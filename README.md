# Axiom

**A private writing assistant that runs on your own computer.** Axiom checks grammar and
spelling, and helps you paraphrase, summarize, translate, change the tone of, and humanize
your writing. It runs on your PC, and there is no account to create. Only the Plagiarism check
can send anything: short phrases, to the online sources you tick, when you press Check.

This repository holds Axiom's installers and update files only. The source code is kept
private.

**[Download the latest version](https://github.com/AbdullahSofi/axiom-releases/releases/latest)**

## Contents

1. [Install Axiom](#install-axiom)
2. [First launch](#first-launch)
3. [Updates](#updates)
4. [What Axiom can do](#what-axiom-can-do)
5. [Privacy](#privacy)
6. [Files in each release](#files-in-each-release)
7. [System requirements](#system-requirements)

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

| Model | Used for | Size | Free memory needed |
|---|---|---|---|
| **Grammar & spelling** | Marking and fixing mistakes | about 0.5 GB | about 0.6 GB |
| **Writing model, Standard** | Paraphrase, Summarize, Translate, Humanize, Tone and more | about 1.0 GB | about 3 GB |
| **Writing model, Better writing** | The same tools, better results | about 2.0 GB | about 4 GB |
| **Writing model, Best quality** | The same tools, best results, slower | about 2.3 GB | about 4.5 GB |
| **Writing model, Best translation** | The same tools; strong at translation | about 2.5 GB | about 4.5 GB |
| **Writing model, Best multilingual** | The same tools; the strongest at translation, Arabic and other languages | about 4.7 GB | about 7 GB |
| **AI detector** (optional) | A better AI-Pattern Check for English | about 0.4 GB | about 2 GB |
| **Meaning model** (optional) | Finds reworded and translated passages in the Plagiarism check | about 0.1 GB | about 0.3 GB |

Axiom reads your PC's memory and marks the largest writing model that leaves enough for your
other programs. You can change models later in **Settings > Writing Model**. No graphics card is
needed.

A writing model loads only when enough memory is free; otherwise Axiom tells you how much it
needs. It leaves memory again after 2 minutes without use.

## Updates

Installed copies of Axiom update themselves. Open **Settings > General > Updates** to check
now, or let Axiom check quietly when it starts. An update installs only if its signature
matches the key built into Axiom.

Using version 0.1.3 or older? Those versions look for updates in an old place and will not
find new ones. Install the latest version once by hand; after that, updates are automatic.

## What Axiom can do

| Tool | What it does |
|---|---|
| **Grammar & spelling** | Underlines mistakes as you type. Fix one at a time or all at once. |
| **Paraphrase** | Rewrites text in nine styles, light or strong, and marks each change so you can undo it. |
| **Summarize** | Key bullets, a short paragraph or an executive brief, short or detailed. |
| **Translate** | 14 languages, including Arabic. |
| **Tone shift** | Formal, Casual, Confident, Friendly, Direct or Diplomatic. |
| **Humanize** | Makes stiff or AI-sounding text read naturally, a few sentences at a time, with its facts checked. It can follow samples of your own writing, better the more you add. |
| **Reader reactions** | Shows how a manager, teacher or client might read your draft. |
| **Drafting helpers** | Emails, outlines, thesis ideas and short social posts. |
| **AI-Pattern Check** | Marks the sentences that read like AI writing and suggests plainer words for them. An estimate, never proof. |
| **Plagiarism** | Compares your text with your own Word, PDF and text files, Wikipedia, scanned books and free paper databases, and shows the source beside each match. |
| **Compare drafts** | Shows what changed between two versions. |
| **Citations** | Builds a bibliography in over 10,000 citation styles. |

Axiom checks English and Arabic, and recognizes by itself which one you type, even line by
line in one text. Other languages are left alone instead of being marked as mistakes. Arabic
text is shown right to left, and the tools answer it in Modern Standard Arabic.

**Works where you type.** On Windows, a small Axiom icon appears in the text box you are
typing in, in apps such as Notepad, Word, mail and chat. It counts the problems in that box
and highlights the wrong words there; click it to see the fixes. Press `Ctrl+Shift+A` to open Axiom from anywhere.
Both work while Axiom runs, also minimized. Closing the window ends Axiom and frees its memory.

## Privacy

- Grammar checks and every writing tool run on your PC. There is no account and no
  cloud service.
- Axiom connects to the internet only to download the models you choose, to check for
  updates (you can turn this off), to look up a DOI or ISBN when you ask it to, to look
  for short phrases of your text in the plagiarism sources you tick when you press Check, and to
  download a citation style that does not ship with the app.
- Your settings, dictionary and citations stay on your PC. Axiom writes no log files.

## Files in each release

| File | What it is |
|---|---|
| `Axiom_<version>_x64-setup.exe` | The Windows installer. This is the one you need. |
| `Axiom_<version>_x64-setup.exe.sig` | Signature the in-app updater checks. You do not need it. |
| `latest.json` | Tells installed copies that an update exists. You do not need it. |

## System requirements

- Windows 10 or 11, 64-bit.
- About 1.6 GB of free disk space for the grammar model and the smallest writing model, up to
  5.3 GB with the largest.
- Enough free memory for the writing model you pick, as listed under
  [First launch](#first-launch). Axiom shows which models fit your PC.
