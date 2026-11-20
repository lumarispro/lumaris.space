<p align="center">
  <a href="https://lumaris.space"><img src="media/banner.svg" width="100%" alt="lumaris.space"></a>
</p>

Source of [lumaris.space](https://lumaris.space). One HTML file and a logo: no framework, no build step, no tracking.

## Layout

```
index.html   the whole site: markup, styles and a few lines of script
logo.png     brand mark, used in the header and as the favicon
media/       images for this README
```

The page is split into the four layers we operate (cloud, platform, observability, network nodes) plus a short "how we work" section. Fonts come from Google Fonts; everything else is inline.

## Run locally

Any static file server works:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Notes

- Colours are CSS variables at the top of `index.html` (`--accent`, `--violet`, `--bg`), taken from the logo gradient.
- Animations respect the viewport: the rack load and pipeline loop only update numbers, and section reveal falls back to visible content when JavaScript is off.
- The page is responsive down to 360 px and has no horizontal scroll.

---

<sub>© 2026 Lumaris. The code is MIT-licensed; the name and logo are not.</sub>
