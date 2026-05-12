# 🌸 Flower Kantin — Malaysian Restaurant Game

A fast-paced restaurant management game inspired by Shawarma Legend, set in a Malaysian food stall. Serve nasi lemak, mee goreng, teh tarik and more across 5 increasingly hectic levels!

## 🎮 Gameplay

1. **Customers** arrive with food orders — each has a patience timer
2. **Click a customer** to see their order (shown in the sidebar)
3. **Click a cooking station** to start making a dish
4. **Click the ready dish** (✅) to move it to your tray
5. **Click Serve** to hand the tray to the selected customer
6. **Earn points** — serve fast for bonuses, build COMBO streaks!

## 🍜 Menu

| Item | Station | Price |
|---|---|---|
| Mee Goreng | 🥘 Wok | RM 5.50 |
| Mee Rebus | 🥘 Wok | RM 5.50 |
| Meehoon Soup | 🥘 Wok | RM 5.00 |
| Nasi Lemak | 🍚 Rice Counter | RM 4.50 |
| Nasi Goreng | 🥘 Wok | RM 6.00 |
| Nasi Ayam | 🍚 Rice Counter | RM 7.00 |
| Roti Canai | 🔥 Grill | RM 2.50 |
| Samosa | 🫕 Deep Fryer | RM 2.00 |
| Goreng Pisang | 🫕 Deep Fryer | RM 1.50 |
| Teh Tarik | 🧃 Drinks Bar | RM 2.00 |
| Kopi O | 🧃 Drinks Bar | RM 1.80 |
| Air Limau | 🧃 Drinks Bar | RM 2.20 |

## 🏆 Levels

| Level | Name | Duration | Difficulty |
|---|---|---|---|
| 1 | Soft Opening | 2 min | Easy |
| 2 | Morning Rush | 2.5 min | Easy |
| 3 | Lunch Crowd | 3 min | Medium |
| 4 | Pasar Malam | 3 min | Medium |
| 5 | Full House Friday | 3.3 min | Hard |

## 🚀 Setup & Run

### Option A — GitHub Pages (Recommended)

```bash
# 1. Fork or clone this repo
git clone https://github.com/YOUR_USERNAME/flower-kantin-game.git
cd flower-kantin-game

# 2. Push to GitHub
git add .
git commit -m "Initial commit"
git push origin main

# 3. Enable GitHub Pages
#    Go to: Settings → Pages → Source: Deploy from branch → main → / (root) → Save
#    Your game will be live at: https://YOUR_USERNAME.github.io/flower-kantin-game/
```

### Option B — Run Locally

```bash
# Requires Node.js (any version)
npx serve .
# Open http://localhost:3000

# OR with Python
python -m http.server 8080
# Open http://localhost:8080
```

> ⚠️ **Must use a local server** — the game uses ES modules (`type="module"`) which browsers block when opening HTML files directly from disk.

### Option C — VS Code Live Server

1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**

## 📁 Project Structure

```
flower-kantin-game/
├── index.html              # Entry point
├── src/
│   ├── main.js             # App controller, screen routing
│   ├── ui.js               # All UI rendering functions
│   ├── style.css           # Complete game stylesheet
│   └── game/
│       ├── data.js         # Menu items, stations, levels, customers
│       └── engine.js       # Game logic, timers, scoring
└── README.md
```

## 🎨 Tech Stack

- **Vanilla JS** (ES Modules, no build tools!)
- **Plain CSS** with CSS custom properties
- **Google Fonts**: Fredoka + Nunito
- **Zero dependencies** — runs in any modern browser

## 🧑‍💻 Customisation Tips

### Add a new menu item
In `src/game/data.js`, add to `MENU`:
```js
myItem: {
  id: 'myItem',
  name: 'Laksa',
  emoji: '🍜',
  price: 6.50,
  station: 'wok',     // must match a station id
  cookTime: 9000,      // milliseconds
  ingredients: ['noodles', 'curry', 'coconut'],
},
```

### Add a new level
In `src/game/data.js`, push to `LEVELS`:
```js
{
  id: 6,
  name: 'Mega Weekend',
  ...
  menuItems: Object.keys(MENU),  // all items
  stations: Object.keys(STATIONS),
}
```

### Adjust difficulty
- `spawnInterval` — ms between customer spawns (lower = harder)
- `maxCustomers` — total customers in the level
- Customer `patience` in CUSTOMERS array (lower = less time)

## 📄 License

MIT — free to use, modify, and share!
