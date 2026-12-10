# lucasrosendahl.com

Portfolio site for Lucas Rosendahl. Static HTML, CSS and vanilla JavaScript, published with GitHub Pages from the `main` branch.

## Structure

| Path | What it is |
| --- | --- |
| `*.html`, `work/*.html` | Pages. Each case study in `work/` uses the same template. |
| `src/sass/` | Sass source for all styles. |
| `css/main.css` | Compiled CSS loaded by every page. Do not edit by hand. |
| `js/` | Scripts (cookie consent and analytics, menu, animations, work filters, contact form). |
| `assets/` | Images, video, fonts, favicons. `assets/email-signatures/` and `assets/images/email/` are used by the email signature. |

## Build CSS

```bash
npx -y sass@1.109.0 --no-source-map src/sass/main.scss css/main.css
```

## Preview locally

```bash
python3 -m http.server 5599
```

Then open http://127.0.0.1:5599/index.html. Links without `.html` (like `/about`) only resolve on GitHub Pages, so add `.html` when testing locally.
