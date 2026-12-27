# Youssef Ashraf ElNaggar — DevOps & Cloud Infrastructure Portfolio

> A high-performance, dark-mode, interactive engineering portfolio designed specifically for **DevOps & Cloud Infrastructure Engineers**. Built with clean HTML5, modern vanilla CSS3, and ES6 modular JavaScript. Ready for instant deployment on [Vercel](https://vercel.com).

---

## 🚀 Key Features

- **Interactive Cloud Terminal (`>_ CLI`)**: Simulated DevOps terminal where recruiters can type `help`, `skills`, `projects`, `kubectl get pods`, `docker stats`, `metrics`, `deploy`, or `cat resume.txt`.
- **Live Simulated CI/CD Pipeline**: Real-time pipeline visualizer showing automated commits, multi-stage Alpine Docker builds, Terraform IaC, and zero-downtime rollouts with a re-run trigger.
- **Architecture Blueprints (Native `<dialog>` Modals)**: Deep dive into the architecture of all 4 flagship production projects with system topology diagrams.
- **Quantifiable Impact Metrics Bar**: Highlighting your `97.5%` container size reduction, `200+` CI nodes managed, `40%` manual effort slashed, and `3.95` GPA with highest honors.
- **Dynamic Cloud Particle Mesh**: Smooth HTML5 canvas rendering of interconnected cloud nodes reacting to cursor movement.
- **Category Filterable Tech Arsenal**: Filter between Cloud & Orchestration, CI/CD & Automation, Observability & Reliability, and Scripting & Data.
- **Full Printable Executive Resume Modal**: Complete with a 1-click **Print / Save PDF** button.
- **Instant Clipboard Actions**: 1-click email & phone copying with toast feedback.
- **Certificate Gallery**: Filterable cards that open each certificate full size, with its description, credential ID, and the issuer's verification link where one exists.
- **Links Hub (`/links`)**: A single page with every profile and contact link, ready for a social media bio.
- **Vercel Zero-Config Deployment**: Optimized with security headers, clean URLs, and static asset caching in `vercel.json`.

---

## 💻 Local Preview

You can preview the portfolio locally using any static web server:

### Option A: Using Python (Built-in)
```bash
python -m http.server 3000
```
Then open your browser at: `http://localhost:3000`

### Option B: Using Node / npx
```bash
npx serve .
```

---

## ☁️ Deploying to Vercel in 2 Minutes

### Method 1: Via GitHub (Recommended for automatic CI/CD)
1. Initialize git and commit:
   ```bash
   git init
   git add .
   git commit -m "feat: Initial DevOps portfolio"
   ```
2. Create a new repository on your GitHub (e.g. `devops-portfolio`) and push:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/devops-portfolio.git
   git branch -M main
   git push -u origin main
   ```
3. Go to [vercel.com](https://vercel.com) and click **"Add New Project"**.
4. Import your `devops-portfolio` repository.
5. Keep default settings (Framework: *Other*, Root Directory: `./`).
6. Click **Deploy**!
   Your site is now live with global edge CDN, HTTPS, and continuous deployments on every `git push`!

### Method 2: Via Vercel CLI
If you have Vercel CLI installed:
```bash
npx vercel
```
Follow the 3 quick prompts and your portfolio will be deployed instantly!

---

## 📂 Project Architecture

```
portfolio/
├── index.html        # Semantic HTML5 structure with SEO & OG tags
├── style.css         # Modern dark cyber theme, glassmorphism & responsive layout
├── app.js            # Particle canvas, terminal simulator, modals & counters
├── links.html        # Link-in-bio page (served at /links)
├── assets/           # Portrait, social preview, and certificate images
├── vercel.json       # Vercel deployment headers and cache control
├── README.md         # Deployment & documentation guide
└── v0-prompt.md      # Master prompt for v0.dev (optional)
```

---

## 📬 Contact & Credentials

- **Email**: [youssef.ashraf.elnaggar@gmail.com](mailto:youssef.ashraf.elnaggar@gmail.com)
- **Business WhatsApp**: +20 104 490 7144
- **Phone**: +20 102 673 5485
- **Location**: 6th October, Giza, Egypt
- **Education**: Nile University — B.Sc. in Computer Science (GPA: 3.95 / 4.00, Highest Honors)
