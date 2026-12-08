# DLD — Tournée Europe 2027 (prototype)

Tour book web (PWA) de Daniel Léveillé Danse : Vicence, Charleroi et Mamer, 3 au 19 mars 2027.

## Ouvrir sur téléphone
Ouvrir https://brodie-somerville.github.io/dld-tour-bible/ , entrer le code prototype fourni par la production, puis « Ajouter à l'écran d'accueil ». Après un premier chargement, l'app fonctionne hors ligne grâce au service worker.

## Mettre à jour
Toutes les données sont dans l'objet `TOUR_DATA` au début du script de `index.html` : villes, personnel, journées, horaires, déplacements et listes « À découvrir ». Modifier les valeurs « À confirmer » au fur et à mesure, incrémenter le nom de cache dans `sw.js`, puis pousser sur `main`. Les téléphones récupèrent la nouvelle version à la prochaine ouverture avec réseau.

## Confidentialité
Prototype hébergé publiquement avec un simple code d'accès : c'est une dissuasion, pas une sécurité réelle. Avant d'y mettre numéros de téléphone, hôtels et horaires détaillés, passer à un hébergement privé ou authentifié.
