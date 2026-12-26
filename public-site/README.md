# APS Public Website

This folder contains the public, informational APS website. It is intentionally separate from the authenticated clinical application.

## Deploy as a separate static site

Recommended first hosting target: Cloudflare Pages, using the GitHub repository.

- Production branch: `migration/glide-source-import` (change only when the release branch is agreed).
- Build command: leave blank.
- Build output directory: `public-site`.
- Root directory: repository root.
- Framework preset: None.

This static site contains no patient records, clinical API calls, login implementation or private environment variables.

## Before public deployment

1. Confirm and register the domain name.
2. Create a separate Pages project for this folder.
3. Set the chosen public domain on the Pages project.
4. Deploy and test HTTPS, mobile layout and all links.
5. Configure the clinical application separately on an app subdomain or other isolated origin.
6. Add the confirmed clinical application sign-in URL to the public page only after that application has a verified secure deployment.
7. Add a sitemap and canonical URL after the final domain is known, then verify the domain in Google Search Console.

Do not publish a link to a local development server. Do not put Supabase or database credentials in this folder.

## Status

The page is a public-facing project introduction only. APS remains a prototype under development. Independent clinical validation, professional review and further security assessment remain outstanding. The site must not claim regulatory approval, clinical validation or production readiness.
