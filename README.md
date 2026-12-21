<img src="./assets/quarkword-mark.svg" alt="QuarkWord mark" width="96" align="right">

# QuarkWord.github.io

Source for [quarkword.org](https://quarkword.org/), the landing page for
[QuarkWord](https://github.com/QuarkWord/quarkword).

- Static HTML/CSS with a small vanilla-JS color-scheme toggle, no build step. Edit
  `index.html`, `assets/css/main.css`, and `assets/js/theme.js` directly.
- The color-scheme toggle is the one from [sitenetsoft.org](https://sitenetsoft.org/). The choice
  persists in localStorage under `pha-color-scheme` (values `system | light | dark`), shared with
  docs on the same origin so the selection stays consistent across `quarkword.org/*`.
- `assets/quarkword-mark.svg` is a copy of `quarkword-mark.svg` from the main repository; update it
  there first. The favicons, `favicon.ico` and `assets/og-banner.png` are rendered from it with
  `rsvg-convert` and ImageMagick.
- The status section reflects the main repository's README and specification; keep it in step
  when modules land. Nothing is released yet, and the page says so.
- Served by GitHub Pages from the `main` branch root, at `quarkword.org`; the `CNAME` file names
  the domain.

Preview locally with `python3 -m http.server` in this directory, then open <http://localhost:8000/>.

WordPress is a registered trademark of the WordPress Foundation. QuarkWord is not affiliated with,
endorsed by or sponsored by the WordPress Foundation or Automattic.
