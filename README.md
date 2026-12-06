# Central AI — Free MVP

## What works now
- Local memory library: add, edit, search, delete, categorize and tag memories.
- Project tracker.
- Conversation capture with simple pattern-based suggestions (review before saving).
- AI Council workspace for manually pasting ChatGPT, Claude and Gemini responses.
- Final synthesis notes and saved sessions.
- JSON backup/import and CSV memory export.
- PWA manifest and service worker for installation when hosted over HTTPS.

## Important limitations
- Data is stored in this browser's localStorage on this device.
- It does not sync across devices.
- It does not automatically read or write to the existing ChatGPT, Claude or Gemini apps.
- Provider API integrations are not configured. No API keys are stored.
- Conversation capture is heuristic, not an LLM-powered summarizer.

## Run locally
Open `index.html` in a modern browser. Some PWA features require HTTPS hosting.

## Free hosting
Create a public GitHub repository, upload all files from this folder to its root, then enable GitHub Pages:
Repository Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
After deployment, open the Pages URL on Android Chrome and use the browser menu → Add to Home screen / Install app.

## Safety
Export JSON backups regularly. Do not store passwords, financial secrets, medical records, or other highly sensitive data in this local prototype.
