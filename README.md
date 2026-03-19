# amnyulwa.github.io

Personal professional website / resume for Anesu Steven Mnyulwa.

Live site: **https://amnyulwa.github.io**

## Deploy to GitHub Pages

### First time setup

1. **Create the GitHub repository**
   - Go to https://github.com/new
   - Repository name must be exactly: `amnyulwa.github.io`
   - Set to **Public**
   - Do NOT initialize with a README (you already have one)
   - Click **Create repository**

2. **Push this project to GitHub**

   ```bash
   cd /home/asm/Python/amnyulwa.github.io
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/amnyulwa/amnyulwa.github.io.git
   git push -u origin main
   ```

3. **Your site is live!**
   - Visit **https://amnyulwa.github.io** — usually live within 60 seconds.

### Updating the site

After making changes to any files:

```bash
git add .
git commit -m "Update resume"
git push
```

GitHub Pages will automatically redeploy within about a minute.

## File Structure

```
amnyulwa.github.io/
├── index.html          # Main resume page
├── assets/
│   ├── css/
│   │   └── style.css   # All styles
│   └── js/
│       └── main.js     # Mobile nav toggle
└── README.md
```

## Local Preview

Open `index.html` directly in your browser — no server needed:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```
