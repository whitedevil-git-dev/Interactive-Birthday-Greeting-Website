# Interactive-Birthday-Greeting-Website
An interactive, single-file birthday greeting website featuring smooth animations, glowing effects, an editable personal message, confetti celebrations, and optional background music. Fully mobile-friendly and deployable in seconds via GitHub Pages.
# 🎂 Birthday Greeting Website

> A complete, interactive birthday celebration — packed into a single HTML file.

An elegant, animated birthday greeting website built for a special friend. Open the gift, blow out the candles, make a wish, and reveal a heartfelt personal message — all wrapped in glowing effects, floating balloons, confetti, and optional music. Designed to be fully responsive, fast, and effortless to deploy.

---

## ✨ Features

| Category | Details |
|---|---|
| 🎁 **Interactive intro** | A glowing animated gift box that opens on tap to reveal the celebration |
| 🕯️ **Blow-the-candles experience** | Blow all candles at once, or tap individual flames — complete with smoke, sound, and a confetti finale |
| 💌 **Personal message card** | A typewriter-style message reveal with a glowing animated border |
| ✍️ **Built-in personalization** | Edit the friend's name, signature, and message directly on the page — changes persist via `localStorage` |
| 🎉 **Confetti & fireworks** | Multi-burst confetti cannons powered by `canvas-confetti` |
| 🎶 **Optional music** | A "Happy Birthday" melody generated with the Web Audio API — no audio files required |
| ✨ **Glowing effects** | Neon text glow, shimmering gradient title, aurora orbs, twinkling starfield, and a sparkle cursor trail |
| 🎈 **Ambient animation** | Floating balloons, rising light orbs, and smooth entrance transitions |
| 📱 **Mobile-first design** | Touch-friendly controls, responsive layout, and safe-area support |
| ♿ **Considerate defaults** | Respects `prefers-reduced-motion` for users who disable animations |
| 📄 **Single file** | The entire experience lives in one `index.html` — nothing to build, nothing to configure |

---

## 🚀 Live Demo

Enable GitHub Pages and share the link with your friend:


https://<your-username>.github.io/<repository-name>/


---

## 🛠️ Getting Started

### Option A — Deploy with GitHub Pages (recommended)

1. Create a new repository on GitHub.
2. Upload `index.html` (or push it via Git).
3. Go to **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder.
5. Click **Save**. Your site will be live within a minute at the Pages URL.

### Option B — Run locally

No build step is required. Simply open the file in a browser:

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>

# Open directly, or serve it locally
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux


💝 How to PersonalizeOn the page (easiest)Scroll to the "Make it yours" section, enter the friend's name, your signature, and your message, then click ✨ Save & update. The changes are stored in the browser and applied instantly.In the code (permanent defaults)Edit the DEFAULTS object inside the <script> section of index.html:


const DEFAULTS = {
  friend: 'Friend',
  from: 'With all my love, your best friend 💖',
  msg: "Your heartfelt message goes here…"
};

