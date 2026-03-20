# Landscape Converter Legal

GitHub Pages site hosting the Privacy Policy and Terms of Service for the **Landscape Converter** iOS app (Bundle ID: `com.landscapeconverter.app`).

## Live URLs

- **Home**: https://davicoo.github.io/landscape-converter-legal/
- **Privacy Policy**: https://davicoo.github.io/landscape-converter-legal/privacy-policy/
- **Terms of Service**: https://davicoo.github.io/landscape-converter-legal/terms-of-service/

## Structure

```
landscape-converter-legal/
├── index.html                    # Landing page with links to both documents
├── privacy-policy/
│   └── index.html                # Full Privacy Policy
├── terms-of-service/
│   └── index.html                # Full Terms of Service
├── assets/
│   └── main.css                  # Stylesheet (matches ConsignTracker legal site style)
└── README.md
```

## Setup Instructions

### 1. Create a new GitHub repository

Go to https://github.com/new and create a repository named exactly:

```
landscape-converter-legal
```

Make sure it is **public** (required for free GitHub Pages hosting).

### 2. Publish to GitHub Pages

Run the following commands in your terminal from the project directory:

```bash
cd /Users/dadsmacbook/Documents/projects/landscape-converter-legal

git init
git add .
git commit -m "Initial commit: Landscape Converter legal site"
git branch -M main
git remote add origin https://github.com/davicoo/landscape-converter-legal.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub: https://github.com/davicoo/landscape-converter-legal
2. Click **Settings** > **Pages** (in the left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Set the branch to **main** and the folder to **/ (root)**
5. Click **Save**

GitHub Pages will deploy within a minute or two. The site will be live at:

https://davicoo.github.io/landscape-converter-legal/

### 4. Making updates

After making any edits to the HTML or CSS files, push the changes:

```bash
cd /Users/dadsmacbook/Documents/projects/landscape-converter-legal
git add .
git commit -m "Update legal content"
git push
```

GitHub Pages will automatically redeploy.

## App Store Usage

Use these URLs in your App Store Connect listing:

- **Privacy Policy URL**: `https://davicoo.github.io/landscape-converter-legal/privacy-policy/`
- **Terms of Service URL**: `https://davicoo.github.io/landscape-converter-legal/terms-of-service/`
