# 🎰 Classic Slots (Vanilla + Tailwind)

A single-file, dependency-free slot machine built with pure HTML, Tailwind (CDN), and JavaScript.  
Fast, simple, and deployable directly on GitHub Pages.

## 🎮 Features
- Single-file app (no build tools)
- Fast, responsive layout via Tailwind CDN
- Configurable spin cost, coin count, and reel count
- Dynamic reels generated with `.map()`
- Keyboard support (`Enter` / `Space` to spin)
- Accessible status updates (`aria-live`)

---

## ⚙️ Configuration
Open `index.html` and adjust these constants at the top of the script:

```js
const COST = 5;          // coins per spin
const START_COINS = 100; // starting bankroll
const REEL_COUNT = 3;    // number of reels
const symbols = ["🍒","🍋","🍉","🔔","⭐","7️⃣"];
const payouts = { "🍒":10, "🍋":15, "🍉":20, "🔔":30, "⭐":50, "7️⃣":100 };
```

---

## 🧩 How to Run
1. Clone or download the repo.  
2. Open `index.html` directly in your browser.  
   *(No server required.)*

Optional live reload for development:
- **VS Code** → Install *Live Server* extension → “Open with Live Server”
- Or run `npx live-server` in the repo folder.

---

## 🚀 Deploy on GitHub Pages
1. Push your repo to GitHub.  
2. Go to **Settings → Pages**.  
3. Under **Build and deployment**, select:  
   - **Source:** “Deploy from a branch”  
   - **Branch:** `main`  
   - **Folder:** `/ (root)`  
4. Save.  

Your app will be available at  
`https://<your-username>.github.io/<your-repo>/`

---

## 🤝 Contributing
Pull requests welcome!  
Keep it clean:
- Use functional JS (`.map()`, `.filter()`, `.every()`).
- Favor explicit booleans (`isSpinning`).
- Keep logic small and composable.

---

## 🪪 License
[MIT](LICENSE) © Jaimes Subroto
