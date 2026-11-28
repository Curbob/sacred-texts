# ✨ The Sacred Texts of Code ✨

**Ancient programming wisdom preserved in a beautiful interactive manuscript**

## 🌐 Live Site
**https://curbob.github.io/sacred-texts**

## 📜 About

The Sacred Texts of Code is an illuminated manuscript containing ancient programming wisdom, presented as a book you can page through, with realistic page turns. Experience the convergence of timeless knowledge and cutting-edge web technology.

### ✨ Features
- 🍃 **Page Curl** - Pages turn like paper; drag a corner, swipe, click, or use the arrow keys
- 📖 **Book Layout** - Spine crease, cover on the right, single or two-page views
- ⛶ **Fullscreen Experience** - The book grows to fill the screen
- 📱 **Mobile Optimized** - Touch-friendly navigation on all devices
- 🔒 **Protected Content** - Right-click protection for sacred pages
- 🎨 **Medieval Theme** - Beautiful golden illuminated styling

## 🛠️ Built With

- **[ImageFlipbook v2.0.0](https://github.com/Curbob/image-flipbook)** - Interactive flipbook library, loaded from unpkg (pinned version)
- **Security hardened** with HTTPS enforcement and content protection

### Updating ImageFlipbook

`index.html` loads a pinned version:

```html
<script src="https://unpkg.com/image-flipbook@2.0.0/dist/image-flipbook.min.js"></script>
```

To upgrade, change the version number, test locally, and check the library's release notes for breaking changes. Don't use `@latest`: a new major version could change the site without warning.

## 📚 Manuscript Contents

The Sacred Texts contain 68 illuminated pages including:

1. **Frontispiece** (Pages 1-8) - Hours of AI, Saints, Great Litany
2. **Saints & Hours** (Pages 9-25) - Remaining Hours and More Saints  
3. **Sacred Protocols** (Pages 26-49) - Litanies, Daily Offices, Wisdom
4. **Gospels & Wisdom** (Pages 50-67) - Literature, Gospels, Calendars, Sacred Geometry
5. **Colophon** (Page 68) - Manuscript completion

## 🚀 Local Development

```bash
# Clone the repository
git clone https://github.com/Curbob/sacred-texts.git
cd sacred-texts

# Serve locally
python3 -m http.server 8080
# or
npx serve .

# Visit http://localhost:8080
```

## 🔒 Security Features

This site implements multiple security layers:
- ✅ **HTTPS enforcement** for secure delivery
- ✅ **Right-click protection** on manuscript pages
- ✅ **Local image hosting** for maximum security
- ✅ **Referrer policy** for privacy protection

## 📖 Reading Instructions

### Desktop
- **Single/Dual Toggle**: Use the "1 Page" / "2 Pages" buttons to switch views
- **Navigation**: Arrow keys or click the Previous/Next buttons
- **Turning pages**: Drag a page corner, click a page, use the arrow keys, or the Prev/Next buttons
- **Fullscreen**: Press F or the fullscreen button (⛶); press F, Esc or ✕ Close to exit

### Mobile
- **Touch Navigation**: Swipe, drag a page corner, or tap the navigation buttons
- **Zoom**: Pinch to zoom on individual pages
- **One page at a time** on narrow screens

## 🎨 Technical Details

- **68 high-resolution pages** in PNG format
- **Medieval color palette** with gold and deep blues
- **Responsive design** that adapts to any screen
- **Progressive enhancement** - works with JavaScript disabled
- **Accessibility compliant** with WCAG guidelines

## 📝 License

The Sacred Texts content is a creative work. The ImageFlipbook library is MIT licensed.

## 🤝 Contributing

Found an issue with the manuscript display? Open an issue or submit a pull request!

---

*"In the beginning was the Code, and the Code was with the Developer, and the Code was good."*