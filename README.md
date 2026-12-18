<div align="center">

<!-- LOGO: optional — drop a 128px GitAsset logo here once branding is done -->
<!-- <img src="assets/git-asset-logo.png" width="120" alt="GitAsset logo"> -->

# GitAsset

### Keep your Obsidian vault lightweight.

**Paste an image, PDF, or MP3, and GitAsset automatically uploads it to GitHub and replaces the local file with a fast hosted link** — so your notes stay small, fast, and portable. Public or private repos, encrypted token storage, desktop & mobile.

[![Built for Obsidian](https://img.shields.io/badge/Built%20for-Obsidian-7B68EE.svg?style=for-the-badge&logo=obsidian&logoColor=white)](https://obsidian.md)
[![Release](https://img.shields.io/github/v/release/argsno/GitAsset?display_name=tag&style=for-the-badge&sort=semver)](https://github.com/argsno/GitAsset/releases/)
[![Downloads](https://img.shields.io/github/downloads/argsno/GitAsset/total?style=for-the-badge)](https://github.com/argsno/GitAsset/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

<!--
HERO MEDIA — PARKED DECISION (see _AUDIT hero notes).
When decided, place the demo here. Options confirmed working on your repo:
  • Drag-drop an MP4/WebM into GitHub's web editor → inline player (click to play).
  • Keep the GIF below as an auto-playing fallback.
Recommended layout: short auto-looping teaser GIF here, full video linked/embedded below.
-->
![GitAsset demo — paste an image and it uploads to GitHub automatically](https://raw.githubusercontent.com/argsno/GitAsset/main/assets/git-asset-demo.gif)

</div>

## 📦 Install

This fork is not published to the Obsidian Community plugins directory yet, so install it manually:

1. Copy `main.js`, `manifest.json`, and `styles.css` into `<vault>/.obsidian/plugins/git-asset/`.
2. Open **Settings → Community plugins → Installed plugins** and enable **GitAsset**.
3. Reload Obsidian or toggle the plugin off/on after updating files.

<sub>Keep `data.json` if you are upgrading from an existing install — it holds your GitHub settings and encrypted token.</sub>

> New here? Jump to the **[Setup Guide](#-setup-guide)** — it takes about 3 minutes.

## 📑 Table of Contents

- [Why GitAsset](#-why-gitasset)
- [Features](#-features)
- [Setup Guide](#-setup-guide)
- [Commands](#-commands)
- [How it works](#-how-it-works)
- [Security](#-security)
- [Support](#-support)
- [License](#-license)

## 💡 Why GitAsset

I built GitAsset after getting burned by third-party image hosts. I was using a public
uploader (Imgur-style), and two things bothered me: my uploaded images were **public** —
anyone who found my account could see all of them — and I had no guarantee the service
would even stick around (plenty have shut down). I didn't want my notes' images living
somewhere I didn't control.

GitAsset fixes that. It uploads your pasted images, PDFs, and MP3s to **your own GitHub
repository** — which can be **private** — and replaces the local file with a hosted link.
Your attachments live in storage *you* own and control, public only if you choose, and
your vault stays lightweight, fast to sync, and portable.

## ✨ Features

The essentials:

- **📋 Paste-and-go** — paste or drag an image, PDF, or MP3 into a note; GitAsset uploads it and swaps in the hosted link automatically. PDFs open in an inline viewer and MP3s in an audio player in both Reading View and Live Preview (private repos load through authenticated fetch, like images).
- **🔒 Public *or* private repos** — private images render on the fly (Reading View **and** Live Preview) via authenticated fetch. **Auto** mode detects your repo's privacy and picks the right link format.
- **🔑 Encrypted token storage** — your GitHub token is encrypted with AES-GCM (never stored in plain text unless you explicitly choose to); unlocked once per session with a master password.
- **📱 Desktop & mobile** — works on Obsidian Desktop and Mobile (Android/iOS), including the mobile attachment button.
- **🗑️ Delete safely** — right-click any GitAsset image or attachment to delete it from **GitHub and the note**, with a guard that warns if it's used in other notes.

<details>
<summary><b>More features</b> (click to expand)</summary>

- **Upload existing attachments** — run *"Upload all local images and attachments in current note"* to upload every already-embedded local image, PDF, or MP3 in one pass (uploads first, then rewrites the note once — no clobbered links).
- **Multi-select delete** — tick several images or attachments from a checklist and delete them together.
- **Find orphaned attachments** — review repo files no note or canvas references anymore, and delete only the ones you pick (report-only; never auto-deletes).
- **Right-click Copy** — copy the actual image (private or public), or copy the URL (public/CDN only). For PDF/MP3 embeds, right-click to copy the URL or delete the file.
- **jsDelivr CDN (optional)** — for public repos, serve images via the fast jsDelivr CDN; commands convert a note's links between raw and CDN. Auto-disabled for private repos.
- **Note-path storage (optional)** — mirror each note's vault path in the repo instead of one global folder.
- **Heading-based filenames (optional)** — name uploads after the note/heading (e.g. `MyNote-Setup-1.png`) instead of a timestamp.
- **Repo Mode Intelligence** — mismatch prompt (Use Auto / Switch to Private / Keep Public) when a private repo has public raw links; self-describing private links that survive repo-setting changes; fallback rendering for old raw links from your other repos.
- **Clean up** — optionally delete the local file after a successful upload (only after the link is safely replaced).
- **Smart hover detection** — password prompts appear only in main document views, not during hover/page previews.

</details>

## 🚀 Setup Guide

<details open>
<summary><b>Step 1 — Create a GitHub repository</b></summary>

Create a [new GitHub repository](https://github.com/new) to store your files. Name it
anything (e.g. `obsidian-assets`). It can be **public** or **private** — GitAsset
supports both.
</details>

<details>
<summary><b>Step 2 — Generate a Personal Access Token (PAT)</b></summary>

GitAsset needs a token to upload files.

**Recommended (fine-grained, safest):**
1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens**.
2. **Generate new token.** Set an expiration.
3. **Repository access → Only select repositories** → choose your image repo.
4. **Permissions → Repository permissions → Contents → Read and write.**
   (*Metadata: Read* is added automatically — that's all GitAsset needs.)
5. Generate and **copy the token immediately** (you won't see it again).

This covers everything: uploading, rendering (public & private), deleting, and finding
orphaned images.

> **Note:** one advanced feature — automatically resolving **old, pre-v2 image links**
> (from very early GitAsset versions, e.g. after you renamed or switched image repos) —
> needs to look across your repositories, which a single-repo token can't do. If you have
> such legacy links, use a classic token (below). New setups never need it.

<details><summary>Or use a classic token</summary>

Developer settings → **Tokens (classic)** → Generate new token (classic) → check the
**`repo`** scope → Generate. Note: a classic `repo` token grants access to *all* your
repos, so the fine-grained option above is safer for most people.
</details>
</details>

<details>
<summary><b>Step 3 — Configure GitAsset</b></summary>

Open **Settings → GitAsset** and fill in:

| Setting | Description | Example |
| :--- | :--- | :--- |
| **GitHub Username** | Your GitHub username (case-sensitive). | `AyushParkara` |
| **Repository Name** | The repo you created in Step 1. | `obsidian-assets` |
| **Repository Visibility** | **Auto** detects privacy and picks the right link format. Public/Private force behavior. | `Auto` |
| **Branch Name** | The branch to upload to. | `main` |
| **Folder Path in Repository** | Directory inside the repo for attachments (a `/` is added automatically). | `assets/` |
| **Delete Local File** | Delete the vault copy after a successful upload. | `false` |
| **Use jsDelivr CDN for public files** | *(Optional)* Serve public-repo files via the CDN. | `false` |
| **Storage layout in repository** | `Global folder` or `Mirror note path`. | `Global` |
| **Name attachments after note/heading** | *(Optional)* `MyNote-1.png` instead of a timestamp. | `false` |
| **File types to upload** | Toggle **Images**, **PDF**, and **MP3** uploads on or off. Disabled types stay local and are left to Obsidian. | all on |

**Encryption (recommended):**
1. Toggle **Enable Encryption** on.
2. Enter a strong **Master Password** (*never saved anywhere*).
3. Paste your **PAT**, then click **Save Encrypted Token**.

You're set — the next image, PDF, or MP3 you paste will upload automatically. ✅
</details>

## 🧰 Commands

Open the Command Palette (`Ctrl/Cmd + P`) and search **“GitAsset”**:

| Command | What it does |
| :--- | :--- |
| **Upload all local images and attachments in current note** | Uploads every local image, PDF, or MP3 embedded in the active note and replaces the links. |
| **Delete attachments in current note (multi-select)** | Checklist of the note's images/PDFs/MP3s; delete selected ones from GitHub + note. |
| **Find orphaned attachments on GitHub** | Lists repo images/PDFs/MP3s no note/canvas references; pick which to delete. |
| **Convert attachment links in note to jsDelivr CDN** | Rewrites the note's public attachment links to CDN format. |
| **Convert attachment links in note to GitHub raw** | Rewrites the note's public attachment links back to raw GitHub format. |

You can also **right-click an image or attachment** (editor or rendered) for **Copy image**, **Copy URL** (public only), and **Delete (GitHub + note)**.

> **Good to know:** PDF and MP3 uploads use GitHub's Contents API, so each file must be **100 MB or smaller**. PDFs and MP3s are stored in the same repo folder as images; private repos render them the same way as private images. The inline PDF viewer and audio player are provided by GitAsset, so notes with PDF/MP3 embeds need the plugin enabled to render them inline.

## ⚙️ How it Works

<details>
<summary><b>Repository visibility modes</b></summary>

**Auto (Recommended)** — on upload, GitAsset checks repo privacy (cached 10 min). Public
→ inserts `https://raw.githubusercontent.com/...`. Private → inserts a self-describing
internal link `obsidian://git-asset/v2/<owner>/<repo>/<branch>/<path>`
(older `obsidian://notepix/v2/...` links from NotePix remain supported).

**Public** — always inserts raw GitHub URLs. Can still render matching existing raw
links from your configured GitHub user via authenticated fetch.

**Private** — always inserts private internal links, fetched and rendered in
Reading/Live Preview using your token.
</details>

<details>
<summary><b>Existing links & mismatch handling</b></summary>

If the repo appears private while notes contain matching raw links, GitAsset shows a
3-button modal: **Use Auto Mode**, **Switch to Private**, or **Keep Public**. Prompts are
suppressed per repo with a cooldown to avoid repeated interruptions.
</details>

<details>
<summary><b>Editor vs Reading View</b></summary>

Private images render in both Reading View and Live Preview through authenticated fetch
(in-memory; no temp files). If encryption is enabled, you're prompted for the master
password once per session when a token unlock is first needed.
</details>

## 🔐 Security

Your GitHub token is protected:

- **AES-GCM (256-bit)** encryption, key derived with **PBKDF2 (100,000 iterations)**.
- **Master password is never stored** — it only exists in memory while you type it.
- The decrypted token lives in memory for the session and is cleared on unload.

See **[SECURITY.md](SECURITY.md)** for the full model and how to report a vulnerability.
For the smallest risk, prefer a **fine-grained token** scoped to just your image repo.

## 🙏 Support

Created by [Ayush Parkara](https://github.com/AyushParkara). If GitAsset saves you time,
consider supporting development:

<a href="https://www.paypal.com/paypalme/AyushParkara" target="_blank"><img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif" alt="Donate with PayPal"></a>

You can also help by **⭐ starring the repo**, reporting bugs, or sharing GitAsset with
other Obsidian users.

## 📄 License

Released under the [MIT License](LICENSE).
