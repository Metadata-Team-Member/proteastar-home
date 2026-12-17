# Proteastar home

One page that links to every Proteastar project, so there is a single link to share: **https://home.proteastar.com/**

| Project | Address |
| --- | --- |
| Humans After Automation | https://humans.proteastar.com/ |
| A Rising Tide Raises All Boats | https://tide.proteastar.com/ |
| Gravity | https://gravity.proteastar.com/ |
| Octoventure | https://octoventure.proteastar.com/ |
| Above the Canopy | https://canopy.proteastar.com/ |

## How it is built

- Plain HTML and CSS. No JavaScript, no build step, no dependencies, relative paths only.
- Accessible: semantic headings, a skip link, visible keyboard focus, large tap targets, alt text on every picture. Each card says what it is in words (Read, Watch, Explore or Play), so nothing relies on colour alone.
- Follows the light or dark setting of the visitor's device.
- No analytics, cookies or trackers.
- Search engines may index it (`sitemap.xml`, a canonical link); known AI crawlers are asked not to (`robots.txt`).

## Add a project

1. Add a picture to `img/` (800 × 500 JPEG).
2. Copy one `<li class="card">` block in `index.html` and change the name, kind, description and link.

See [SECURITY.md](SECURITY.md) for how the site is protected.
