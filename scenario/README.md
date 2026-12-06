# Scénario

Cette section présente le scénario de l’interactivité du projet.

<!-- Pour chaque étape/scène : une image avec du texte descriptif et une explication de la transition -->

<!--
Éléments du scénarimage
Séquence visuelle
Chaque scène ou séquence du scénarimage doit être clairement illustrée, montrant les éléments visuels qui seront projetés ou affichés. Cette séquence visuelle peut inclure des captures d'écran, des croquis ou des rendus 3D, en fonction des besoins du projet.

Points d'interaction
Le scénarimage dans un cadre interactif inclut les moments où l'utilisateur interagit avec l'installation. Ces points d’interaction doivent être représentés graphiquement pour indiquer comment et quand l’utilisateur influencera la progression du récit ou des effets visuels et sonores.

Évolution du récit
Comme pour le scénario narratif, le scénarimage doit montrer la progression de l’histoire ou de l’expérience au fil des interactions. Il permet de visualiser comment l’installation évolue en fonction des actions de l'utilisateur, avec des embranchements possibles selon ses choix.

Retour visuel et sensoriel
Le scénarimage doit inclure des annotations ou des visuels montrant les réponses visuelles, sonores ou tactiles à chaque interaction. Cela peut inclure des changements d’éclairage, des transitions vidéo, ou des effets sonores qui réagissent aux actions de l’utilisateur.
-->

## Scène #1 : Introduction et assignation des chaises

![](https://placehold.co/600x400?text=Sc%C3%A9narimage+-+Sc%C3%A8ne+%231)

**Ce que l’interacteur voit :**

- Sur l’écran projeté : le titre **Gyroforce**, un décor humoristique et cartoonesque, l’invite à scanner le code QR avec son téléphone intelligent, puis la grille des chaises numérotées `1` à `4` pour **Team A** (à gauche) et **Team B** (à droite), ainsi qu’un compte à rebours (`3, 2, 1, PARTEZ !`) une fois tout le monde prêt.
- Sur son téléphone intelligent : la manette web après scan du code QR, permettant de démarrer la configuration, de choisir et valider un numéro de chaise (`1` à `4`) et de voir son statut de préparation.
- Dans l’espace : l’éclairage d’ambiance du studio (bâtons lumineux et lumière de plafond) en mode d’accueil/préparation.

**Ce que l’interacteur entend :**

- Une musique d’accueil entraînante et humoristique diffusée sur les haut-parleurs, accompagnée de sons d’ambiance légers.
- Des effets sonores (`SFX`) de navigation, de sélection, de verrouillage de numéro de chaise, de validation collective et de compte à rebours vers la course.

### Tableau des automatisations

| Déclenchement                                                         | Effet visuel                                                                                                                                       | Effet sonore                                                                                                    | Effet interactif                                                                                        |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Arrivée de joueurs dans la zone et état d’attente initial             | Affichage du menu d’accueil **Gyroforce** avec animation d’arrière-plan, code QR visible et répartition suggérée vers **Team A** et **Team B**.    | Diffusion en boucle de la musique d’accueil et d’une ambiance sonore légère.                                    | L’installation est en attente d’une première interaction pour lancer la configuration.                  |
| Tous les joueurs actifs ont choisi et validé leur chiffre (`1` à `4`) | Tous les emplacements sélectionnés passent au vert/actif, affichage d’un bandeau _Équipes prêtes_ suivi du compte à rebours (`3, 2, 1, PARTEZ !`). | `SFX` de validation collective, jingle de compte à rebours et transition progressive vers la musique de course. | Verrouille les sélections de chaises et déclenche le passage automatique vers la **Scène #2 : Course**. |

### Tableau des actions

| Verbe d’action                  | Condition / contexte                                                                                                                   | Effet visuel                                                                                                                             | Effet sonore                                                               | Effet interactif                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Scanner et démarrer             | Un joueur/hôte scanne le code QR avec son téléphone intelligent et lance la configuration depuis l’accueil.                            | Transition du menu d’accueil vers l’écran de sélection des chaises (**Team A : 1–4** à gauche, **Team B : 1–4** à droite).               | `SFX` de confirmation de menu et légère montée de l’énergie musicale.      | Fait passer l’installation de l’état _Menu d’accueil_ à l’état _Assignation des chaises (1 à 4)_.           |
| Choisir un chiffre (`1` à `4`)  | Le joueur est assis sur la chaise `1`, `2`, `3` ou `4` de **Team A** ou **Team B** et valide son numéro sur son téléphone intelligent. | Le slot (`1`–`4`) dans **Team A** ou **Team B** s’illumine et passe en statut _Prêt / Assigné_ (ou clignote si le numéro est déjà pris). | Son de sélection lors du choix puis `SFX` de verrouillage à la validation. | Associe le téléphone intelligent du joueur à son équipe (`A` ou `B`) et à son numéro de chaise (`1` à `4`). |
| Modifier ou annuler son chiffre | Avant le départ de la course, le joueur change de numéro ou annule sa sélection sur son téléphone intelligent.                         | Le slot précédent redevient disponible et le nouveau choix est mis en évidence.                                                          | Petit `SFX` d’annulation ou de déverrouillage discret.                     | Libère le numéro précédent dans l’équipe et met à jour l’état de préparation.                               |

---
