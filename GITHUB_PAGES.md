# GitHub Pages Setup - Quick Guide

## The Fastest Way to Host Your Game Online

### What You'll Get
After following these steps, your game will be live at:
```
https://YOUR_USERNAME.github.io/super-minnu-game/
```

Playable by anyone, anywhere, completely free!

---

## ⚡ 5-Minute Setup

### Prerequisites
- GitHub account (free at [github.com](https://github.com))
- Git installed on your computer (optional but easier)

### Method 1: GitHub Web Interface (No Git Required)

**Step 1: Create Repository**
1. Go to [github.com](https://github.com)
2. Click **Repositories** → **New** (or use this link: https://github.com/new)
3. Repository name: `super-minnu-game`
4. Description: "A Super Mario-style platformer web game"
5. Select **Public**
6. Click **Create repository**

**Step 2: Upload Game File**
1. You should see an empty repository page
2. Click **"Add file"** → **"Upload files"**
3. Drag `index.html` into the upload area (or click to browse)
4. Add commit message: "Add Super Minnu game"
5. Click **Commit changes**

**Step 3: Enable GitHub Pages**
1. Click **Settings** (top right of repo)
2. On the left sidebar, click **Pages**
3. Under "Source":
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**

**Step 4: Wait & Play!**
- GitHub will show: "Your site is published at `https://USERNAME.github.io/super-minnu-game/`"
- This takes 1-3 minutes
- Click the link and play!

---

### Method 2: Command Line (With Git)

**Step 1: Create Repository on GitHub**
Follow steps 1-2 from Method 1 above

**Step 2: Clone & Upload**
```bash
# Clone the empty repo
git clone https://github.com/YOUR_USERNAME/super-minnu-game.git
cd super-minnu-game

# Copy index.html to this folder
cp /Users/rajeeshshenoy/Coding/super-minnu-web/index.html .

# Stage, commit, and push
git add index.html
git commit -m "Initial commit: Super Minnu game"
git branch -M main
git push -u origin main
```

**Step 3: Enable GitHub Pages**
Follow Step 3 from Method 1 above

---

## 🚀 What Happens Next?

After setup completes (1-3 minutes):

✅ Your game is **live on the internet**
✅ Anyone can play by visiting your link
✅ No servers to manage
✅ No hosting fees
✅ Automatically updates when you push changes

### Your Game URL
```
https://YOUR_USERNAME.github.io/super-minnu-game/
```

Example (if your username is "rajeeshshenoy"):
```
https://rajeeshshenoy.github.io/super-minnu-game/
```

---

## 🔄 Making Updates

Once deployed, any changes are easy:

### Via Web Interface:
1. Open the file in your repo
2. Click the pencil icon (Edit)
3. Make changes
4. Click "Commit changes"

### Via Git Command Line:
```bash
cd /Users/rajeeshshenoy/Coding/super-minnu-web
git add index.html
git commit -m "Update game mechanics"
git push
```

Changes go live in 1-3 minutes!

---

## 📊 Custom Domain (Optional)

Don't like the `.github.io` domain? Use your own:

1. Buy a domain (optional - not required to play)
2. In repository **Settings** → **Pages**
3. Under "Custom domain", enter your domain
4. Save and follow the DNS setup instructions

---

## 🎮 Sharing Your Game

Once live, share with anyone:

**Social Media:**
```
Check out my game! https://yourname.github.io/super-minnu-game/ 🎮
```

**Email/Chat:**
```
Play SUPER MINNU here: https://yourname.github.io/super-minnu-game/
```

**Embed on Website:**
```html
<iframe src="https://yourname.github.io/super-minnu-game/" 
        width="1000" 
        height="600" 
        style="border: 5px solid white;"></iframe>
```

---

## ❓ Troubleshooting

### "I see a 404 error"
- ✅ Check if your repo is **Public** (not Private)
- ✅ Verify you uploaded `index.html` to the root folder
- ✅ Wait 2-3 minutes for GitHub to deploy
- ✅ Try refreshing the page (Ctrl+Shift+R)

### "My changes aren't showing"
- ✅ Wait 1-3 minutes for redeploy
- ✅ Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- ✅ Check GitHub Actions tab to see deployment status

### "Game is slow/laggy"
- ✅ Close other browser tabs
- ✅ Try a different browser
- ✅ Update your browser to latest version

### "Can't upload the file"
- ✅ Make sure the file is named exactly `index.html`
- ✅ Make sure it's in the root folder, not a subfolder
- ✅ Check your repo is **Public**

---

## 💡 Pro Tips

1. **README.md** - Add a README to your repo to show game instructions
2. **Releases** - Tag versions in Git for milestones
3. **Analytics** - Add Google Analytics to track plays
4. **Mobile** - The game works on phones and tablets!
5. **Updates** - Push bug fixes and new levels anytime

---

## 📚 Learn More

- [GitHub Pages Official Docs](https://pages.github.com/)
- [GitHub Desktop](https://desktop.github.com/) - GUI alternative to Git
- [How to Use Git](https://guides.github.com/introduction/git-handbook/)

---

**Your game is now ready to be shared with the world! 🌍**

Enjoy! 🎮
