# getsidequests.app

The one-screen marketing page for **Sidequests · Train to say yes.**, an iPhone training app. Plain HTML, CSS and a little JavaScript; no build step, no framework, no third-party requests (fonts are self-hosted).

## Settings

Everything that changes at launch lives in the `window.SITE` block at the top of `index.html`:

| Setting | Off (today) | On |
| --- | --- | --- |
| `live` | `false` — the button reads "Coming soon to the App Store" and is not a link | `true` — "Download on the App Store", linking to `appStoreUrl` |
| `rating` | `null` — no rating line | the real App Store average, e.g. `4.9` |
| `press` | `[]` — no "Featured on" row | e.g. `[{ name: 'Product Hunt', note: '#1 Product of the Day' }, { name: 'Men’s Health' }]` |

Only switch something on once it is true: an App Store rating or a press feature shown before it exists is a false claim to visitors.

Press entries may carry `logo: 'assets/press/<file>.svg'` to show an official logo file instead of lettering. Use each outlet's own press-kit artwork, in a light or reversed version that reads on the dark background. Four or more entries turn the row into a slow stepping carousel; up to three sit still, centred.

At launch, also consider replacing the text button with Apple's official "Download on the App Store" badge from Apple's marketing resources, and adding `<meta name="apple-itunes-app" content="app-id=6834670173">` to the head for Safari's app banner.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk will not load the fonts.

## Publishing on GitHub Pages

1. Repository **Settings → Pages**: source "Deploy from a branch", branch `main`, folder `/ (root)`.
2. Custom domain: `getsidequests.app` (the `CNAME` file in this repository already says so).
3. At the domain registrar, point the apex domain at GitHub Pages:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - optionally `CNAME` for `www` → `kingroryg.github.io`
4. Once the certificate is issued, tick **Enforce HTTPS**. `.app` domains only work over HTTPS.

GitHub Pages from a private repository needs a paid GitHub plan; the published site is public either way.

## Behaviour

- Landscape windows get a 16:9 stage scaled to fit; portrait screens get a single column that fills the screen. Nothing scrolls.
- The coral line is the training: dots are workouts, rings are wins, and the phone cuts to each win as the line reaches it. The next ring stays faint.
- With Reduce Motion on, the page shows one still frame.

## Assets

- `assets/screens/` — WebP exports of the app repository’s `docs/design/app-store/screens/` using synthetic accounts. The animated route follows a plan, a shorter session and an earned outing. Avoid promising a specific activity on a fixed week.
- `assets/emblem.png`, `favicon.png`, `apple-touch-icon.png` — the Sidequests emblem and app icon.
- `assets/fonts/` — Barlow Condensed, Inter, JetBrains Mono and Libre Baskerville (Latin subsets), each under the SIL Open Font License; the licence texts sit beside the font files.

The privacy policy is served from `privacy/index.html` at `https://getsidequests.app/privacy/`.
