# DLD — Tournée Europe 2027 (prototype)

Tour book web (PWA) de Daniel Léveillé Danse : Vicence, Charleroi et Mamer, 3 au 19 mars 2027.

## Ouvrir sur téléphone
Ouvrir l'URL GitHub Pages, entrer le code prototype fourni par la production, puis « Ajouter à l'écran d'accueil ». Après un premier chargement, l'app fonctionne hors ligne grâce au service worker.

## Mettre à jour
Toutes les données sont dans l'objet `TOUR_DATA` au début du script de `index.html` : villes, personnel, journées, horaires, déplacements et listes « À découvrir ». Modifier les valeurs « À confirmer » au fur et à mesure, incrémenter le nom de cache dans `sw.js`, puis pousser sur `main`. Les téléphones récupèrent la nouvelle version à la prochaine ouverture avec réseau.

## Confidentialité
Prototype hébergé publiquement avec un simple code d'accès : c'est une dissuasion, pas une sécurité réelle. Avant d'y mettre numéros de téléphone, hôtels et horaires détaillés, passer à un hébergement privé ou authentifié.

## WhatsApp et téléphones
- Numéros : champ `phone` de chaque personne dans `TOUR_DATA.personnel`, format international chiffres seulement (ex. `15145551234`). Dès qu'un numéro est inscrit, les boutons WhatsApp (`https://wa.me/<numéro>`), Appeler (`tel:`) et SMS (`sms:`) apparaissent dans l'onglet Personnel; sinon « WhatsApp — nº à compléter ».
- Groupe de la tournée : coller le lien d'invitation WhatsApp dans `TOUR_DATA.whatsappGroup`. Le bouton « Groupe WhatsApp de la tournée » (Aujourd'hui + Personnel) devient actif; sinon « lien du groupe à ajouter ».
- **Confidentialité : ce site est statique et public. Tout numéro de téléphone et tout lien d'invitation inscrits dans `index.html` sont visibles par quiconque consulte le code source — le code d'accès n'est qu'une dissuasion, pas une sécurité réelle.** N'inscrire que des numéros dont les propriétaires acceptent cette visibilité, ou passer à un hébergement privé/authentifié avant de les ajouter.

## Production — documents techniques
- Onglet « Production » : catégories dans `TOUR_DATA.production`, chaque document `{title, url, note, updated}`. Coller l'URL (Google Drive, Dropbox, PDF…) dans `url` pour activer le bouton « Ouvrir » (nouvel onglet); vide = « Lien à ajouter ». Recherche intégrée en haut de l'onglet.
- Visible par tous pour l'instant; restriction possible plus tard selon le rôle « Qui suis-je ? » (production/techniciens).
- **Confidentialité : les liens inscrits dans `index.html` sont visibles dans le code source public — le code d'accès n'est qu'une dissuasion.** Régler le partage Drive/Dropbox avec soin (surtout contrats, cachets, budget, RAMQ) : un lien « toute personne disposant du lien » devient de fait public. Préférer un partage restreint aux comptes de l'équipe pour les documents sensibles.


## Production — documents par lieu

L'onglet Production sépare les documents techniques par lieu (Vicence — Teatro Comunale Vicenza, Charleroi — Charleroi Danse, Mamer — Kinneksbond) parce que les plans changent selon la salle : fiche technique du lieu, plans scène/éclairage/son, conduite adaptée, horaire technique, contacts, accès/chargement, loges. Les documents généraux (rider compagnie, contrats, RAMQ, budget, costumes, tour book, urgences) suivent. Remplir `url` dans `TOUR_DATA.production` pour activer un lien.

## Fonctions artistes (déc. 2026)
- **Chambres (rooming list)** : `TOUR_DATA.cities[].rooming` = liste de `{occupants:[noms exacts], room:"", note:""}` par ville. `room` vide = « nº à l'arrivée ». Visible dans Personnel et dans le bloc hôtel d'Aujourd'hui; la chambre de la personne « Qui suis-je ? » est surlignée.
- **Compte à rebours** : bloc « Prochain rendez-vous » dans Aujourd'hui, calculé depuis l'horaire (appels de la personne choisie), rafraîchi aux 30 s. Sans heures arrêtées, il affiche l'état d'attente.
- **Carte d'urgence** : bouton « Urgence » dans l'en-tête (et dans Personnel), plein écran, hors ligne : 112, contact production, adresses hôtel/lieu en gros caractères « montrer au chauffeur » (italien à Vicence, français ailleurs), assurance. Remplir `TOUR_DATA.emergency` (`contactPhone`, `insurance`).
- **Découvrir — vie pratique** : par ville, `cities[].practical` = `laundry`, `medical` (physio/pharmacie/urgences), `basics` (épicerie/ATM), `warmup` (échauffement/classe), `showDay` (entrée des artistes, loges, changements rapides — aussi dans Production par lieu et dans Aujourd'hui les jours de spectacle).
- Adresses pratiques relevées le 10 déc. 2026 (recherche web, sources et réserves dans `research-artist-20261210.md`, fichier local non publié) : ItaliaWash Vicence, Hub Salute, Ospedale San Bortolo, Betty Tezza Danza; Novotel Charleroi Centre (Place Verte 17), Proxy Delhaize/BNP Rive Gauche, urgences GHdC Les Viviers à Gilly (pas Notre-Dame), pharmacie de garde pharmacie.be / 0903 99 000; EcoClean Mamer, kiné Coussement, Pharmacie du Centre, urgences Luxembourg-Ville CHL/Kirchberg en alternance, pharmacie de garde pharmacie.lu. Horaires/prix à revérifier à l'approche de la tournée; plusieurs entrées sont marquées « à vérifier » dans l'app.

## Répétitrice (10 déc. 2026)
- 14e personne à Vicence : la répétitrice, chambre simple à l'Hotel Cristina (5 doubles + 4 simples = 14). Entrée personnel « Répétitrice — nom à confirmer », rôle Répétitrice, Groupe 1 (Vicence-Charleroi), appels filtrés comme « Danseurs ».
- Confirmé par Brodie le 10 déc. 2026 : elle continue à Charleroi seulement (Vicence + Charleroi, pas le Luxembourg), chambre simple dans les deux villes. **Nom encore à confirmer.**

- Correction 10 déc. 2026 : Jean-Luc Huet est Groupe 1 seulement (Vicence-Charleroi, retour de Charleroi, pas Luxembourg). Groupe 3 = Gravel, Chopinet, Savoie, Labrecque-Gilbert, Brodie (5); Luxembourg = Groupe 2+3 = 7.

## Horaire type — fiche technique (10 déc. 2026)
- `TOUR_DATA.techSchedule` : modèle J-1 (montage) et jour du spectacle transmis par Brodie, affiché dans Production et, en référence seulement, dans Aujourd’hui tant que l’horaire arrêté du jour est « À confirmer ». Marqué « horaire type · à confirmer par lieu »; il ne nourrit ni le compte à rebours ni l’export calendrier.
- Texte source : `tech-rider-schedule.md` (local, non publié). **À inclure à la prochaine régénération du PDF** du tour book.

## Horaire type — Mamer (10 déc. 2026)
- Mamer est un spectacle différent : `TOUR_DATA.techSchedules` contient deux modèles, « Chansons » (Vicence/Charleroi) et Mamer. Production affiche les deux; Aujourd’hui choisit le modèle selon la ville.
- 17 mars = montage Mamer (repos pour la plupart le jour, technique/production dès 9 h, balance/spacing 19 h–22 h); 18 mars = spectacle Mamer (représentation 20 h–21 h 15, démontage 21 h 15). Libellés traduits en français, marqués « horaire type — à confirmer ».
- Texte source : `tech-rider-mamer.md` (local, non publié).
