# Running Paris 2027

## Déploiement GitHub Pages
1. Sur https://github.com/new, créer un dépôt public nommé `running-paris-2027`.
2. Décompresser le ZIP. Dans le dépôt, choisir Add file > Upload files. Déposer les fichiers du dossier directement à la racine (index.html doit être à la racine). Commit changes.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch. Branch: main, dossier / (root). Save.
4. Attendre la publication et ouvrir le lien affiché dans Settings > Pages (habituellement https://VOTRE-PSEUDO.github.io/running-paris-2027/).
5. Sur iPhone, ouvrir ce lien dans Safari > Partager > Sur l’écran d’accueil > Ajouter (activer Ouvrir comme app web si proposé).
6. Ouvrir l’application en ligne une première fois pour mettre en cache les fichiers. Tester ensuite en mode avion.

## Données et limites
Les validations et le journal sont stockés localement sur l’appareil. Export JSON dans Suivi ; restaurer via le même écran. Une suppression des données du navigateur peut les effacer. Aucun compte, serveur, Strava ou notification push. Les chronomètres fonctionnent à l’écran ; aucune alarme garantie en arrière-plan ou écran verrouillé. Le code est public sur GitHub mais le journal local n’est pas envoyé à GitHub.

Date de course supposée : 7 mars 2027, à confirmer. Le programme conserve les 14 semaines et les durées convenues. Récupération entre blocs : 3 minutes. Adapter les séances intenses à la récupération.

## Test local
Depuis le dossier : `python -m http.server 8000`, puis http://localhost:8000. Ne pas ouvrir index.html directement pour tester le mode hors ligne. Pour mettre à jour le cache, incrémenter CACHE dans sw.js avant de republier.
