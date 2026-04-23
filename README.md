# SUPER MINNU - Web Version

A browser-based Super Mario-style platformer game. **Play immediately** - no installation required!

## 🎮 Play Online

**Coming Soon:** GitHub Pages hosted version (once you set it up)

## ✨ Features

- ✅ **100% Browser-Based** - No downloads, no installation
- ✅ **Works Offline** - Play anywhere, anytime
- ✅ **Responsive Design** - Works on most devices
- ✅ **3 Difficulty Levels** - Level 1 (tutorial), Level 2 (hard), Level 3+ (extreme)
- ✅ **Smooth Gameplay** - 60 FPS performance
- ✅ **Mobile Friendly** - Can be played on tablets

## 🎮 Game Controls

| Key | Action |
|-----|--------|
| **← →** | Move Left/Right |
| **SPACE** | Jump |
| **R** | Retry / Next Level |
| **P** | Pause / Resume |

## 🚀 How to Play Locally

### Option 1: Direct File (Fastest)
1. Download or navigate to the project folder
2. Open `index.html` in your web browser
3. Play immediately!

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (http-server)
npx http-server
```
Then visit: `http://localhost:8000`

## 📖 Game Guide

### Objective
Collect all coins to complete each level!

### Mechanics
- **Move** with arrow keys
- **Jump** with spacebar (hold for higher jumps)
- **Enemies** (orange squares) - Avoid their sides but jump on top to defeat them
- **Coins** (yellow circles) - Collect them all to win
- **Scoring** - 100 points per coin

### Level Progression
- **Level 1**: 5 platforms, 5 coins, 2 enemies (Easy - learn the basics)
- **Level 2**: 7 platforms, 7 coins, 3 enemies (Hard - advanced platforming)
- **Level 3+**: Custom layouts with increasing difficulty

## 🌐 Hosting on GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) and sign in
2. Click **"New"** to create a new repository
3. Name it: `super-minnu-game` (or any name you prefer)
4. Make it **Public**
5. Click **Create Repository**

### Step 2: Upload the Files
#### Option A: Using Git Command Line
```bash
# Navigate to your project folder
cd /Users/rajeeshshenoy/Coding/super-minnu-web

# Initialize git
git init
git add index.html

# Commit
git commit -m "Initial commit: Super Minnu web game"

# Add remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/super-minnu-game.git

# Push to GitHub
git branch -M main
git push -u origin main
```

#### Option B: Using GitHub Web Interface
1. Go to your repository page
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop `index.html` into the upload area
4. Click **"Commit changes"**

### Step 3: Enable GitHub Pages
1. Go to your repository **Settings** (top right)
2. Scroll to **"Pages"** section (left sidebar)
3. Under **"Source"**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment
6. Your game will be live at: `https://USERNAME.github.io/super-minnu-game/`

### Step 4: Share Your Game!
Your game is now live and playable by anyone with the link:
```
https://USERNAME.github.io/super-minnu-game/
```

## 📝 File Structure

```
super-minnu-web/
├── index.html          # Everything in one file (HTML + CSS + JavaScript)
├── README.md          # This file
└── GITHUB_PAGES.md    # Detailed GitHub Pages setup guide
```

## 🔧 Customization

You can easily customize the game by editing `index.html`:

### Change Colors
Find the `COLORS` object:
```javascript
const COLORS = {
    sky: '#87CEEB',      // Sky blue
    player: '#FF0000',   // Player color (red)
    platform: '#8B4513', // Platform color
    enemy: '#FFA500',    // Enemy color
    coin: '#FFD700',     // Coin color
};
```

### Adjust Difficulty
Modify these values:
```javascript
const GRAVITY = 0.6;        // Lower = floatier
const JUMP_POWER = 15;      // Higher = higher jumps
const PLAYER_SPEED = 7;     // Higher = faster movement
const ENEMY_SPEED = 3;      // Higher = faster enemies
```

### Add More Levels
Look for the `setupLevel()` function and add more level conditions:
```javascript
else if (level === 3) {
    // Define platforms, enemies, coins for level 3
}
```

## 🐛 Troubleshooting

**Game won't load?**
- Make sure `index.html` is in the same folder
- Try opening directly in your browser
- Check browser console for errors (F12 → Console)

**Game is slow?**
- Close other browser tabs
- Update your browser
- Try a different browser

**GitHub Pages not working?**
- Wait 2-3 minutes after enabling Pages
- Check repository is set to Public
- Verify you selected the correct branch and folder

## 📱 Mobile Play

While designed for desktop, you can play on mobile:
- Open `index.html` in your phone's browser
- Touch controls can be added if needed

## 💡 Tips & Tricks

- Practice jumping on level 1 to master the mechanics
- Watch enemy patrol patterns before jumping
- Collect coins efficiently to maximize score
- Hard jumps are easier if you already have momentum
- Some platforms require precise timing

## 📜 License

Free to use and modify. Enjoy!

---

**Made with ❤️ as a web version of the Python Super Minnu game**
