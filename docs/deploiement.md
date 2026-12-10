# Déploiement

## Cible

- Projet Vercel `raphael-portfolio` (`prj_hwzBwVMKT7UES1f280TcAKXzSHbM`), alias `https://raphael-portfolio-seven.vercel.app`.
- Le projet n'est pas relié à Git : les déploiements se font par fichiers (API ou CLI), pas par `git push`. La mention « chaque `git push` redéploie » du `README.md` local ne vaut que si le projet est un jour relié à un dépôt.
- Réglages : framework « Other », dossier de sortie `public`, pas de commande de build.
- `vercel.json` : URLs propres, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, JS et CSS en `max-age=0, must-revalidate` (un rechargement suffit, pas de cache périmé).

## Procédure par l'API Vercel (création de déploiement avec fichiers)

1. Lister les fichiers du déploiement courant (`list_deployment_files`) pour connaître l'empreinte (sha) de chacun.
2. Dans `create_deployment`, lister **tous** les fichiers : un déploiement remplace l'ensemble.
   - fichier inchangé : `{ file, sha, size }` ;
   - fichier modifié ou nouveau : contenu en ligne, `encoding: "base64"`, `data`.
3. Un fichier référencé par sha doit déjà exister côté Vercel, sinon erreur 400 `missing_files`.
4. Attendre l'état READY (`get_deployment`) et vérifier que l'alias pointe sur le nouveau déploiement.
5. **Vérifier chaque média** : comparer le sha des fichiers en ligne avec `sha1sum` du fichier local.

## Pièges rencontrés

| Problème | Cause | Parade |
| --- | --- | --- |
| 400 `missing_files` | Référence à un sha qui n'existe pas côté Vercel | Relire les sha en ligne avant de référencer |
| Images cassées | Base64 recopié à la main, altéré ou tronqué | Médias de quelques Ko, un ou deux par déploiement, chaîne jamais abrégée, vérification du sha |
| Déploiement avec données tronquées | Chaîne coupée | Redéployer aussitôt avec la chaîne complète |
| Sortie trop volumineuse | Vidéo de 27 Ko (36 Ko en base64) | Ré-encodage à 16 Ko (CRF 42) |
| Pas de contrôle visuel | Navigateurs inaccessibles depuis la session, site injoignable depuis le bac à sable | Contrôle par empreintes, puis vérification par Raphaël (recharger avec `?v=3`) |
| Code local différent du code en ligne | Le local n'a pas suivi les derniers déploiements | Ne jamais redéployer le local sans l'avoir comparé ; la version en ligne fait foi |

## Mise en ligne du 10 décembre 2026 (version avec Logiss en premier, accessibilité, LinkedIn)

- Déploiement de production `dpl_B79pgQLcB8qARzyvSLb9Abej652A`, 26 fichiers, tous vérifiés par sha1 contre le local (sauf `cases.js`, voir ci-dessous).
- Le premier essai a été incomplet (6 fichiers seulement) et a cassé le site : retour arrière immédiat avec `request_rollback`.
- **Le retour arrière fige l'alias de production** sur l'ancien déploiement. Les déploiements suivants restaient en ligne sans être servis : il a fallu `request_promote` (`dpl_2MyyZYw4…`) pour que l'adresse publique serve la nouvelle version.
- Un déploiement sans Git remplace **tout** le site : lister chaque fichier (`vercel.json` et `styles.css` compris). Un fichier non modifié se référence par son sha **en ligne**, pas celui du local.
- `cases.js` : le local contient la correction « RGAA niveau AA », mais sa transcription dans le déploiement ne donnait pas le même sha (60 Ko, écart introuvable, Vercel tronque la lecture). Plutôt que d'envoyer un fichier non vérifiable, `cases.js` reste en version en ligne (sha `7135c072…`) et `corrections.js` (sha `fc082f23…`, 455 octets) remplace « RGAA AAA » par « RGAA AA » dans les données au chargement. Vérifié dans un navigateur : plus aucun « AAA ».
- À faire quand le dépôt sera relié à Vercel (déploiement par `git push`) : supprimer `corrections.js` et sa balise dans `index.html`, le `cases.js` local étant déjà correct.

## Mise en ligne durable (recommandée)

Relier le projet Vercel à ce dépôt GitHub : un `git push` redéploie. Pour cela, le code du site doit d'abord être synchronisé depuis la version en ligne (voir [journal-des-decisions.md](journal-des-decisions.md)), puis le dossier `public/` servi comme dossier de sortie. Attention : ce dépôt contient encore l'ancien site Lovable à sa racine ; il faudra choisir entre le remplacer ou créer un nouveau dépôt.

## Contrôle avant de dire « terminé »

- Les fichiers déployés ont le même sha que les fichiers locaux.
- Rechargement forcé, étude Logiss ouverte : logo, cinq images, vidéo.
- Test à 320 px, mode clair et sombre, navigation clavier.
