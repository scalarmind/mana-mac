# Mana for Mac

Mana for Mac keeps the memories of your AI agents on your Mac, and shows them in one window where you search, add and export them.
When your organization uses [Mana](https://mana.scalarmind.com), you can sign in and find its memories in the same list.

This is a beta. This repository holds the downloads and the updates. It holds no source code of the app.

## What it needs

- A Mac with an Apple chip (M1 or later). It does not run on a Mac with an Intel chip.
- macOS 14 or later.
- About 270 MB on the disk. The search by meaning is optional and takes 87 MB more.

It connects to Claude Code, Claude Desktop, Cursor, Codex and OpenCode. You need no account to keep memories on your Mac.

## Download

Open [Releases](https://github.com/scalarmind/mana-mac/releases), and take the `.dmg` file of the newest **Mana for Mac** beta.
The release named "Not a download" is a file for the app itself.

### Check the file

Each release shows the SHA-256 of its file. In Terminal, run this command and compare the two:

```
shasum -a 256 ~/Downloads/Mana-for-Mac-*.dmg
```

The same number means that the file came whole and is the one of that page. Download it only from this repository or from mana.scalarmind.com.

## Open it the first time

Apple has not checked this beta: it has no signature of an Apple developer account. So macOS stops it the first time.
[Apple advises](https://support.apple.com/guide/mac-help/mh40616/mac) not to open an app that it has not checked. Go on only when you trust us and the file.

1. Open the `.dmg` file and drag **Mana for Mac** to **Applications**.
2. Open **Mana for Mac** in Applications. macOS says that it could not verify the app. Click **Done**, not **Move to Trash**.
3. Open **System Settings > Privacy & Security** and scroll down to **Security**.
4. Click **Open Anyway**. The button is there for about an hour after step 2.
5. Confirm, and enter your Mac password.

The words can differ a little between versions of macOS. When your company manages your Mac, it can forbid this.
After you opened it, Mana takes the download mark of macOS off its own files, so that your agents can start its helper.

## Connect your agents

In **Setup**, **Connect** adds Mana to the settings of an agent. The window shows the change first, and nothing changes before your click.
Mana keeps one copy of the settings file as it was. **Undo all** takes Mana out again.

## Updates

- Mana looks for a new version at most once a day. You install it with one click.
- **Update by itself** is off until you turn it on. With **Look for new versions** off, Mana asks nothing.
- Each update has our own signature. Mana refuses a file without it, a file that is not whole, and an older version.
- When a new version cannot open your memories, the version of before comes back with them.
- When you are signed in to your organization, macOS asks after each update if Mana may use its item in the Keychain. Enter your Mac password and click **Always Allow**.
- When macOS refuses the change, allow Mana in **System Settings > Privacy & Security > App Management**.

## What stays on your Mac, and what leaves it

These stay on your Mac, in `~/Library/Application Support/Mana for Mac`: your own memories, your settings, the index of your Obsidian notes, and the copies of settings files. We cannot read them. We make no backup of them.

These connections leave your Mac:

| To | When | What it gets |
|---|---|---|
| GitHub | at most once a day by itself, when you click **Check now**, and when you download a version | your IP address, the time and the name of the file, not the version that you have |
| Hugging Face | once, only when you turn on **Find by meaning** | your IP address, the time and the names of the files |
| mcp.mana.scalarmind.com, our server | only when you sign in to an organization, or when an agent of yours is connected to it already | your sign-in, what you search there and the memories that you add there |

- The app sends no usage counts, no crash reports and no identifier of your Mac.
- An agent that you connect can read the memories of your Mac. It sends what it reads to the company that runs its model, as it does with your other files.
- The app opens a link in your browser only after a click.

## Remove it

Do this in this order, because Mana cannot undo its connections when the app is gone:

1. To keep your memories as Markdown files, use **Export** in **Settings**.
2. In **Setup**, click **Undo all**. If you are signed in, click **Sign out** in **Settings**.
3. Click the Mana icon in the menu bar, then **Quit**.
4. Put **Mana for Mac** in the Trash.
5. In the Finder, select **Go > Go to Folder** and enter `~/Library/Application Support`. Put the folder `Mana for Mac` in the Trash, then empty it.

Step 5 deletes the memories of this Mac. It also deletes the copies of settings files, which can hold passwords and keys. Backups, such as Time Machine, can still hold these files.

## Report a fault

[Open an issue](https://github.com/scalarmind/mana-mac/issues/new/choose). Everybody can read it, so do not paste a memory, a key or a settings file.
For a security problem, follow [SECURITY.md](SECURITY.md). For all else, write to <contact@scalarmind.com>.

## Licence

Mana for Mac, and Mana Memory in it, have the Functional Source License 1.1 (FSL-1.1-ALv2): [LICENSE.md](LICENSE.md).

You may use the app for free, at home and at work, and copy it, change it and pass it on with its licence, but not in a commercial product or service that competes with ours.
Two years after we publish a version, you may also use that version under the Apache License 2.0.

The licence is about the app as you download it. It does not promise the source code of the app, and this repository has none.
The parts that others made keep their own licences: [NOTICE.md](NOTICE.md) names them.
