# AutoShirt

End-to-end helper for creating, uploading, and putting Roblox clothing items on sale — with a focus on repeatable daily workflows.

- Generate visuals from catalog inspirations
- Prepare minimal metadata next to each image
- Upload via Roblox APIs with token handling and operation polling
- Publish with safe fallbacks if moderation blocks your text
- Keep a lightweight history and a blacklist to avoid re-uploads

This repo ships an interactive runner and small Python utilities so you can run the full pipeline or any step on its own.

## Watch

<video src="assets/sstashy.mp4" controls playsinline muted width="720">
  <a href="assets/sstashy.mp4">Hello</a>
</video>

---

## Highlights

- Single command menu: Generate → Meta → Upload → Publish
- Upload that survives token changes and waits for final asset IDs
- Publish that can reuse your meta name/description or override them
- Optional, gentle fallback when Roblox flags your publish text
- History and blacklist to skip items you don’t want (or already did)
- Minimal logs for what was sent and what came back

---

## How it works (high level)

1) Generate
- Produces a PNG for each candidate (based on simple masking/paneling).

2) Meta
- Stores a small JSON next to each PNG (name, description, type).
- That JSON is later used by upload/publish unless you override.

3) Upload
- Sends PNG + meta to Roblox, fetches the resulting assetId.
- Moves the processed JSON to an “uploaded” folder and logs a compact record.

4) Publish
- Puts the item on sale using name/description from meta by default.
- If moderation blocks the text, it can retry with a safer fallback.

5) History / Blacklist
- Tracks uploaded sources and png hashes to avoid duplicates.
- Lets you skip certain IDs or names (basic matching or regex).

---

## Quick start

- Make sure you have Python installed (3.11+ recommended).
- Place your Roblox security cookie in one of these:
  - A text file under a secrets folder, or
  - An environment variable, or
  - A .env file
- Optionally review the configuration file in this repo (kept minimal and commented). You’ll likely only need to set your group and a few paths.

Then run the interactive menu:
```bash
./auto_runner.sh
```
Or pick specific steps:
```bash
# Generate + Meta + Upload
./auto_runner.sh --generate --meta --upload

# Only publish the latest uploaded asset
./auto_runner.sh --publish
```

Tip (Windows): Use Git Bash, WSL, or run the Python scripts directly.

---

## Metadata (what it is)

Each PNG has a neighbor JSON (“meta”) with the item’s basic info (name, description, type). Upload uses it; publish also uses it unless you deliberately put an override. If you later change your mind, just edit that JSON before the upload.

---

## Publishing notes

- The tool prints debug lines so you can see exactly which name/description it is about to send.
- If Roblox returns a moderation error for the text, the publisher can automatically retry once with a toned-down fallback. You can disable or customize that behavior.
- You can also keep your own overrides that always take precedence.

---

## History & Blacklist (short)

- History keeps: which source was uploaded, the new asset id, and a tiny fingerprint of the image content.
- Blacklist lets you rule out some sources or names before the upload even starts.
- Both are simple local files you can inspect or reset whenever you want.

---

## Troubleshooting

- “Name or Description was moderated”
  - Keep descriptions short and avoid dense keyword lists.
  - Use your meta or an override; as a last resort rely on the safe fallback.
- “Could not obtain CSRF” or random 403s
  - Verify the cookie is valid; try again a bit later (rate limits happen).
- “No asset found to publish”
  - Make sure an upload finished recently; the uploader writes a JSON in the uploaded folder.

---

## Orders & Contact

- Discord: aaaaaaaaaaaaaa123
- Telegram: satasiiii
- Website: https://sstashy.io

---

## Disclaimer

Use responsibly and follow Roblox rules and community guidelines. You control the content you generate, upload, and publish. This project is intended to streamline repetitive tasks, not to bypass platform policies.
