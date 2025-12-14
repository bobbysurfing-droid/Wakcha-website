# Wakcha Group Website - Deployment Guide

## What You Have

A complete 4-page website ready for Netlify:
- **Home** - Logo landing page
- **ABLE Navigator** - Your interactive tool (already built!)
- **About** - Company story + contact form
- **Blog** - Blog listing with Netlify CMS for easy weekly posts

## Quick Deploy to Netlify (15 minutes)

### Step 1: Upload to GitHub (5 minutes)

1. Go to https://github.com/new
2. Create new repository:
   - Name: `wakcha-website`
   - Make it Public
   - Don't initialize with README
   - Click "Create repository"

3. Download this entire `wakcha-site` folder
4. On GitHub page, click "uploading an existing file"
5. Drag ALL files from wakcha-site folder
6. Click "Commit changes"

### Step 2: Connect to Netlify (5 minutes)

1. Go to https://app.netlify.com
2. Click "Add new site" → "Import an existing project"
3. Choose GitHub
4. Select `wakcha-website` repository
5. Deploy settings:
   - **Build command**: Leave blank
   - **Publish directory**: `.` (just a dot)
6. Click "Deploy site"

### Step 3: Connect Your Domain (3 minutes)

1. In Netlify, go to Site settings → Domain management
2. Click "Add custom domain"
3. Enter: `wakchagroup.com`
4. Netlify will show you DNS settings
5. You already moved your domain to Netlify, so it should auto-connect!

### Step 4: Enable Netlify CMS (2 minutes)

1. In Netlify, go to Site settings → Identity
2. Click "Enable Identity"
3. Go to Settings → Identity → Registration → "Invite only"
4. Go to Settings → Identity → Services → Enable Git Gateway
5. Go to Identity tab → "Invite users"
6. Add your email: bobbylucas.info@gmail.com
7. Check your email and accept invite
8. Set your password

## Writing Your First Blog Post

1. Go to: `https://wakchagroup.com/admin/`
2. Log in with your email/password
3. Click "New Blog Post"
4. Fill in:
   - Title
   - Date (picks today automatically)
   - Excerpt (short summary)
   - Body (your full post - use the editor like Word)
   - Tags (select from: ABLE, Health, Work, Life, etc.)
5. Click "Publish"
6. Done! It auto-deploys to your site

## Adding Your Logo & Avatar

You need to upload these images:

1. **Logo**: Save as `wakcha-logo.png`
   - Upload to: `images/wakcha-logo.png` in GitHub
   
2. **Avatar**: Save as `bobby-avatar.png`
   - Upload to: `images/bobby-avatar.png` in GitHub

### How to upload images to GitHub:
1. Go to your GitHub repository
2. Click "images" folder (or create it)
3. Click "Add file" → "Upload files"
4. Drag your images
5. Click "Commit changes"
6. Netlify auto-deploys in 30 seconds!

## File Structure

```
wakcha-site/
├── index.html          # Home page
├── navigator.html      # ABLE Navigator tool
├── about.html          # About page
├── blog.html           # Blog listing
├── admin/
│   ├── index.html      # CMS login page
│   └── config.yml      # CMS settings
├── blog/
│   └── posts/          # Blog posts go here (auto-created by CMS)
├── images/             # Your images
│   ├── wakcha-logo.png     (YOU NEED TO ADD)
│   └── bobby-avatar.png    (YOU NEED TO ADD)
└── netlify.toml        # Netlify config
```

## Contact Form

The contact form on the About page is already configured for Netlify Forms:
- Form submissions go to: Site settings → Forms in Netlify
- You can set up email notifications there

## Updating Pages Later

### To update Home, About, or Navigator pages:
1. Ask me (Claude) to make changes
2. I'll give you updated HTML file
3. Upload to GitHub (replace old file)
4. Auto-deploys!

### To write blog posts:
1. Go to `wakchagroup.com/admin/`
2. Log in
3. Write/publish
4. That's it!

## Cost

- Netlify: **FREE** (100GB bandwidth, perfect for your needs)
- Domain: Already paid through 2027
- CMS: **FREE** (unlimited posts, images, etc.)

**Total: $0/month**

## Need Help?

- Netlify CMS guide: https://www.netlifycms.org/docs/
- Or just ask me (Claude) - I'm here to help!

## Next Steps

1. Deploy now (follow steps above)
2. Upload logo + avatar images
3. Test the contact form
4. Write your first blog post
5. Share the site!

You're ready to go live. This is exactly what we built together - now it's on your domain, under your control, forever free.
