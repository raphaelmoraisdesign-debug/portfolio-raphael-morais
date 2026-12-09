# Documentation du portfolio de Raphaël Morais Leal

Portfolio de Raphaël Morais Leal, Product Designer senior et Product Builder (Paris). Il remplace l'ancien site Lovable (le code Lovable est celui qui se trouve encore à la racine de ce dépôt).

- Site en ligne : https://raphael-portfolio-seven.vercel.app
- Hébergement : Vercel, projet `raphael-portfolio` (`prj_hwzBwVMKT7UES1f280TcAKXzSHbM`)
- Technique : site statique HTML / CSS / JS, sans build, dossier servi `public/`
- Fabrication : codé avec Claude Code

## Sommaire

| Document | Contenu |
| --- | --- |
| [projet.md](projet.md) | Objectif, positionnement, structure de la page, fichiers, règles de contenu |
| [decisions-design.md](decisions-design.md) | Tokens, typographie, couleurs, thèmes clair et sombre, inspirations |
| [decisions-ux.md](decisions-ux.md) | Parcours de lecture, études de cas, navigation, accessibilité, mobile |
| [animations.md](animations.md) | Chaque animation : ce qu'elle fait, comment, et comment elle respecte `prefers-reduced-motion` |
| [skills.md](skills.md) | Les skills Claude utilisés pour rédiger, maintenir et auditer le portfolio |
| [etude-logiss.md](etude-logiss.md) | L'étude de cas Logiss : structure, médias, mécanique d'injection |
| [deploiement.md](deploiement.md) | Mise en ligne Vercel, procédure par l'API, pièges rencontrés |
| [journal-des-decisions.md](journal-des-decisions.md) | Journal daté des décisions, avec leur statut |

## Statut du code dans ce dépôt

Cette branche ajoute uniquement la documentation. Le code source du nouveau site n'y figure pas encore : la copie locale de travail a pris du retard sur la version en ligne (`cases.js`, `app.js`, `styles.css`, `images.js`, `index.html` diffèrent). La version en ligne fait foi. Synchroniser le code est la prochaine étape (voir `journal-des-decisions.md`, section « Ouvert »).

## Règles qui valent pour tout le projet

1. Aucun lien vers l'ancien site Lovable : chaque projet est complet dans la page.
2. Ne jamais inventer un chiffre, une citation ou un fait : source = textes validés de Raphaël.
3. Confidentialité : aucune donnée privée de clients (surtout bancaires) dans le contenu ni dans les captures.
4. Inspiré de radilson.com et onlines.com.ar, jamais copié (ni textes, ni logos, ni illustrations).
5. Accessibilité (focus visible, contrastes AA), mode clair et sombre, test à 320 px, aucune dépendance lourde.
