# resolve.lettre.ai — resolver of fr: addresses

`https://resolve.lettre.ai/fr/<address>` opens any object of the Famulus reference collections in its reader: a
document, a page, a paragraph, a figure (notation famulus-ref/2). The site is static (GitHub Pages): `404.html` loads
`/fr/routes.json` and `/_famulus/fr-route.js`; what the table knows opens directly, an address of the house
(`fr:publishing/…`) goes to publishing.lettre.ai, anything else to the live resolver, which from outside only opens
an address (texts, search and the register stay internal).

Written by `python -m famulus_reference.static_routes <clone> --site resolve.lettre.ai --resolver
https://lettre.ngrok.dev/resolve --delegate publishing=https://publishing.lettre.ai/fr` (pdai/famulus-reference);
rebuild and push when editions, viewer routes or machines change. OpenScienceTechnology GmbH.
