# Tilt Maze (Labyrinthe à bascule)

Un jeu de labyrinthe à bascule en 3D, réalisé avec **Unity 6** et **C#**.
Le joueur ne déplace pas la bille : il incline le plateau, et la gravité fait rouler la bille dans le labyrinthe.
Il faut éviter les trous, atteindre l'arrivée et battre son meilleur temps.

**Auteures :** Roumaissae KAINE et Soumya AZAQAQ
**Cours :** C# pour Unity - ENSAM Casablanca, 2026-2027
**Version d'Unity :** 6000.3 (Unity 6.3 LTS) - Built-In Render Pipeline - package Input System

---

## Comment ouvrir le projet

1. Installer Unity Hub et Unity **6000.3.x** (le projet a été réalisé avec 6000.3.28f1).
2. Dans Unity Hub : **Add** > **Add project from disk** > choisir le dossier du projet (celui qui contient `Assets`, `Packages` et `ProjectSettings`).
3. Ouvrir le projet. Le premier chargement est long : Unity recrée son dossier `Library`.
4. Ouvrir la scène `Assets/Scenes/Menu` et appuyer sur **Play**.

Si TextMeshPro demande ses ressources, cliquer sur **Import TMP Essentials**.

## Commandes

| Action                  | Clavier | Manette        |
|-------------------------|---------|----------------|
| Incliner le plateau     | W A S D | Stick gauche   |
| Pause / reprendre       | Échap   | Bouton Start   |
| Recommencer le niveau   | R       | -              |

Inclinaison maximale : **15 degrés** sur chaque axe.
Les menus se contrôlent avec la souris.

## Comment jouer

1. Cliquer sur **Jouer** dans le menu principal.
2. Incliner le plateau pour faire rouler la bille jusqu'à l'**arrivée** verte.
3. Passer sur un **checkpoint** pour enregistrer la position de réapparition.
4. Si la bille tombe dans un **trou** (ou hors du plateau), elle revient au dernier checkpoint. Les chutes sont comptées.
5. Ramasser les **gemmes** si possible (facultatif).
6. À l'arrivée, le chronomètre s'arrête et un panneau affiche le temps, les chutes, les gemmes et le record.
7. Terminer les 3 niveaux, puis retourner au menu.

Le meilleur temps de chaque niveau est enregistré sur l'ordinateur et affiché dans le menu principal.

## Niveaux

| Niveau | Description |
|--------|-------------|
| Level1 | Labyrinthe d'introduction avec 3 trous, 2 checkpoints et une barre qui tourne dans une salle annexe. |
| Level2 | Couloirs en zigzag avec un mur mobile et davantage de trous. |
| Level3 | Spirale vers le centre, avec une barre qui tourne autour de l'arrivée. |

## Fonctionnalités

- Menu principal avec meilleurs temps, curseur de volume, fond animé et bouton pour effacer les records.
- 3 niveaux jouables (Level1, Level2, Level3).
- Plateau incliné au clavier **et** à la manette (Input System, action `Tilt`), limité à 15 degrés.
- Bille pilotée par le moteur physique (Rigidbody, Physics Material, détection de collision continue).
- Trous, zone de chute et checkpoints (position de réapparition enregistrée dans le repère local du plateau).
- Arrivée avec panneau de fin de niveau ; chronomètre et compteur de chutes par niveau.
- Meilleur temps par niveau enregistré avec `PlayerPrefs` ; temps total et chutes totales de la partie.
- Menu pause (Reprendre / Recommencer / Quitter) avec `Time.timeScale`.
- Effets sonores (checkpoint, chute, victoire, gemme, clic de bouton, roulement) et musique de fond.
- Extras : gemmes à ramasser, barre qui tourne, mur mobile, zones de glace et de boue (Physics Materials).

## Structure du projet

```
Assets/
  Scenes/    Menu, Level1, Level2, Level3
  Scripts/   scripts C# (voir ci-dessous)
  Materials/ matériaux et physics materials
  Audio/     effets sonores et musiques
  UI/        image de fond du menu
Packages/
ProjectSettings/
```

## Scripts

| Script | Attaché à | Rôle |
|--------|-----------|------|
| `BoardTilt` | Board | Lit l'action `Tilt` et fait tourner le plateau (15° max) dans `FixedUpdate`. |
| `BallRespawn` | Ball | Mémorise le dernier checkpoint et y replace la bille ; compte les chutes ; joue les sons. |
| `CheckpointTrigger` | Chaque checkpoint | Prévient `BallRespawn` qu'un checkpoint est atteint. |
| `HoleTrigger` | Chaque trou et la zone de chute | Renvoie la bille au dernier checkpoint. |
| `GoalTrigger` | Goal | Prévient le `GameManager` que le niveau est terminé. |
| `GameManager` | GameManager (un par niveau) | Chronomètre, chutes, gemmes, meilleur temps, panneau de fin, niveau suivant. |
| `GameData` | (classe statique) | Temps et chutes totaux entre les scènes, format du temps, clés des records. |
| `PauseMenu` | PauseManager | Pause (Échap / Start), recommencer (R), reprendre, quitter vers le menu. |
| `MainMenu` | MenuManager | Jouer, quitter, afficher et effacer les meilleurs temps. |
| `Gem` | Chaque gemme | Tourne sur elle-même ; ramassée quand la bille la touche. |
| `Spinner` | Barre qui tourne | Fait tourner un Rigidbody cinématique. |
| `MovingWall` | Mur mobile | Déplace un Rigidbody cinématique en allers-retours. |
| `BallRollSound` | RollSound (enfant de Ball) | Volume et hauteur du roulement selon la vitesse de la bille. |
| `UIButtonSounds` | Canvas | Son de clic pour chaque bouton. |
| `VolumeSlider` | Curseur de volume (Menu) | Règle et sauvegarde le volume général. |
| `MenuBoardDemo` | MenuBoard (Menu) | Plateau animé en fond du menu. |
| `TitlePulse` | Titre du menu | Petite animation du titre. |

## Problèmes connus et limitations

Aucun bug majeur n'est actuellement connu après les tests effectués sur les trois niveaux.
Les limitations suivantes restent présentes :

* **Support de la manette :** les commandes pour incliner le plateau et mettre le jeu en pause sont prévues pour une manette, mais elles n'ont pas encore été testées avec une manette physique.
* **Navigation dans les menus :** les menus et les boutons se contrôlent uniquement avec la souris.
* **Sauvegarde locale :** les meilleurs temps sont enregistrés localement sur l'ordinateur avec `PlayerPrefs`. Ils ne sont pas partagés entre plusieurs ordinateurs.

Les problèmes rencontrés pendant le développement ont été corrigés :

* La bille était projetée en l'air lors de l'inclinaison du plateau : ce problème a été corrigé en réduisant la vitesse d'inclinaison (`Tilt Speed`).
* La bille disparaissait parfois après le retour au Checkpoint 2 : ce problème a été corrigé en enregistrant la position du checkpoint dans le repère local du plateau (`Board`).

## Tests

Tous les points de test (ce qui a été testé, résultat attendu, OK / KO et explication en cas d'échec) sont dans le tableau de tests rempli, livré avec ce projet (`test_points.pdf`).

## Crédits

- Conception et code : Roumaissae KAINE et Soumya AZAQAQ (d'après le projet de cours « Labyrinthe à bascule »).
- Effets sonores, musiques et image de fond du menu : générés pour ce projet.
- Réalisé avec Unity 6, Input System et TextMeshPro.
