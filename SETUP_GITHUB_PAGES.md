# Super Minnu on GitHub Pages - Setup Guide

Follow these steps to host your Super Minnu game on GitHub Pages:

## Prerequisites
- GitHub account (free at https://github.com)
- Git installed on your computer (download from https://git-scm.com)

## Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. **Repository name:** `super-minnu-game` (or any name you prefer)
3. **Description:** "A Super Mario-style platformer web game"
4. **Visibility:** Select **Public**
5. **Skip** initializing with README, gitignore, or license
6. Click **Create repository**

## Step 2: Set Up Git Locally

Open your terminal and run these commands:

```bash
# Navigate to the game folder
cd /Users/rajeeshshenoy/Coding/super-minnu-web

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Super Minnu game"

# Add remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/super-minnu-game.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

**If you get prompted for password:** Use a personal access token instead:
1. Go to https://github.com/settings/tokens
2. Click "Generate new token"
3. Select "repo" permission
4. Copy the token and paste it when prompted

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** in the left sidebar
4. Under "Source":
   - **Branch:** Select `main`
   - **Folder:** Select `/ (root)`
5. Click **Save**

## Step 4: Your Game is Live!

Wait 1-3 minutes for GitHub to deploy. Your game will be at:

```
https://USERNAME.github.io/super-minnu-game/
```

Replace `USERNAME` with your actual GitHub username.

Example: `https://rajeeshshenoy.github.io/super-minnu-game/`

## Updating Your Game

After making changes locally:

```bash
cd /Users/rajeeshshenoy/Coding/super-minnu-web
git add .
git commit -m "Your change description"
git push
```

Changes will be live in 1-3 minutes!

## Troubleshooting

**"404 error when visiting your site?"**
- Make sure your repo is **Public** (not Private)
- Wait 2-3 minutes for GitHub to build
- Refresh the page (Ctrl+Shift+R or Cmd+Shift+R)
- Check that `index.html` is in the root folder

**"Still see old version?"**
- Clear browser cache
- Try incognito/private window
- Check GitHub Actions for build status

**"Git push asks for password?"**
- Use a personal access token (see Step 2 above)
- Or use GitHub Desktop GUI instead

## Optional: Add to Your Portfolio

Add this to your GitHub profile README:

```markdown
## 🎮 Super Minnu Game

A Mario-style platformer game built with HTML5 Canvas and JavaScript.

[Play Now](https://USERNAME.github.io/super-minnu-game/) | [View Code](https://github.com/USERNAME/super-minnu-game)

### Features
- 🎮 3 playable levels with increasing difficulty
- 🍄 Power-up mushrooms
- 🎵 Sound effects
- ✨ Particle effects and animations
```

---

**Ready? Let's go! Follow the steps above and your game will be online in minutes!** 🚀
