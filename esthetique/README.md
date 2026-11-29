# Esthétique


...

<iframe width="560" height="315"
  src="https://www.youtube.com/embed/ABWCq8j8qys?si=prydXi1QfvX2tqLw"
  title="YouTube video"
  frameborder="0"
  allowfullscreen>
</iframe>


[Son demonstrative.mp3](demonstrative.mp3)
# 🎨 Esthétique — Gyroforce

Cette section présente la direction artistique, l'interface utilisateur, les concepts visuels, l'intégration graphique dans Unity ainsi que l'environnement sonore du projet Gyroforce.

---

## 1. Direction artistique

Gyroforce adopte une direction artistique **cartoon 3D stylisée**, inspirée des jeux de course arcade. L'objectif est de créer un univers coloré, humoristique et chaotique dans lequel les joueurs peuvent facilement reconnaître les différents éléments du jeu.

Les principales caractéristiques visuelles sont :

- Des couleurs vives et contrastées.
- Des formes arrondies et exagérées.
- Des environnements colorés et détaillés.
- Des obstacles originaux et humoristiques.
- Des animations dynamiques.
- Des effets visuels lors de l'utilisation des pouvoirs.

### Palette de couleurs

| Couleur | Utilisation |
| :--- | :--- |
|  Vert | Environnement de jungle |
|  Orange | Environnement désertique |
|  Bleu | Équipe bleue et éléments d'interface |
|  Rouge | Équipe rouge et éléments d'alerte |
|  Jaune | Accélération et pouvoirs |
|  Violet | Effets spéciaux et pouvoirs |

---

## 2. Interface utilisateur (UI)

L'interface utilisateur doit être simple, lisible et accessible aux huit joueurs simultanément. Puisque tout le monde partage le même écran, les informations importantes doivent être facilement repérables.

### Éléments de l'interface

| Élément | Fonction |
| :--- | :--- |
| Identification des équipes | Distinguer les deux équipes adverses |
| Barre de progression | Afficher l'avancement de chaque équipe |
| Compteur de vitesse | Indiquer la vitesse du traîneau |
| Numéros des joueurs | Identifier les quatre joueurs de chaque équipe |
| Icônes des pouvoirs | Afficher les pouvoirs obtenus |
| Compte à rebours | Préparer les joueurs au départ |
| Indicateur d'accélération | Montrer la puissance d'accélération collective |

### Écrans principaux

1. **Écran d'accueil :** présentation du logo Gyroforce et accès au jeu.
2. **Écran de sélection :** choix de l'équipe et du numéro de chaise.
3. **Écran d'attente :** indication des joueurs prêts à commencer.
4. **Écran de course :** affichage des informations essentielles pendant la partie.
5. **Écran de résultats :** présentation de l'équipe gagnante et du résultat de la course.

---

## 3. Concept art

Le concept art permet de définir l'apparence des différents éléments visuels avant leur modélisation et leur intégration dans Unity.

### Carte 1 — Jungle tropicale

**Ambiance :** une jungle tropicale colorée avec de grandes plantes, des cascades, des bouées et des obstacles surprenants.

**Éléments visuels :**
- Végétation abondante et colorée.
- Cascades et rivières.
- Bouées flottantes.
- Troncs d'arbres et plantes géantes.
- Passerelles et chemins en bois.

**Couleurs dominantes :** vert, bleu et jaune.

### Carte 2 — Désert

**Ambiance :** un désert humoristique avec des dunes, des cactus géants et des formations rocheuses.

**Éléments visuels :**
- Grandes dunes de sable.
- Cactus géants.
- Rochers et obstacles.
- Oasis.
- Tempêtes de sable.

**Couleurs dominantes :** orange, jaune et rouge.

### Le traîneau

Le traîneau possède un design cartoon simple et reconnaissable. Son apparence doit correspondre à l'univers humoristique du jeu tout en restant cohérente avec les deux environnements.

### Les pouvoirs

Chaque pouvoir possède une identité visuelle distincte afin que les joueurs puissent rapidement comprendre son effet.

| Pouvoir | Identité visuelle |
| :--- | :--- |
| Accélération | Éclair jaune |
| Protection | Bulle bleue |
| Tornade | Tourbillon orange |

---

## 4. Démonstration d'intégration

Cette étape consiste à démontrer comment les différents éléments esthétiques sont intégrés dans le moteur de jeu Unity.

| Élément | Méthode d'intégration |
| :--- | :--- |
| Environnements | Modèles 3D, textures et matériaux |
| Traîneau | Modèle 3D et animations |
| Interface utilisateur | Canvas, TextMeshPro et images |
| Pouvoirs | Particules, animations et icônes |
| Éclairage | Directional Light et effets lumineux |
| Ambiance sonore | Audio Source et Audio Mixer |

### Exemple d'intégration d'un pouvoir

Lorsqu'un joueur récupère un pouvoir :

1. Une animation apparaît autour du traîneau.
2. Une icône s'affiche dans l'interface du joueur concerné.
3. Un effet visuel accompagne l'activation du pouvoir.
4. Un son spécifique est joué.

La démonstration pourra présenter une portion de la jungle, le traîneau, quelques obstacles, l'interface de course et un pouvoir fonctionnel.

---

## 5. Soundboard — Ambiances et effets sonores

L'environnement sonore contribue à renforcer l'impression de vitesse, de compétition et de chaos. Le Soundboard est divisé en deux catégories : les ambiances sonores et les effets sonores ponctuels.

### Ambiances sonores

| Son | Utilisation |
| :--- | :--- |
| Musique de jungle | Pendant la course sur la carte jungle |
| Musique du désert | Pendant la course sur la carte désert |
| Vent | Ambiance générale du parcours |
| Eau et cascades | Ambiance de la jungle |
| Vent du désert | Ambiance de la carte désert |

### Effets sonores ponctuels

| Son | Déclencheur |
| :--- | :--- |
| Cloche de départ | Début de la course |
| Accélération | Utilisation de la touche A |
| Glissade | Virage ou déplacement brusque |
| Collision | Contact avec un obstacle |
| Obtention d'un pouvoir | Récupération d'un pouvoir |
| Activation d'un pouvoir | Utilisation d'un pouvoir |
| Explosion | Déclenchement d'un effet explosif |
| Victoire | Fin de la course gagnée |
| Défaite | Fin de la course perdue |

### Intégration sonore dans Unity

Les sons seront intégrés à l'aide des composants Audio Source et Audio Mixer.

L'Audio Mixer permettra de séparer et de contrôler différents groupes sonores :

- **Musique :** musiques des deux environnements.
- **Ambiance :** sons environnementaux continus.
- **Effets sonores :** collisions, pouvoirs et accélérations.

### Sources sonores

Quelques plateformes permettant de trouver des ressources audio :

- [Freesound](https://freesound.org/) — effets sonores et ambiances.
- [Pixabay Sound Effects](https://pixabay.com/sound-effects/) — effets sonores.
- [Mixkit](https://mixkit.co/free-sound-effects/) — effets sonores gratuits.
- [Pixabay Music](https://pixabay.com/music/) — musiques d'ambiance.

---

## Conclusion

La direction artistique de Gyroforce vise à créer une expérience visuelle et sonore cohérente avec le caractère compétitif et humoristique du projet. L'utilisation d'environnements colorés, d'une interface facilement compréhensible, d'effets visuels dynamiques et d'une ambiance sonore adaptée permettra de renforcer l'immersion des joueurs et de rendre l'expérience plus divertissante.

### Crédit et outils utilisés

ChatGPT a été utilisé comme outil d'assistance pour la correction orthographique, grammaticale et syntaxique des textes de cette documentation.
