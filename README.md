# GitHub Pages Setup Instructions

## Enable GitHub Pages for Your Repository

Follow these steps to enable the website (index.html) on GitHub Pages:

### Step 1: Go to Repository Settings
1. Navigate to your GitHub repository
2. Click on **"Settings"** tab (top menu)
3. Scroll down to **"Pages"** section in the left sidebar

### Step 2: Configure GitHub Pages
1. Under **"Source"**, select:
   - **Branch**: `main` (or `master`)
   - **Folder**: `/ (root)`
2. Click **"Save"**

### Step 3: Wait for Deployment
- GitHub will build and deploy your site
- This usually takes 1-2 minutes
- You'll see a message: "Your site is live at: https://yourusername.github.io/CSE-AIML-RSVP-Manager"

### Step 4: Access Your Website
- Visit: `https://yourusername.github.io/CSE-AIML-RSVP-Manager`
- Your index.html will be displayed automatically
- The website includes project overview, features, modules, and setup instructions

---

## Repository Structure for GitHub Pages

✅ **Correct Structure** (Currently configured):
```
repository/
├── index.html          ← Landing page
├── style.css           ← Styling
├── README.md           ← Documentation
├── RSVP_System.jar     ← Executable
├── src/                ← Source code
├── data/               ← Data files
└── .gitignore          ← Git configuration
```

---

## What Appears on GitHub Pages

Your website will display:
- **🏠 Hero Section**: Project title and quick introduction
- **📋 Overview**: Detailed project description
- **✨ Features**: 6 key features with icons
- **🏗️ Modules**: 5 system modules explained
- **🚀 Setup**: How to run the application
- **📊 Info**: Department, technology stack, file structure
- **📞 Footer**: Attribution and links

---

## Custom Domain (Optional)

To use a custom domain:
1. Go to Settings → Pages
2. Under "Custom domain", enter your domain
3. Configure DNS records with your domain provider

---

## Troubleshooting

### Page not showing up?
- ✅ Ensure index.html is in the root folder
- ✅ Wait 1-2 minutes after enabling Pages
- ✅ Hard refresh your browser (Ctrl+Shift+R)

### Styling not loading?
- ✅ Verify style.css is in the root folder
- ✅ Check file paths in index.html match the structure
- ✅ Clear browser cache

### Want to update the website?
- Simply edit index.html or style.css and push to GitHub
- Changes will appear within 1-2 minutes

---

## Additional GitHub Setup

### Rich Repository Display
Your repository will also show:
- README.md content on the main page
- Project statistics
- Latest commits
- Java language badge

### Recommended Additions
Consider adding:
- Screenshots in GitHub repo
- Release versions with JAR file
- Contributor guidelines
- License file (MIT/Apache 2.0)

---

**Questions?** Refer to official GitHub Pages documentation:
https://docs.github.com/en/pages/getting-started-with-github-pages

---

**Project Ready**: Your RSVP System is now fully configured for GitHub Pages showcasing! 🚀
