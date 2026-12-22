# MYLA TV

Application pour piloter CineRegal sur Fire OS, Android TV et Google TV avec une télécommande.

**Dernière version : 2.7.8**

[Télécharger directement l’APK](https://cmp-al-1.github.io/cineregal-tv-download/MYLA-TV.apk) — aucun compte GitHub nécessaire.

[Voir la release et sa somme SHA-256](https://github.com/cmp-al-1/cineregal-tv-download/releases/latest).

## Nouveautés 2.7.8

**« La vidéo ne se charge pas » corrigé.** Pour certains titres dont le premier serveur est en panne (erreur 502) alors que leurs relais fonctionnent — Avengers : Doomsday par exemple — l'application bascule maintenant toute seule sur un relais qui marche, sans que vous ayez à cliquer quoi que ce soit.

## Nouveautés 2.7.4 → 2.7.7

**Zéro pub sur tout le catalogue.** La lecture démarre directement, sans les 4 pubs d'entracte, pour les films, les séries et les animes — y compris à la réouverture d'un titre déjà vu. Les titres au source différée passent l'entracte avec un seul captcha au lieu de 4 pubs, et le lecteur ne reste plus figé en pause. Si le site change de structure ou qu'un flux est indisponible, l'application revient automatiquement au parcours publicitaire existant — sans blocage.

**Correction 2.7.5.** Un écran noir pouvait apparaître à la seconde ouverture d'un titre déjà lu ; le lecteur du site est maintenant utilisé en priorité, et un flux servi sans image vidéo bascule seul sur le parcours publicitaire automatisé.

**Site EmberTV.** Le menu, le catalogue, les fiches, les saisons, les épisodes et la recherche suivent le nouveau site `embertv.site` (annoncé par `embertv.live`). La carte « Reprendre », le suivi de lecture et le panneau du lecteur restent disponibles.

## Nouveautés 2.7.0

**Navigation fiable (2.7).** Maintenir Bas ou Haut ne bloque plus la sélection, dans le menu comme sur l’accueil, et toutes les affiches s’affichent.

**Nouvel accueil.** Une grande carte **Reprendre** relance la dernière lecture à sa position ; si l’épisode était terminé, elle propose directement l’**épisode suivant**, avec « Voir la fiche » à côté.

**Recommandations par genre.** Action, Comédie, Drame, Horreur, Thriller, Science-Fiction, Animation et Romance, films et séries mélangés, en rangées qui défilent avec la télécommande. Les sections de l’accueil du site restent affichées ensuite.

Les fonctions précédentes restent disponibles : Ma liste sans compte, suivi des épisodes et des saisons, panneau du lecteur (Haut/Bas), Retour qui met en pause, touche du menu personnalisable, adresse active lue depuis [embertv.live](https://embertv.live/).

## Mises à jour depuis 1.10.0

- Mises à jour par fichiers HTTPS directs, avec miroir de secours et releases classiques en dernier recours.
- Fichiers contrôlés avant publication et après téléchargement : taille, SHA-256, package, version et signature.
- Vérifier maintenant ouvre l’installation système lorsqu’un APK est prêt. Annuler conserve le fichier et permet de réessayer.
- Diagnostic conservé par étape et bouton rendu après un échec ; une erreur du catalogue ne ferme plus le menu des mises à jour.
- Une réponse ancienne du serveur principal est confrontée au miroir avant d’annoncer que l’app est à jour.

Les adaptations TV précédentes sont conservées : en-tête et footer masqués, recherche et filtres compacts, fiches sur un écran, synopsis avec Voir plus, épisodes séparés, commandes du lecteur et avance accélérée, attente MYLA et étapes avant lecture. La validation normale du site reste requise.

Le mécanisme de mise à jour HTTPS a également été vérifié lors des versions précédentes sur Android TV 14 et Android TV 11, avec intégrité des APK et conservation des données. Les tests sur émulateur ne certifient pas les appareils Fire OS/TCL physiques.

## Installation et mises à jour

Télécharger l’APK avec Downloader ou un navigateur sur la TV et l’installer par-dessus MYLA TV. Package, signature et nom du fichier restent identiques aux anciennes versions CineRegal TV pour conserver les données. Autoriser la source d’installation si le système le demande.

Si une ancienne version, notamment 1.7.0, affiche « Vérifie Internet » et ne parvient pas à se mettre à jour, utiliser le lien direct ci-dessus et installer cet APK manuellement pour bénéficier du mécanisme corrigé. Depuis 1.10, le parcours normal utilise un petit manifeste HTTPS et un miroir sans API ni redirection de release. Les tentatives sont bornées et les erreurs de réseau, sécurité, HTTP, stockage et validation sont distinctes.

Chaque release stable déclenche la vérification de l’APK, sa publication statique et le contrôle des deux téléchargements anonymes. Les deux sources restent hébergées par GitHub : une panne générale peut affecter les deux.

Les nouvelles releases stables sont recherchées pendant l’utilisation et téléchargées automatiquement, avec installation hors lecture. Android/Fire OS ou sa protection système peut imposer une confirmation. Réglages et aide → Mises à jour permet une vérification manuelle.

## Télécommande

Catalogue : flèches pour sélectionner, OK pour ouvrir. Film/épisode : OK pour lecture/pause ; Gauche/Bas pour reculer, Droite/Haut pour avancer. Maintenir accélère le déplacement. Menu ouvre les options et Commandes du lecteur rend accessibles les épisodes et le plein écran. Retour ferme le clavier ou une liste et revient. Appui long sur OK pour le curseur. Quitter l’application se trouve dans le menu.

## Compatibilité

APK universel installable sur Android/Fire OS API 21+ avec un WebView suffisamment récent pour le site, y compris les TCL sous Android TV/Google TV. Un moteur trop ancien, notamment WebView 90, doit être mis à jour. Les DRM, codecs et lecteurs externes dépendent de l’appareil. Vega OS utilise un autre format et ne peut pas installer cet APK.

Le site, les comptes et les contenus restent fournis par CineRegal. Le filtrage d’une régie externe observée peut nécessiter une adaptation si elle change de domaine.
