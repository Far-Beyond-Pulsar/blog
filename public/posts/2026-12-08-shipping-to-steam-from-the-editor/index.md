---
title: "Shipping to Steam From the Editor"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "plugins", "steam", "publishing", "build"]
description: "Pulsar's editor now has a publish button. The engine knows no store: a publisher is a plugin, and the first one builds your game and hands it to SteamCMD. This is how it works, what it refuses to do, and why we have not yet proven it against a live Steam app."
thumbnail: ./assets/publish-list.jpg
---

Building a game is one button. Getting that build to players is usually a folder of scripts that one person on the team understands: which output goes to which depot, which files to leave out, which account signs in and what must never be set live by accident.

We have added a publish button to the editor, and a first publisher behind it for Steam.

**Read this before relying on it:** the Steam publisher has not been proven against a live Steam app. No real upload has been tested. What exists is the code and unit tests for the parts that do not need Steam. Section 7 has the details.

![The publish list at the right end of the editor's toolbar, with Steam greyed out and saying what is missing.](./assets/publish-list.jpg)

## 1. The engine knows no store

As with [object kinds](/2026-11-17-every-kind-is-a-plugin) and [scripting languages](/2026-12-08-scripting-languages-are-plugins), nothing in the engine or editor knows what Steam is. A publisher is a plugin that makes one registration:

```rust
p.add(Publisher {
    origin: p.origin(),
    id: settings::OWNER,
    label: "Steam",
    handles,
    requirements,
    destination: |_| SteamSettings::from_project().destination(),
    publish: |request| Box::pin(upload::publish(request, SteamSettings::from_project())),
});
```

Each field answers one question. Which platforms do you take? What is still missing? Where would an upload go? And then the upload itself, which receives the packaged builds, a work folder of its own and a channel for log lines.

A plugin's configuration is its ordinary project settings, so the publishing system stores none of it. Disable the plugin in the project and Steam leaves the list.

## 2. Greyed until it can work

A publisher that is not configured can be seen but not chosen. Its row says what is missing, and a settings button opens the right page. The checks run off the UI thread, and run again when the settings or the enabled plugins change and each time the list is opened.

For Steam, four things have to be true: there is an App ID, at least one operating system has a depot ID, there is an upload account and `steamcmd` can be found.

![The Steam page under Project Settings, with the app, depot and upload settings still empty.](./assets/steam-settings.jpg)

`steamcmd` is Valve's command-line client, available in the Steamworks SDK. The plugin looks at the path in the settings, then the `STEAMCMD` environment variable, then `PATH`. A configured path that is wrong stays wrong. It is not quietly replaced by some other copy found elsewhere.

## 3. No password in the project

The plugin never asks for a password and never stores one. You sign the upload account in once on the machine, answering Steam Guard in a terminal:

```text
steamcmd +login <account> +quit
```

After that, `steamcmd` keeps the sign-in itself. The upload runs with password prompts disabled, so a missing sign-in fails with the command to run instead of waiting for input nobody can type.

## 4. What one click does

1. The editor asks for confirmation, naming the build configuration, its profile and the destination, for example the app number and whether the build will be set live.
2. It runs the selected build configuration. That configuration must have both its **build** and **pack content** steps on, or publishing stops before it starts.
3. Each platform the publisher takes must have been packaged by its platform plugin.
4. The plugin writes a SteamPipe build script, with one depot per operating system, and runs `steamcmd` on it.

![A build configuration's steps. Publishing needs both the build and the content packing step.](./assets/build-steps.jpg)

The upload is an ordinary [editor task](/2026-12-08-nothing-runs-unseen) with its own log, and `steamcmd`'s output arrives there line by line. Cancelling the build stops the process. The generated script and `steamcmd`'s output stay in the project under `.pulsar/publish/steam/`, so you can read exactly what was sent.

## 5. What it refuses to do

Most of the care in this plugin goes into not doing the wrong thing.

- **The default branch is never set live.** A build is set live only if you name a beta branch. Typing `default` greys the publisher out; promoting a build to everyone stays a deliberate step on Valve's partner site.
- **Two builds cannot share a depot.** If two architectures of one operating system would land in the same depot, the publish fails with an explanation.
- **Debug symbols stay home.** `*.pdb` files are excluded.
- **Settings cannot become commands.** Account and branch names are limited to safe characters, and quotes and control characters are stripped from the build description before it goes into the script.

On macOS output, an `.app` bundle is uploaded as a folder of its own so that it arrives as an `.app`.

There is also **Preview Only**, which has `steamcmd` go through the build without uploading anything. The confirmation says so.

## 6. Writing another publisher

The contract is small on purpose. A publisher for another store or for your own file host needs the registration above, a settings page and an async function that takes finished build folders and returns either a message or an error. It does not need to know how the game was built.

## 7. What has been verified

The unit tests cover what can be checked without a store: that each operating system goes to its own depot, that text cannot break out of its quotes in the script, that unsafe account names and the default branch are refused, how `steamcmd` is located, and how its output is read as success or failure. On the editor side they cover which publisher is selected and which builds are handed over.

What they do not cover is Steam itself. The success and failure cases are fed lines of text written into the tests to look like `steamcmd` output. **We have not run an upload against a real app**, so treat the sign-in handling, the script and the result parsing as unproven. Start with Preview Only, read the generated script, and keep setting builds live by hand until you have watched it work.

The platforms behind it have limits too. Steam depots exist here for Windows, Linux and macOS, but our platform plugins have uneven evidence. A Windows package folder has been built from the editor. The Linux and macOS targets are written and have not been verified on those systems.

Steam and the Steam logo are trademarks of Valve Corporation. The plugin is not an official Valve project, and is not affiliated with or endorsed by Valve.
