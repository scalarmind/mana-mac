<p align="center">
  <img src=".github/assets/mana-mark.webp" width="72" height="72" alt="">
</p>

<h1 align="center">Mana for Mac</h1>

<p align="center">
  <strong>One memory for Claude, Codex and Cursor, on your Mac.</strong><br>
  What you tell one agent, the others can find. You see all of it in one window.
</p>

<p align="center">
  <a href="https://github.com/scalarmind/mana-mac/releases"><strong>Download the .dmg file</strong></a>, drag Mana for Mac to Applications, then <a href="#open-it-the-first-time">allow it one time</a>.
</p>

<p align="center">
  Beta 0.1.0 · macOS 14 or later · Apple chip · <a href="#licence">Free, FSL-1.1-ALv2</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/memories-dark.webp">
    <img src=".github/assets/memories-light.webp" width="820" alt="The window of Mana for Mac. On the left the library, in the middle a list of memories, on the right the memory Pump oil with its text and a related memory.">
  </picture>
</p>

## What you can do with it

### Tell it once

Say "Remember that …" to an agent, or click **+** and write it yourself. Your other connected agents can find it.
The search finds a memory by its words. Turn on **Find by meaning**, and it also finds what you ask in other words.

### Go on in the agent you like

Open a memory in Claude, Claude Code, ChatGPT, Cursor or VS Code. Mana writes the text in the box, and you decide if you send it.
**Export** writes your memories as Markdown files.

### Find your notes and your team's memories too

Choose an Obsidian vault, and its notes show in the search of this window. Your agents do not see them there.
When your organization uses [Mana](https://mana.scalarmind.com), sign in and its memories stand in the same list.

### Write down a meeting

Mana writes the words while people speak, and shows what you already know about the subject. No sound file is kept.
Afterwards your Mac or your agent writes the notes. You choose which lines become a memory.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/meeting-dark.webp">
    <img src=".github/assets/meeting-light.webp" width="820" alt="A meeting in French while it runs. The words of each side stand in the middle. On the right, Mana shows an earlier memory with another price.">
  </picture>
</p>

This part needs macOS 26. Ask everybody first: a meeting starts only after you confirm that all know and agree.

## Quick start

1. Download the `.dmg` file, drag **Mana for Mac** to **Applications**, and [open it the first time](#open-it-the-first-time).
2. In **Setup**, click **Connect** beside an agent. The window shows the change first, and nothing changes before your click.
3. Start a new session of that agent. Say: *"Remember that our API uses snake_case field names."*
4. Connect a second agent, and ask it how the API names its fields.

You need no account for this.

### Open it the first time

Apple has not checked this beta: it has no signature of an Apple developer account. So macOS stops it the first time.
[Apple advises](https://support.apple.com/guide/mac-help/mh40616/mac) not to open an app that it has not checked. Go on only when you trust us and the file.

1. Open **Mana for Mac** in Applications. macOS says that it could not verify the app. Click **Done**, not **Move to Trash**.
2. Open **System Settings > Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway**. The button is there for about an hour after step 1.
4. Confirm, and enter your Mac password.

The words can differ a little between versions of macOS. When your company manages your Mac, it can forbid this.

<details>
<summary>Check the file before you open it</summary>

Each release shows the SHA-256 of its file. In Terminal, run this command and compare the two:

```sh
shasum -a 256 ~/Downloads/Mana-for-Mac-*.dmg
```

The same number means that the file came whole and is the one of that page. Download it only from this repository or from mana.scalarmind.com.
After you opened the app, it takes the download mark of macOS off its own files, so that your agents can start its helper.

</details>

## Works with

| Agent | Keeps and finds memories | Opens a memory from the window |
|---|---|---|
| Claude Code | yes | yes |
| Claude Desktop | yes | yes |
| Codex | yes | yes, in the ChatGPT app |
| Cursor | yes | yes |
| OpenCode | yes | no |
| VS Code | no | yes |

An agent that runs on a website, such as claude.ai in a browser, cannot reach the memories of your Mac.

**Connect** adds Mana to the settings of the agent. It can also add short rules, so that the agent searches and stores by itself.
Mana keeps one copy of each file as it was. **Undo all** takes Mana out again.

## Privacy

Your memories, your settings, the index of your Obsidian notes and the words of your meetings are in `~/Library/Application Support/Mana for Mac`. We cannot read them, and we make no backup of them.
The app sends no usage counts, no crash reports and no identifier of your Mac.

These connections leave your Mac:

- **GitHub:** at most once a day to look for a new version, and when you download a version or the model that tells speakers apart. It gets your IP address, the time and the name of the file.
- **Hugging Face:** only when you download a model in **Settings**. It gets your IP address, the time and the names of the files.
- **Apple:** only when you download a language for your meetings. It gets what macOS sends for such a download.
- **The company of your agent:** when a connected agent reads a memory, and when you release the words of a meeting to it. It gets what the agent reads.
- **Our server, mcp.mana.scalarmind.com:** only when you sign in to an organization, or when an agent of yours is connected to it already. It gets your sign-in, what you search there and the memories that you add there.

You can switch off **Look for new versions**. Then the app asks GitHub nothing by itself.
The app opens a link in your browser only after a click.

## What it cannot do yet

- **No check by Apple.** That is why the first start takes four steps.
- **No Mac with an Intel chip.**
- **No sync.** The memories of one Mac stay on that Mac. For two Macs or a team, you need an organization in [Mana](https://mana.scalarmind.com).
- **No backup by itself.** Use **Export**, or your own backup of the Mac.
- **No button that changes or deletes one memory.** Ask an agent to correct it or to take it back. Its text stays on the disk until you delete the folder of Mana.
- **The window is in English only.** Memories and meetings can be in other languages.
- **Meeting notes need your eye.** The model on your Mac gets names, numbers and who said what wrong at times. It needs 16 GB of memory and a download of about 5 GB.

## Questions

**Where is the source code?**

Not here. This repository holds the downloads, the updates and this page. The memory inside the app is [Mana Memory](https://github.com/scalarmind/mana-memory), which you can read, and also run without the app.

**How large is it?**

About 340 MB on the disk. The models are not in it: the one for **Find by meaning** takes 87 MB more.

**How do updates work?**

Mana offers a new version, and you install it with one click. **Update by itself** is off until you turn it on.
Each update has our own signature. Mana refuses a file without it, a file that is not whole, and an older version.
When a new version cannot open your memories, the version of before comes back with them.

<details>
<summary>macOS asks for something after an update</summary>

- When you are signed in to your organization, macOS asks after each update if Mana may use its item in the Keychain. Enter your Mac password and click **Always Allow**.
- When macOS refuses the change, allow Mana in **System Settings > Privacy & Security > App Management**.

</details>

**How do I remove it?**

Do it in this order, because Mana cannot undo its connections when the app is gone:

1. To keep your memories as Markdown files, use **Export** in **Settings**.
2. In **Setup**, click **Undo all**. If you are signed in, click **Sign out** in **Settings**.
3. Click the Mana icon in the menu bar, then **Quit**.
4. Put **Mana for Mac** in the Trash.
5. In the Finder, select **Go > Go to Folder** and enter `~/Library/Application Support`. Put the folder `Mana for Mac` in the Trash, then empty it.

Step 5 deletes the memories of this Mac. It also deletes the copies of settings files, which can hold passwords and keys. Backups, such as Time Machine, can still hold these files.

## Report a fault

[Open an issue](https://github.com/scalarmind/mana-mac/issues/new/choose). Everybody can read it, so do not paste a memory, a key or a settings file.
For a security problem, follow [SECURITY.md](SECURITY.md). For ideas and pull requests, read [CONTRIBUTING.md](CONTRIBUTING.md). For all else, write to <contact@scalarmind.com>.

## Licence

You may use the app for free, at home and at work, copy it, change it and pass it on with its licence, but not in a commercial product or service that competes with ours.
Two years after we publish a version, you may also use that version under the Apache License 2.0.

The full text is the Functional Source License 1.1 (FSL-1.1-ALv2): [LICENSE.md](LICENSE.md). It is about the app as you download it, and does not promise its source code.
The parts that others made keep their own licences: [NOTICE.md](NOTICE.md) names them.
