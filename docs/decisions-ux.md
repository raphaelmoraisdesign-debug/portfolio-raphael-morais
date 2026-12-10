# Décisions UX

## Gagner les dix premières secondes

- Coordonnées dès le hero : bouton « Parlons-en » fixe en haut qui copie l'adresse, plus une ligne de contact dans le hero.
- Ligne de positionnement sous le titre.
- Dates visibles sur les cartes de projet.
- Les projets les plus pertinents sont les six vitrines ; le reste est en liste compacte (« Autres projets »), pour guider sans cacher.

## Études de cas sans quitter la page

- Chaque étude s'ouvre dans un overlay (`#ovb`, titre `#ovt`) : aucun lien sortant, aucun retour vers l'ancien site.
- Le contenu est rendu depuis `window.CASES`, les médias depuis `window.IMGS[k]`.
- `IMGS[k].mode === 'steps'` rattache l'image `l[k+1]` à la phase `k` de la méthode ; sinon les images vont en galerie.
- Navigation clavier : ouverture et fermeture à la touche, focus renvoyé à l'élément déclencheur (`last = document.activeElement`).

## Accessibilité

- `:focus-visible` : contour 2 px accent, décalage 3 px.
- Contrastes visés AA, en clair comme en sombre.
- `prefers-reduced-motion: reduce` coupe toutes les animations et transitions CSS, et empêche le démarrage de Lenis, du mot qui change et de la timeline.
- Éléments décoratifs du hero en `aria-hidden="true"`.
- Mockup mobile avec `role="img"` et libellé.
- Vidéo Logiss : muette, en boucle, avec contrôles visibles et légende.

## Mobile

- Éléments flottants secondaires masqués sous 860 px (classe `hide-m`).
- L'avatar passe en bas du hero, centré, sous 860 px.
- Grilles qui passent à une colonne (760 à 900 px selon le bloc), timeline resserrée sous 520 px.
- Test à 320 px à refaire après chaque changement de mise en page.

## Contact

- Une seule action : copier l'adresse e-mail, avec retour « Copié ✓ » pendant 1,8 s, ou « Copie refusée » si le navigateur bloque.

## Contenu

- Version anglaise : pas encore faite.


## Accessibilité et parcours (décembre 2026)

- Niveau RGAA affiché : AA.
- Parcours : 5 Degrés en ligne principale, avec Bpifrance et BNP Personal Finance en sous-lignes « mission pour le compte de 5 Degrés » ; une phrase explique le chevauchement des périodes.
- Clavier : lien d'évitement, cartes avec un vrai bouton « Lire l'étude de cas », fenêtre d'étude avec focus piégé, fond inerte, retour du focus, ← → pour passer d'une étude à l'autre, Échap pour fermer.
- Coordonnées : « Parlons-en » et l'e-mail sont de vrais liens mailto.
