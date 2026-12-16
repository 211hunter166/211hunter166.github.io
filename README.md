# Recruiter-Focused Portfolio (Free GitHub Pages Ready)

A clean, fast, zero-build portfolio designed for **15–30 second recruiter scans**, with a built-in printable resume (`resume.html`), dark/light mode, project category filters, and one-click email copy.

## Quick Customization Checklist

1. **Personal Info & Links:** Search and replace `Alex Rivera`, `alex.rivera@example.com`, `yourusername`, and `San Francisco, CA` in [`index.html`](index.html) and [`resume.html`](resume.html).
2. **Projects:** Update the 3 project cards in `index.html` with your own Problem → Solution → Impact bullets, tech tags, and **Code** / **Live Demo** links.
3. **Contact Form (Optional):** By default, the form uses `mailto:`. For instant in-page submissions on GitHub Pages (free), create a free endpoint on [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com) and replace the `action` attribute on `#contact-form` in `index.html`.
4. **Resume:** Edit `resume.html` (recruiters can print or save it as PDF directly), or replace the `resume.html` link with your own `resume.pdf` file.

---

## Preview Locally

Run a local static server from this folder:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

---

## Deploy for Free on GitHub Pages (2 Minutes)

1. Create a new **public** repository on GitHub named **`<your-username>.github.io`** (this gives you the clean URL `https://<your-username>.github.io`).
2. Push this folder to `main`:

```powershell
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```

3. On GitHub, go to **Settings → Pages**:
   - Under **Source**, choose **Deploy from a branch**.
   - Select **`main`** and **`/ (root)`**, then click **Save**.
4. Wait ~1 minute and visit **`https://<your-username>.github.io`**.

### Alternative Free Hosts (if you want a private repo)
- **Cloudflare Pages:** Connect your GitHub repo (public or private), leave build command empty, set output directory to `/`.
- **Vercel / Netlify:** Import your GitHub repo and deploy with zero build settings.
