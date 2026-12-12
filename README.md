# Rollventure

## Réalisé par :

- **Siham Jdira**
- **Imane Ait-Mouh**


## 1. Présentation du projet

**Rollventure** est un jeu de plateau en 3D jouable dans un navigateur. Les joueurs lancent un dé, parcourent un plateau de 30 cases et résolvent des quiz, des défis et des événements représentés par des cartes interactives.

Ce projet a été réalisé à l’**ENSAM Casablanca** dans le cadre du module **Développement WebGL**, pour l’année universitaire **2026–2027**.

## 2. Fonctionnalités

### Modes de jeu

- **Solo** : une personne joue contre le défi du plateau.
- **2 joueurs** : deux personnes jouent à tour de rôle sur le même plateau.
- Menu principal, menu de pause accessible avec `Échap`, consultation des règles et écran de fin permettant de relancer une partie.

### Plateau et déplacements

- Plateau composé de **30 cases**, réparties en trois zones de difficulté de 10 cases.
- Dé virtuel à six faces, lancé en cliquant dessus. Le pion avance case par case et ne dépasse pas la case finale.
- Cases **quiz**, **défi**, **bonus**, **piège**, **portail** et **checkpoint**, en plus des cases de départ, normales et finale.
- Checkpoints aux cases **10 et 20** : ils sont activés lorsqu’un joueur les atteint ou passe dessus.
- Portails : la case 17 mène à la case 19 et la case 26 à la case 29. L’arrivée par portail ne déclenche pas l’événement de la case de destination.

### Quiz et défis

- Quiz à quatre propositions ; les questions et l’ordre des réponses sont mélangés. Les questions sont choisies selon la zone et ne sont pas répétées avant épuisement du lot de cette zone.
- Trois mini-jeux de défi, tirés au hasard sans répéter deux fois de suite le même :
  - **Cristaux** : mémoriser puis reproduire une séquence de cristaux.
  - **Puzzle coulissant** : remettre les cases numérotées en ordre avant la fin du compte à rebours.
  - **Jeu de mémoire** : retrouver les paires de formes en respectant le nombre d’erreurs autorisées.
- Les paramètres augmentent selon la zone :

| Zone | Cristaux à reproduire | Puzzle coulissant | Jeu de mémoire |
|---|---:|---|---|
| 1 — cases 1 à 10 | 4 éléments | 3 × 3, 70 s | 4 paires, 5 erreurs autorisées |
| 2 — cases 11 à 20 | 6 éléments | 3 × 3, 50 s | 5 paires, 5 erreurs autorisées |
| 3 — cases 21 à 30 | 8 éléments | 4 × 4, 60 s | 6 paires, 4 erreurs autorisées |

### Bonus, dangers et victoire

- Réussir un quiz ou un défi déclenche une carte bonus ; échouer déclenche une carte danger. Les cases bonus et piège déclenchent directement leur carte correspondante.
- **Bonus** : avancer jusqu’à trois cases (sans atteindre la case finale par cet effet), rejouer immédiatement en mode deux joueurs, doubler le prochain lancer ou ne recevoir aucun bonus.
- **Danger** : reculer jusqu’à trois cases sans dépasser le dernier checkpoint, passer le prochain tour en mode deux joueurs, réduire de moitié le prochain lancer (arrondi au supérieur, minimum 1), retourner au checkpoint ou ne subir aucun effet.
- Pour gagner, il faut réussir le défi difficile de la case 30. En solo, trois échecs à ce défi entraînent la défaite. En mode deux joueurs, le premier à le réussir gagne.

## 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| HTML5 | Point d’entrée et chargement de l’application |
| CSS3 | Mise en page plein écran du conteneur WebGL |
| JavaScript (modules ES) | Logique du jeu, données, interface et animations |
| Three.js **0.160.0** | Scène 3D, rendu WebGL, géométries, matériaux et objets |
| Modules complémentaires Three.js | `OrbitControls`, `RoundedBoxGeometry`, `FontLoader` et `TextGeometry` |
| Police JSON locale | Création des textes en 3D, chargée depuis `assets/fonts/` |

Three.js et ses modules sont chargés depuis **jsDelivr** au moyen d’une import map définie dans `index.html`. Aucun gestionnaire de paquets ni manifeste npm n’est fourni dans le projet.

## 4. Concepts Three.js

- **Scène et rendu** : `Scene`, `WebGLRenderer` avec anticrénelage, pixel ratio limité à 2, tone mapping ACES et redimensionnement à la fenêtre.
- **Caméra** : caméra perspective contrôlée par `OrbitControls`, avec amortissement, limites de distance et d’angle, et déplacement panoramique désactivé.
- **Géométries** : boîtes et boîtes arrondies, cylindres, sphères, tores, octaèdres, plans, géométries extrudées, `LatheGeometry` pour les pions et `TextGeometry` pour les textes.
- **Matériaux et éclairage** : matériaux `MeshStandardMaterial`, `MeshPhongMaterial`, `MeshBasicMaterial` et `ShadowMaterial`, associés à des lumières hémisphérique, directionnelle et ponctuelle.
- **Ombres** : ombres portées et reçues, avec une lumière directionnelle et un sol utilisant `ShadowMaterial`.
- **Interactions** : `Raycaster` pour détecter les clics et survols des objets 3D ; glisser la souris permet d’orbiter autour du plateau. `Échap` ouvre le menu de pause.
- **Animations** : boucle de rendu `requestAnimationFrame` et gestion centralisée des animations, notamment pour le dé, les déplacements des pions, les cartes, les portails et les interfaces.
- **Objets composés** : scènes regroupées avec `Group`, cartes retournables, symboles et textes extrudés, ainsi que des géométries et matériaux partagés lorsque pertinent.

## 5. Installation et lancement

### Prérequis

- Git
- Visual Studio Code
- Un navigateur compatible WebGL
- Une connexion Internet pour charger Three.js et ses modules depuis jsDelivr
- L’extension **Live Server** dans Visual Studio Code, afin de servir les modules et la police locale via HTTP

### Étapes

Clonez le dépôt, puis ouvrez son dossier dans Visual Studio Code :

```bash
git clone https://github.com/JdiraSiham/Projet-WebGL.git
cd Projet-WebGL
code .
```

Dans Visual Studio Code, ouvrez `index.html` et lancez **Open with Live Server** (clic droit sur le fichier ou commande de la palette). L’application s’ouvre alors dans le navigateur.

> N’ouvrez pas directement `index.html` avec le protocole `file://` : le projet utilise des modules ES et charge une police depuis un fichier local.

## 6. Structure du projet

| Chemin | Rôle |
|---|---|
| `index.html` | Document HTML, import map Three.js et chargement de `js/main.js` |
| `css/style.css` | Styles de la page et du conteneur de rendu |
| `js/main.js` | Point d’entrée : création et initialisation du jeu |
| `js/core/` | Orchestration de la partie, état du jeu, scène et caméra |
| `js/data/` | Configuration des cases, questions et règles de génération des défis |
| `js/entities/` | Pions des joueurs et dé 3D |
| `js/systems/` | Règles, tours, événements, entrées utilisateur, questions et animations |
| `js/world/` | Plateau, cases, environnement, matériaux et symboles |
| `js/cards/` | Cartes d’événement et composants 3D des mini-jeux |
| `js/ui/` | Menus, règles, écran de fin et création des textes 3D |
| `assets/fonts/` | Police 3D au format JSON et fichiers d’information/licence associés |
