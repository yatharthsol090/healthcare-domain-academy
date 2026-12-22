# Healthcare domain academy

A free, self-paced reading course on the US healthcare payment system: payers, claims, codes, coverage, pricing, prior authorization, payment integrity and the provider revenue cycle. Four courses, 23 lessons, diagrams, a graded check after every lesson and an exam for each course.

Live site: [https://healthcare-domain-academy.vercel.app](https://healthcare-domain-academy.vercel.app)

It is a static site: no build step, no server code. Progress is saved in each visitor's browser. Visitors can also sign in with a one-time email link to sync progress across devices.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole site: lessons, questions, diagrams and app code |
| `config.js` | Supabase project URL and public key (empty = browser-only progress) |
| `vendor/supabase-2.119.2.js` | Supabase's browser client, pinned (MIT licence in `vendor/SUPABASE-LICENSE`) |
| `supabase/schema.sql` | Creates the `progress` table with row-level security |
| `vercel.json` | Security headers and caching for Vercel |
| `LICENSE` | MIT licence |

## Sign-in and progress

Sign-in is optional. Without it, lesson answers, completions and exam scores stay in that browser.

With Supabase configured, the header shows **Sign in to sync progress**. The visitor enters an email address, gets a one-time sign-in link, and opens it in the same browser. Local progress is merged into the account. The site stores the email address and lesson progress only.

`config.js` already has this project's URL and publishable key. Both are safe to publish: the row-level security policies in `supabase/schema.sql` let each signed-in visitor read and write only their own row. Use the project URL (`https://<project-ref>.supabase.co`), not the `/rest/v1/` API path.

If those values are empty, the site still works and keeps progress in the browser.

## Local development

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

For email sign-in while testing locally, add `http://localhost:8000` to **Redirect URLs** in the Supabase project (**Authentication > URL Configuration**). The production **Site URL** is `https://healthcare-domain-academy.vercel.app`.

## Deploy

The GitHub repository is [yatharthsol090/healthcare-domain-academy](https://github.com/yatharthsol090/healthcare-domain-academy). Vercel is connected to `main` and redeploys on push.

1. In Vercel, the framework preset is **Other**. Leave the build command empty and the output directory as the repository root.
2. Commit and push to `main`.

## Supabase setup

This is already done for the live site. If you recreate the project:

1. Create a project at [supabase.com](https://supabase.com).
2. Open **SQL Editor**, paste `supabase/schema.sql` and run it.
3. Under **Authentication > URL Configuration**, set **Site URL** to the Vercel address and add that address to **Redirect URLs**. Add `http://localhost:8000` for local testing.
4. Email sign-in is on by default. Supabase's built-in email sender is rate-limited and meant for testing; for real visitors, add your own SMTP provider under **Authentication > Emails**.
5. Under **Project settings > API**, copy the project URL and the publishable (anon) key into `config.js`.
6. Commit and push.

## Editing content

Each lesson is an `<article id="...">` in `index.html`. Questions live in the `Q` object in the script at the bottom (each question: text, options, index of the correct option, explanation). Answer options are shuffled on screen, so the correct one can be at any index. Diagrams are defined in the `DG` object as boxes and labelled arrows.

Figures and rules are current as of December 2026; each lesson links to its sources.

## Licence

MIT. See `LICENSE`.
