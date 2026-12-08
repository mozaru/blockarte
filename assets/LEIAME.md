# Identidade visual — BlockMarte

Kit padrao 11Tech gerado por `Produtos/tools/assets-kit/build-assets.mjs` a partir de `symbol.svg` (vetorial, fonte unica da verdade).

| Arquivo | Uso |
| --- | --- |
| `symbol.svg`, `symbol-1024.png` | simbolo isolado |
| `logo.svg`, `logo.png` | simbolo + nome (texto convertido em curvas) |
| `favicon.svg`, `favicon.ico`, `favicon-16/32/48.png` | aba do navegador |
| `icon-app.svg`, `icon-64..1024.png` | icone de aplicativo |
| `icon-app-maskable.svg`, `icon-maskable-192/512.png` | PWA maskable (area segura 60%) |
| `apple-touch-icon.png` | iOS (180x180, sem cantos arredondados) |
| `og-image.svg/png`, `github-social.png` | compartilhamento (1200x630 / 1280x640) |

Cor da marca: `#C2410C` · tinta: `#1F2937` · modo do tile: `white`.

Regenerar: `node Produtos/tools/assets-kit/build-assets.mjs --out assets --symbol assets/symbol.svg --name "BlockMarte" --tile "#C2410C" --tile-mode white`.
Nao usar icones padrao de ferramentas (vite.svg, react.svg, astro.svg, hero.png, icons.svg, avalonia-logo.ico).
