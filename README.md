# GTNationDEV — Home of IT Solutions

Responsive GTNationDEV website using the dark-first Stitch design direction (obsidian/navy surfaces, restrained indigo/violet accents, Space Grotesk, Commissioner and Space Mono).

## Run locally
This is a static site. Open `index.html` locally or run a static server, for example:
```bash
python -m http.server 4173
```
Then visit http://localhost:4173. For local route testing, use Vercel CLI or another server configured to rewrite paths to `index.html`.

## Deploy to Vercel
- Import `danmungufeni-dev/GTNationDEV` into Vercel.
- Framework preset: **Other** (static site).
- Build command: leave blank.
- Output directory: `.`
- Install command: leave blank.
- `vercel.json` rewrites app routes to `index.html`.

## Enquiry form
The contact and quote forms use the existing Formspree endpoint `https://formspree.io/f/xgayyywg`. Verify the endpoint is active in the Formspree account before launch. The browser displays success only after a successful provider response.

## Notes before launch
- The supplied Stitch export contains 20 screens; this implementation consolidates them into a responsive routed website, with dedicated routes for the core pages and shared reusable layouts.
- Portfolio entries are clearly marked as concepts, not verified client work.
- System Status is explicitly informational because no live monitoring API is connected.
- The privacy and terms pages are starter notices and should be reviewed for your actual data handling and business terms.
- Social profile destinations are based on the supplied handles. Confirm the live profiles before public launch.
- The AJMStore destination is not hard-coded because a confirmed production URL was not present in the supplied project details.
- No backend, analytics, uptime monitor or secret environment variables are required for this static implementation.
