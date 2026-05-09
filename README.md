# Divyansh Tyagi — Portfolio

A single-file, modern dark-themed portfolio for **Divyansh Tyagi**, a second-year Computer Science student at SRM Institute of Science and Technology, KTR.

🔗 **Live site:** [your-url-here.vercel.app](https://your-url-here.vercel.app)

## ⚡ Highlights

- **Pure HTML / CSS / JavaScript** — zero frameworks, zero build step
- **Single-file architecture** — everything lives in `index.html`
- **Custom cursor** with a smooth lag-following ring
- **Ambient gradient orbs** drifting in the background
- **Scroll-triggered reveals** powered by IntersectionObserver
- **Mouse-tracking spotlight** on project cards
- **Fully responsive** — works on mobile and desktop

## 🛠️ Tech Stack

- HTML5
- CSS3 (custom properties, gradients, animations)
- Vanilla JavaScript (IntersectionObserver, requestAnimationFrame)
- Google Fonts: Instrument Serif, Satoshi (via Fontshare)

## 🚀 Quick Start

Clone and open in a browser — no install required:

```bash
git clone https://github.com/divyansh4424/portfolio.git
cd portfolio
open index.html
```

Or run a quick local server:

```bash
# Python 3
python -m http.server 3000

# Node (if you have npx)
npx serve
```

Visit `http://localhost:3000`.

## 📦 Deployment

### Vercel (recommended)

1. Push this repo to GitHub
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Click **Deploy** — that's it. Auto-deploys on every push to `main`.

### GitHub Pages

1. Push to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to `main` branch, root folder
4. Save. Live in ~1 minute at `https://divyansh4424.github.io/portfolio/`

### Netlify

Drag and drop the project folder onto [app.netlify.com/drop](https://app.netlify.com/drop) — done.

## 📁 Structure

```
portfolio/
├── index.html          # The entire site
├── README.md           # You're reading it
├── DEPLOY.md           # Step-by-step deployment guide
├── LICENSE             # MIT
├── vercel.json         # Vercel config
├── robots.txt          # SEO
├── sitemap.xml         # SEO
└── .gitignore
```

## 🎨 Customization

Open `index.html` and look for the `:root` block at the top of the `<style>` tag. Tweak these to recolor the whole site:

```css
--accent: #b8a4ff;      /* Primary accent (purple) */
--accent-2: #ff8b9a;    /* Secondary accent (pink) */
--bg: #0b0b0f;          /* Background */
```

## 📬 Contact

- **Email:** [divy4nsh444@gmail.com](mailto:divy4nsh444@gmail.com)
- **GitHub:** [@divyansh4424](https://github.com/divyansh4424)
- **LinkedIn:** [Divyansh Tyagi](https://www.linkedin.com/in/divyansh-tyagi-a72897389/)

---

Built with ☕ and a healthy disregard for sleep schedules.
