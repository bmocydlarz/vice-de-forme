# Vice de forme

Parie sur tes amis, construis ta tour. Jeu en ligne de 2 à 8 joueurs, chacun sur son téléphone, avec un code de salle.

Tout tient dans `index.html` : pas de serveur, pas de compte, pas d'installation.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt **public**, par exemple `vice-de-forme`.
2. **Add file > Upload files** : envoie `index.html` et `README.md`, puis **Commit changes**.
3. **Settings > Pages** : source **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, le jeu est sur `https://TON-PSEUDO.github.io/vice-de-forme/`.

## Jouer

1. Un joueur choisit **Créer une salle** et obtient un code de 5 lettres.
2. Il partage le lien ou le code.
3. À partir de 2 joueurs, il lance la partie. **Ajouter un bot** permet de tester seul.

**L'hôte doit garder le jeu affiché** : son appareil fait tourner la partie. S'il recharge la page, elle reprend où elle en était.

## Modifier le jeu

Dans `index.html` :

- `RÉGLAGES` : argent, multiplicateurs, prix des étages, difficulté de la grue, temps par étape.
- `const Q` : questions, par thème puis par niveau. La bonne réponse est toujours la première.
- `const PERSO` : cartes Perso, avec deux choix.

## Comment ça marche

Même réseau que « Ça part en sauce » : deux relais MQTT publics et gratuits (EMQX et HiveMQ), sans garantie de service. Les messages sont chiffrés avec une clé tirée du code de la salle, ce qui suffit pour un jeu mais pas pour des données sensibles.

Pour ton propre relais, ajoute `?relais=wss://ton-serveur/mqtt` à l'adresse.

La ville 3D utilise three.js (licence MIT), chargé depuis cdnjs.
