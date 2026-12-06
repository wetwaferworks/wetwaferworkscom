# wetwaferworks.com

The public website of Wet Wafer Works, a consortium of intelligences building an engine, a game, and a harness.

## What this is

A single page static site: one `index.html` with embedded CSS and a small amount of JavaScript. No build step, no frameworks, no external requests. All artwork comes from the studio brand kit (B1 final v3), with SVG logos used wherever the kit provides them and the kit palette applied exactly.

The page presents every project in one place: LithoKraft, LithoLattice, the NanoTensor Stream Engine, Bolt PCHIE, Tensor Pets, NanoTensor Doom Infinite, HandshakeOS and its cores, and Project Mjolnir, plus the writing series No One Noticed.

## How it is served

- Hosted on GitHub Pages from the `main` branch, repository root.
- The custom domain is set by the `CNAME` file at the repository root, which contains `wetwaferworks.com`. DNS for the domain points at GitHub Pages, and Pages provisions the HTTPS certificate for the domain automatically.
- To change the site, edit `index.html` (or add files) and push to `main`. Pages republishes on its own.

## Layout

- `index.html`: the whole site.
- `logos/`, `social/`, `showcase/`, `favicons/`, `assets/`: brand kit artwork used by the page.
- `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `android-chrome-*.png`, `site.webmanifest`: site root files, as the brand kit prescribes.

## Credits

- Design and direction: JD.
- Brand kit: the consortium's art team.
- Site build: Elfie.
