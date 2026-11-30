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

## Scène #1.1 : Introduction (actions)

| Verbe Action | Condition de déclenchement  | Effet visuel | Effet sonore | Effet interactif |
| :-------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| Entrer et regarder l'accueil            | Des joueurs arrivent dans la zone de l'installation et regardent l'écran principal.                                                            | Affichage du menu d'accueil **Gyroforce** (logo, animation d'arrière-plan cartoonesque, invite à démarrer et à rejoindre les chaises **Team A** / **Team B**).                            | Musique d'accueil entraînante et humoristique diffusée sur les 4 haut-parleurs ; sons d'ambiance légers.              | L'installation est prête à recevoir les interactions ; l'écran attend l'action de démarrage.                                      |
| Démarrer la configuration               | Un joueur/hôte actionne le démarrage depuis le menu d'accueil (ex. : appui sur un bouton du téléphone intelligent).                            | Transition du menu d'accueil vers l'écran de sélection des chaises (**Team A : 1–4** à gauche, **Team B : 1–4** à droite), avec emplacements vides/disponibles.                           | Son de validation/confirmation de menu (`SFX` dynamique) et montée légère de l'énergie musicale.                      | Passage de l'état _Menu d'accueil_ à l'état _Assignation des chaises (1 à 4)_.                                                    |
| S'asseoir et choisir un chiffre (1 à 4) | Le joueur est assis sur la chaise `1`, `2`, `3` ou `4` de **Team A** ou **Team B** et navigue/valide le chiffre correspondant sur l'interface. | Le slot correspondant (`1`–`4`) dans **Team A** ou **Team B** s'illumine, affiche le numéro choisi et passe en statut _Prêt / Assigné_ (ou clignote en rouge si le numéro est déjà pris). | Son de sélection à chaque changement de chiffre, puis `SFX` de verrouillage/confirmation quand le chiffre est validé. | Associe le joueur/le téléphone intelligent à l'équipe (`A` ou `B`) et au numéro de chaise (`1` à `4`) pour la suite de la partie. |
| Changer ou annuler son chiffre          | Avant le lancement de la course, le joueur modifie son choix ou annule sa sélection.                                                           | Le slot revient à l'état non verrouillé et le nouveau numéro est mis en surbrillance.                                                                                                     | Petit son d'annulation ou de déverrouillage discret.                                                                  | Libère le numéro précédent dans l'équipe et met à jour l'état de préparation.                                                     |
| Lancer la partie (tous prêts)           | Tous les joueurs (ou tous les joueurs actifs selon le mode choisi) ont sélectionné leur chiffre et sont prêts.                                 | Tous les slots passent au vert/actif, affichage d'un bandeau _Équipes prêtes_ + compte à rebours (`3, 2, 1, PARTEZ !`), puis transition vers la scène de course.                          | `SFX` de validation collective, jingle/compte à rebours rythmé et transition musicale vers le thème de course.        | Verrouille les sélections de chaises et charge la scène de jeu (carte Jungle ou arctique).                                        |

## Scène #2.1 : Course (actions)

| Verbe Action | Condition de déclenchement | Effet visuel | Effet sonore | Effet interactif |
| :-------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| Démarrer la course                                  | La Scène #1 se termine après le compte à rebours (`3, 2, 1, PARTEZ !`).                                                            | Affichage de la carte choisie (Jungle avec bouées ou Arctique), des deux traîneaux (**Team A** et **Team B**) sur la ligne de départ et de l'interface de course (progression, indicateurs des joueurs 1 à 4).        | Musique de course rythmée et humoristique diffusée sur les 4 haut-parleurs ; coup de sifflet ou corne de départ.              | Les traîneaux commencent à avancer à leur vitesse lente de base et les contrôles du téléphone intelligent deviennent actifs.                         |
| Incliner le téléphone intelligent (gauche / droite) | Pendant la course, un ou plusieurs joueurs inclinent leur téléphone intelligent tenue à l'horizontale vers la gauche ou la droite. | Le traîneau de l'équipe pivote et se déplace latéralement sur la piste selon la résultante des inclinaisons ; les personnages à bord se penchent dans la direction du virage.                                         | Bruit de glisse sur le sable/l'herbe ou frottement des patins qui varie selon l'angle du virage.                              | Applique une force directionnelle latérale au traîneau de l'équipe (**Team A** ou **Team B**).                                                       |
| Maintenir le bouton d'accélération (`A`)            | Pendant la course, de 1 à 4 joueurs d'une même équipe maintiennent la touche `A` enfoncée simultanément.                           | Plus il y a de joueurs qui appuient sur `A`, plus le traîneau gagne en vitesse et affiche des effets visuels d'accélération (traînée de vitesse, poussière/éclaboussures, jauge d'effort d'équipe remplie).           | Montée progressive du son de vitesse/vent et effet d'accélération dynamique proportionnel au nombre de boutons `A` maintenus. | Augmente la vitesse de déplacement du traîneau par paliers selon le nombre de coéquipiers (1/4, 2/4, 3/4 ou 4/4) qui maintiennent `A`.               |
| Percuter un obstacle ou sortir de la trajectoire    | Pendant la course, un traîneau heurte un élément du décor, une bouée (Jungle) ou un obstacle créé sur le parcours.                 | Secousse de caméra, animation cartoonesque de rebond/collision et perte temporaire d'élan du traîneau.                                                                                                                | `SFX` humoristique d'impact/collision et décélération brève.                                                                  | Ralentit momentanément le traîneau et le repousse légèrement sur la piste sans interrompre la course.                                                |
| Ramasser un pouvoir sur le parcours                 | Le traîneau d'une équipe traverse une caisse/zone de pouvoir sur la piste.                                                         | Animation d'obtention de pouvoir, tirage aléatoire affiché à l'écran associant le pouvoir au **numéro de chaise (`1`, `2`, `3` ou `4`)** d'un joueur de l'équipe.                                                     | `SFX` de collecte et petit jingle d'alerte indiquant le numéro du joueur désigné.                                             | Attribue aléatoirement le pouvoir à l'un des 4 joueurs de l'équipe et lie son activation au numéro de sa chaise.                                     |
| Activer un pouvoir (joueur désigné)                 | Le joueur portant le numéro désigné (`1` à `4`) déclenche son pouvoir sur sa téléphone intelligent.                                | Transformation visible et permanente du parcours devant ou derrière les traîneaux (apparition d'obstacles, déviation de voie, modification de surface dans la Jungle ou l'arctique) avec icône du joueur déclencheur. | `SFX` spectaculaire et cartoonesque propre au pouvoir activé, audible dans toute la salle.                                    | Modifie durablement l'état du circuit pour le reste de la manche, forçant **Team A** et **Team B** à adapter leur trajectoire et leur communication. |
| Franchir la ligne d'arrivée                         | Le premier traîneau (**Team A** ou **Team B**) traverse la ligne d'arrivée.                                                        | Ralentissement dramatique / arrêt sur image festif, confettis ou effet de victoire autour du traîneau gagnant, puis transition vers la Scène #3.                                                                      | Fanfare de fin de course, bruit de franchissement de ligne et baisse progressive de la musique de course.                     | Termine la course, enregistre l'équipe gagnante et bascule vers la **Scène #3 : Fin de la course**.                                                  |

## Scène #3.1 : Fin de la course

| Verbe Action | Condition de déclenchement | Effet visuel  | Effet sonore | Effet interactif |
| :----------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| Afficher les résultats de la course        | La Scène #2 se termine dès qu'une équipe franchit la ligne d'arrivée.                                                                     | Affichage du podium/écran de victoire mettant en avant l'équipe gagnante (**Team A** ou **Team B**), les 4 numéros de chaises (`1` à `4`) de chaque équipe, le temps/classement et les actions marquantes. | Musique de victoire entraînante et applauses/acclamations diffusés sur les 4 haut-parleurs. | Verrouille les contrôles de course et affiche les options de fin de partie (rejouer ou retourner à l'accueil).                                       |
| Sélectionner « Rejouer » (nouvelle manche) | Les joueurs ou l'hôte choisissent de relancer une course (sur la même carte ou en changeant entre Jungle et Arctique).                    | Transition visuelle de réinitialisation de la piste et retour au décompte de départ (ou à l'écran de choix rapide) en conservant les équipes actuelles.                                                    | `SFX` de validation de menu et relance de la transition musicale vers la course.            | Réinitialise le parcours (efface les modifications permanentes des pouvoirs), replace les traîneaux au départ et relance la **Scène #2**.            |
| Sélectionner « Retour au menu » / Quitter  | Les joueurs terminent leur session et quittent les chaises `1` à `4` de **Team A** et **Team B**, ou sélectionnent le retour à l'accueil. | Transition vers le menu d'accueil de la **Scène #1** avec réinitialisation de tous les emplacements de chaises (`1`–`4`).                                                                                  | `SFX` de retour et transition douce vers la musique d'accueil de la salle.                  | Libère toutes les associations téléphone intelligent/chaises et remet l'installation en attente d'un nouveau groupe de joueurs dans la **Scène #1**. |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

**Ce que l’interacteur voit :**

- ...

**Ce que l’interacteur entend :**

- ...

### Scène #1.1 : Introduction (automatisations)

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| ------------- | ------------ | ------------ | ---------------- |
|               |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

### Scène #2.1 : Course (automatisations)

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| ------------- | ------------ | ------------ | ---------------- |
|               |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

### Scène #3.1 : Fin de la course (automatisations)

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| ------------- | ------------ | ------------ | ---------------- |
|               |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

### Scène #1.1 : Introduction (actions)

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -------------- | -------------------- | ------------ | ------------ | ---------------- |
|                |                      |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

### Scène #2.1 : Course (actions)

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -------------- | -------------------- | ------------ | ------------ | ---------------- |
|                |                      |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)

### Scène #3.1 : Fin de la course (actions)

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -------------- | -------------------- | ------------ | ------------ | ---------------- |
|                |                      |              |              |                  |

![](https://placehold.co/600x400?text=Sc%C3%A9narimage)
