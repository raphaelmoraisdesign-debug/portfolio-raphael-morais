# Le projet

## Objectif et positionnement

- Remplacer le site Lovable par un portfolio autonome, plus rapide à lire et entièrement maintenu avec Claude Code.
- Titre de la page : « Raphaël Morais Leal · Product Designer senior & Product Builder · Paris ».
- Description : finance, services publics, outils internes et produits IA.
- Signal émergent : le profil « Product Builder » (conception et réalisation de produits, IA incluse). Il se voit dans le mot qui défile du hero (« parcours. », « outils métier. », « systèmes. », « produits IA. ») et dans les études Matcha, VintCheck, Oméga et Logiss.
- Principe directeur repris de la méthode The Product Crew : chaque décision doit gagner les dix premières secondes (voir [skills.md](skills.md)).

## Structure de la page

Une seule page, ancres internes.

1. En-tête fixe : signature « raphaël ml. » et bouton « Parlons-en » (copie l'e-mail).
2. Hero : grille de fond, titre géant avec mot qui change, éléments flottants (curseurs de collaborateurs, puces d'outils, bulles, mockup mobile, wireframe, extrait de code), avatar photo.
3. Statement et convictions.
4. Méthode : timeline animée « Découvrir → Livrer » (branche, test, fusion, livraison).
5. Projets : six cartes vitrines, puis la liste des « Autres projets ».
6. Parcours.
7. Contact : copie de l'e-mail.

Chaque étude de cas s'ouvre dans un overlay plein écran (pas de page séparée, pas de lien sortant).

## Fichiers (`public/`)

| Fichier | Rôle |
| --- | --- |
| `index.html` | Structure de la page |
| `styles.css` | Tokens clair / sombre, mise en page, animations CSS |
| `hero.css`, `hero.js` | Éléments flottants du hero, placés par script sans chevaucher le contenu, avec curseurs qui « cliquent » |
| `method.css`, `method.js` | Timeline « Découvrir → Livrer » |
| `gallery.css`, `images.js` | Galeries d'images des études (`window.IMGS`, par clé d'étude) |
| `app.js` | Mot qui change, défilement Lenis, transition blanc → noir, overlay d'étude, navigation clavier, copie de l'e-mail |
| `cases.js` | Contenu de toutes les études (`window.CASES`). C'est ici qu'on édite le texte |
| `logiss.js` | Étude Logiss et injection du logo et de la vidéo (voir [etude-logiss.md](etude-logiss.md)) |
| `img/`, `logos/` | Photo de profil, médias Logiss, logos Figma, Notion, Jira en SVG |
| `vercel.json` | URLs propres, en-têtes de sécurité, cache des JS et CSS |

## Études de cas en ligne

Onze études. Les six premières sont des cartes vitrines, les suivantes des lignes dans « Autres projets » (`P = ALL.slice(0, 6)`, `OT = ALL.slice(6)`).

Dans la copie locale de `cases.js` (dix études) l'ordre est :

1. Matcha (2026, IA, B2B interne)
2. VintCheck (2026, projet perso)
3. Bpifrance / Oméga (mars 2026 → en cours)
4. Cetelem : souscription crédit, de 68 % d'abandon à 42 % (2025)
5. BNP Personal Finance : interface vendeur omnicanale (2024)
6. Éducation nationale / ENE (2023)
7. Voxaly & Pollux Docaposte : vote électronique pour les CSE (2023)
8. Région Hauts-de-France : carte jeunes Génération #HDF (2023)
9. Docaposte / DocaFlex (2022)
10. ENGIE GBS / MyPortal (2021)

En ligne, Logiss est ajouté en 3e position et ENE passe dans « Autres projets » : les vitrines sont donc Matcha, VintCheck, Logiss, Oméga, Cetelem, BNP Personal Finance.

## Format d'une étude (`cases.js`)

`k, id, t, sub, tag[], per, g, c, lead, m[], f[], s[], ac[], S[[titre, accroche, paragraphes[], puces?]], M[[valeur, label, détail]], Q[], L[], P[[étape, intro, puces[], livrables]]`

La structure suit les cinq blocs de la méthode : contexte, rôle et contributions, recherche et étapes, résultats et livrables, retours et leçons.

## À faire

- Vraies captures d'écran par projet, hors informations confidentielles.
- Version anglaise, relecture orthographique, tests Safari et 320 px.
- Domaine personnalisé.
- Synchroniser le code local avec la version en ligne.
