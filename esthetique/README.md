
# Esthétique

## 🎨 Esthétique — Gyroforce

Cette section présente la direction artistique, l'interface utilisateur, les concepts visuels, l'intégration graphique dans Unity ainsi que l'environnement sonore du projet Gyroforce.

### 1. Direction artistique

Gyroforce adopte une direction artistique cartoon 3D stylisée, inspirée des jeux de course arcade. L'objectif est de créer un univers coloré, humoristique et chaotique dans lequel les joueurs peuvent facilement reconnaître les différents éléments du jeu.

Les principales caractéristiques visuelles sont :

- Des couleurs vives et contrastées.
- Des formes arrondies et exagérées.
- Des environnements colorés et détaillés.
- Des obstacles originaux et humoristiques.
- Des animations dynamiques.
- Des effets visuels lors de l'utilisation des pouvoirs.

**Palette de couleurs**

| Couleur | Utilisation |
|---|---|
| Vert | Environnement de jungle |
| Blanc et bleu pâle | Environnement enneigé |
| Bleu | Équipe bleue et éléments d'interface |
| Rouge | Équipe rouge et éléments d'alerte |
| Jaune | Accélération et pouvoirs |
| Violet | Effets spéciaux et pouvoirs |

### 2. Interface utilisateur (UI)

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
- Écran de sélection : choix de l'équipe et du numéro de chaise.
- Écran d'attente : indication des joueurs prêts à commencer.
- Écran de course : affichage des informations essentielles pendant la partie.
- Écran de résultats : présentation de l'équipe gagnante et du résultat de la course.

### 3. Concept art

Le concept art permet de définir l'apparence des différents éléments visuels avant leur modélisation et leur intégration dans Unity.

**Carte 1 — Forêt montagneuse**

Ambiance : une forêt montagneuse entourée de grands sapins, de montagnes imposantes et de collines verdoyantes. Un chemin de terre traverse l'environnement et comporte des traces de pneus, des flaques d'eau et des objets mystérieux à découvrir.

**Éléments visuels :**

- Grands sapins et arbres morts dispersés dans la forêt.
- Montagnes rocheuses et collines verdoyantes en arrière-plan.
- Chemin de terre avec des traces de pneus et des flaques de boue.
- Rochers, fleurs et petites plantes qui bordent le parcours.
- Bulles de pouvoir lumineuses avec des points d'interrogation.

**Couleurs dominantes :** vert, brun, gris et bleu pâle.
<img width="1920" height="1080" alt="esthetique" src="https://github.com/user-attachments/assets/425704c5-6fe4-4789-9416-95ed60e6c686" />

**Carte 2 — Montagne enneigée**

Ambiance : un environnement hivernal coloré avec de grandes montagnes enneigées, des sapins, des glaciers et des obstacles surprenants.

Éléments visuels :

- Grandes montagnes recouvertes de neige.
- Sapins enneigés.
- Pentes glacées et zones de glissade.
- Igloos et petits chalets.
- Bonhommes de neige.
- Blocs de glace et obstacles.
- Tempêtes de neige.

Couleurs dominantes : blanc, bleu pâle et turquoise.
<img width="1672" height="941" alt="hiver" src="https://github.com/user-attachments/assets/8139e0ef-e0c1-4e5b-baeb-d1620db7d4e2" />

**Le traîneau**

Le traîneau possède un design cartoon simple et reconnaissable. Son apparence doit correspondre à l'univers humoristique du jeu tout en restant cohérente avec les deux environnements.
<img width="1672" height="941" alt="Traîneau quatre places stylisé" src="https://github.com/user-attachments/assets/31c615af-c76d-475d-819a-688734963f40" />

**Les pouvoirs**

Chaque pouvoir possède une identité visuelle distincte afin que les joueurs puissent rapidement comprendre son effet.

| Pouvoir | Identité visuelle |
|---|---|
| Accélération | Éclair jaune |
| Protection | Bulle bleue |
| Tornade | Tourbillon orange |

### 4. Démonstration d'intégration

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

La démonstration pourra présenter une portion de la jungle, le traîneau, quelques obstacles, l'interface de course et un pouvoir fonctionnel.

### 5. Soundboard — Ambiances et effets sonores

L'environnement sonore contribue à renforcer l'impression de vitesse, de compétition et de chaos. Le Soundboard est divisé en deux catégories : les ambiances sonores et les effets sonores ponctuels.

**Ambiances sonores**

| Son | Utilisation |
|---|---|
| Musique de jungle | Pendant la course sur la carte jungle |
| Musique hivernale | Pendant la course sur la carte enneigée |
| Vent | Ambiance générale du parcours |
| Eau et cascades | Ambiance de la jungle |
| Vent glacial | Ambiance de la carte enneigée |
| Craquements de glace | Ambiance des zones glacées |

**Effets sonores ponctuels**

| Son | Déclencheur |
|---|---|
| Cloche de départ | Début de la course |
| Accélération | Utilisation de la touche A |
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

**Sources sonores**

Quelques plateformes permettant de trouver des ressources audio :

- Freesound — effets sonores et ambiances.
- Pixabay Sound Effects — effets sonores.
- Mixkit — effets sonores gratuits.
- Pixabay Music — musiques d'ambiance.
### Vent
[vent_jeux_video_course.wav]([esthetique/medias/vent_jeux_video_course.wav](https://github.com/NicolasCruzzz/gyroforce_04_582-501MO/blob/main/esthetique/medias/collision_jeux_video.wav))
### Accélération
[power_up_jeux_video_propulsion_acceleration.wav](https://github.com/user-attachments/files/35623908/power_up_jeux_video_propulsion_acceleration.wav)
### Traineaux neige
[traineaux_glissant_sur_la_neige.wav](https://github.com/user-attachments/files/35623907/traineaux_glissant_sur_la_neige.wav)
### Traineaux gazon
[traineaux_glissant_sur_le_gazon.wav](https://github.com/user-attachments/files/35623905/traineaux_glissant_sur_le_gazon.wav)
### Collision
[collision_jeux_video.wav](https://github.com/user-attachments/files/35623904/collision_jeux_video.wav)
### Power up
[power_up_jeux_video_bulle.wav](https://github.com/user-attachments/files/35623903/power_up_jeux_video_bulle.wav)


### Conclusion

La direction artistique de Gyroforce vise à créer une expérience visuelle et sonore cohérente avec le caractère compétitif et humoristique du projet. L'utilisation d'environnements colorés, d'une interface facilement compréhensible, d'effets visuels dynamiques et d'une ambiance sonore adaptée permettra de renforcer l'immersion des joueurs et de rendre l'expérience plus divertissante.

### Crédit et outils utilisés

ChatGPT a été utilisé comme outil d'assistance pour la correction orthographique, grammaticale et syntaxique des textes de cette documentation.
