# Lucas Rosendahls portfolio (lucasrosendahl.com)

Statisk portfoliosajt (HTML, CSS, vanilla JS) som publiceras via GitHub Pages från `main`
(repo: Luchkiin/lucas-rosendahl, domän i `CNAME`). Projektet är helt skilt från appen Duovo –
blanda inte in Duovo eller dess regler här.

## Arbetsregler

- **Rapporter och svar till Lucas skrivs på svenska**, i enkla termer. Sajtens egna texter (copy) är på **engelska**.
- **Inget committas, pushas eller publiceras utan Lucas uttryckliga godkännande.** En push till `main` går direkt live.
- **Visa före/efter innan commit:** bilder sida vid sida, kodändringar och ändrade texter, gärna som en lokal jämförelsesida.
- Ändra bara det som efterfrågats. Andra problem du hittar listar du som förslag.
- Rapportera prioriterat (hög/medel/låg) med fil och rad.

## Struktur

- `index.html`, `about.html`, `work.html`, `contact.html`, `404.html`, `privacy-policy.html`, `cookie-policy.html`
- `work/*.html` – en sida per case, alla byggda på samma mall (kopiera en befintlig case-sida för ett nytt case).
- `css/main.css` – den CSS som sajten laddar. **Den är kompilerad från `src/sass/`** – redigera Sass-filerna och kompilera, ändra inte `main.css` för hand.
  - Kompilera: `npx -y sass@1.109.0 --no-source-map src/sass/main.scss css/main.css`. Använd exakt den versionen – andra versioner ordnar om CSS:en.
- `js/main.js` – cookiebanner + Google Analytics, mobilmeny, sticky header, laddning av hover-bilder, årtal i footern. Laddas på alla sidor.
- `js/reveal.js` (animationer), `js/accordions.js`, `js/work.js` (filter/vy på work.html), `js/contact-form.js` (Formspree).
- `assets/images/projects/<case>/` – `hero-<case>.webp`, `hero-<case>-1440.webp`, `overview-device.webp`, `challenge-0X.webp`, `approach-0X.webp`, `thumbnail-<case>.webp` (+ `-320` och `-700`), `thumbnail-hover-<case>.webp` (+ `-700`).
- `assets/email-signatures/` och `assets/images/email/` hör till e-postsignaturen. Ta inte bort dem: signaturen hämtar bilderna från lucasrosendahl.com.
- `README.md` beskriver struktur och bygge på engelska.

## Konventioner

- Interna länkar är absoluta och **utan `.html`**: `/about`, `/work/jtt`. GitHub Pages löser upp dem.
- `canonical` och `og:url` använder samma adress utan `.html`. Nya sidor läggs även in i `sitemap.xml`.
- Strukturerad data (JSON-LD i `<head>`): startsidan har `Person` (`@id` `https://lucasrosendahl.com/#person`), About har `ProfilePage`, varje case har `CreativeWork` + `BreadcrumbList` som pekar på samma `@id`. Ett nytt case får en kopia med egna värden (namn, beskrivning, adress, delningsbild, år).
- Bilder sparas som WebP, komprimerade (inte förlustfritt):
  - Hero: 2880 px bred + en 1440 px-version, med `srcset`/`sizes`, `width`/`height` och `fetchpriority="high"`.
  - Hover-miniatyrer: under ~100 kB. I HTML används `data-src` (inte `src`) – `js/main.js` laddar dem bara på enheter med mus.
  - Miniatyrer (1384 px) har mindre versioner på 320 och 700 px och används med `srcset`/`sizes` (kort: samma `sizes` som befintliga kort, listvyn på Work: `sizes="75px"`). Hover-bilden har `data-srcset`.
  - Övriga bilder: `loading="lazy"` och en beskrivande `alt`. Dekorativa bilder får `alt=""`.
  - Alla `<img>` har `width`/`height` med bildens verkliga mått (CSS har `height: auto`).
  - Varje case har en delningsbild `assets/images/og/og-<case>.jpg` (1200×630, beskuren från hero-bilden) som används i `og:image` och `twitter:image`. `og:title` = sidans `<title>`.
- Google Analytics 4 (ID i `js/main.js`) laddas **först efter samtycke** i cookiebannern. Ändras cookies eller tredjepartstjänster ska `privacy-policy.html` och `cookie-policy.html` uppdateras (inklusive datumet "Last updated").
- Kontaktformuläret skickar till Formspree (`contact.html`).
- **Ljust/mörkt läge:** färger som ska följa temat använder `$c-*`-variablerna (t.ex. `$c-text`, `$c-bg`, `$c-border`), inte `$black`/`$white` direkt. Paletterna finns i `src/sass/abstracts/_colors.scss` (`$theme-light`, `$theme-dark`). Testa nya delar i båda lägena. Ikoner i inline-SVG använder `currentColor`.
- Temaknappen (`.theme-toggle`) och skriptet i `<head>` som läser det sparade valet finns i varje HTML-fil, precis som headern.
- "Cookie settings" i footern är en `<button data-cookie-settings>` som öppnar cookiebannern igen.
- Header, footer, mobilmeny och cookiebanner är kopierade i varje HTML-fil. En ändring där måste göras i **alla** sidor.

## Förhandsgranska lokalt

- `python3 -m http.server 5599` i repomappen och öppna `http://127.0.0.1:5599/index.html`.
- Den lokala servern löser inte upp adresser utan `.html` – lägg till `.html` för hand vid test.
- Klicka inte "Accept" i cookiebannern vid test – då skickas riktig statistik till Lucas GA-konto.
