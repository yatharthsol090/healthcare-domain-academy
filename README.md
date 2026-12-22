# Healthcare domain academy

A free, self-paced reading course on the US healthcare payment system: payers, claims, codes, coverage, pricing, prior authorization, payment integrity and the provider revenue cycle. Four courses, 23 lessons, diagrams, a graded check after every lesson and an exam for each course.

It is a static site: no build step, no server code. Progress is saved in each visitor's browser, and syncs across devices for visitors who sign in (optional, via Supabase).

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole site: lessons, questions, diagrams and app code |
| `config.js` | Your Supabase URL and public key (empty = browser-only progress) |
| `vendor/supabase-2.119.2.js` | Supabase's browser client, pinned (MIT licence in `vendor/SUPABASE-LICENSE`) |
| `supabase/schema.sql` | Creates the `progress` table with row-level security |
| `vercel.json` | Security headers and caching for Vercel |

## 1. Put it on GitHub

Create a new repository on your GitHub account, then either upload these files on github.com ("Add file" > "Upload files"), or from this folder:

```bash
git init
git add .
git commit -m "Healthcare domain academy"
git branch -M main
git remote add origin https://github.com/<you>/healthcare-domain-academy.git
git push -u origin main
```

## 2. Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import the repository.
2. Framework preset: **Other**. Leave the build command empty and the output directory as the repository root.
3. Deploy. The site works now, with progress saved in each browser.

## 3. Turn on sign-in (optional, for cross-device progress)

1. Create a project at supabase.com.
2. Open **SQL Editor**, paste `supabase/schema.sql` and run it.
3. Under **Authentication > URL Configuration**, set **Site URL** to your Vercel address (for example `https://healthcare-domain-academy.vercel.app`) and add the same address to **Redirect URLs**. Add `http://localhost:8000` too if you test locally.
4. Email sign-in is on by default. Supabase's built-in email sender is rate-limited and meant for testing; for real visitors, add your own SMTP provider under **Authentication > Emails**.
5. Under **Project settings > API**, copy the project URL (`https://<project-ref>.supabase.co`, without `/rest/v1/`) and the publishable (anon) key into `config.js`. Both are safe to publish; the row-level security policies make sure each visitor can read and write only their own progress.
6. Commit and push. Vercel redeploys automatically.

Visitors then see "Sign in to sync progress", get a one-time sign-in link by email, and their browser progress is merged into their account.

## Testing locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Editing content

Each lesson is an `<article id="...">` in `index.html`. Questions live in the `Q` object in the script at the bottom (each question: text, options, index of the correct option, explanation). Answer options are shuffled on screen, so the correct one can be at any index. Diagrams are defined in the `DG` object as boxes and labelled arrows.

Figures and rules are current as of December 2026; each lesson links to its sources.
