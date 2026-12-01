# GravityRunner

Projet de jeu vidéo réalisé dans le cadre du cours de **Conception de Jeux Vidéo** — ENSIM 5e année.

## Description

GravityRunner est un jeu de type *endless runner* en vue de côté (side-scroller) où le joueur contrôle un personnage qui avance automatiquement et doit éviter des obstacles en retournant la gravité. Un système d'énergie limite les retournements et introduit une gestion stratégique via le ralenti.

## Prérequis

- Unreal Engine 5.8
- Système d'exploitation : Windows 10/11

## Lancer le projet

1. Ouvrir **GravityRunner.uproject** avec Unreal Engine 5.8
2. Lancer la scène **Lvl_GravityRunner** (Content/GravityRunner/Maps/)
3. Appuyer sur **Play** dans l'éditeur

## Contrôles

| Action              | Clavier     | Manette              |
|---------------------|-------------|----------------------|
| Retourner gravité   | F           | Bouton A             |
| Activer le ralenti  | Espace      | Gâchette haute gauche (LB) |
| Désactiver ralenti  | Relâcher Espace | Relâcher LB      |
| Redémarrer         | R           | —                    |

## Mécaniques de jeu

### Retournement de gravité
- Appuyez sur **F** (ou bouton **A** manette) pour inverser la gravité.
- Le personnage se retourne et peut courir au plafond.
- Chaque retournement consomme de l'**énergie** (`EnergyFlipCost`).
- Si l'énergie est insuffisante, le retournement est bloqué.

### Système d'énergie
- La jauge d'énergie se recharge automatiquement au fil du temps (`EnergyRechargeRate`).
- Le ralenti draine l'énergie en continu (`EnergySlowMoCostPerSec`).
- La barre d'énergie est visible en permanence dans le HUD.

### Ralenti
- Maintenir **Espace** (ou **LB** manette) réduit la dilatation temporelle à 0,5×.
- Utile pour anticiper les obstacles ou se positionner précisément.
- Consomme de l'énergie tant qu'il est actif.

### Zones de gravité (BP_GravityZone)
- Des zones spéciales retournent automatiquement la gravité du joueur à l'entrée.
- Utilisées dans les niveaux pour créer des passages contraints.

### Score
- Le score augmente automatiquement en fonction du temps de survie.
- Le score est affiché dans le HUD en temps réel.

### Game Over
- Toucher un obstacle déclenche le game over.
- Un écran de fin s'affiche avec le score final.
- Appuyer sur **R** pour recommencer.

## Structure du projet

```
Content/GravityRunner/
├── Blueprints/
│   ├── BP_GravityRunnerCharacter   — Personnage joueur (gravité, énergie, ralenti)
│   ├── BP_GravityRunnerGameMode    — Mode de jeu
│   ├── BP_Obstacle                 — Obstacle généré procéduralement
│   ├── BP_ObstacleSpawner          — Générateur d'obstacles
│   └── BP_GravityZone             — Zone de retournement automatique
├── Maps/
│   └── Lvl_GravityRunner           — Scène principale
└── UI/
    ├── WBP_HUD                     — Affichage score + énergie
    └── WBP_GameOver                — Écran de fin de partie
```

## Étapes réalisées

| Étape | Description | Statut |
|-------|-------------|--------|
| 1 | Niveau, personnage, obstacles procéduraux | ✓ |
| 2 | Système d'énergie + HUD dynamique | ✓ |
| 3 | Multimodalité (clavier + manette, ralenti) | ✓ |
| 4 | Zones pédagogiques (BP_GravityZone) | ✓ |
| 5 | Documentation | ✓ |

## Auteur

**Franck Jaures** — ENSIM, promotion 2026
