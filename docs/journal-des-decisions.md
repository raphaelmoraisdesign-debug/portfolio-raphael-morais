# Journal des décisions

Statuts : **Acté** (décidé par Raphaël ou imposé par une règle), **Fait** (réalisé), **À confirmer**, **Ouvert**.

## Projet

| Décision | Statut |
| --- | --- |
| Remplacer le site Lovable par un site statique autonome | Acté |
| Aucun lien vers l'ancien site Lovable | Acté |
| Hébergement sur Vercel | Acté |
| Code produit avec Claude Code | Acté |
| Aucune dépendance lourde (sauf Lenis) | Fait |
| Ajouter l'étude Logiss en 3e position | Acté |
| Déplacer ENE dans « Autres projets » pour faire place à Logiss | À confirmer |
| Illustrer Logiss avec vidéos, images et logo, directement dans le projet | Acté |

## Design

| Décision | Statut |
| --- | --- |
| Page claire à grille, mot géant qui change, éléments flottants | Fait |
| Transition vers le noir pour la section projets, via `--p` | Fait |
| Thèmes clair et sombre, suivant le système | Fait |
| Inter Tight et JetBrains Mono | Fait |
| Photo de profil en avatar | Fait |
| Logos Figma, Notion, Jira en SVG locaux | Fait |
| Logo Claude Code | Ouvert (fichier attendu) |

## UX

| Décision | Statut |
| --- | --- |
| Études en overlay, sans quitter la page | Fait |
| Six vitrines et une liste « Autres projets » | Fait |
| Copie de l'e-mail en un clic comme seule action de contact | Fait |
| Navigation clavier et focus visible | Fait |
| Version anglaise | Ouvert |
| Relecture orthographique, tests Safari et 320 px | Ouvert |

## Animation

| Décision | Statut |
| --- | --- |
| Mot qui défile dans une boîte de sélection | Fait |
| Défilement doux Lenis | Fait |
| Placement automatique des éléments flottants, curseurs qui cliquent | Fait |
| Timeline « Découvrir → Livrer » en SVG, en pause hors écran | Fait |
| Toutes les animations coupées avec `prefers-reduced-motion` | Fait |
| Vidéo Logiss : enchaînement des captures plutôt qu'un vrai enregistrement | À remplacer |

## Skills

| Décision | Statut |
| --- | --- |
| Cinq skills : product-designer, rédacteur, mainteneur, auditeur, style d'écriture | Fait |
| Toujours auditer avant de déclarer terminé | Acté |
| Ne jamais changer la visibilité d'une page publiée | Acté |
| Skill de déploiement par l'API Vercel | Ouvert |

## Déploiement

| Décision | Statut |
| --- | --- |
| Médias de quelques Ko, vérifiés par sha après déploiement | Fait |
| Relier Vercel à GitHub pour que `git push` redéploie | Ouvert |
| Domaine personnalisé | Ouvert |

## Ouvert

1. Synchroniser le code local avec la version en ligne, puis le pousser dans ce dépôt (et corriger « 10 études » en « 11 »).
2. Décider du sort du code Lovable présent à la racine de ce dépôt.
3. Obtenir de Raphaël : logo Claude Code, vrais enregistrements d'écran de Logiss, confirmation de « construit avec Claude Code » et des prénoms de démonstration.
4. Version anglaise, relecture, tests Safari et 320 px.
