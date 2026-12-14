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

![Écran d'accueil (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_1.png)

![Écran d'accueil (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_2.png)

![Écran de sélection (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_3.png)

![Écran de sélection (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_4.png)

**Ce que l’interacteur voit :**

- Sur l’écran projeté : le titre **Gyroforce**, un décor humoristique et cartoonesque, l’invite à scanner le code QR avec son téléphone intelligent, puis la grille des chaises numérotées `1` à `4` pour **Team A** (à gauche) et **Team B** (à droite), ainsi qu’un compte à rebours (`3, 2, 1, PARTEZ !`) une fois tout le monde prêt.
- Sur son téléphone intelligent : la manette web après scan du code QR, permettant de démarrer la configuration, de choisir et valider un numéro de chaise (`1` à `4`) et de voir son statut de préparation.
- Dans l’espace : l’éclairage d’ambiance du studio (bâtons lumineux et lumière de plafond) en mode d’accueil/préparation.

**Ce que l’interacteur entend :**

- Une musique d’accueil humoristique est diffusée sur les haut-parleurs.
- Des effets sonores (`SFX`) de navigation, de sélection, de verrouillage de numéro de chaise, de validation collective et de compte à rebours vers la course.

### Tableau des automatisations

| Déclenchement                                                         | Effet visuel                                                                                                                                       | Effet sonore                                                                                          | Effet interactif                                                                                        |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Arrivée de joueurs dans la zone et état d’attente initial             | Affichage du menu d’accueil **Gyroforce** avec animation d’arrière-plan, code QR visible et répartition suggérée vers **Team A** et **Team B**.    | Diffusion en boucle de la musique d’accueil.                                                          | L’installation est en attente d’une première interaction pour lancer la configuration.                  |
| Tous les joueurs actifs ont choisi et validé leur chiffre (`1` à `4`) | Tous les emplacements sélectionnés passent au vert/actif, affichage d’un bandeau _Équipes prêtes_ suivi du compte à rebours (`3, 2, 1, PARTEZ !`). | `SFX` de validation collective, compte à rebours et transition progressive vers la musique de course. | Verrouille les sélections de chaises et déclenche le passage automatique vers la **Scène #2 : Course**. |

### Tableau des actions

| Verbe d’action                  | Condition / contexte                                                                                                                   | Effet visuel                                                                                                                             | Effet sonore                                                               | Effet interactif                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Scanner et démarrer             | Un joueur scanne le code QR avec son téléphone intelligent et lance la configuration depuis l’accueil.                                 | Transition du menu d’accueil vers l’écran de sélection des chaises (**Team A : 1–4** à gauche, **Team B : 1–4** à droite).               | `SFX` de confirmation de menu et légère montée de l’énergie musicale.      | Fait passer l’installation de l’état _Menu d’accueil_ à l’état _Assignation des chaises (1 à 4)_.           |
| Choisir un chiffre (`1` à `4`)  | Le joueur est assis sur la chaise `1`, `2`, `3` ou `4` de **Team A** ou **Team B** et valide son numéro sur son téléphone intelligent. | Le slot (`1`–`4`) dans **Team A** ou **Team B** s’illumine et passe en statut _Prêt / Assigné_ (ou clignote si le numéro est déjà pris). | Son de sélection lors du choix puis `SFX` de verrouillage à la validation. | Associe le téléphone intelligent du joueur à son équipe (`A` ou `B`) et à son numéro de chaise (`1` à `4`). |
| Modifier ou annuler son chiffre | Avant le départ de la course, le joueur change de numéro ou annule sa sélection sur son téléphone intelligent.                         | Le slot précédent redevient disponible et le nouveau choix est mis en évidence.                                                          | Petit `SFX` d’annulation ou de déverrouillage discret.                     | Libère le numéro précédent dans l’équipe et met à jour l’état de préparation.                               |

---

## Scène #2 : Annonce de carte, attente et course

![Écran d'annonce de la carte (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_5.png)

![Écran d'annonce de la carte (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_6.png)

![Écran d'attente (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_7.png)

![Écran d'attente (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_8.png)

![Écran de course (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_9.png)

![Écran de course (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_10.png)

**Ce que l’interacteur voit :**

- Sur l’écran projeté : la carte choisie aléatoirement (**Jungle** ou **Arctique**), les traîneaux de **Team A** et **Team B**, les indicateurs des joueurs `1` à `4`, les effets de vitesse et de collision, l’annonce du numéro de chaise (`1` à `4`) tiré au sort pour un pouvoir, les modifications permanentes du parcours et la ligne d’arrivée.
- Sur son téléphone intelligent : les commandes actives de course (inclinaison du téléphone tenu à l’horizontale pour diriger, maintien du bouton `A` pour accélérer, et déclenchement du pouvoir lorsqu’il est attribué à son numéro de chaise).
- Dans l’espace : les bâtons lumineux et l’éclairage d’ambiance réagissant au rythme de la course et aux événements.

**Ce que l’interacteur entend :**

- Une musique de course rythmée et humoristique sur les haut-parleurs, lancée par un signal de départ.
- Des `SFX` de glisse latérale selon l’inclinaison, une montée progressive du son de vitesse selon le nombre de boutons `A` maintenus, des impacts/collisions, la collecte et l’activation des pouvoirs, puis la fanfare d’arrivée.

### Tableau des automatisations

| Déclenchement                                                                                           | Effet visuel                                                                                                                  | Effet sonore                                                                                                               | Effet interactif                                                                                  |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Fin du compte à rebours de la **Scène #1**                                                              | Apparition de la piste (**Jungle** ou **Arctique**), des traîneaux de **Team A** et **Team B** au départ et du HUD de course. | Signal de départ et démarrage de la musique de course.                                                                     | Les traîneaux avancent à leur vitesse lente de base et les contrôles mobiles deviennent actifs.   |
| Collision contre un obstacle ou sortie de trajectoire                                                   | Un traîneau heurte un obstacle ou sort de la piste dans la **Jungle** ou l’**Arctique**.                                      | Secousse de caméra, animation cartoonesque de rebond/collision et perte temporaire d’élan.                                 | `SFX` humoristique de collision et décélération brève.                                            |
| Passage sur une zone/caisse de pouvoir (Éclair de vitesse, Bouclier d'immunité et la Rafale défensive.) | Le traîneau d’une équipe ramasse un pouvoir sur le parcours.                                                                  | Animation d’obtention et affichage du tirage aléatoire associant le pouvoir à un numéro de chaise (`1` à `4`) de l’équipe. | `SFX` de collecte et d’alerte désignant le numéro du joueur.                                      |
| Franchissement de la ligne d’arrivée par un traîneau                                                    | **Team A** ou **Team B** passe la ligne d’arrivée en premier.                                                                 | Son festif avec l'équipe gagnante. De plus, la musique de fond est baisée quand les deux équipes ont terminé la course.    | Clôture de la course, enregistre l’équipe gagnante et bascule vers la Scène #3. Fin de la course. |

### Tableau des actions

| Verbe d’action                    | Condition / contexte                                                                                                  | Effet visuel                                                                                                                                         | Effet sonore                                                                                        | Effet interactif                                                                                            |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Incliner le téléphone intelligent | Pendant la course, un ou plusieurs joueurs inclinent leur téléphone tenu à l’horizontale vers la gauche ou la droite. | Le traîneau pivote et se déplace latéralement selon la résultante des inclinaisons. Les personnages à bord se penchent dépendament de l'inclinaison. | Son de glissement/frottement modulé par l’angle d’inclinaison.                                      | Applique une poussée latérale au traîneau de **Team A** ou **Team B**.                                      |
| Maintenir la touche `A`           | Pendant la course, de 1 à 4 coéquipiers maintiennent `A` enfoncé simultanément sur leur téléphone intelligent.        | Augmentation de la vitesse, traînées visuelles, projections de décor et jauge d’effort d’équipe remplie selon le nombre de joueurs actifs.           | Montée progressive du son de vitesse/vent selon le nombre de boutons `A` maintenus (`1/4` à `4/4`). | Accélère le traîneau par paliers proportionnels au nombre de joueurs de l’équipe qui maintiennent `A`.      |
| Déclencher un pouvoir             | Le joueur portant le numéro de chaise (`1` à `4`) désigné active le pouvoir reçu sur son téléphone intelligent.       | Modification visible et durable du parcours (**Jungle** ou **Arctique**) avec rappel visuel du numéro/icône du joueur.                               | `SFX` cartoonesque et marqué propre au pouvoir déclenché.                                           | Transforme de façon permanente le tracé pour le reste de la manche, obligeant les deux équipes à s’adapter. |

---

## Scène #3 : Fin de la course

![Écran de résultats (Grand écran) par Affinity](./medias/Esthetique_Ui_Gyroforce_11.png)

![Écran de résultats (Écran mobile) par Affinity](./medias/Esthetique_Ui_Gyroforce_12.png)

**Ce que l’interacteur voit :**

- Sur l’écran projeté : l’écran de victoire mettant en valeur l’équipe gagnante (**Team A** ou **Team B**), les joueurs (`1` à `4`) et les options pour relancer une manche ou revenir à l’accueil.
- Sur son téléphone intelligent : l’affichage de fin de manche et les contrôles disponibles pour rejouer ou quitter/retourner au menu.
- Dans l’espace : l’éclairage d’ambiance célébrant la fin de la course puis revenant à l’état d’accueil en cas de retour au menu.

**Ce que l’interacteur entend :**

- Une musique de victoire et du résumé des résultats.
- Des `SFX` de validation ou de retour selon le choix de relancer une manche ou de retourner à l’accueil.

### Tableau des automatisations

| Déclenchement                        | Effet visuel                                                                                                                                         | Effet sonore                                   | Effet interactif                                                         |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------ |
| Arrivée d’une équipe en **Scène #2** | Affichage de l’écran de victoire avec l’équipe gagnante (**Team A** ou **Team B**), les numéros `1` à `4` et les choix _Rejouer_ / _Retour au menu_. | Musique de victoire et du résumé de la course. | Verrouille les contrôles de course et active les choix de fin de manche. |

### Tableau des actions

| Verbe d’action              | Condition / contexte                                                                                      | Effet visuel                                                                                            | Effet sonore                                                   | Effet interactif                                                                                                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Choisir « Rejouer »         | Les joueurs ou l’hôte relancent une nouvelle manche (même carte ou alternance **Jungle** / **Arctique**). | Réinitialisation visuelle de la piste et retour au départ/décompte en conservant les équipes actuelles. | `SFX` de validation et transition vers la musique de course.   | Efface les modifications permanentes des pouvoirs de la manche précédente, replace les traîneaux et relance la **Scène #2**. |
| Retourner au menu / Quitter | Les joueurs quittent les chaises `1` à `4` ou sélectionnent le retour à l’accueil.                        | Retour au menu d’accueil de la **Scène #1** et remise à zéro des emplacements de chaises (`1` à `4`).   | `SFX` de retour et transition douce vers la musique d’accueil. | Libère les associations téléphones/chaises et remet l’installation en attente d’une nouvelle session en **Scène #1**.        |
