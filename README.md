# sarahddaily.com

Personal website for Sarah Daily, served by GitHub Pages. It replaces the old HubSpot CMS site. HubSpot stays as the CRM: the tracking code, contact form and meetings scheduler are embedded on these pages, so visits, form fills and bookings still land in HubSpot.

## How it's built

Jekyll, which GitHub Pages builds automatically on every push to `main`. There's nothing to install to publish.

| To change | Edit |
| --- | --- |
| Menu | `_data/nav.yml` |
| "What I'm working on" cards (home and About) | `_data/roles.yml` |
| Testimonials | `_data/testimonials.yml` |
| Case study list | `_data/case_studies.yml` |
| Colors and fonts | the `:root` block at the top of `assets/css/site.css` |
| HubSpot portal, form and meeting link, GTM | `_config.yml` |

Old HubSpot URLs keep working: `/about`, `/services`, `/contact`, the four service pages, the three case studies all have the same paths. The old blog URLs redirect to the home page.

### HubSpot embeds

- **Tracking code** loads on every page from `_includes/hubspot-tracking.html` (portal `22163015`, region `na1`).
- **Contact form**: `{% include hubspot-form.html %}` embeds form `f61ea663-…`. Pass `form_id="…"` to embed a different form.
- **Meetings scheduler**: `{% include hubspot-meetings.html %}` embeds `meetings.hubspot.com/sdaily`.

In HubSpot, add `sarahddaily.com` under **Settings > Tracking & Analytics > Tracking Code > Advanced tracking** (or the domains list) if it isn't there already, so external-site traffic is attributed correctly.

### Local preview (optional)

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Launch checklist

These are steps only Sarah can do, in this order:

1. **Turn on Pages.** Repo **Settings > Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`. Pages on a private repo needs a paid GitHub plan; on a free plan, make the repo public first (**Settings > General > Danger Zone > Change visibility**).
2. **Check the preview** at `https://sarahddaily.github.io/` once the first build finishes.
3. **Verify the domain with GitHub** (recommended, prevents takeovers): profile **Settings > Pages > Add a domain**, then add the TXT record GitHub shows at your DNS provider.
4. **Paste the legal pages.** `privacy-policy.md` and `cookies.md` are placeholders. Copy the current text from the live site before cutover.
5. **Switch DNS** at the registrar or DNS host for `sarahddaily.com`:
   - Remove the HubSpot records for the apex and `www` (usually a CNAME to `…hs-sites.com` or HubSpot A records).
   - Add four `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` for `www` pointing to `sarahddaily.github.io`
6. **Connect the domain in the repo.** **Settings > Pages > Custom domain**: `sarahddaily.com` (GitHub commits a `CNAME` file for you). This is left out until DNS is ready so the github.io preview keeps working. Once the certificate is issued, tick **Enforce HTTPS**.
7. **Disconnect the domain in HubSpot.** **Settings > Content > Domains & URLs**: remove or unpublish `sarahddaily.com` so HubSpot stops serving it. Keep the HubSpot account; forms, meetings and tracking keep working.
8. **Test after DNS propagates** (minutes to a few hours): submit the contact form and book a test meeting, and confirm both show up in HubSpot.

Sources: [GitHub Pages custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
