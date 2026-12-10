# Skills Claude du projet

Les skills sont des dossiers d'instructions que Claude charge selon la tâche. Ceux du portfolio vivent dans le compte Claude de Raphaël (ils ne sont pas dans ce dépôt). Ce document décrit leur rôle et l'ordre dans lequel les utiliser.

| Skill | Rôle |
| --- | --- |
| `portfolio-product-designer` | Méthodologie complète (The Product Crew) : positionnement, sélection des projets, structure, processus, format, mise à jour, diffusion. À charger en premier |
| `portfolio-redacteur-case-study` | Rédige ou retravaille une étude à partir des faits réels de Raphaël, selon les cinq blocs, sans rien inventer |
| `portfolio-mainteneur-site` | Applique les modifications validées sur la page et la republie |
| `portfolio-auditeur` | Contrôle qualité : grille des 15 erreurs, test des dix secondes, mobile, orthographe, rapport priorisé |
| `my-writing-style` | Écrit à la voix de Raphaël (LinkedIn, messages de candidature, commentaires) |

## Ordre de travail

1. **Cadrer** avec `portfolio-product-designer` : public cible, secteur, histoire à raconter.
2. **Rédiger** une étude avec `portfolio-redacteur-case-study`, à partir de faits fournis par Raphaël.
3. **Intégrer** avec `portfolio-mainteneur-site` : récupérer d'abord la version en ligne, jamais une copie ancienne ; garder les ancres, les tokens et la navigation clavier.
4. **Auditer** avec `portfolio-auditeur` avant de déclarer terminé.
5. **Publier**, puis mettre à jour l'état du projet.

## Les cinq blocs d'une étude

1. Contexte, objectif, client
2. Rôle et contributions
3. Recherche, esquisses, étapes intermédiaires
4. Résultats finaux et livrables
5. Retours, impact, leçons

## Garde-fous communs

- Ne jamais inventer de contenu : textes validés ou espaces réservés marqués.
- Aucun contenu privé (voir les règles de confidentialité de Raphaël).
- Ne jamais changer la visibilité d'une page publiée : c'est Raphaël qui la partage.
- Citer la source précise quand on s'appuie sur un retour de manager ou de client.

## Design system de l'app Logiss

Pour l'étude Logiss, la source de vérité du design est le dépôt `raphaelmoraisdesign-debug/app-familiale` : dossier `docs/logiss/` et `docs/logiss/tokens.json`. Ses règles : tokens plutôt que hex, échelle typographique, grille 4 / 8 / 16 / 24 / 32 / 48, encre pour agir, couleur pour reconnaître, clair et sombre, tutoiement des textes. Toute modification visible de l'app met Logiss à jour dans la même PR. Le portfolio ne doit pas contredire ces choix.

## À améliorer

- Ajouter dans le skill mainteneur une étape « vérifier le poids des médias et l'égalité des fichiers déployés ».
- Documenter dans un skill la procédure de déploiement par l'API Vercel (voir [deploiement.md](deploiement.md)).
