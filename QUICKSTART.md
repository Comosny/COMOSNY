# Quick Start Guide

## Starting the Development Server

### Option 1: VS Code Task (Recommended)
1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Type: "Run Task"
3. Select: "Serve COMOSNY Landing Page"
4. The server will start on `http://localhost:8000`

### Option 2: Python (Built-in)
```bash
python -m http.server 8000
```
Then open: `http://localhost:8000`

### Option 3: Node.js (if installed)
```bash
npm install -g http-server
http-server
```

## Project Layout

```
index.html          → Main page (landing page HTML)
css/
  └── styles.css   → All styling (colors, layout, responsive)
js/
  └── script.js    → Interactivity (smooth scroll, animations)
assets/            → Images, icons, media (empty - ready for media)
.vscode/
  └── tasks.json   → VS Code task configuration
```

## File Organization Philosophy

- **70% Whitespace**: Information density matches page intent
- **Single-Responsibility**: HTML (structure) → CSS (style) → JS (behavior)
- **No Dependencies**: Pure HTML5, CSS3, vanilla JavaScript
- **Mobile-First**: Desktop design built on mobile foundation

## Customization

### Colors
Edit `css/styles.css`:
- Electric Blue: `#00d4ff` (primary accent)
- Neon Orange: `#ff6b35` (secondary accent)
- Black: `#000000` (background)

Use Find & Replace (`Ctrl+H`):
- Replace `#00d4ff` with your primary color
- Replace `#ff6b35` with your secondary color

### Content
Edit `index.html` directly - all sections are clearly labeled

### Typography
In `css/styles.css`, change the `font-family` declarations

## Build & Deploy

**No build step required!**

Simply serve the files via any static host:
- Vercel (recommended)
- Netlify
- AWS S3 + CloudFront
- GitHub Pages
- Any web server (nginx, Apache)

Just upload:
- `index.html`
- `css/` folder
- `js/` folder
- `assets/` folder (optional)

## Performance Tips

- All CSS is inline-friendly (consider using `<style>` tag for faster first paint)
- JavaScript is vanilla (no parsing overhead)
- No external CDN dependencies
- Images will lazy-load automatically (when added to `assets/`)

## Responsive Breakpoints

- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px
- Small mobile: < 480px

All handled automatically by `css/styles.css`

## Browser Testing

```
Chrome:   ✓ Full support
Firefox:  ✓ Full support
Safari:   ✓ Full support (macOS + iOS)
Edge:     ✓ Full support
IE 11:    ✗ Not supported (unsupported: CSS Grid, modern JS)
```

## Next Steps

1. ✓ Server is running
2. ✓ Page is accessible at `http://localhost:8000`
3. Edit content in `index.html`
4. Customize colors in `css/styles.css`
5. Add events/features in `js/script.js`
6. Deploy to any static host

---

**Questions?** Contact: comosnythf@gmail.com
