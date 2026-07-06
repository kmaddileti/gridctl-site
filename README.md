# gridctl.tech

Marketing site for GridCtl — a demand-response control plane that gives operators and automation
agents one console and one CLI over OpenADR and OCPP. This repo is the site only: plain static
HTML/CSS, no build step, deployed via GitHub Pages at the `gridctl.tech` apex domain.

Live demo: [demo.gridctl.tech](https://demo.gridctl.tech) (private beta — see the banner on the
site for access).

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

No build tooling, no dependencies — just a static file server.

## Structure

- `index.html` — the page.
- `assets/style.css` — styles, including light/dark theme tokens.
- `assets/fonts/` — self-hosted `.woff2` files (Inter, Instrument Serif, JetBrains Mono), all under
  the SIL Open Font License. Fonts are vendored locally; the page makes no runtime request to
  Google Fonts or any other third party.
- `CNAME` — GitHub Pages custom-domain marker (`gridctl.tech`).
- `.nojekyll` — disables Jekyll processing, since this is plain static HTML.

## Deployment

Hosted on GitHub Pages: Settings → Pages → source = deploy from branch (`main`, `/root`), custom
domain = `gridctl.tech`, HTTPS enforced. DNS for the apex `@` record points at GitHub Pages' four
fixed IPs:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
