# sarahddaily.com

Source for [sarahddaily.com](https://sarahddaily.com), Sarah Daily's personal website. The site is live on GitHub Pages with a custom domain and HTTPS enforced; `www.sarahddaily.com` redirects to the apex domain.

HubSpot is the CRM behind the site. Its tracking code, contact form and meetings scheduler are embedded on these pages, so visits, form fills and bookings land in HubSpot.

## Publishing changes

The site is built with Jekyll, which GitHub Pages runs automatically on every push to `main`. Merge a change to `main` and it's live within a minute or two. There's nothing to install to publish.

| To change | Edit |
| --- | --- |
| Menu | `_data/nav.yml` |
| "What I'm working on" cards (home and About) | `_data/roles.yml` |
| Testimonials | `_data/testimonials.yml` |
| Case study list | `_data/case_studies.yml` |
| Client logos | `_data/clients.yml` |
| Industries section on Services | `_data/industries.yml` |
| Colors and fonts | the `:root` block at the top of `assets/css/site.css` |
| HubSpot portal, form and meeting link, GTM | `_config.yml` |
| Privacy and cookie policies | `privacy-policy.md`, `cookies.md` |

### HubSpot embeds

- **Tracking code** loads on every page from `_includes/hubspot-tracking.html` (portal `22163015`, region `na1`).
- **Contact form**: `{% include hubspot-form.html %}` embeds form `f61ea663-…`. Pass `form_id="…"` to embed a different form.
- **Meetings scheduler**: `{% include hubspot-meetings.html %}` embeds `meetings.hubspot.com/sdaily`.

### URLs

Pages that existed on the earlier HubSpot-hosted site keep their paths: `/about`, `/services`, `/contact`, the four service pages and the three case studies. The old blog URLs under `/blog/` redirect to the home page.

### Local preview (optional)

```sh
bundle install
LANG=C.UTF-8 LC_ALL=C.UTF-8 bundle exec jekyll serve
```

Then open http://localhost:4000. The locale variables avoid an encoding error in the theme's SCSS on some systems.

## Hosting and domain

- **Pages source**: repo **Settings > Pages**, deploy from branch `main`, folder `/ (root)`.
- **Custom domain**: `sarahddaily.com`, set in **Settings > Pages** and recorded in the `CNAME` file. Don't delete `CNAME`, or Pages drops the custom domain.
- **DNS** is managed at SiteGround: four `A` records for `@` pointing to GitHub Pages (`185.199.108.153` to `185.199.111.153`) and a `CNAME` for `www` pointing to `sarahddaily.github.io`. The domain is verified in Sarah's GitHub account with a `_github-pages-challenge-sarahddaily` TXT record.
- **HTTPS**: certificate issued by GitHub Pages, with **Enforce HTTPS** on. If the certificate ever gets stuck, removing and re-adding the custom domain in **Settings > Pages** triggers a fresh request.

See GitHub's guide to [managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
