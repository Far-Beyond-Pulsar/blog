---
title: "Your Editor Has an API for AI"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "mcp", "ai", "tooling", "profiling", "security"]
description: "The Pulsar editor can host a Model Context Protocol server, so an external assistant can read the log, check the Problems panel, run a build and query a profile instead of guessing from source files. It is off by default. This is what it exposes, how it is locked down and how a plugin adds a tool."
thumbnail: ./assets/mcp-settings.jpg
---

A coding assistant pointed at a game project can read the source, and that is about all. It cannot see that the build failed, what the log said, which object is selected or why the frame rate dropped. So you copy and paste, and describe your screen in words.

The Pulsar editor can host a [Model Context Protocol](https://modelcontextprotocol.io) server that closes that gap. A client such as Claude Code or an IDE connects to the **running editor** and calls tools on it. It is entirely optional and **off by default**.

![The MCP Server page in Editor Settings: one switch, off by default and turned on here, and a port.](./assets/mcp-settings.jpg)

## 1. What it can ask

The number of tools depends on which plugins are enabled. The editor we counted offered 113: 51 marked read-only and 12 marked destructive, with the rest ordinary edits.

| Area | Examples |
|---|---|
| Build and run | start, stop, status, output |
| Logs | search with filters, or wait for the next matching line |
| State of the editor | tasks, threads, problems, plugins |
| Performance | live frame timings, recordings, queries over a profile |
| Level | list and inspect objects, camera, components, undo and redo |
| Graphs and code | Blueprint and material nodes, reading open files, diagnostics |
| Capture | a screenshot of the viewport to a file |

The level, graph and code tools are the same ones the editor's own chat panel uses. There is one set of tools with two ways in, not a second integration to keep in step.

## 2. Answering with evidence

The tools we find most interesting are the ones that only read. "Why is this slow?" is a question an assistant normally answers by guessing from code. Here it can record a profile and ask the recording.

A recording is queryable with read-only SQL, with one row per timed scope:

```sql
SELECT name, COUNT(*) AS calls, MAX(duration_ns) / 1e6 AS worst_ms
FROM profile_events
GROUP BY name
ORDER BY worst_ms DESC
LIMIT 10;
```

There are canned tools on top for frame time percentiles, GPU time per pass, input latency, memory by owner and a before-and-after comparison of two recordings. One of them even reports the scopes that are mostly their own time, which is to say where the profiler needs finer markers.

![A recording open in the Profiler window: the same data these tools query.](./assets/profiler.jpg)

Where a value is not available, the answer says `n/a` rather than zero. A zero invites a confident wrong conclusion.

## 3. Locking it down

An HTTP server that can edit your project deserves some paranoia, even on your own machine.

- **Loopback only.** It binds to `127.0.0.1`, never to the network.
- **A fresh token every start.** 256 random bits, compared in constant time, written to a file in your user's app data and not into the project, so it cannot end up in version control. The file is deleted when the server stops.
- **DNS rebinding is refused.** A web page in your browser can try to reach local services. The server rejects any request whose `Host` or `Origin` is not loopback.
- **Annotated tools.** Each says whether it reads, writes or destroys, so a client can ask you before the ones that matter.
- **Visible.** The server and its workers are ordinary editor services, listed in [the Tasks window](/2026-12-08-nothing-runs-unseen) with everything else.

Be clear about what this does not do. Anything running as your user can read the token file, and a connected client can do what its tools allow, including deleting objects. Leave the switch off when you are not using it, and keep your project in version control.

## 4. Connecting

Turn it on in Editor Settings, and the editor writes an endpoint file containing the URL, the token and a ready-made client configuration:

```json
{
  "mcpServers": {
    "pulsar": {
      "type": "http",
      "url": "http://127.0.0.1:47832/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

You do not need an assistant to use it. It is plain JSON-RPC over HTTP:

```powershell
$e = Get-Content "$env:APPDATA\Pulsar\Pulsar_Engine\data\mcp\endpoint.json" | ConvertFrom-Json
Invoke-RestMethod $e.url -Method Post -Headers @{ Authorization = "Bearer $($e.token)" } `
  -ContentType application/json `
  -Body '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"build_status","arguments":{}}}'
```

## 5. The same commands for people

Once every system describes its actions with a name, a schema and a function, that list is useful to humans too. In the editor's terminal, a line starting with `pulsar` runs the same tools:

```text
pulsar show performance
pulsar help
```

Arguments come from each tool's schema, and results print as tables. Nobody writes a terminal command separately; registering the tool is enough.

![The editor terminal running pulsar show performance and printing the result as tables.](./assets/terminal-performance.jpg)

The 8 frames a second in that capture is deliberate: a viewport in a window without focus slows down to leave the GPU alone.

## 6. Adding a tool from a plugin

A tool is one registration:

```rust
p.add(McpToolRegistration {
    origin: pulsar_plugins::origin!(),
    name: "voxel_bake",
    // title, description, input_schema, annotations
    call: bake,
});
```

`call` takes the arguments as JSON text and returns strings, so nothing with a complicated memory layout crosses a library boundary. The server contains no tool code at all. Disable the plugin and its tools leave the list.

Tools run on a server worker, never on the UI thread. One that needs the UI, to open a tab for instance, hops there with a timeout.

## 7. What is missing

It is a request and response server. There is no streaming, so watching a build means a tool that waits for the next matching log line, which has the advantage of working with every client. There is no stdio transport; a client that only speaks stdio needs a bridge. It cannot yet send input to a running game or frame a chosen object in the viewport.
