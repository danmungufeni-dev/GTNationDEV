# GTNationDEV — Home of IT Solutions

GTNationDEV is a technology and digital creative brand offering software and web development, mobile apps, graphic design, branding, multimedia, IT support, hardware repair, and selected digital products.

This repository is the existing responsive static website. The site keeps its current dark-first visual system and uses client-side routing in `index.html`; Vercel rewrites clean URLs to that entry point.

## Routes

| Route | Purpose |
|---|---|
| `/` | Home |
| `/about` | About GTNationDEV |
| `/services` | Services catalogue |
| `/service/software` | Software and web development |
| `/service/design` | Graphic design and branding |
| `/service/media` | Videography and photography |
| `/service/it` | IT solutions and hardware repair |
| `/service/digital` | Digital products |
| `/services/detail?category=software` | Compatibility route for Stitch service-detail links; supports `design`, `media`, `it`, and `digital` too |
| `/portfolio` | Portfolio concepts |
| `/portfolio/case-study?project=digital-storefront` | Case-study detail |
| `/testimonials` | Client feedback page (does not invent testimonials) |
| `/process` | How we work |
| `/insights` | Insights and tutorials |
| `/contact` | Contact and enquiry form |
| `/quote` | Request a quote |
| `/faq` | Frequently asked questions |
| `/support` | Support centre |
| `/status` | Informational system-status page |
| `/search?q=...` | Site search |
| `/privacy` | Privacy notice |
| `/terms` | Terms of service |

Unknown routes show a branded 404 view. Clean routes are rewritten to `index.html` by `vercel.json`.

## Run locally

This is a static site. From the repository root, run:

```bash
python -m http.server 4173
```

Then open http://localhost:4173. For testing clean routes locally, use Vercel CLI or another local server configured to rewrite paths to `index.html`.

## Deploy to Vercel

- Import `danmungufeni-dev/GTNationDEV` into Vercel.
- Framework preset: **Other** (static site).
- Build command: leave blank.
- Output directory: `.`.
- Install command: leave blank.
- Keep `vercel.json` so clean routes resolve to the app entry point.

If the repository is already connected to Vercel, pushes to the configured production branch may trigger a deployment. Verify the deployment in Vercel before treating the live site as updated.

## Enquiry form

The contact and quote forms use the configured Formspree endpoint `https://formspree.io/f/xgayyywg`. Verify that the endpoint is active and test it before launch. The page reports success only after a successful provider response.

## Before launch

- Portfolio entries are clearly labelled as concepts, not verified client work.
- Testimonials are not fabricated; publish genuine feedback only with permission.
- The System Status page is informational because no live monitoring API is connected.
- Privacy and terms pages are starter notices and should be reviewed against actual data handling and business terms.
- Confirm social profile destinations and any production destination for the Explore AJMStore action before public launch.
- No backend, analytics, uptime monitor, or secret environment variables are required for this static implementation.
