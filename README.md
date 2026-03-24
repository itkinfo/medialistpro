# medialistpro.com

Static site for [Media List Pro](https://www.medialistpro.com) — a custom journalist research service for PR professionals.

## Project Structure

```
medialistpro.com/
├── index.html        # Main single-page site
├── style.css         # Design system & responsive styles
├── hero.png          # Hero section image
├── renee.jpg         # Testimonial headshot
└── katherine.jpg     # Testimonial headshot
```

## Deploying to Cloudflare Pages

### 1. Push to GitHub

```bash
cd "/Volumes/CA_2TB/2TB_Documents_Christophe/Antigravity/website migrations/medialistpro.com"
git init
git add .
git commit -m "Initial commit — MediaListPro redesign"
# Create a new repo on GitHub named medialistpro-com, then:
git remote add origin https://github.com/YOUR_USERNAME/medialistpro-com.git
git push -u origin main
```

### 2. Connect to Cloudflare Pages

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Go to **Workers & Pages → Create → Pages → Connect to Git**
3. Select the `medialistpro-com` repository
4. Set the **Build settings**:
   - Framework preset: **None**
   - Build command: *(leave blank)*
   - Build output directory: `/` (or leave blank)
5. Click **Save and Deploy**

### 3. Add Custom Domain

1. In Cloudflare Pages → your project → **Custom Domains**
2. Add `medialistpro.com` and `www.medialistpro.com`
3. Cloudflare will automatically configure DNS if your domain is already on Cloudflare

### Notes
- This is a fully static site — no build step needed
- The Airtable embed loads from Airtable's servers, no server-side code required
- Cloudflare Pages free tier is sufficient for this site
# medialistpro
