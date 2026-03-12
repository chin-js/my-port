# Deploy Portfolio to GitHub Pages

## Quick Setup (5 minutes)

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon (top right) → "New repository"
3. Name it: `portfolio` (or any name you prefer)
4. Keep it **Public**
5. Don't initialize with README
6. Click "Create repository"

### Step 2: Push Your Code

Open terminal in the `portfolio` folder and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial portfolio website"

# Add your GitHub repository as remote (replace YOUR-USERNAME)
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** tab
3. Click **Pages** in the left sidebar
4. Under "Source":
   - Select branch: `main`
   - Select folder: `/ (root)`
5. Click **Save**

### Step 4: Access Your Website

After 1-2 minutes, your site will be live at:
```
https://YOUR-USERNAME.github.io/portfolio/
```

## Custom Domain (Optional)

If you own a domain (e.g., chinnawat.dev):

1. In GitHub Pages settings, add your custom domain
2. In your domain registrar (Namecheap, GoDaddy, etc.), add DNS records:
   ```
   Type: A
   Host: @
   Value: 185.199.108.153
   
   Type: A
   Host: @
   Value: 185.199.109.153
   
   Type: A
   Host: @
   Value: 185.199.110.153
   
   Type: A
   Host: @
   Value: 185.199.111.153
   
   Type: CNAME
   Host: www
   Value: YOUR-USERNAME.github.io
   ```

## Update Your Website

Whenever you make changes:

```bash
git add .
git commit -m "Update portfolio"
git push
```

Changes will appear in 1-2 minutes.

## Troubleshooting

**Site not loading?**
- Wait 2-3 minutes after enabling Pages
- Check that index.html is in the root folder
- Verify branch and folder settings in Pages

**CSS not loading?**
- Check that styles.css is in the same folder as index.html
- Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)

**404 Error?**
- Make sure you're using the correct URL
- Check that files are pushed to the main branch
