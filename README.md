# talaan-dev.github.io

The root of https://talaan-dev.github.io/: a one-page introduction to
[Talaan](https://github.com/talaan-dev/talaan), `robots.txt`, and the sitemap index that points
search engines at the [docs](https://talaan-dev.github.io/docs/) (built from
[talaan-dev/docs](https://github.com/talaan-dev/docs)).

Plain static files: no build, no scripts, no trackers. The page's Content Security Policy allows
only its own stylesheet and images.

Also kept here: the Google Search Console verification file (`google*.html`). Don't delete it, or
the site's Search Console property stops being verified.

Security notes for whoever changes this page (Patrick's review): a web font must be self-hosted,
with `font-src 'self'` added to the CSP, never loaded from Google Fonts. If the site ever moves off
GitHub Pages (behind Cloudflare, say), send the CSP as a real header, together with
`frame-ancestors 'none'` and HSTS.
