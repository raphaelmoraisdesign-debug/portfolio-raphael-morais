# Décisions de design

## Direction

Page claire à grille, mot géant qui change, curseurs flottants (commentaire en tête de `styles.css`). Passage au noir quand on arrive aux projets, piloté par une variable CSS au scroll. Inspiré de radilson.com et onlines.com.ar, jamais copié.

## Tokens (`styles.css`, `:root`)

| Token | Clair | Sombre | Usage |
| --- | --- | --- | --- |
| `--bg` | `#fafafa` | `#0f1012` | Fond |
| `--ink` | `#1c1c1e` | `#f2f3f6` | Texte et éléments d'action |
| `--mute` | `#6b6f7b` | `#9a9eab` | Texte secondaire |
| `--ghost` | `#b9bfce` | `#3a3d47` | Éléments très discrets |
| `--line` | `#e6e7ec` | `#202228` | Filets, grille |
| `--card` | `#fff` | `#17181c` | Cartes, puces flottantes |
| `--accent` | `#0a4fd8` | idem | Focus, interrupteur, accent |
| `--dark` | `#0b0b0d` | `#000` | Fond atteint pendant la transition projets |
| `--p` | 0 à 1 | idem | Progression de la transition blanc → noir |

Polices : Inter Tight (400 à 800) pour l'interface, JetBrains Mono (400, 500) pour les métadonnées et le code. Chargées depuis Google Fonts avec `preconnect`.

## Décisions

- **Clair et sombre** : suit `prefers-color-scheme`, avec surcharge possible par `data-theme="light"` ou `"dark"` sur `<html>`.
- **Titre** : `clamp(52px, 11vw, 160px)`, graisse 800, interlettrage `-.045em`. Le mot qui change est dans une boîte de sélection pointillée avec poignées, comme dans un outil de design.
- **Éléments flottants** : chacun a une légère rotation propre (cycle -3, 2, -5, 4 degrés), des ombres douces (`0 6px 20px rgba(16,18,24,.09)`), et des couleurs de curseur distinctes par rôle (UX Research, UI Design, Facilitation).
- **Logos d'outils** : Figma, Notion, Jira en SVG locaux dans `logos/`. Le logo Claude Code manque encore (puce orange en attendant) : en attente du fichier de Raphaël.
- **Photo de profil** : `img/raphael.webp` (11,7 Ko), avatar dans le hero.
- **Légèreté** : aucune dépendance lourde. Seule bibliothèque externe : Lenis pour le défilement doux.
- **Poids des médias** : images WebP de quelques Ko, vidéo MP4 de 16 Ko (voir [etude-logiss.md](etude-logiss.md)).

## Échelle typographique (15 décembre 2026)

Demande de Raphaël : réduire le nombre de tailles de texte. Une quarantaine de valeurs (25 tailles fixes et 11 tailles fluides) sont ramenées à 10 tokens définis dans `:root` de `styles.css`. Les polices ne changent pas : Inter Tight et JetBrains Mono.

| Token | Valeur | Usage |
|---|---|---|
| `--fs-display` | `clamp(52px, 11vw, 160px)` | Titre du hero |
| `--fs-h1` | `clamp(40px, 8vw, 112px)` | Titre de l'appel à contact |
| `--fs-h2` | `clamp(32px, 4.6vw, 56px)` | Texte d'accroche, titre de la méthode, titre d'une étude ouverte |
| `--fs-h3` | `clamp(28px, 3.4vw, 42px)` | Titre d'une carte projet |
| `--fs-h4` | `clamp(22px, 2.6vw, 28px)` | Sous-titre d'accroche, titres de blocs, chiffres clés |
| `--fs-xl` | 20 px | Logo, lignes de liste, phrases clés |
| `--fs-lg` | 18 px | Sous-titre du hero, chapô d'une étude, titres d'étapes |
| `--fs-md` | 16 px | Texte courant |
| `--fs-sm` | 14 px | Boutons, titres de sections en mono, liens secondaires |
| `--fs-xs` | 12 px | Métadonnées, étiquettes, légendes en mono |

Interlettrage : trois tokens, `--ls-display` (-.045em), `--ls-h` (-.04em, titres), `--ls-t` (-.02em, sous-titres et phrases clés).

Hors échelle, volontairement : l'intérieur des maquettes du hero (téléphone, bulles, code, frise de la méthode, de 9,5 à 11 px), qui sont des illustrations masquées aux lecteurs d'écran. Rien en dessous de 12 px n'est du texte à lire.

Changements visibles : le texte d'accroche passe de 68 à 56 px au maximum, les titres d'étapes de 18 px restent, les textes de 13, 15 et 17 px rejoignent 12, 14, 16 ou 18 px. Choix par défaut, à valider par Raphaël.

## Règles d'écriture visuelle des études

- Pas de donnée client privée dans les captures.
- Prénoms de démonstration visibles dans les captures Logiss (Camille, Léa et Tom, Hugo) : à confirmer comme acceptables.
