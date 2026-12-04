# LC · Landing ONE NIGHT ONLY · The Xmas Edit II

Prototipo HTML estático de la segunda landing de Navidad (concepto de partida: HARD XMAS). Copia de `lc-proto` (V1): mismo código, grid, motion y footer; cambian el texto, las imágenes y el color. Sin build.

- `index.html` — página completa (CSS + JS inline, Lenis por CDN, fuentes de Google Fonts)
- `img/` — assets exportados de Figma (frame "★ HARD XMAS · Xmas Edit II · Desktop")

## Diferencias con la V1
- Toda la landing en modo **Dark** de LC · Color semantic (`--bg`, `--fg`, `--fg2` y los `--light-*` con los valores Dark), footer incluido.
- Dividers del footer: `white/alpha-20` (blanco al 20 %).
- Las cards de packshot pendientes van en gris (`.ph.empty`, `--placeholder`).
- Capítulos: Imponente, Apasionada, Audaz, Magnética, Radiante.

## Deploy en Vercel
Proyecto `xmas-lc-proto-night`, Framework Preset **Other**, Root Directory `lc-proto-night`. Se despliega solo al hacer push a `main`.

## Local
`npx serve .`
