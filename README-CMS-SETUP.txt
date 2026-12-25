AFNAN IT SOLUTIONS — Decap CMS upgrade package

WHAT THIS PACKAGE DOES
- Keeps the existing Home page and WhatsApp booking form.
- Adds /admin CMS interface.
- Makes Services editable from CMS.
- Adds Gallery / Work Photos and Customer Reviews sections.
- Product section is intentionally NOT included.
- Contact / WhatsApp number remains 01322315177.

IMPORTANT: THIS IS A PREPARED CMS PACKAGE, NOT YET CONNECTED
The CMS requires a GitHub repository and a Decap Turbo site ID. It will not log in until those are configured.

Recommended connection:
1. Create/sign in to GitHub and create a new repository.
2. Upload all files/folders from this package to the repository root.
3. Connect that repository to the existing Netlify site (Site configuration > Build & deploy > Continuous deployment > Link repository). Keep the same Netlify site so the public URL stays the same.
4. Create a free Decap Turbo organization, connect the GitHub account, then create a site using:
   - Repository: your GitHub repo
   - Branch: main
   - Config path: admin/config.yml
   - Admin URL: https://magnificent-shortbread-98074e.netlify.app/admin/
5. Copy the Site ID from Decap Turbo and replace YOUR_TURBO_SITE_ID in admin/config.yml.
6. Add the same updated config.yml to GitHub. Netlify will redeploy.
7. Open https://magnificent-shortbread-98074e.netlify.app/admin/

Decap Turbo Free plan currently lists 1 site, 1 seat, 100 CMS saves/month, 5GB content/media/month. It is optional hosted authentication; Decap CMS itself is open source.
Admin UI lets you edit content. New photos are stored in /uploads in the GitHub repository.

BOOKING SYSTEM
booking.html remains unchanged. Service booking form still sends a prefilled WhatsApp message to 8801322315177; customer confirms by pressing Send.

Do not publish fake customer reviews. Add only real customer feedback with permission.
