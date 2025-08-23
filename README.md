# AutoShirt

Automate the creation, upload, and publishing of Roblox clothing items — designed for efficient, repeatable daily workflows.

- Generate visuals from catalog inspirations
- Prepare lightweight metadata for each item
- Upload via Roblox APIs with secure token handling and status polling
- Publish with fallback logic if moderation blocks your text
- Maintain history and a blacklist to avoid duplicates

This repo provides an interactive runner and focused Python scripts for running the full pipeline or individual steps.

---

## Watch

[![](https://img.youtube.com/vi/AjWfY7SnMBI/maxresdefault.jpg)](https://github.com/user-attachments/assets/294179f3-0316-4c18-a4f4-398d233da85e)
<!-- For a thumbnail: 
[![Watch the demo](assets/sstashy-poster.png)](assets/sstashy.mp4)
-->

---

## Highlights

- One-command menu: Generate → Meta → Upload → Publish
- Upload process handles token changes and waits for asset IDs
- Publisher can reuse your meta name/description or override them
- Gentle fallback logic if Roblox flags your publish text
- History and blacklist to skip items you've already processed
- Minimal logs for what was sent and received

---

## How it works

1) **Generate:**  
   Creates a PNG for each candidate, using simple masking/paneling.

2) **Meta:**  
   Writes a small JSON next to each PNG (name, description, type).  
   Upload/publish use this unless you provide an override.

3) **Upload:**  
   Sends PNG + meta to Roblox, retrieves the assetId,  
   moves processed JSON to an uploaded folder and logs the event.

4) **Publish:**  
   Puts the item on sale using name/description from meta by default.  
   If moderation blocks the text, retries once with a safer fallback.

5) **History / Blacklist:**  
   Tracks uploaded sources and image hashes to avoid duplicates.  
   Lets you skip certain IDs or names (simple match or regex).

---

## Quick Start

- Install Python (3.11+ recommended).
- Place your Roblox security cookie in:
  - A secrets text file, or
  - An environment variable, or
  - A `.env` file
- Optionally review the configuration file in the repo (minimal and commented).

Run the interactive menu:
```bash
./auto_runner.sh
```
Or run specific steps:
```bash
# Generate + Meta + Upload
./auto_runner.sh --generate --meta --upload

# Only publish the latest uploaded asset
./auto_runner.sh --publish
```

*Tip: On Windows, use Git Bash, WSL, or run the Python scripts directly.*

---

## Metadata (What is it?)

Each PNG gets a sidecar JSON ("meta") with its basic info (name, description, type).  
Upload uses it; publish also uses it unless you set an override.  
You can edit the JSON before upload for more control.

---

## Publishing Notes

- The publisher prints debug info showing exactly which name/description is being sent.
- If Roblox returns a moderation error, it can retry once with a safe fallback (configurable).
- You can set overrides to always take precedence.

---

## History & Blacklist

- History records: uploaded sources, asset IDs, and a fingerprint of the image.
- Blacklist lets you block certain sources or names before upload.
- Both are simple local files you can inspect or reset.

---

## Troubleshooting

- **"Name or Description was moderated":**
  - Keep descriptions short and avoid dense keyword lists.
  - Use your meta or an override; fallback logic handles the rest.
- **"Could not obtain CSRF" or random 403s:**
  - Make sure your cookie is valid; try again later (rate limits can occur).
- **"No asset found to publish":**
  - Make sure an upload completed recently; the uploader writes a JSON in the uploaded folder.

---

## Orders & Contact

- Discord: aaaaaaaaaaaaaa123
- Telegram: satasiiii
- Website: https://sstashy.io

---

## Disclaimer

Use responsibly and follow Roblox rules and community guidelines.  
You control the content you generate, upload, and publish.  
This project is intended to streamline repetitive tasks, not to bypass platform policies.
