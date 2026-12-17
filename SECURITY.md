# Security

Proteastar home is a static page (plain HTML and CSS, no JavaScript, no server code, no accounts, no cookies, no analytics, no third-party requests). It is served by GitHub Pages at **https://home.proteastar.com/**, with Cloudflare in front as the DNS host and proxy.

No public web page can be made completely impossible to scrape or copy. The measures below raise the cost for bots and attackers.

- Cloudflare sends a strict Content-Security-Policy (`default-src 'self'`, no inline scripts or styles) plus HSTS, `nosniff`, `X-Frame-Options: DENY`, a Referrer-Policy and a Permissions-Policy.
- SSL is Full (strict). Bot Fight Mode is on and known AI crawlers are blocked at Cloudflare.
- `robots.txt` welcomes search engines and asks known AI crawlers not to collect the site. It is voluntary.
- `<meta name="robots" content="noai, noimageai">` asks AI services not to train on the page.

Please report a security problem through [GitHub issues](https://github.com/Metadata-Team-Member/proteastar-home/issues). Do not include personal information in an issue.
