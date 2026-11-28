# schule-apps

Petites applications web pour la classe (HTML, CSS et JavaScript dans un seul fichier, sans ressource externe).

| Application | Adresse |
|---|---|
| Carnet de classe | `carnet-de-classe/` |

## Données et confidentialité
- Aucune donnée d'élève dans ce dépôt, ni sur un serveur ou un cloud.
- Données chiffrées dans le navigateur : AES-256-GCM, clé dérivée du mot de passe de l'utilisateur (PBKDF2-SHA256, 600 000 itérations).
- Synchro entre appareils : PeerJS (serveur de signalisation `yam-iamax.onrender.com`) + relais TURN Metered. Les données passent d'appareil à appareil, chiffrées avec le mot de passe avant l'envoi.
- Aucun outil de mesure d'audience. Une règle CSP n'autorise que les appels réseau de la synchro.
- Les sauvegardes (`.carnet`, `.json`), exports (`.csv`) et PDF ne doivent jamais être ajoutés ici (voir `.gitignore`).

## Publication
GitHub Pages : branche `main`, dossier `/ (root)`.

## Ajouter une application
Créer un dossier `nom-de-l-appli/` contenant un `index.html`, puis l'ajouter à la liste de `index.html` à la racine.
