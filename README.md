# NikharAI for Mac, Windows and Ubuntu

Select text in any app and NikharAI helps you with it, in Hindi, Gujarati, English or any mix of them:

- **Coding agent prompts:** a rough Hinglish or Gujarati note becomes a clear English instruction for Claude
  Code, Cursor, Codex or GitHub Copilot.
- **Suggestions and grammar check:** your English checked with one click or Tab, with three ways to say it.
- **Ask NikharAI:** ask anything about the selected text in your own words.
- **Reply:** answer a chat or an email from what you type in your own language, in any of six tones.
- **Images and screenshots:** copy a screenshot with ⌃⇧⌘4 and ask about it (only on the Mac for now).
- **Meaning:** any word or paragraph explained in simple English and your language.

A small model runs on your own computer, so your text and images never leave it.

Website and guide: **https://pareshprajapati.netlify.app/nikharai/** · Designed and built by
[Paresh Prajapati](https://pareshprajapati.netlify.app/).

This repository only holds the downloads.

## Download

| System | Download | Version |
|---|---|---|
| Mac | **[NikharAI.dmg](https://github.com/paresh-112/nikharai-releases/releases/latest/download/NikharAI.dmg)** | the newest |
| Windows | **[NikharAI-Setup.exe](https://github.com/paresh-112/nikharai-releases/releases/download/desktop-v0.1.0/NikharAI-Setup.exe)** | 0.1.0, beta |
| Ubuntu | **[NikharAI_amd64.deb](https://github.com/paresh-112/nikharai-releases/releases/download/desktop-v0.1.0/NikharAI_amd64.deb)** | 0.1.0, beta |

The Mac app and the Windows and Ubuntu app have their own version numbers. Releases for Windows and Ubuntu are tagged
`desktop-v…` and marked as pre-releases; "Latest" is always the Mac app.

Each release lists what changed and includes a `.sha256` file. To check a download, save both files to
Downloads and run `cd ~/Downloads && shasum -a 256 -c NikharAI.dmg.sha256` in Terminal: it should say `OK`.

**Using a Mac version before 0.11.0? Update now.** In those versions, a web page open in your browser could read
NikharAI's local model server, including your last text. See [SECURITY.md](SECURITY.md).

## Requirements

**Mac**

- A Mac with Apple silicon (M1 or later)
- macOS 14 Sonoma or later
- 8 GB of memory
- About 3 GB of free disk space for the model, downloaded once (about 560 MB more to ask about images)

**Windows and Ubuntu (beta)**

- Windows 10 or 11, or Ubuntu 22.04 or later, on a 64-bit Intel or AMD processor
- 8 GB of memory, or 4 GB with the smallest model
- About 3.5 GB of free disk space for the model, downloaded once

No account, no API key and no subscription.

## Install on a Mac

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

## Install on Windows (beta)

1. Open `NikharAI-Setup.exe`. It isn't signed, so Windows may say *Windows protected your PC*: click **More info**, then
   **Run anyway**. It installs for you only and needs no administrator rights.
2. Open NikharAI and download the model once.
3. Select text in any app and press **Ctrl+Alt+P**.

## Install on Ubuntu (beta)

1. In your Downloads folder, run `sudo apt install ./NikharAI_amd64.deb`.
2. Open NikharAI and download the model once. If you see **Add the shortcut**, click it.
3. Select text in any app and press **Ctrl+Alt+P**. On Ubuntu's Wayland desktop, NikharAI copies the new text and you
   press **Ctrl+V**.

## Security

Found a security problem? Please report it privately: **Security › Report a vulnerability** on this
repository. Details in [SECURITY.md](SECURITY.md).
