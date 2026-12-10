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

## Règles d'écriture visuelle des études

- Pas de donnée client privée dans les captures.
- Prénoms de démonstration visibles dans les captures Logiss (Camille, Léa et Tom, Hugo) : à confirmer comme acceptables.
