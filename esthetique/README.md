# Esthétique

## 🎨 Esthétique — Gyroforce

Cette section présente la direction artistique, l'interface utilisateur, les concepts visuels, l'intégration graphique dans Unity ainsi que l'environnement sonore du projet Gyroforce.

## Nathan Simon 

### 1. Direction artistique

Gyroforce adopte une direction artistique **3D cartoon stylisée, inspirée des jeux de course arcade**. L'objectif est de créer un univers coloré, humoristique et dynamique dans lequel les joueurs peuvent facilement reconnaître les différents éléments du jeu.

Les environnements et les objets utilisent un style low-poly avec des formes légèrement exagérées, des textures stylisées et des couleurs contrastées. L'ensemble doit conserver une apparence cohérente entre les différentes cartes et les éléments du jeu.

**Les principales caractéristiques visuelles sont :**

- Des couleurs vives et contrastées.
- Des formes arrondies et légèrement exagérées.
- Des modèles 3D stylisés de type low-poly.
- Des textures peintes et des matériaux simples.
- Des environnements naturels riches en détails.
- Des obstacles originaux et humoristiques.
- Des animations dynamiques.
- Des effets visuels lors de l'utilisation des pouvoirs.

**Palette de couleurs**

| Couleur | Utilisation |
|---|---|
| Vert | Environnement de forêt montagneuse |
| Brun | Chemins de terre et éléments naturels |
| Blanc et bleu pâle | Environnement enneigé |
| Turquoise | Glace et éléments lumineux |
| Bleu | Équipe bleue et éléments d'interface |
| Rouge | Équipe rouge et éléments d'alerte |
| Jaune | Accélération et pouvoirs |
| Violet | Effets spéciaux et pouvoirs |

### 2. Concept art

Le concept art permet de définir l'apparence des différents éléments visuels avant leur modélisation et leur intégration dans Unity.

## **Carte 1 — Forêt montagneuse**

Ambiance : une forêt montagneuse colorée entourée de grands sapins, de montagnes rocheuses et de collines verdoyantes. Un parcours de terre traverse l'environnement en descendant vers l'avant-plan. Le chemin présente des traces de pneus, des flaques de boue et différents éléments à découvrir pendant la course.

**Éléments visuels :**

- Grands sapins et arbres morts dispersés dans la forêt.
- Montagnes rocheuses et collines verdoyantes en arrière-plan.
- Parcours descendant en terre avec des traces de pneus et des flaques de boue.
- Rochers, fleurs et petites plantes qui bordent le parcours.
- Bulles de pouvoir lumineuses avec des points d'interrogation.
- Végétation dense et éléments naturels stylisés.

**Couleurs dominantes :** vert, brun, gris et bleu pâle.

<img width="1920" alt="Concept art de la forêt montagneuse" src="https://github.com/user-attachments/assets/425704c5-6fe4-4789-9416-95ed60e6c686" />

## **Carte 2 — Montagne enneigée**

Ambiance : un environnement hivernal coloré composé de grandes montagnes enneigées, de sapins et de formations glacées. Le parcours descend à travers les montagnes et propose différentes zones de glissade ainsi que des obstacles surprenants.

**Éléments visuels :**

- Grandes montagnes rocheuses recouvertes de neige.
- Sapins enneigés.
- Pentes glacées et zones de glissade.
- Igloos et petits chalets.
- Bonhommes de neige.
- Blocs de glace et obstacles.
- Effets de vent et de tempête de neige.

**Couleurs dominantes :** blanc, bleu pâle et turquoise.

<img width="1672" alt="Concept art de la montagne enneigée" src="https://github.com/user-attachments/assets/8139e0ef-e0c1-4e5b-baeb-d1620db7d4e2" />

## **Le traîneau**

Le traîneau possède un design cartoon simple et reconnaissable. Il est conçu pour accueillir quatre joueurs et possède une structure principalement composée de bois et de pièces métalliques. Des patins permettent son déplacement sur les différentes surfaces.

Quelques éléments technologiques, comme des bonbonnes de gaz à l'arrière et de petits indicateurs lumineux, ajoutent une touche originale au design sans surcharger son apparence.

Son style doit rester cohérent avec l'univers humoristique et coloré de Gyroforce ainsi qu'avec les deux environnements.

<img width="1672" alt="Concept art du traîneau quatre places" src="https://github.com/user-attachments/assets/31c615af-c76d-475d-819a-688734963f40" />

## **Les pouvoirs**

Chaque pouvoir possède une identité visuelle distincte afin que les joueurs puissent rapidement comprendre son effet.

| Pouvoir | Identité visuelle |
|---|---|
| Accélération | Éclair jaune |
| Protection | Bulle bleue |
| Tornade | Tourbillon orange |

Les pouvoirs utilisent des couleurs vives, des formes simples et des effets lumineux afin d'être facilement reconnaissables pendant la course.

### 3. Démonstration d'intégration

Cette étape consiste à démontrer comment les différents éléments esthétiques sont intégrés dans le moteur de jeu Unity.

| Élément | Méthode d'intégration |
|---|---|
| Environnements | Modèles 3D, textures et matériaux |
| Traîneau | Modèle 3D et animations |
| Interface utilisateur | Canvas, TextMeshPro et images |
| Pouvoirs | Particules, animations et icônes |
| Éclairage | Directional Light et effets lumineux |
| Ambiance sonore | Audio Source et Audio Mixer |

**Exemple d'intégration d'un pouvoir**

Lorsqu'un joueur récupère un pouvoir :

- Une animation apparaît autour du traîneau.
- Une icône s'affiche dans l'interface du joueur concerné.
- Un effet visuel accompagne l'activation du pouvoir.
- Un son spécifique est joué.

La démonstration pourra présenter une portion de la forêt montagneuse, le traîneau, quelques obstacles, l'interface de course et un pouvoir fonctionnel.

### 4. Soundboard — Ambiances et effets sonores

L'environnement sonore contribue à renforcer l'impression de vitesse, de compétition et de chaos. Le Soundboard est divisé en deux catégories : les ambiances sonores et les effets sonores ponctuels.

**Ambiances sonores**

| Son | Utilisation |
|---|---|
| Musique de jungle | Pendant la course sur la carte forestière |
| Musique hivernale | Pendant la course sur la carte enneigée |
| Vent | Ambiance générale du parcours |
| Eau et cascades | Ambiance de la forêt |
| Vent glacial | Ambiance de la carte enneigée |
| Craquements de glace | Ambiance des zones glacées |

**Effets sonores ponctuels**

| Son | Déclencheur |
|---|---|
| Cloche de départ | Début de la course |
| Accélération | Utilisation du pouvoir |
| Glissade | Virage ou déplacement brusque |
| Collision | Contact avec un obstacle |
| Obtention d'un pouvoir | Récupération d'un pouvoir |
| Activation d'un pouvoir | Utilisation d'un pouvoir |
| Explosion | Déclenchement d'un effet explosif |
| Victoire | Fin de la course gagnée |
| Défaite | Fin de la course perdue |

**Intégration sonore dans Unity**

Les sons seront intégrés à l'aide des composants Audio Source et Audio Mixer.

L'Audio Mixer permettra de séparer et de contrôler différents groupes sonores :

- Musique : musiques des deux environnements.
- Ambiance : sons environnementaux continus.
- Effets sonores : collisions, pouvoirs et accélérations.

**Extraits sonores**

#### Vent
<audio controls preload="metadata" src="esthetique/medias/vent_jeux_video_course.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Accélération
<audio controls preload="metadata" src="esthetique/medias/power_up_jeux_video_propulsion_acceleration.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Traîneau sur la neige
<audio controls preload="metadata" src="esthetique/medias/traineaux_glissant_sur_la_neige.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Traîneau sur le gazon
<audio controls preload="metadata" src="esthetique/medias/traineaux_glissant_sur_le_gazon.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Collision
<audio controls preload="metadata" src="esthetique/medias/collision_jeux_video.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

#### Power-up
<audio controls preload="metadata" src="esthetique/medias/power_up_jeux_video_bulle.wav">Votre navigateur ne prend pas en charge la lecture audio.</audio>

### Conclusion

La direction artistique de Gyroforce vise à créer une expérience visuelle et sonore cohérente avec le caractère compétitif et humoristique du projet. L'utilisation d'environnements 3D stylisés, d'un traîneau reconnaissable, d'obstacles originaux, d'une interface facilement compréhensible et d'effets visuels dynamiques permettra de renforcer l'immersion des joueurs et de rendre l'expérience plus divertissante.

### Crédit et outils utilisés

ChatGPT a été utilisé comme outil d'assistance pour la correction orthographique, grammaticale et syntaxique des textes de cette documentation.

## Cristian Mendoza 

### 1. Interface utilisateur (UI)

L'interface utilisateur doit être simple, lisible et accessible aux huit joueurs simultanément. Puisque tout le monde partage le même écran, les informations importantes doivent être facilement repérables.

**Éléments de l'interface**

| Élément | Fonction |
|---|---|
| Identification des équipes | Distinguer les deux équipes adverses |
| Barre de progression | Afficher l'avancement de chaque équipe |
| Compteur de vitesse | Indiquer la vitesse du traîneau |
| Numéros des joueurs | Identifier les quatre joueurs de chaque équipe |
| Icônes des pouvoirs | Afficher les pouvoirs obtenus |
| Compte à rebours | Préparer les joueurs au départ |
| Indicateur d'accélération | Montrer la puissance d'accélération collective |

**Écrans principaux**

- Écran d'accueil : présentation du logo Gyroforce et accès au jeu.
- Écran de sélection : choix de l'équipe et de la place dans le traîneau.
- Écran d'attente : indication des joueurs prêts à commencer.
- Écran de course : affichage des informations essentielles pendant la partie.
- Écran de résultats : présentation de l'équipe gagnante et du résultat de la course.

