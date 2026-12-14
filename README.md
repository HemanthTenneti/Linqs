# Linqs

A bulk link cleaner for documents. Upload a file and Linqs strips the tracking parameters (`utm_*`, `gclid`, `fbclid` and friends) from every URL inside it, then hands you back a clean copy. Handy if you paste a lot of research from ChatGPT or the web into your docs.

**Live:** [linqs.10eti.dev](https://linqs.10eti.dev)

## Features

- **Bulk uploads:** up to 5 files per batch, 10 MB each.
- **Supported formats:** `.docx`, `.doc`, `.pdf`, `.md` and `.txt`.
- **Format-aware cleaning:** hyperlinks inside Word files and PDF link annotations are rewritten in place, so the document keeps its formatting. Legacy `.doc` files get a warning, since their formatting can't always be preserved.
- **Link diff:** every cleaned URL is shown next to its original, with the parameters that were removed.
- **Broad blocklist:** covers UTM, Google Ads, Meta, HubSpot, Mailchimp, Marketo, Microsoft, LinkedIn, Adobe Analytics and more, plus prefix matching for custom `utm_` variants. URL fragments are left untouched, and non-HTTP links like `mailto:` are skipped.
- **Downloads:** grab files one by one or all at once as a ZIP.
- **Dashboard:** file history, stats and an expiry badge on each upload.
- **Sign-in:** Google, GitHub or an email magic link (Resend), via Auth.js.
- **Auto-cleanup:** files are kept for 7 days, then a daily cron job deletes them from storage.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, Framer Motion, GSAP, Phosphor Icons |
| Auth | Auth.js (NextAuth v5) with the MongoDB adapter |
| Database | MongoDB Atlas with Mongoose |
| Storage | Cloudflare R2 (S3-compatible) with presigned download URLs |
| Document processing | mammoth, word-extractor, pdf-lib, pdf-parse-new, JSZip |
| Email | Resend |
| Hosting | Vercel, with Vercel Cron for cleanup |

## How it works

1. You upload a batch of files. Originals go to an R2 bucket.
2. A processor is picked per file type (a small Strategy pattern in `lib/processors/`).
3. Each URL runs through the sanitizer in `lib/sanitizer/`, which removes known tracking parameters and records what it removed.
4. The cleaned file goes to a second R2 bucket, and the results page shows the link diff.
5. Every night, `/api/cron/cleanup` purges files older than 7 days.

## Getting started

### Prerequisites

- Node.js 18 or later
- A MongoDB Atlas cluster
- A Cloudflare R2 account with two buckets (originals and cleaned)
- OAuth apps for Google and GitHub, and a Resend API key

### Setup

```bash
git clone https://github.com/HemanthTenneti/Linqs.git
cd Linqs
npm install
cp .env.example .env.local   # then fill in the values
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string |
| `AUTH_SECRET`, `AUTH_URL` | Auth.js secret and base URL |
| `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | Google OAuth |
| `AUTH_GITHUB_ID`, `AUTH_GITHUB_SECRET` | GitHub OAuth |
| `AUTH_RESEND_KEY` | Resend key for email sign-in |
| `CF_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | Cloudflare R2 credentials |
| `R2_ORIGINALS_BUCKET`, `R2_CLEANED_BUCKET` | Bucket names |
| `CRON_SECRET` | Bearer token that protects the cleanup endpoint |

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | Lint with ESLint |
| `npm run reset_database` | Wipe the app's MongoDB collections (asks for confirmation, or pass `--yes`) |

## Project structure

```
app/
  (app)/          dashboard and clean pages (signed in)
  (auth)/         sign-in and error pages
  api/            upload/clean, files, ZIP download, auth, cron cleanup
components/       landing, dashboard, upload, processing, results, ui
lib/
  processors/     docx, doc, pdf and text processors
  sanitizer/      tracking-parameter blocklist and URL cleaner
  models/         Mongoose models for files and batches
  r2.ts           Cloudflare R2 client and helpers
scripts/          reset-database.mjs
```
