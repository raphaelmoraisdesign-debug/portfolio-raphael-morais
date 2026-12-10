# Étude de cas : Logiss

Logiss est l'application familiale de Raphaël (dépôt `raphaelmoraisdesign-debug/app-familiale`) et le nom de son design system. L'étude est en 3e position des vitrines.

## Fichiers

- `public/logiss.js` : texte de l'étude (`window.CASES`), images (`window.IMGS.logiss`) et injection du logo et de la vidéo.
- `public/img/logiss/` : médias.

| Fichier | Poids | Usage |
| --- | --- | --- |
| `logiss-logo.webp` | 512 o | Logo (la porte en arche), affiché en 64 × 64 avant le titre |
| `logiss-hero.webp` | 13,6 Ko | Image d'ouverture |
| `logiss-identite.webp` | 3,8 Ko | Phase identité |
| `logiss-onglets.webp` | 5,3 Ko | Phase onglets (400 × 225, qualité 40) |
| `logiss-integrations.webp` | 5,3 Ko | Phase intégrations (520 px) |
| `logiss-native.webp` | 1,5 Ko | Phase app native, icône et écran de lancement (520 px) |
| `logiss-tour.mp4` | 16,2 Ko | Parcours en vidéo, 208 × 450, 8,1 s, CRF 42 |

## Mécanique

- `IMGS.logiss = { loc: 1, mode: 'steps', l: [...] }` : la phase `k` de la méthode reçoit l'image `l[k+1]`. Les phases sans image valent `null`.
- Un `MutationObserver` sur `#ovb` (le corps de l'overlay) :
  - insère le logo (`.lglogo`) avant le titre `#ovt` ;
  - insère le bloc vidéo (`.blk.lgvid`, étiquette « PARCOURS EN VIDÉO ») avant le bloc des étapes (`.blk.steps`).
- La vidéo : `muted loop playsinline autoplay controls`, avec légende.

## Décisions

- Médias très légers, parce qu'ils sont déployés par l'API (voir [deploiement.md](deploiement.md)) : mieux vaut une qualité modeste qu'une image abîmée.
- Un logo plutôt qu'un simple titre, pour que l'étude se reconnaisse dans la liste.
- La vidéo illustre le parcours, mais ce n'est pas un enregistrement d'écran : c'est un enchaînement des quatre captures de l'app. À remplacer par de vrais enregistrements quand Raphaël les fournira.

## Points à confirmer avec Raphaël

- « Construit avec Claude Code » : déduit, pas confirmé.
- Les prénoms de démonstration visibles dans les captures (Camille, Léa et Tom, Hugo) : acceptables ?
- Logo Claude Code à intégrer : fichier attendu.
- ENE a été déplacé dans « Autres projets » pour faire place à Logiss : validé ?

## Incident de livraison (décembre 2026)

Trois images (onglets, intégrations, native) s'affichaient cassées : les octets déployés ne correspondaient pas aux fichiers locaux, car l'encodage base64 recopié à la main avait été altéré. Correction : images ré-encodées plus légères, redéployées, puis vérification que l'empreinte SHA-1 de chaque fichier en ligne est identique à celle du fichier local. Détail dans [deploiement.md](deploiement.md).
