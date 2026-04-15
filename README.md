<div align="center">

# ✦ Cueframe

**Svelte cue stack editor with animated reordering, live editing controls, and a reactive stage preview**

[![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)](https://svelte.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Netlify](https://img.shields.io/badge/Netlify-Deploy-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://netlify.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<br/>

*A compact Svelte pet project built to demonstrate list reordering the way Svelte makes it feel best: edit a cue, change the stack rule, and watch the board restack itself with `animate:flip` while the live stage preview recomputes from the same state.*

</div>

---

## ✨ Highlights

- Manual and auto-stack modes for cue ordering: `Manual`, `Intensity`, `Focus`, and `Duration`
- Live cue editing with armed state, label updates, duplication, removal, and timing controls
- `animate:flip`-driven card reordering that reacts immediately to sort mode and slider changes
- Reactive stage preview that derives channel output from the lead cue plus board trim controls
- Tailwind CSS 4 as the styling base with a small custom range-input layer
- Static Vite setup with Netlify-ready deployment

---

## 🧭 Scope

- `/` - the Cueframe cue stack editor

---

## 🛠️ Tech Stack

| Layer | Technology |
|------|------------|
| Framework | Svelte 5 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 + compact custom slider styling |
| Motion | `animate:flip`, `fade`, `fly` |
| Build Tool | Vite 8 |
| Hosting | Static deployment ready |

---

## 🔀 Cue Stack Logic

- `Manual` mode keeps your explicit order and enables move up / move down controls
- `Intensity`, `Focus`, and `Duration` modes auto-restack the queue from live cue values
- Editing a cue while auto-stack is enabled can immediately change its position in the queue

---

## 🗂️ Project Structure

```text
svelte-cue-stack-editor/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.svelte
│   ├── app.css
│   ├── main.ts
│   ├── vite-env.d.ts
│   └── lib/
│       └── CueSlider.svelte
├── LICENSE
├── netlify.toml
├── package.json
└── README.md
```

---

## 🚀 Local Development

### 📦 Install

```bash
npm install
```

### ▶️ Run dev server

```bash
npm run dev
```

### 🏗️ Build

```bash
npm run build
```

---

## 🌐 Deployment

### 🌐 Netlify (Recommended)

1. Push your code to GitHub
2. Connect repository to Netlify
3. Build settings are auto-configured via `netlify.toml`
4. Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

---

## 📄 License

MIT License. See `LICENSE`.
