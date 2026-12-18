# Axiom

**A private writing assistant that runs on your own computer.** Axiom checks grammar and
spelling, and helps you paraphrase, summarize, translate, change the tone of, and humanize
your writing. Everything runs on your PC: your text is never sent to a server, and there is
no account to create.

This repository holds Axiom's installers and update files only. The source code is kept
private.

**[Download the latest version](https://github.com/AbdullahSofi/axiom-releases/releases/latest)**

## Contents

1. [Install Axiom](#install-axiom)
2. [First launch](#first-launch)
3. [Updates](#updates)
4. [Browser extension](#browser-extension)
5. [What Axiom can do](#what-axiom-can-do)
6. [Privacy](#privacy)
7. [Files in each release](#files-in-each-release)
8. [System requirements](#system-requirements)

## Install Axiom

1. Open the [latest release](https://github.com/AbdullahSofi/axiom-releases/releases/latest).
2. Under **Assets**, download `Axiom_<version>_x64-setup.exe`.
3. Run the file and follow the installer.

Windows may show **"Windows protected your PC"** because the installer is new and not yet
known to Microsoft. Click **More info**, then **Run anyway**. The in-app updater checks a
digital signature on every update before installing it.

## First launch

Axiom ships without AI models, so the installer stays small. On first launch it asks which
models you want, and nothing downloads until you choose.

| Model | Used for | Size |
|---|---|---|
| **Grammar & spelling** | Marking and fixing mistakes | about 0.5 GB |
| **Writing model, Standard** | Paraphrase, Summarize, Translate, Humanize, Tone and more | about 1.0 GB |
| **Writing model, Better writing** | The same tools, better results | about 2.0 GB |
| **Writing model, Best quality** | The same tools, best results, slower | about 2.3 GB |

Axiom reads your PC's memory and marks the largest writing model that fits. You can change
models later in **Settings > AI & Models**. No graphics card is needed.

## Updates

Installed copies of Axiom update themselves. Open **Settings > General > Updates** to check
now, or let Axiom check quietly when it starts. An update installs only if its signature
matches the key built into Axiom.

Using version 0.1.3 or older? Those versions look for updates in an old place and will not
find new ones. Install the latest version once by hand; after that, updates are automatic.

## Browser extension

The extension adds Axiom to text boxes on web pages in Chrome and Edge. It uses the models
of the Axiom app, so keep the app open while you use it.

1. Download `axiom-extension.zip` from the latest release and unzip it into a folder you
   will keep.
2. Open `chrome://extensions` in Chrome, or `edge://extensions` in Edge.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the unzipped folder.

The extension never reads password or card fields. The first time you use it on a website,
the browser asks you to allow that site.

## What Axiom can do

| Tool | What it does |
|---|---|
| **Grammar & spelling** | Underlines mistakes as you type. Fix one at a time or all at once. |
| **Paraphrase** | Rewrites text in eight styles, from Formal to Creative. |
| **Summarize** | A paragraph, bullet points or key ideas, short or detailed. |
| **Translate** | 14 languages, including Arabic. |
| **Tone shift** | Formal, Casual, Confident, Friendly, Direct or Diplomatic. |
| **Humanize** | Makes stiff or AI-sounding text read naturally, keeping every fact. |
| **Reader reactions** | Shows how a manager, teacher or client might read your draft. |
| **Drafting helpers** | Emails, outlines, thesis ideas and short social posts. |
| **AI-Pattern Check** | Estimates how AI-like a text reads and shows why. |
| **Compare drafts** | Shows what changed between two versions. |
| **Citations** | Builds a bibliography in over 10,000 citation styles. |

Axiom works in English and Arabic. Arabic text is shown right to left, and the tools answer
it in Modern Standard Arabic.

**Works where you type.** On Windows, a small Axiom icon appears in the text box you are
typing in, in apps such as Notepad, Word, mail and chat. It counts the problems in that box;
click it to see the fixes. Press `Ctrl+Shift+A` to open Axiom from anywhere.

## Privacy

- Grammar checks and every writing tool run on your PC. There is no account, no API key and
  no cloud service.
- Axiom connects to the internet only to download the models you choose, to check for
  updates (you can turn this off), and to look up a DOI or ISBN when you ask it to.
- Your settings, dictionary and logs stay on your PC.

## Files in each release

| File | What it is |
|---|---|
| `Axiom_<version>_x64-setup.exe` | The Windows installer. This is the one you need. |
| `axiom-extension.zip` | The browser extension for Chrome and Edge. |
| `Axiom_<version>_x64-setup.exe.sig` | Signature the in-app updater checks. You do not need it. |
| `latest.json` | Tells installed copies that an update exists. You do not need it. |

## System requirements

- Windows 10 or 11, 64-bit.
- About 1.5 GB of free disk space for the smallest models, up to 3 GB for the largest.
- Enough memory for the writing model you pick. Axiom shows which models fit your PC.
