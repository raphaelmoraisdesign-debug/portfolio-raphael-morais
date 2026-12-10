# Animations

Principe : sobres, utiles, jamais bloquantes. Tout est coupé si l'utilisateur demande moins de mouvement.

| Animation | Où | Comment | Détail |
| --- | --- | --- | --- |
| Mot qui change | `app.js` | Liste `WORDS`, un `<span>` entre par le bas, l'ancien sort par le haut, la boîte de sélection s'adapte à la largeur du mot | Toutes les 2,8 s, transition 0,65 s en `cubic-bezier(.7,0,.2,1)`, largeur en 0,55 s. Démarre une fois les polices chargées |
| Défilement doux | `app.js` | Lenis, `duration: 1.1`. Les ancres `#…` passent par `lenis.scrollTo` | Absent si `prefers-reduced-motion` |
| Transition blanc → noir | `app.js`, `styles.css` | Variable `--p` (0 à 1) calculée au scroll sur la scène des projets ; le fond est `color-mix(var(--dark) p%, var(--bg))` ; le logo et le bouton s'inversent avec la même variable | `p = clamp((vh*.95 - top) / (vh*.5), 0, 1)` |
| Apparition des éléments | `styles.css` | Keyframes `enter` (opacité et échelle de .6 à 1), délais échelonnés par `--e` | 0,07 s entre éléments |
| Flottement | `styles.css` | `bob` (montée de 8 px, 6 à 8 s, aller-retour) pour puces, bulles et mockup ; `drift` pour les curseurs | Décalage par `--dl` pour désynchroniser |
| Parallaxe de souris | `app.js`, `styles.css` | Variables `--px`, `--py` (-0,5 à 0,5) sur le hero, appliquées en `translate` multipliées par `--k` propre à chaque élément | Transition 0,8 s |
| Grille de fond | `styles.css` | `gridmove`, 22 s, aller-retour linéaire, 60 px | |
| Placement des éléments flottants | `hero.js` | Calcule la place du contenu (`core`, avatar), pousse chaque élément hors des zones occupées (`settle`, 60 itérations max) et le garde dans le cadre | Recalculé au redimensionnement |
| Curseurs qui cliquent | `hero.css`, `hero.js` | Classe `clk` : le curseur se contracte (`clk`), l'étiquette rebondit (`clkb`), une onde (`rip`) part du pointeur | 0,38 s et 0,5 s |
| Interrupteur « Mode IA » | `styles.css` | `swk` (curseur) et `swbg` (couleur), cycle de 6 s | |
| Mockup mobile | `styles.css` | `rowhl` (ligne mise en surbrillance), `headbob`, `blink` pour le petit personnage | |
| Timeline « Découvrir → Livrer » | `method.js`, `method.css` | SVG : une tête (`head`) parcourt la branche, le test, la fusion et la livraison via `getPointAtLength` ; easing cubique in-out ; la pastille et les nœuds changent d'état | Se met en pause quand la section n'est pas visible (`visible`, `gate`), reprend là où elle s'est arrêtée |
| Ouverture d'une étude | `styles.css` | `ovin` : fondu et montée de 16 px | |
| Bouton | `styles.css` | `.pill:active { transform: scale(.96) }` | |
| Vidéo Logiss | `logiss.js` | `<video muted loop playsinline autoplay controls>` | Voir [etude-logiss.md](etude-logiss.md) |

## Réduction de mouvement

- CSS : `@media (prefers-reduced-motion: reduce)` neutralise `animation` et `transition` partout et remet `scroll-behavior: auto`.
- JS : `RM = matchMedia('(prefers-reduced-motion:reduce)').matches` empêche Lenis, le `setInterval` du mot qui change et la timeline.

## Pistes non faites

- Mesurer la fluidité sur mobile bas de gamme.
- Réduire encore le coût du recalcul de placement du hero au redimensionnement.


## Mouvement figeable (décembre 2026)

- `window.Motion` (a11y.js) : `frozen()`, `subscribe()`, `whenPlaying()`, `set()`. État dans `localStorage` (`motion`), par défaut égal à `prefers-reduced-motion`.
- Bouton discret en bas à droite (44 × 44 px) ; `aria-pressed`, annonce vocale « Animations figées / reprises ».
- Figé : plus d'animation CSS, boucle du hero arrêtée, mot rotatif immobile, frise de méthode à l'état final, vidéos en pause.
- Hero « piste A » : avatar, mockup Voxaly, trois curseurs ; le reste a été retiré pour réduire le bruit.

## Curseurs du hero : rôles qui changent, avec glitch (10 décembre 2026)

- Demande de Raphaël : les trois curseurs ne montrent plus des compétences fixes mais des rôles qui changent toutes les 30 secondes, avec un effet de glitch.
- `glitch.js` : six rôles (Product Builder, UX Researcher, UI Designer, UX Designer, Product Designer, IA). Au départ : UX Researcher, UI Designer, Product Builder. Les trois curseurs avancent d'un rôle à chaque période, décalés de 260 ms, et ne montrent jamais le même rôle en même temps.
- Glitch d'environ 0,5 s : le texte se brouille en caractères aléatoires puis se recompose, avec tremblement, tranches découpées et décalage cyan / magenta.
- Largeur fixée pendant l'effet pour éviter les sauts, puis largeur des curseurs remise à jour pour le placement du hero.
- Respecte le bouton pour figer : rien ne change tant que le mouvement est figé ; l'onglet caché ne change pas non plus.
- Libellé « IA » seul à confirmer (alternative proposée : « Designer IA »).
