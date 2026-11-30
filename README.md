# 265Jobs Bridge

**Smarter Job Searching. Better Careers.**  
A custom-built Malawi-first recruitment platform starter, designed to be edited by us and deployed to Netlify.

## Included in this project

- Responsive landing page and job search UI
- Supabase email/password authentication
- Job seeker and employer account roles
- Published vacancy listing from Supabase
- Employer vacancy submission (pending administrator review)
- Job application submission
- AI CV and application-letter drafting through a secure Netlify Function
- Supabase SQL schema with Row Level Security policies
- Netlify deployment configuration

## Important status

This is a working first-release foundation, not a finished commercial recruitment system. Demo vacancy cards are clearly marked as sample data in the interface. Real user accounts, job posting, applications and AI drafting require the setup below. Admin moderation dashboard, employer application-management dashboard, file uploads, email notifications, payments and production-grade abuse protection are planned next.

## 1. Create a Supabase project

1. Visit https://supabase.com and create a project.
2. Open SQL Editor in your Supabase project.
3. Open `supabase/schema.sql` from this project, copy all its contents and run it.
4. Go to Project Settings → API (or Connect) and copy:
   - Project URL
   - anon / publishable key
5. Edit `config.js` and paste those two public values.

The anon/publishable key is intended for browser use. Never place a Supabase `service_role` key in `config.js`.

For initial testing, configure Supabase Authentication email settings as desired. If email confirmation is enabled, users must confirm their email before signing in.

## 2. Configure AI drafting

1. Create an OpenAI API key from your OpenAI developer account.
2. In Netlify, open your site → Site configuration → Environment variables.
3. Add `OPENAI_API_KEY` with your secret key.
4. Optionally add `OPENAI_MODEL` with `gpt-4o-mini`.
5. Redeploy the site so the function receives the environment variable.

Never put the OpenAI API key in `index.html`, `app.js`, or `config.js`.

AI output is a draft and must be checked by the applicant. The service can incur API charges.

## 3. Upload to Netlify

1. Extract the project ZIP on your phone or computer.
2. Make sure `index.html`, `styles.css`, `app.js`, `config.js`, `netlify.toml`, `package.json`, and the `netlify` and `supabase` folders are at the project root.
3. Sign in at https://app.netlify.com.
4. Choose Add new project → Deploy manually (the wording may vary).
5. Upload the extracted project folder or drag the project files into the deploy area.
6. For the Netlify Functions build and dependencies, connect the folder to a GitHub repository and let Netlify build it. Manual drag-and-drop can publish the static page, but functions/dependency installation may require a Git-connected build.
7. After deployment, set the environment variables and redeploy.

Recommended Git-connected build settings:
- Build command: `npm install`
- Publish directory: `.`
- Functions directory: `netlify/functions`

## 4. Local development

Requires Node.js 18+.

```bash
npm install
npx netlify-cli dev
```

Open the local URL shown by Netlify CLI.

## Current database rules

- Anyone can read published jobs.
- A signed-in employer can submit a vacancy, which starts as `pending`.
- A job seeker can apply to published vacancies.
- Applicants can read their own applications.
- Employers can read applications for their own vacancies.
- An administrator approval interface is not included yet; do not publish employer-submitted jobs until the admin workflow is added.

## Next development milestones

1. Admin dashboard: verify employers, approve/reject vacancies, suspend suspicious accounts.
2. Employer dashboard: manage vacancies and review applicants.
3. Job seeker dashboard: profile editor, saved jobs and application tracker.
4. CV file export (PDF/DOCX), attachments and document storage.
5. Email notifications and applicant-approved email sending.
6. Subscription and payment integration using an appropriate Malawi-supported payment provider.
7. Security review, privacy policy, terms, backups and production testing.

## Branding

Product: **265Jobs Bridge**  
Tagline: **Smarter Job Searching. Better Careers.**  
Initial market: Malawi, with future African expansion.
