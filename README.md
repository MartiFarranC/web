# martifarran.me

Portfoli personal de Martí Farran Colell. Pàgina estàtica (`index.html`), sense build, preparada per a GitHub Pages.

## Revisió amb comentaris

`revisio/index.html` mostra la pàgina original dins d'un iframe i permet deixar-hi comentaris (💬 Comentar) i exportar-los en Markdown (🗒️ Comentaris). No modifica `index.html`. Els comentaris es desen al `localStorage` de cada navegador.

## Idiomes

La web és en català (el text d'`index.html`) i es tradueix al castellà, francès i anglès amb `i18n.js`. Cada clau de `i18n.js` correspon a un atribut `data-i18n` / `data-i18n-aria` de l'HTML o a una crida `tx('clau', …)` del script. Si canvies un text en català, canvia'l també a les tres llengües de `i18n.js`.

L'idioma es tria així: `?lang=xx` a l'adreça, si no l'última tria del selector (dalt a la dreta), si no l'idioma del navegador (ca, es, fr o en) i, si no és cap d'aquests, anglès. Els cercadors veuen el català a l'arrel i cada traducció a `?lang=es`, `?lang=fr` i `?lang=en`.

## SEO

`index.html` porta títol, descripció, `canonical`, `hreflang`, Open Graph (`og.png`) i dades estructurades `Person` per a «Martí Farran Colell». `robots.txt` i `sitemap.xml` apunten a `https://martifarran.me/`; si el domini canvia, cal canviar-lo en aquests fitxers i a la capçalera d'`index.html`.
