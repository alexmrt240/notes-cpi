# Notes CPI : contexte du projet

App web (PWA) de suivi de notes pour les élèves du CPI (Cycle Préparatoire Intégré) d'ONIRIS, à Nantes.
Propriétaire : Alexandre (compte GitHub `alexmrt240`), redoublant de CPI 1. Ses amis de CPI 2 l'utilisent aussi.
L'interface est entièrement en **français**, avec un ton familier (tutoiement).

## Hébergement et déploiement
- **Site :** https://alexmrt240.github.io/notes-cpi/, hébergé sur GitHub Pages (branche `main`, dossier racine).
- **Mise en ligne :** un push sur `main` publie le site en une ou deux minutes. C'est en ligne immédiatement pour tous les utilisateurs : teste avant de pousser.
- **Firebase :** projet `notes-cpi`, offre Spark gratuite. Il utilise Authentication (e-mail et mot de passe uniquement) et Firestore (région Europe).
- **Règles Firestore :** fichier `firestore.rules`. Pour les publier : `firebase deploy --only firestore:rules`. Il faut le CLI Firebase et `firebase login` fait par Alexandre.
- **Clé API web Firebase :** elle se trouve dans `index.html`. Elle est publique par conception. GitHub l'a signalée et l'alerte a été fermée en « won't fix ». Dans Google Cloud, elle est restreinte aux référents `https://alexmrt240.github.io/*` et `https://notes-cpi.firebaseapp.com/*`. Ne pas la révoquer ni la déplacer.
- **Domaines autorisés dans Firebase Auth :** `alexmrt240.github.io`.

## Fichiers
- `index.html` : toute l'app, en un seul fichier (HTML + CSS + JS en module). Le SDK Firebase 10.12.2 est chargé depuis gstatic en import dynamique.
- `manifest.webmanifest`, `icon-180.png` (apple-touch-icon), `icon-512.png` : écran d'accueil.
  Les icônes portent `?v=2` dans les liens pour forcer l'iPhone à les recharger. Incrémente ce numéro si tu changes d'icône.
- `firestore.rules`, `LISEZMOI.md` (guide de mise en ligne).

## Modèle de données
Il y a un document par utilisateur, `users/{uid}`, que seul cet utilisateur peut lire et écrire. Ses champs :
- `program` : `'CPI1'` ou `'CPI2'` ; `name` : le prénom.
- `grades` : `[{id, ec, t, n, s, c, d, at}]`. `ec` est le code de l'EC, `t` l'intitulé, `n` la note sur `s`, `c` le coefficient du DS, `d` la date au format `YYYY-MM-DD`, `at` l'horodatage.
- `upcoming` : `[{id, ec, t, d}]` (DS à venir).
- `ratt` : `{ueId: note}` (note de session 2, qui remplace la moyenne de l'UE).
- `kept` : `{ue: {ueId: true}, ec: {ecId: note}}` (redoublement : UE validées l'an dernier, EC conservés avec leur note).
- `debts` : `{ueId: {old, from, r}}` (dettes de CPI 1 repassées en CPI 2). `old` est la moyenne de l'UE l'an dernier (ou `null`), `from` le début de l'année scolaire : les notes de l'UE datées d'avant sont celles de l'an dernier et sont ignorées. `r` est la date du rattrapage de la dette (ou `null`), affichée dans l'Agenda tant qu'aucune note n'est entrée à cette date ou après.
- `todo` : `[{id, ec, t, d, done}]` (devoirs non notés). `done` est la date à laquelle le devoir a été coché, ou `null` s'il reste à faire.
- `updated` : un `serverTimestamp`.

Tout ce qui est lu passe par `clean()`, qui valide et nettoie les données. Les règles Firestore ne filtrent plus les champs, donc on peut en ajouter sans modifier les règles.

## Formations
Elles sont définies dans `PROGRAMS`, avec `CPI1_SEMS` (semestres 1 et 2) et `CPI2_SEMS` (semestres 3 et 4).
- Une UE s'écrit `{id, n, ects, tp, e (emoji), h (teinte), ecs: [{id, n, c}]}`.
- **Les identifiants d'UE et d'EC doivent être uniques entre toutes les formations.**
- `tp: true` signifie qu'il n'y a pas de session 2 (UE avec TP).
- Les tableaux officiels viennent des fichiers Word d'ONIRIS.

## Règles de calcul (confirmées par Alexandre)
- **Moyenne d'un EC :** moyenne des DS pondérée par leur coef (1 par défaut).
- **Moyenne d'une UE :** moyenne des EC pondérée par leurs coefs, avec compensation entre EC. Si elle atteint 10, les ECTS de l'UE sont acquis ; sinon, l'UE est en dette.
- **Rattrapage :** toute l'UE est repassée, sauf si elle a des TP. La note de session 2 remplace la moyenne de l'UE.
- **Moyenne du semestre et moyenne annuelle (onglet « Année ») :** pondérées par les ECTS. Alexandre ne veut **pas** de fonction d'objectifs : la moyenne générale compte peu dans la formation.
- **Redoublement :** une UE validée compte ses ECTS comme acquis et est exclue des moyennes. Un EC conservé utilise la note de l'an dernier à la place de ses DS.
- **Dettes (CPI 2 seulement) :** l'élève passé en CPI 2 repasse toute l'UE de CPI 1, en même temps que les CPI 1 : une UE du S1 s'affiche dans l'onglet S3, une UE du S2 dans l'onglet S4. La meilleure des deux moyennes d'UE (an dernier ou cette année) est gardée. Les dettes ne comptent **ni** dans les moyennes **ni** dans les ECTS de CPI 2.

## Fonctions existantes
- Inscription et connexion, mot de passe oublié, suppression du compte.
- Choix de la formation (CPI 1 ou CPI 2).
- Deux pages avec une barre en bas (`setPage`) : **Notes** (courbe, moyennes, dernières notes, UE, dettes) et **Agenda** (`renderAgenda` : devoirs en retard, puis devoirs et DS regroupés par jour, devoirs terminés, et DS passés tout en bas, pour toute l'année). Le bouton + ajoute une note côté Notes, un devoir ou un DS à venir côté Agenda. La pastille compte les devoirs en retard, pour aujourd'hui ou pour demain.
- Onglets S1/S2 (ou S3/S4) et Année.
- Courbe de la moyenne : interpolation monotone sur un axe en temps réel, avec un curseur jour par jour (`scrubDay`).
- Dernières notes, et DS à venir dans l'Agenda (avec compte à rebours).
- Fiche EC : simulateur « Et si… ? » et note nécessaire pour que l'UE atteigne 10.
- Fiche UE : rattrapage et « déjà validée ».
- Devoirs non notés : cochables dans l'Agenda, avec une liste repliée « Terminés » (recocher remet à faire), jamais comptée dans les moyennes.
- Feuille « Redoublement ».
- Feuille « Mes dettes » (CPI 2), section « Dettes de CPI 1 » et fiche de dette.
- Réglages : apparence (auto, clair, sombre), police (6 choix), taille du texte (zoom), export et import JSON.
- Recherche, annulation après suppression.
- « Enregistrer et ajouter une autre », date du DS mémorisée pendant la saisie.

## Points délicats (ne pas casser)
- **Synchronisation dans `startUser()` et `commit()` :**
  - `localDirty` : on ignore les instantanés du serveur pendant qu'une écriture locale attend son envoi (délai de 350 ms), sinon la note précédente est écrasée.
  - `known` : on ne fait jamais `setDoc` avant de connaître le contenu du document distant, sinon on risque d'écraser les notes d'un utilisateur qui se connecte hors ligne sur un nouvel appareil.
  - Si le serveur ne répond pas, l'app s'ouvre quand même au bout de 6 secondes avec un message. C'était le correctif d'un écran figé à l'inscription.
- **Firestore** est initialisé avec `persistentLocalCache` et `experimentalAutoDetectLongPolling`, avec un repli sur `memoryLocalCache`.
- **Thème :** l'attribut `data-mode` sur `<html>` prime sur `data-theme`. Les couleurs utilisent `light-dark()`.
- **Mode démo :** si la clé API ne commence pas par `AIza`, l'app fonctionne en local (localStorage), ce qui est pratique pour tester sans Firebase.
- **Données saisies par les utilisateurs :** toujours échappées avec `esc()` avant d'être insérées dans du HTML.

## Tester
Sers le dossier en local (`python3 -m http.server`) et ouvre-le avec une clé de test, ou en mode démo. Vérifie les moyennes à la main sur quelques notes. Teste sur une largeur de 390 px (iPhone) et de 1280 px (Mac), en clair et en sombre. Les champs de date s'affichent différemment dans Safari sur iPhone : vérifie-les dans le simulateur iOS.
