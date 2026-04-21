# ZCC Event Platform — Static Frontend

Interactive registration + admin portal for the Zion Christian Church event pilot.

**Two files, zero backend, deploys anywhere for free.**

---

## 📁 What's in this folder

| File | Purpose |
|------|---------|
| `index.html` | Public registration portal (users) |
| `admin.html` | Management console (staff) |

That's it. No build step. No dependencies to install. No server to run.

---

## 🚀 Deploy it (pick one — all free)

### Option 1: Cloudflare Pages ⭐ Recommended

Fastest global CDN. Unlimited sites. No credit card.

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com) → Sign up
2. **Create project** → **Upload assets** (or connect GitHub)
3. Drag both HTML files into the upload zone (or push to GitHub and connect)
4. **Framework preset**: None
5. **Build command**: *(leave blank)*
6. **Build output directory**: `/`
7. Deploy

URL will be like `your-project.pages.dev`. Done.

### Option 2: GitHub Pages

Free forever, directly from your repo.

1. Create a GitHub repo, push these two files to the root
2. Repo → **Settings** → **Pages**
3. **Source**: Deploy from a branch → `main` → `/ (root)`
4. Save — URL appears in ~1 minute at `username.github.io/repo-name`

### Option 3: Netlify Drop

Literally drag-and-drop to deploy.

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this whole folder onto the page
3. Done — get a URL like `random-name.netlify.app`

### Option 4: Vercel

1. Go to [vercel.com](https://vercel.com) → Sign in with GitHub
2. Import your repo (or upload)
3. **Framework preset**: Other
4. **Build command**: *(leave blank)*
5. **Output directory**: *(leave blank)*
6. Deploy

### Option 5: Just open the files

Double-click `index.html` on your computer. It works. Share screenshots on WhatsApp. 100% free.

---

## 🔐 Admin login

- Username: `admin`
- Password: `zcc2025`

Or use operator: `operator` / `operator2025`

⚠️ **This is demo-only auth.** Passwords are hardcoded in the HTML (anyone can view source). For production, add a real backend.

---

## 💾 How data is stored

Everything lives in your browser's **localStorage**:
- Data persists when you close and reopen the browser
- Data is **per-device** — registrations on phone A don't show on laptop B
- Data survives until the user clears browser data
- No privacy concerns — nothing ever leaves the device

### When you need real multi-device sync

If this pilot grows beyond one device, you need a backend. Options:
- Use the full-stack version (Flask + SQLite) from the main `zcc-platform` project
- Or add a lightweight backend-as-a-service (Supabase, Firebase — both have free tiers)

---

## 🎯 Features

**Registration portal (`index.html`)**
- 3-step flow: Register → QR Code → Confirmation
- SA ID validation with real Luhn checksum
- Duplicate registration prevention (per browser)
- Downloadable QR code PNG
- Mobile-responsive

**Admin portal (`admin.html`)**
- Login-gated access
- Dashboard with 4 stats + 3 charts (Chart.js)
- Searchable/filterable registrations table
- One-click check-in by UID
- CSV export
- Delete individual registrations or clear all

---

## 🛠️ Customization

Want to change the event name, venue, or dates? Open `index.html` and find:

```html
<h4>Annual Easter Gathering 2025</h4>
<p>Moria Mountain, Limpopo · 18–21 April 2025</p>
```

Edit those lines. Save. Redeploy.

Colors, fonts, and styling are defined at the top of each file in CSS custom properties (`:root` block). Easy to swap.
