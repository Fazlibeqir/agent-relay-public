# Agent Relay

Agent Relay turns an idea, or a project you already have, into a plan and builds it task by task with several AI tools while you watch. It is a desktop app with its own window. You stay in charge: it shows what each AI is doing, runs your project's tests, has a second AI review the work, and waits for your decision before a task counts as done.

This repository only holds the **downloads**. The source code is private.

> **Status: beta.** Expect rough edges. Please report what you find (see [Reporting problems](#reporting-problems)).

## Download

Get the latest build from the **[Releases page](../../releases/latest)**.

| System | File | Run it |
|---|---|---|
| Windows 10 or 11 (64-bit) | `AgentRelay-windows-x64.zip` | Extract the zip, then double-click `AgentRelay.exe`. |
| Linux (x86_64, normal desktop) | `AgentRelay-linux-x86_64.tar.gz` | `tar -xzf AgentRelay-linux-x86_64.tar.gz && ./AgentRelay/AgentRelay` |

**Windows:** if the Microsoft WebView2 runtime is missing, Agent Relay offers to install it. For browser mode instead of the app window, run `AgentRelay.exe --open`.

**Linux:** you need a few system libraries, including the graphics driver and C++ runtime. On Debian or Ubuntu:

```
sudo apt install libnss3 libxkbcommon-x11-0 libxcb-cursor0 libasound2 libgl1 libgbm1 libstdc++6
```

The Linux build passes an automated start-up check on clean machines, but a person has not yet used its terminals, package installs and relay start on a real desktop. Treat it as less proven than Windows.

## What you need

- **git** and **Python 3**. The app's first screen checks for them.
- At least one AI tool the app can drive. The app helps you install the tools and sign in. Agent Relay does not include any AI service: you use your own accounts and their usage limits.

## Check your download

Every release includes `SHA256SUMS.txt`. Compare the checksum of your file with the line in that list.

Windows (PowerShell):

```
Get-FileHash .\AgentRelay-windows-x64.zip -Algorithm SHA256
```

Linux:

```
sha256sum -c --ignore-missing SHA256SUMS.txt
```

If the values differ, do not run the file.

## Updates

Builds from v0.3.53 on check this repository for newer versions and tell you when one is available. Older builds cannot see this repository, so download the latest release once by hand. The app only accepts version tags that look like `v1.2.3` and verifies the downloaded file against `SHA256SUMS.txt` before using it.

## Your data

Your projects stay on your computer. The update check is a plain request for the latest release with a fixed program name and no project data. Each release also lists the third-party software it contains in the `THIRD-PARTY-NOTICES` files.

## Licence

Copyright © 2026 Fazlibeqir. **All rights reserved.** You may download Agent Relay from the official releases page and run it on your own computers. You may not copy, redistribute, sell or sublicense it without written permission. Software and files you build with Agent Relay belong to you. The full text is included in each download as `LICENSE.txt`. This licence text is still a draft pending a legal read.

## Reporting problems

Open an [issue](../../issues) and include:

- the version (shown in the app's About box),
- your system (Windows or Linux, and which version),
- what you did, what you expected, and what happened,
- any error text shown in the app.

Do not post passwords, access tokens or private project files. Redact them first.
