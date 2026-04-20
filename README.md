# Manul's Digital Dash 🐱
**Yandex Ads Thailand Event — Interactive Game**

A 3D perspective dodge game featuring Manul, Yandex Ads' brand mascot.
Players dodge neon obstacles flying through a cyberpunk tunnel and unlock a secret event code at 500 points.

---

## 🚀 Deploy to Vercel (2 minutes)

### Option A — GitHub + Vercel (recommended)
1. Create a new GitHub repo and push this folder to it
2. Go to [vercel.com](https://vercel.com) → **New Project** → Import your repo
3. Framework preset: **Other** (static) — Vercel auto-detects
4. Click **Deploy** — done ✅

### Option B — Vercel CLI
```bash
npm i -g vercel
cd manul-game
vercel --prod
```

---

## 📁 File Structure
```
manul-game/
├── index.html          ← entire game (single file)
├── vercel.json         ← deployment config
├── README.md
└── assets/
    ├── manul-idle.png  ← standing pose
    ├── manul-left.png  ← dodge left
    ├── manul-right.png ← dodge right
    ├── manul-hit.png   ← got hit
    ├── manul-win.png   ← victory
    └── logo-white.png  ← Yandex Ads logo
```

---

## 🎮 Game Details
- **Type:** 3D perspective dodge game
- **Languages:** English + Thai
- **Lives:** 3
- **Win condition:** Reach 500 points
- **Secret code:** Revealed on win screen
- **Event:** Yandex Ads Thailand Event

## 🕹️ Controls
| Input | Action |
|-------|--------|
| ← Arrow / A | Move left |
| → Arrow / D | Move right |
| Tap left third | Move left |
| Tap right third | Move right |

---

*Built for Yandex Ads — Manul character © Yandex Ads*
