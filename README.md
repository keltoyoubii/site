# Maëldan — Portfolio

Portfolio one-page + pages projet. Réalisateur / motion / photo / graphisme.
Galerie claire, N&B pour l'interface, la couleur vient des images. Scroll fluide,
type kinétique, grain animé, flou au survol des grands titres.

## Stack
HTML / CSS / JS natif, sans build. Lenis (scroll), GSAP (animations) via CDN.
Typos (Typekit / Adobe Fonts, kit `fwk0sal`) : Helvetica Bold (titres) ·
Argent Pixel (corps) · Beth Ellen (accent). Fallbacks Helvetica Neue / Arial.
La section Travaux est une séquence verticale de projets (pas une grille).

## Structure
```
index.html            accueil (showreel Vimeo, grille, à propos, contact)
projet.html           page projet dynamique (?id=slug)
css/styles.css        styles accueil + tokens
css/project.css       styles page projet
js/projects.js        >>> DONNÉES PROJETS (à éditer)
js/main.js            accueil
js/project.js         page projet
assets/projets/<slug>/01.webp…   visuels par projet
assets/portrait/01.webp          portrait (à propos)
assets/logo.svg                  logo
docs/                 brief + moodboard (référence)
```

## Éditer / ajouter un projet
1. Créer `assets/projets/<slug>/` et y mettre les images `01.webp`, `02.webp`…
2. Ajouter une entrée dans `js/projects.js` (slug, title, type, cat, images, yt, desc…).
   - `cat` : `video` | `graphisme` | `photographie` | `motion`
   - `yt`  : ids YouTube pour les vidéos de la page projet
   - `cover` : optionnel (sinon `01.webp`)
3. Les filtres s'affichent automatiquement selon les catégories présentes.

## Showreel
Vidéo Vimeo en fond d'accueil (id `839054878`, mode background, sans overlay).
Pour la changer : modifier l'`iframe` dans `index.html`.

## Déployer
Production : **Vercel**, branche `claude/quirky-curie-i5rayc` (déploiement automatique à chaque push / merge).
- `maeldan.fr` → redirection 308 vers `www.maeldan.fr` (Production).
- URL Vercel de secours : `https://site-alpha-ten-23.vercel.app`.

GitHub Pages déploie aussi la même branche, sans domaine personnalisé :
`https://keltoyoubii.github.io/site/` (copie de secours, pas de fichier `CNAME`).

## Domaine maeldan.fr (DNS chez OVH)
Domaine et zone DNS chez OVH (serveurs `dns17.ovh.net` / `ns17.ovh.net`).
Enregistrements du site :

| Sous-domaine | Type | Cible |
|---|---|---|
| `@`   | A | `76.76.21.21` |
| `www` | A | `76.76.21.21` |

**Ne pas remplacer `76.76.21.21` par l'IP que Vercel recommande (`216.198.79.1`).**
Cette plage récente (`216.198.79.x`) est bloquée par certains pare-feu d'entreprise :
le site y tombe en `ERR_CONNECTION_TIMED_OUT` (constaté en décembre 2026).
`76.76.21.21` reste acceptée par Vercel. Si Vercel → Settings → Domains passe un jour
en « Invalid Configuration », c'est que cette IP n'est plus acceptée : revoir ce choix.

Ne pas toucher aux enregistrements MX, SPF, SRV et TXT : ils servent aux e-mails OVH
(inclus dans l'hébergement Starter, à ne pas résilier tant que les e-mails en dépendent).

Le SEO (canonical, sitemap, Open Graph, JSON-LD) est configuré pour `https://maeldan.fr`.
Google Search Console : propriété `maeldan.fr` (validation DNS), sitemap
`https://maeldan.fr/sitemap.xml`.

## Icônes SVG
Exporter depuis Illustrator en décochant « Conserver les fonctions d'édition
d'Illustrator » (sinon ~300 Ko de métadonnées par fichier). Optimiser ensuite :
`npx svgo --multipass -p 2 fichier.svg`.

## SEO — à maintenir
- `sitemap.xml` : ajouter une ligne `<url>` à chaque nouveau projet.
- `assets/og.jpg` : image de partage (1200×630) pour réseaux sociaux.
- Les pages projet génèrent leurs méta (title, description, canonical, JSON-LD) en JS.
