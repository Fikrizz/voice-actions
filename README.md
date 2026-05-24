# 🎤 Voice Actions

> Meeting bertele-tele jadi action items siap-share

Paste transkrip meeting, AI extract action items dengan owner, deadline, dan priority. Plus voice input langsung di browser.

## ✨ Features

- 🎙️ Voice input langsung (browser speech recognition)
- ✅ Extract action items + owner + deadline + priority
- 💡 Capture decisions + rationale
- 🚧 Identify risks / blockers
- 🔄 Follow-up topics
- 📤 Copy as Markdown / Slack / Download
- 🎯 6 meeting types: standup / planning / retro / client / 1-on-1

## 🚀 Quick Deploy

### Option 1: Vercel (paling cepat)
1. Fork/clone repo ini
2. Connect ke [Vercel](https://vercel.com/new)
3. Deploy — done. URL hidup dalam 30 detik.

### Option 2: Drag & Drop
1. Download `index.html`
2. Drag ke [vercel.com/new](https://vercel.com/new) atau Netlify Drop
3. Live URL siap

### Option 3: Local
```bash
cd voice-actions
python3 -m http.server 8000
# buka http://localhost:8000
```

## 🔑 Pakai MiMo API Key (recommended)

1. Klik tombol **⚙ Settings** di header
2. Paste API key dari [api.xiaomimimo.com](https://api.xiaomimimo.com)
3. Pilih model — `mimo-v2.5-reasoning` lebih akurat, `mimo-v2.5` lebih cepat
4. **Test Connection** → **Save**

Tanpa API key, app fallback ke Pollinations free endpoint (terbatas, demo only).

## 🏗️ Stack

- **Frontend:** Single-file HTML, vanilla JS, zero dependencies
- **AI:** Xiaomi MiMo V2.5 (primary) → Pollinations (fallback)
- **Storage:** localStorage (settings only, no server)
- **Deploy:** Static file, kompatibel Vercel / Netlify / GitHub Pages / IPFS

## 📦 Built for

[**MiMo 100T Creator Program**](https://100t.xiaomimimo.com) — Xiaomi's developer incentive untuk app yang pakai MiMo AI.

## 📄 License

MIT — bebas fork, modify, gunakan komersial.

---

Made by [@Fikrizz](https://github.com/Fikrizz) · Powered by Xiaomi MiMo
