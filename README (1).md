# Connie’s Portfolio

A six-language (简体中文 / English / 한국어 / 日本語 / Français / Deutsch) art-gallery-style portfolio built with Next.js and Supabase.

## Included
- Responsive public portfolio with category filters
- Six language interfaces and shareable routes: `/zh`, `/` (English), `/ko`, `/ja`, `/fr`, `/de`
- Sections for AI art, AI video, AI projects, research, design, about, CV, and contact
- Supabase-backed content and media upload CMS at `/admin`
- Draft/publish toggle and delete controls
- Public sitemap and robots rules (admin excluded from indexing)

## Run locally
1. Install Node.js 20.9+.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local` and fill in your Supabase project URL, publishable/anon key, public contact email, and site URL.
4. Run `npm run dev` and open http://localhost:3000.

The public site can render a design preview without Supabase, but uploading and managing real work requires Supabase setup.

## Supabase setup
1. Create a project at https://supabase.com.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Authentication > Users, create your owner account with your email and a strong unique password. Disable public sign-ups because this is a single-owner portfolio.
4. Copy that user's UUID and run the final `insert into public.admin_users ...` statement from the SQL file, replacing the placeholder UUID.
5. In Project Settings > API, copy the Project URL and publishable/anon key into `.env.local`. Never use a service-role/secret key in browser variables.
6. Restart the dev server. Visit `/admin` and sign in.

The SQL policies ensure that visitors can only read published work and only user IDs explicitly added to `admin_users` can create, update, publish, or delete portfolio content. The storage bucket is public by design so published media can be viewed without login; do not upload private or unreleased files.

## Deploy publicly with Vercel
1. Push this project to a GitHub repository (private is fine).
2. Import the repository at https://vercel.com/new.
3. Add these environment variables in Project Settings > Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_CONTACT_EMAIL`
   - `NEXT_PUBLIC_SITE_URL`
4. Deploy. Vercel will provide a public `*.vercel.app` URL. Set `NEXT_PUBLIC_SITE_URL` to that final URL and redeploy so sitemap/robots use the right host.
5. In Supabase Authentication URL Configuration, set the deployed site as the Site URL and add the required redirect URL(s).
6. Open the public URL in a private/incognito browser and test all language routes, published media, and contact email. Test `/admin` sign-in separately.

Vercel's Git integration can automatically deploy updates whenever you push changes to the connected repository.

## Six-language behavior
- Navigation, section headings, category labels, and interface copy are translated into Chinese, English, Korean, Japanese, French, and German.
- Shareable language URLs are `/zh`, `/` (English), `/ko`, `/ja`, `/fr`, and `/de`.
- Work titles and descriptions entered in the CMS are currently stored as one language and are not automatically translated. Add translated work copy manually in a later content update if you want each work card fully localized.

## Launch security checklist
- Keep Supabase RLS enabled; never expose a service-role/secret key in `NEXT_PUBLIC_*` variables.
- Disable public sign-ups and only insert your own Auth user UUID into `admin_users`.
- Use a unique strong admin password and enable MFA on your GitHub, Vercel, and Supabase accounts where available.
- The portfolio media bucket is public by design because published artwork must be viewable without login. The upload form accepts JPG, PNG, WebP, GIF, MP4, and WebM up to 50 MB.
- `/admin` is excluded from sitemap and robots crawl rules; this is not access control. Actual write access is enforced by Supabase RLS.
- Before launch, test as a signed-out visitor that drafts are not visible and that a non-admin user cannot upload, edit, or delete. Review Supabase Security Advisor and production security checklist.

## Before sharing publicly
- Set `NEXT_PUBLIC_CONTACT_EMAIL` to the email address you want public. Do not publish a private email address.
- Replace the generic biography, research interests, education, and CV copy with accurate information.
- Upload only work you own or have permission to display.
- The current admin supports upload, publish/unpublish, and delete. Full editing of existing metadata and per-language work descriptions can be added in a later iteration.
