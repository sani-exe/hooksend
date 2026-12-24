# HookSend

A lightweight, single-file Discord webhook sender.  
Send messages with custom username and avatar — no backend, no dependencies, fully client-side.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Web-lightgrey.svg)
![Status](https://img.shields.io/badge/status-stable-brightgreen.svg)

---

## Features

- Save, name, select, and remove multiple Discord webhooks
- Compose rich messages with live Discord-style preview
- Add embed titles, descriptions, colors, and footers
- Override the webhook username and avatar
- Add text-to-speech and `@everyone` payload options
- Upload multiple file attachments
- Copy the generated JSON payload
- Auto-save drafts locally and recover them after a reload
- Review, reuse, resend, or delete recent sent messages
- Responsive dark interface with no external dependencies

---

## Live Demo

**[Open HookSend](https://sani-exe.github.io/hooksend/)**

---

## Usage

1. Open the page
2. Paste a Discord webhook URL
3. Click **Save** or **Use This Webhook**
4. (Optional) Set a custom display name and avatar URL
5. Type your message and click **Send Message**

### Notes

- Avatar URL must be a direct image link (`.png`, `.jpg`, `.gif`, or `.webp`)
- Username is limited to 80 characters
- Message content is limited to 2000 characters (Discord limit)

---

## Self-Hosting

### Option 1: GitHub Pages (Recommended)

1. Fork or clone this repository
2. Enable **GitHub Pages** in the repository settings
3. Select the `main` branch and `/ (root)` folder
4. Your instance will be available at:  
   `https://yourusername.github.io/hooksend/`

### Option 2: Local

Simply download `index.html` and open it in any modern browser.

### Option 3: Other Static Hosts

Works on Netlify, Vercel, Cloudflare Pages, or any static file host.

---

## Privacy

- No data is sent to any third-party server except Discord
- Webhook URLs and preferences are stored only in your browser’s `localStorage`
- Nothing is tracked or logged by this tool

---

## Disclaimer

This tool is intended for legitimate use only.  
Misusing Discord webhooks (including impersonation) may violate Discord’s Terms of Service and can result in account or webhook termination. Use responsibly.

---

## License

MIT License — free to use, modify, and distribute.
