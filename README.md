<p align="center">
  <img src=".github/assets/mana-mark.webp" width="72" height="72" alt="">
</p>

<h1 align="center">Mana for Mac</h1>

<p align="center">
  <strong>One memory for Claude, Codex and Cursor, on your Mac.</strong><br>
  What you tell one agent, the others can find. You see all of it in one window.
</p>

<p align="center">
  <a href="https://github.com/scalarmind/mana-mac/releases"><strong>Download the .dmg file</strong></a>, drag Mana to Applications, then <a href="#open-it-the-first-time">allow it one time</a>.
</p>

<p align="center">
  Beta 0.1.1 · macOS 14 or later · Apple chip · <a href="#licence">Free, FSL-1.1-ALv2</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/memories-dark.webp">
    <img src=".github/assets/memories-light.webp" width="820" alt="The window of Mana for Mac. On the left the library, in the middle a list of memories, on the right the memory &quot;A wrong reading is marked, never deleted&quot; with its reason and two related memories.">
  </picture>
</p>

## What you can do with it

### Tell it once

Say "Remember that …" to an agent, or click **+** and write it yourself. Your other connected agents can find it.

An invented example: Nora and a few volunteers look after a river, and she builds a map of what they measure. On Monday she tells Claude Code that a wrong reading is marked, never deleted, because they once lost a storm that way. On Thursday Codex plans to delete the wrong rows. It looks in Mana first, and marks them.

The search finds a memory by its words. Turn on **Find by meaning**, and it also finds what you ask in other words.

### Keep what matters from a meeting

Use the note taker you like. Choose the folder where your notes are, such as an Obsidian vault, or paste a note from any app.
Under **Worth keeping** you see what was learned or decided. Tick a line and save it, and it is a memory that your agents can find. The other lines stay in your notes.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/worth-keeping-dark.webp">
    <img src=".github/assets/worth-keeping-light.webp" width="820" alt="The meeting Spring planting. Under Worth keeping stand three lines. Two have a tick, and the button says Save 2 memories.">
  </picture>
</p>

Claude Code looks for these lines when you ask it to. Without Claude Code, Mana shows the lines under headings such as Decisions.

Mana can also write a meeting down itself, while people speak. It keeps no sound file. This needs macOS 26, and a meeting starts only after you confirm that everybody knows and agrees.

### Go on in the agent you like

Open a memory in Claude, Claude Code, ChatGPT, Cursor or VS Code. Mana writes the text in the box, and you decide if you send it.

**Ways to work**, in **Settings > Agents**, are four messages that are ready to use: keep a decision with its reason, look before a new task, keep the lesson of a fault, and see what you learned this week. Open one in your agent, or add it to Claude Code as a command, such as `/mana-decision`.

### Find your notes and your team's memories too

Choose an Obsidian vault for the search, and its notes show in the search of this window. Your agents do not see them there.
When your organization uses [Mana](https://mana.scalarmind.com), sign in and its memories stand in the same list.

## Quick start

1. Download the `.dmg` file, drag **Mana** to **Applications**, and [open it the first time](#open-it-the-first-time).
2. Connect an agent in the first steps, or later with **Connect** in **Settings > Agents**. You see the change first, and nothing changes before your click.
3. Start a new session of that agent. Say: *"Remember that our API uses snake_case field names."*
4. Connect a second agent, and ask it how the API names its fields.

You need no account for this.

### Open it the first time

Apple has not checked this beta: it has no signature of an Apple developer account. So macOS stops it the first time.
[Apple advises](https://support.apple.com/guide/mac-help/mh40616/mac) not to open an app that it has not checked. Go on only when you trust us and the file.

1. Open **Mana** in Applications. macOS says that it could not verify the app. Click **Done**, not **Move to Trash**.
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

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/agents-dark.webp">
    <img src=".github/assets/agents-light.webp" width="820" alt="Settings, Agents. Claude Code, Cursor and Codex are connected to the memories on this Mac, each with the time of its last memory.">
  </picture>
</p>

**The Mana plugin** for Claude Code is for people who are signed in to an organization. **Settings > Agents** can install it, and shows the commands first. For the memories on your Mac you do not need it.

## Privacy

Your memories, your settings, the index of your Obsidian notes and the words of your meetings are in `~/Library/Application Support/Mana`. We cannot read them, and we make no backup of them.
Your meeting notes stay where they are. Mana reads the ones in the folder that you choose, and copies none.

Mana for Mac sends no usage counts, no crash reports and no identifier of your Mac. About once a day it asks GitHub if there is a new version. GitHub shows us how often that happens, so we know about how many Macs use Mana, but not which ones. You can switch it off in **Settings > Updates**.

These connections leave your Mac:

- **GitHub:** to look for a new version, and when you download one, the model that tells speakers apart, or the plugin. It gets your IP address, the time and the name of the file.
- **Hugging Face:** only when you download a model in **Settings**. It gets your IP address, the time and the names of the files.
- **Apple:** only when you download a language for your meetings. It gets what macOS sends for such a download.
- **The company of your agent:** when a connected agent reads a memory, and when you let it read the notes or the words of a meeting, by a click or, if you switched that on, after each meeting. It gets what the agent reads.
- **Our server, mcp.mana.scalarmind.com:** only when you sign in to an organization, or when an agent of yours is connected to it already. It gets your sign-in, what you search there and the memories that you add there.

The app opens a link in your browser only after a click.

## What it cannot do yet

- **No check by Apple.** That is why the first start takes four steps.
- **No Mac with an Intel chip.**
- **No sync.** The memories of one Mac stay on that Mac. For two Macs or a team, you need an organization in [Mana](https://mana.scalarmind.com).
- **No backup by itself.** Use **Export**, or your own backup of the Mac.
- **No button that changes or deletes one memory.** Ask an agent to correct it or to take it back. Its text stays on the disk until you delete the folder of Mana.
- **The window is in English only.** Memories and meetings can be in other languages.
- **Notes that Mana writes need your eye.** The model on your Mac gets names, numbers and who said what wrong at times. It needs 16 GB of memory and a download of about 5 GB.

## Questions

**Where is the source code?**

Not here. This repository holds the downloads, the updates and this page. The memory inside the app is [Mana Memory](https://github.com/scalarmind/mana-memory), which you can read, and also run without the app.

**How large is it?**

About 210 MB on the disk, and 48 MB to download. The models are not in it: the one for **Find by meaning** takes 87 MB more.

**How do updates work?**

Mana offers a new version, and you install it with one click. **Update by itself** is off until you turn it on.
Each update has our own signature. Mana refuses a file without it, a file that is not whole, and an older version.
When a new version cannot open your memories, the version of before comes back with them.

<details>
<summary>After an update</summary>

- When you were signed in to your organization, sign in again. Mana says so, and the memories on your Mac stay.
- When you leave version 0.1.0, first let Mana send what waits in its menu. What was not sent to the organization is lost.
- When macOS refuses the change, allow Mana in **System Settings > Privacy & Security > App Management**.

</details>

**How do I remove it?**

Do it in this order, because Mana cannot undo its connections when the app is gone:

1. To keep your memories as Markdown files, use **Export** in **Settings**.
2. In **Settings > Agents**, click **Undo all**, and **Remove** beside the plugin and each way to work that you added. If you are signed in, click **Sign out** under **Organization**.
3. Click the Mana icon in the menu bar, then **Quit**.
4. In Applications, put **Mana** in the Trash.
5. In the Finder, select **Go > Go to Folder** and enter `~/Library/Application Support`. Put the folder `Mana` in the Trash, then empty it.

Step 5 deletes the memories of this Mac. It also deletes the copies of settings files, which can hold passwords and keys. Backups, such as Time Machine, can still hold these files.

## Report a fault

[Open an issue](https://github.com/scalarmind/mana-mac/issues/new/choose). Everybody can read it, so do not paste a memory, a key or a settings file.
For a security problem, follow [SECURITY.md](SECURITY.md). For ideas and pull requests, read [CONTRIBUTING.md](CONTRIBUTING.md). For all else, write to <contact@scalarmind.com>.

## Licence

You may use the app for free, at home and at work, copy it, change it and pass it on with its licence, but not in a commercial product or service that competes with ours.
Two years after we publish a version, you may also use that version under the Apache License 2.0.

The full text is the Functional Source License 1.1 (FSL-1.1-ALv2): [LICENSE.md](LICENSE.md). It is about the app as you download it, and does not promise its source code.
The parts that others made keep their own licences: [NOTICE.md](NOTICE.md) names them.
