# IT Support → Cloud & Automation Portfolio - HTML - AWS S3 - AWS AMPLIFY

<p align="center">
  <img src="./images/08.png" alt="Diagram" width="500">
</p>

A single-file HTML portfolio landing page for an IT Technology Support Specialist transitioning into Cloud Computing and Automation. Built as a static site and deployed via AWS Amplify (manual/no-Git deploy).

## Overview

The page is a self-contained `index.html` (HTML, CSS, and JS in one file — no build step, no dependencies) styled like a NOC/systems dashboard: dark slate-navy theme, mint/amber status indicators, IBM Plex Mono + Space Grotesk typography, and a terminal-style hero animation (`whoami --verbose`).

**Sections:**
- **Hero** — headshot, headline, animated terminal summary, CTA buttons
- **Stat strip** — years of experience, tickets resolved, platforms supported
- **About** — background summary and a pull-quote
- **Experience** — previous roles styled as an "incident log," with placeholder company names/dates marked for editing
- **Skills** — Core Productivity, Identity & Access, OS & Networking, Enterprise Platforms, plus a distinct "in progress" card for Cloud & Automation tooling (AWS, Azure, Python, GitHub, Automation)
- **Projects** — placeholder screenshot cards ready to swap in real project images
- **Contact** — email / LinkedIn / GitHub links

## Tech Stack

- HTML5, CSS3 (custom properties, no framework), vanilla JavaScript
- Google Fonts: Space Grotesk, IBM Plex Sans, IBM Plex Mono
- Hosted on **AWS Amplify** (manual deploy, static hosting)

## Deployment

1. Keep `index.html` and the `images/` folder at the same root level.
2. Zip `index.html` together with `images/` so `index.html` sits at the **root** of the zip (not nested inside another folder).
3. In the Amplify Console: **Deploy without a Git provider** → drag in the zip → deploy.
4. Confirm the deployed URL loads correctly, including images.

## Editing checklist before going live

Search the file for `EDIT:` comments to find every placeholder that needs real content:
- Real name (nav logo, footer, terminal output)
- Real headshot (`.avatar-frame` placeholder → `<img>`)
- Real company names, job titles, and dates in the Experience section
- Real project titles, descriptions, and links
- Real project screenshots (`.project-thumb` placeholder → `<img>`)
- Real email / LinkedIn / GitHub URLs

---

## Troubleshooting Log: Broken Image Links on AWS Amplify

**Symptom:** Project images displayed correctly when viewed locally in VS Code, but did not appear at all on the live AWS Amplify deployment.

<p align="center">
  <img src="./images/01.png" alt="Investigation Step 1" width="500">
</p>
### Investigation steps

1. **Inspected the deployed page** in Chrome and confirmed the image elements were rendering as broken/missing.

<p align="center">
<img src="images/02.png" alt="Broken image" width="500">
</P>

2. **Opened Chrome DevTools → Network tab** and filtered by `Img` to isolate image requests.

<p align="center">
<img src="images/03.png" alt="Network image" width="500">
</P>

3. **Identified the failure**: each image request returned a **404 status** with a response `Type` of `text/html` rather than an image MIME type — meaning the server was returning its default "not found" page instead of the actual file. This confirmed the files weren't resolving at the requested paths, rather than a rendering or caching issue.

4. **Reviewed the folder structure and path casing.** The images were stored locally in a folder named `Images` (capital "I"), while the HTML referenced the lowercase path `images/`. This had worked without issue in local development because Windows/macOS file systems are case-insensitive by default — but AWS Amplify's underlying Linux-based hosting is case-sensitive, so `Images/` and `images/` are treated as two different, non-matching paths.

<p align="center">
<img src="images/04.png" alt="path image" width="500">
</P>

5. **Corrected the folder name** from `Images` to `images` in the root project folder to match the lowercase paths referenced in the HTML.

<p align="center">
<img src="images/05.png" alt="path image" width="500">
</P>

6. **Reviewed file extensions** as a second pass, since case sensitivity affects file names as well as folder names. Several image files were saved with an uppercase `.PNG` extension, which would also fail to resolve against lowercase `.png` references in the code.
7. **Batch-corrected the extensions using PowerShell**, renaming all `.PNG` files to lowercase `.png` in a single pass:
   ```powershell
   Get-ChildItem -Recurse -Filter *.PNG | Rename-Item -NewName { $_.Name -replace '\.PNG$','.png' }
   ```
<p align="center">
<img src="images/07.png" alt="Network image" width="500">
</P>

8. **Re-zipped and redeployed** the corrected project folder to AWS Amplify via manual deploy, then re-checked the Network tab to confirm all image requests returned `200` with the correct image MIME type.

### Root cause

Case-sensitivity mismatch between the local (case-insensitive) development environment and the deployed (case-sensitive) Linux-based hosting environment, affecting both a folder name (`Images` vs `images`) and file extensions (`.PNG` vs `.png`).

### Resolution

All folder and file names were normalized to lowercase to match the paths referenced in `index.html`, and the site was redeployed. Images now load correctly on the live Amplify URL.

<p align="center">
<img src="images/06.png" alt="path image" width="500">
</P>

### Takeaway

When deploying static sites to Linux-based hosts (VSCODE, S3, AWS Amplify, always match file and folder name casing exactly between code references and the file system — inconsistencies that go unnoticed on Windows/macOS during development will surface as 404s in production.
