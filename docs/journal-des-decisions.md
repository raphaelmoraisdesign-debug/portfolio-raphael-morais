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

## Audit du portfolio : arbitrages et corrections (décembre 2026)

| Décision | Statut |
| --- | --- |
| Confidentialité des études Bpifrance/Oméga, BNP Personal Finance et Cetelem : statu quo (Décision 001) | Acté, à ne pas rouvrir |
| Chevauchement des dates : expliqué par les missions menées pour le compte de 5 Degrés (plusieurs projets chez un même client ou plusieurs missions pour la même agence) ; le parcours regroupe désormais Bpifrance et BNP Personal Finance sous 5 Degrés, dates inchangées | Fait |
| « RGAA AAA » remplacé par « RGAA niveau AA » partout dans l'étude Voxaly / Pollux | Fait |
| Bouton discret pour figer les animations (44 × 44 px, en bas à droite, mémorisé, respecte `prefers-reduced-motion`, met aussi les vidéos en pause) | Fait |
| Accessibilité : lien d'évitement, focus visible, cartes en vrais boutons, fenêtre d'étude avec focus piégé et fond inerte, flèches ← → entre études, contrastes revus, titres hiérarchisés, plus de `aria-label` interdit sur les titres animés, cibles tactiles de 44 px | Fait |
| Hero « piste A » : suppression des puces d'outils, du mode IA, des bulles, du wireframe et du code ; il reste l'avatar, le mockup Voxaly et trois curseurs, plus un bouton « Voir les projets » | Fait |
| Positionnement : Product Designer senior & Product Builder | Fait |
| Logiss passe en première position des études (demande de Raphaël) ; bouton de contact « Un produit complexe à clarifier ? » conservé | Fait |
| Lien LinkedIn réel ajouté (sans paramètres de suivi), ouvert dans un nouvel onglet | Fait |
| Contrôle automatisé axe-core : 4 constats avant, 0 après (bureau, mobile, thème sombre) ; aucun débordement à 320 px | Vérifié |

### Mise en ligne du 10 décembre 2026

Mise en production de la version locale (Logiss en première carte, lien LinkedIn, accessibilité corrigée, bouton discret pour figer les animations, positionnement Product Builder, parcours 5 Degrés). Déploiement `dpl_B79pgQLc…`, fichiers vérifiés par sha. Détails et pièges (retour arrière qui fige l'alias, `request_promote`, `corrections.js` pour le niveau RGAA AA) dans [deploiement.md](deploiement.md). Décision prise par Raphaël : « met en ligne ».

## Ouvert

1. Synchroniser le code local avec la version en ligne, puis le pousser dans ce dépôt (et corriger « 10 études » en « 11 »).
2. Décider du sort du code Lovable présent à la racine de ce dépôt.
3. Obtenir de Raphaël : logo Claude Code, vrais enregistrements d'écran de Logiss, confirmation de « construit avec Claude Code » et des prénoms de démonstration.
4. Version anglaise, relecture, tests Safari.
6. Héberger localement les images des études (dépendance au domaine de l'ancien site), Open Graph, favicon, robots, sitemap, SRI de Lenis.
5. Héberger localement les images des études, Open Graph, favicon, robots, sitemap, SRI de Lenis (voir point 6).

## Échelle typographique (15 décembre 2026)

Demande de Raphaël : harmoniser les typographies et les tailles pour limiter les variantes. Cible : le CSS du portfolio, échelle serrée. Résultat : 10 tailles nommées (voir [decisions-design.md](decisions-design.md)), à valider une fois vue en ligne.
