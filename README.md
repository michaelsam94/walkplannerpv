# walkplannerpv

Static privacy policy site for **WalkPlanner**, deployed on [Netlify](https://www.netlify.com/).

## Deploy to Netlify

### Option A — Drag and drop

1. Sign in at [app.netlify.com](https://app.netlify.com/)
2. Drag this `walkplannerpv` folder onto the deploy area
3. Set your site name (e.g. `walkplanner-privacy`) or connect a custom domain

### Option B — Git connect

1. Push this folder to a Git repository
2. In Netlify: **Add new site → Import an existing project**
3. Build settings:
   - **Base directory:** `walkplannerpv` (if repo root is the parent `walkplanner` folder)
   - **Publish directory:** `.` (or `walkplannerpv` from repo root)
   - **Build command:** leave empty (static site)

### Play Console URL

After deploy, use your Netlify URL as the privacy policy link in Google Play Console, for example:

```
https://your-site-name.netlify.app/
```

## Local preview

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
