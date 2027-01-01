# Vice de forme

Parie sur tes amis, construis ta tour. Jeu en ligne de 2 à 8 joueurs, chacun sur son téléphone, avec un code de salle.

Le jeu tient dans `index.html`, les questions dans `questions.js` : pas de serveur, pas de compte, pas d'installation.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt **public**, par exemple `vice-de-forme`.
2. **Add file > Upload files** : envoie `index.html`, `questions.js` et `README.md`, puis **Commit changes**.
3. **Settings > Pages** : source **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, le jeu est sur `https://TON-PSEUDO.github.io/vice-de-forme/`.

## Jouer

1. Un joueur choisit **Créer une salle** et obtient un code de 5 lettres.
2. Il partage le lien ou le code.
3. À partir de 2 joueurs, il lance la partie. **Ajouter un bot** permet de tester seul.

**L'hôte doit garder le jeu affiché** : son appareil fait tourner la partie. S'il recharge la page, elle reprend où elle en était.

## Les deux modes

- **Famille** : tout public, sans les questions adultes ni les sujets trop pointus.
- **Épicé (18 ans et plus)** : toutes les questions, plus des questions coquines et des cartes Perso épicées.

L'hôte choisit dans la salle, avant de lancer.

## Les villes

Le pays vient du fuseau horaire du téléphone, sans demander la localisation. La tour de chaque joueur prend le style de son pays, et le quartier autour suit le pays du téléphone qui regarde. On peut choisir un autre style à l'accueil. Le pays choisi ou détecté est envoyé aux autres joueurs de la salle.

## Modifier le jeu

- `const PAYS`, `const FUSEAUX` et `const DECO` : pays, fuseaux horaires et styles d'architecture.

Dans `index.html` :

- `RÉGLAGES` : argent, multiplicateurs, prix des étages, difficulté de la grue, temps par étape.
- `const Q` : nos questions maison, par thème puis par niveau. La bonne réponse est toujours la première.
- `const PERSO` : cartes Perso, avec deux choix.

## Comment ça marche

Même réseau que « Ça part en sauce » : deux relais MQTT publics et gratuits (EMQX et HiveMQ), sans garantie de service. Les messages sont chiffrés avec une clé tirée du code de la salle, ce qui suffit pour un jeu mais pas pour des données sensibles.

Pour ton propre relais, ajoute `?relais=wss://ton-serveur/mqtt` à l'adresse.

La ville 3D utilise three.js (licence MIT), chargé depuis cdnjs.

## Questions

`questions.js` contient une sélection de plus de 6 800 questions tirées d'[OpenQuizzDB](https://www.openquizzdb.org), de Philippe Bresoux et d'autres rédacteurs (Catherine De Smeytere, Alexandre Verfaillie, Damien Moreau, Edouard Swit, Nicolas Humbert, Gérard Le Bras, Geremia Fortunato, Corentin Declercq), via la [copie GitHub de Zeuh](https://github.com/Zeuh/OpenQuizzDB).

Ce fichier est sous licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) : garde cette mention, et partage tes versions modifiées du fichier sous la même licence. Modifications faites : sélection, regroupement de thèmes, corrections d'accents et mise en forme.
