# Esthétique

## Esthétique — Gyroforce

Cette section présente la direction artistique, l'interface utilisateur, les concepts visuels, l'intégration graphique dans Unity ainsi que l'environnement sonore du projet Gyroforce.

## Nathan Simon

### 1. Direction artistique

Gyroforce adopte une direction artistique **3D low poly**.

Les environnements et les objets utilisent un style low-poly, des textures stylisées et des couleurs contrastées. L'ensemble doit conserver une apparence cohérente entre les différentes cartes et les éléments du jeu.

**Palette de couleurs**

| Couleur | Utilisation                           |
| ------- | ------------------------------------- |
| Vert    | Environnement de forêt montagneuse    |
| Brun    | Chemins de terre et éléments naturels |
| Bleu    | Équipe bleue et éléments d'interface  |
| Rouge   | Équipe rouge et éléments d'alerte     |
| Jaune   | Accélération et pouvoirs              |
| Violet  | Effets spéciaux et pouvoirs           |

### 2. Concept art

Le concept art permet de définir l'apparence des différents éléments visuels avant leur modélisation et leur intégration dans Unity.

## **Carte 1 — Forêt montagneuse**

Ambiance : une forêt montagneuse colorée entourée de grands sapins, de montagnes rocheuses et de collines verdoyantes. Un parcours de terre traverse l'environnement en descendant. Le chemin présente des traces de pneus, des flaques de boue, etc.

**Éléments visuels :**

- Grands sapins et arbres morts dispersés dans la forêt.
- Montagnes rocheuses et collines verdoyantes en arrière-plan.
- Parcours descendant en terre avec des traces de pneus et des flaques de boue.
- Rochers, fleurs et petites plantes qui bordent le parcours.
- Bulles de pouvoir lumineuses avec des points d'interrogation.

**Couleurs dominantes :** vert, brun, gris et bleu pâle.

<img alt="foret" src="https://github.com/user-attachments/assets/a65aef06-9c9e-4296-855a-0f6183626f2c" />

<img alt="foret_2" src="https://github.com/user-attachments/assets/ed888ced-090f-4dcf-ad5f-c2cbc05500fe" />
<img alt="foret_3" src="https://github.com/user-attachments/assets/cc1f9b57-1d70-4e2c-9852-476916baffdd" />

### **Parcours**

<img alt="map" src="https://github.com/user-attachments/assets/dea5c34e-bee6-4793-b78d-0aba8bce482e" />

## **Le traîneau**

Le traîneau possède un design low poly simple. Il est conçu pour accueillir quatre joueurs et possède une structure principalement composée de bois et de pièces métalliques. Des patins permettent son déplacement sur les différentes surfaces.

Quelques éléments technologiques, comme des bonbonnes de gaz à l'arrière et de petits indicateurs lumineux.

<img alt="traineaux_2" src="https://github.com/user-attachments/assets/9e586b18-927b-4227-b14d-1d4b257b7bd2" />
<img alt="traineaux" src="https://github.com/user-attachments/assets/6aeed34f-1bfc-4cc4-b1f4-0c58b4a9d0bd" />
<img alt="traineaux_3" src="https://github.com/user-attachments/assets/359ac8b9-6136-42df-8566-0fdcce77650d" />

## **Les Personnages**

Les personnages son en low poly simple et avec des couleurs simples de veste.

<img alt="perso_3" src="https://github.com/user-attachments/assets/8d274f5d-9931-4db6-b848-81c456f257ce" />
<img alt="perso_2" src="https://github.com/user-attachments/assets/52d7e60f-4dbc-4ca7-9f6c-128f57bd3bf3" />
<img alt="perso" src="https://github.com/user-attachments/assets/ac61592f-009f-4c54-a2e2-bc4c13e54fd3" />

## **Les pouvoirs**

Chaque pouvoir possède une identité visuelle distincte afin que les joueurs puissent rapidement comprendre son effet.

| Pouvoir      | Identité visuelle |
| ------------ | ----------------- |
| Accélération | Éclair jaune      |
| Protection   | Bulle bleue       |
| Tornade      | Tourbillon orange |

Les pouvoirs utilisent des couleurs vives, des formes simples et des effets lumineux afin d'être facilement reconnaissables pendant la course.

### 3. Démonstration d'intégration

Cette étape consiste à démontrer comment les différents éléments esthétiques sont intégrés dans le moteur de jeu Unity.

| Élément               | Méthode d'intégration                |
| --------------------- | ------------------------------------ |
| Environnements        | Modèles 3D, textures et matériaux    |
| Traîneau              | Modèle 3D et animations              |
| Interface utilisateur | Canvas, TextMeshPro et images        |
| Pouvoirs              | Particules, animations et icônes     |
| Éclairage             | Directional Light et effets lumineux |
| Ambiance sonore       | Audio Source et Audio Mixer          |

**Exemple d'intégration d'un pouvoir**

Lorsqu'un joueur récupère un pouvoir :

- Une animation apparaît autour du traîneau.
- Une icône s'affiche dans l'interface du joueur concerné.
- Un effet visuel accompagne l'activation du pouvoir.
- Un son spécifique est joué.

### 4. Soundboard — Ambiances et effets sonores

L'environnement sonore contribue à renforcer l'impression de vitesse, de compétition et de chaos. Le Soundboard est divisé en deux catégories : les ambiances sonores et les effets sonores ponctuels.

**Ambiances sonores**

| Son                  | Utilisation                               |
| -------------------- | ----------------------------------------- |
| Musique de jungle    | Pendant la course sur la carte forestière |
| Musique hivernale    | Pendant la course sur la carte enneigée   |
| Vent                 | Ambiance générale du parcours             |
| Eau et cascades      | Ambiance de la forêt                      |
| Vent glacial         | Ambiance de la carte enneigée             |
| Craquements de glace | Ambiance des zones glacées                |

**Effets sonores ponctuels**

| Son                     | Déclencheur                       |
| ----------------------- | --------------------------------- |
| Cloche de départ        | Début de la course                |
| Accélération            | Utilisation du pouvoir            |
| Glissade                | Virage ou déplacement brusque     |
| Collision               | Contact avec un obstacle          |
| Obtention d'un pouvoir  | Récupération d'un pouvoir         |
| Activation d'un pouvoir | Utilisation d'un pouvoir          |
| Explosion               | Déclenchement d'un effet explosif |
| Victoire                | Fin de la course gagnée           |
| Défaite                 | Fin de la course perdue           |

**Intégration sonore dans Unity**

Les sons seront intégrés à l'aide des composants Audio Source et Audio Mixer.

L'Audio Mixer permettra de séparer et de contrôler différents groupes sonores :

**Extraits sonores**

#### Scénario 2 — Course

#### Vent — Action

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\actions (sons Nathan)\SON_VITESSE_2_VENT.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Accélération — Action

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\actions (sons Nathan)\SON_VITESSE_1_ACCELERATION.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Traîneau glisse sur l'arctique — Action

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\actions (sons Nathan)\SON_FROTTEMENT_ARCTIQUE.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Traîneau glisse sur la jungle — Action

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\actions (sons Nathan)\SON_FROTTEMENT_JUNGLE.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Power-up — Action

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\actions (sons Nathan)\DÉCLENCHER_POUVOIR.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Collision — Automatisation

<audio controls preload="metadata" src="esthetique\medias\audio\scénario 2\automatisations\COLLISION_NATHAN.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

## Christian Mendoza

### 1. Interface utilisateur (IU)

L'interface utilisateur doit être simple, lisible et accessible aux huit joueurs simultanément. Puisque tout le monde partage le même écran, les informations importantes doivent être facilement repérables.

**Éléments de l'interface**

| Élément                    | Fonction                                       |
| -------------------------- | ---------------------------------------------- |
| Identification des équipes | Distinguer les deux équipes adverses           |
| Barre de progression       | Afficher l'avancement de chaque équipe         |
| Compteur de vitesse        | Indiquer la vitesse du traîneau                |
| Numéros des joueurs        | Identifier les quatre joueurs de chaque équipe |
| Icônes des pouvoirs        | Afficher les pouvoirs obtenus                  |
| Compte à rebours           | Préparer les joueurs au départ                 |
| Indicateur d'accélération  | Montrer la puissance d'accélération collective |

**Écrans principaux**

### **Écran d'accueil**
- Écran d'accueil : Présentation du logo Gyroforce et accès au jeu.

![Écran d'accueil (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_1.png)

![Écran d'accueil (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_2.png)

### **Écran de sélection**
- Écran de sélection : Choix de l'équipe et de la place dans le traîneau.

![Écran de sélection (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_3.png)

![Écran de sélection (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_4.png)

### **Écran d'annonce de la carte**
- Écran d'annonce de la carte : Révélation du circuit choisi aléatoirement avant le début de la course.

![Écran d'annonce de la carte (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_5.png)

![Écran d'annonce de la carte (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_6.png)

### **Écran d'attente**
- Écran d'attente : Indication des joueurs prêts à commencer.

![Écran d'attente (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_7.png)

![Écran d'attente (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_8.png)

### **Écran de course**
- Écran de course : Affichage des informations essentielles pendant la partie.

![Écran de course (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_9.png)

![Écran de course (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_10.png)

### **Écran de résultats**
- Écran de résultats : Présentation de l'équipe gagnante et du résultat de la course.

![Écran de résultats (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_11.png)

![Écran de résultats (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_12.png)

### **Extraits sonores (IU)**

#### Scénario 1 — Menu

##### Confirmation de menu — Action

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 1/actions/SFX_CONFIRMATION_MENU.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Annulation de choix — Action

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 1/actions/SON_ANNULATION_CHOIX.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Sélection — Action

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 1/actions/SON_SELECTION.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Musique du menu principal — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 1/automatisations/BGM_MENU_PRINCIPAL.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Validation — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 1/automatisations/SFX_VALIDATION.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Scénario 2 — Course

##### Musique de course — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 2/automatisations/BGM_COURSE.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Collision — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 2/automatisations/COLLISION_CRISTIAN.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Signal de départ — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 2/automatisations/SIGNAL_DEPART.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Obtention d'un pouvoir — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 2/automatisations/TIRAGE_OBTENTION_POUVOIR.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Victoire — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 2/automatisations/VICTOIRE.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Scénario 3 — Fin de course

##### Musique de fin de course — Automatisation

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 3/automatisations/BGM_FIN_COURSE.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Validation — Action

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 3/actions/SFX_VALIDATION.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

##### Annulation de choix — Action

<audio controls preload="metadata" src="esthetique/medias/audio/scénario 3/actions/SON_ANNULATION_CHOIX.mp3">Votre navigateur ne prend pas en charge la lecture audio.</audio>

_Le GML a été utilisé dans le but de séparer et organiser les sons uniquement_
