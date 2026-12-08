# LC · Landing ONE NIGHT ONLY · The Xmas Edit II

Prototipo HTML estático de la segunda landing de Navidad (concepto de partida: HARD XMAS). Copia de `lc-proto` (V1): mismo código, grid, motion y footer; cambian el texto, las imágenes y el color. Sin build.

- `index.html` — página completa (CSS + JS inline, Lenis por CDN, fuentes de Google Fonts)
- `img/` — assets exportados de Figma (frame "★ One Night Only Landing FINAL")

## Diferencias con la V1
- Toda la landing en modo **Dark** de LC · Color semantic (`--bg`, `--fg`, `--fg2` y los `--light-*` con los valores Dark), footer incluido.
- Dividers del footer: `white/alpha-20` (blanco al 20 %).
- Las cards sin foto van en blanco, como en Figma (pendientes de packshot).
- Visuales full width, en orden de página: `feat-1` (lazo joya, tras Imponente), `feat-camisa` (tras Distinguida), `feat-leopardo` (tras Audaz), `feat-brocado` (tras Radiante).
- Desktop: grid de 12 columnas como en Figma (`.g12`). Cada card declara `--col`, `--span` y `--drop`; las parejas de Imponente, Distinguida y Audaz van en col 2 y col 7 (esta baja `--pair-drop`), la card grande en col 4 con 6.
- Flotación (solo desktop, apagada con movimiento reducido): cada card sube a su ritmo (`data-speed`); la amplitud es `--float` en `:root`. Con la fila centrada queda igual que Figma.
- Mobile de los visuales: recorte 2:3 centrado de lo que se ve en desktop (render 2x de Figma), sin deformar.
- Capítulos: Imponente, Magnética, Distinguida, Audaz, Radiante.

## Deploy en Vercel
Proyecto `xmas-lc-proto-night`, Framework Preset **Other**, Root Directory `lc-proto-night`. Se despliega solo al hacer push a `main`.

## Local
`npx serve .`
