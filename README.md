# NikharAI for macOS

Select text in any app and NikharAI helps you with it, in Hindi, Gujarati, English or any mix of them:

- **Coding agent prompts:** a rough Hinglish or Gujarati note becomes a clear English instruction for Claude
  Code, Cursor, Codex or GitHub Copilot.
- **Suggestions and grammar check:** your English checked with one click or Tab, with three ways to say it.
- **Ask NikharAI:** ask anything about the selected text in your own words.
- **Reply:** answer a chat or an email from what you type in your own language, in any of six tones.
- **Images and screenshots:** copy a screenshot with ⌃⇧⌘4 and ask about it.
- **Meaning:** any word or paragraph explained in simple English and your language.

A small model runs on your Mac, so your text and images never leave it.

Website and guide: **https://pareshprajapati.netlify.app/nikharai/** · Designed and built by
[Paresh Prajapati](https://pareshprajapati.netlify.app/).

This repository only holds the downloads.

## Download

**[Download NikharAI.dmg](https://github.com/paresh-112/nikharai-releases/releases/latest/download/NikharAI.dmg)** (newest version)

Each release lists what changed and includes a `.sha256` file. To check a download, save both files to
Downloads and run `cd ~/Downloads && shasum -a 256 -c NikharAI.dmg.sha256` in Terminal: it should say `OK`.

**Using a version before 0.11.0? Update now.** In those versions, a web page open in your browser could read
NikharAI's local model server, including your last text. See [SECURITY.md](SECURITY.md).

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 14 Sonoma or later
- 8 GB of memory
- About 3 GB of free disk space for the model, downloaded once (about 560 MB more to ask about images)

No account, no API key and no subscription.

## Install

1. Open `NikharAI.dmg` and drag NikharAI onto the Applications folder.
2. Open NikharAI from Applications. It is free and not notarized by Apple, so macOS says it can't check
   the app: click **Done**. Then open **System Settings › Privacy & Security**, click **Open Anyway** next
   to the message about NikharAI, and confirm. You do this once for each version.
3. NikharAI appears in the menu bar and opens its setup window. Allow **Accessibility** there, so it can
   read the text you select and put the result back. From 0.11.2 on, updates keep this permission (every
   release is signed with the same certificate); coming from 0.11.1 or earlier, allow it once more.
4. NikharAI turns on **Open at Login** the first time it runs from Applications, so it starts after every
   restart. Turn it off in its menu if you'd rather open it yourself.

From 0.11.1, NikharAI tells you when a new version is out: once a day it reads the newest version number from
this repository's release list, shows a notification and adds **Update Available** to its menu. Nothing about
you or your text is sent; turn it off with **Check for Updates Daily** in the menu.

## Security

Found a security problem? Please report it privately: **Security › Report a vulnerability** on this
repository. Details in [SECURITY.md](SECURITY.md).
