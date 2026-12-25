# Security

## Reporting a problem

Please report security problems privately, not in a public issue: on this repository, open
**Security › Report a vulnerability**. Say which system and version you use (on a Mac: NikharAI menu › About NikharAI;
on Windows and Ubuntu: at the bottom of NikharAI's settings), what happens and how to make it happen. You'll get an
answer within a week.

## Supported versions

Only the newest release gets security fixes. Update from
[the latest release](https://github.com/paresh-112/nikharai-releases/releases/latest).

| Version | Supported |
|---|---|
| Mac: 0.11.0 and later | Yes |
| Mac: before 0.11.0 | No: update now |
| Windows and Ubuntu (beta): the newest one | Yes |

## Known issues fixed

**Mac, before 0.11.0: the local model server could be read by web pages.** NikharAI runs its model in a server on
`127.0.0.1`. Before 0.11.0 that server had no key and accepted requests from any web page, so a page open in
your browser could read its state, including the last text NikharAI sent the model, unless the browser
blocked pages from reaching your own computer. From 0.11.0 the server needs a secret key that only
NikharAI knows, and its web page and state endpoint are turned off.

## What NikharAI does with your text

Your text, images and settings stay on your computer: the model runs locally, and NikharAI connects to the
internet only to download the models you choose from Hugging Face and, from 0.11.1, to read the newest
version number from this repository's public release list once a day (turn it off in the menu, or in the settings on
Windows and Ubuntu). Where an app doesn't show its selection to the system, NikharAI briefly uses the clipboard to copy
it and then puts your clipboard back; clipboard history apps may see that moment.
