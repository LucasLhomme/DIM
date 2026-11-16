# 🦀 DIM — Disney Infinity Modding

> **Umbrella repository uniting all open-source Disney Infinity 3.0 (PC) modding projects, tools, and extensions created and maintained by [Lucas Lhomme (Crabe)](https://github.com/LucasLhomme).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Submodules](https://img.shields.io/badge/Git-Submodules-orange.svg)](#structure-du-projet)
[![Platform](https://img.shields.io/badge/Platform-Disney%20Infinity%203.0%20(PC)-purple.svg)](https://github.com/LucasLhomme/DIM)

---

## 📂 Structure du Projet

L'ensemble des projets publics est regroupé par rôle au sein de l'arborescence :

```text
DIM/
├── core/
│   └── CrabeLoader/                   # Modloader C++/Octane Engine pour DI 3.0
├── multiplayer/
│   └── DisneyInfinity-SplitScreenMods/ # Mod 2-joueurs en écran scindé (PC)
├── tools/
│   └── DisneyInfinityCreator/         # Outils de création d'assets et scripts de build
└── mods/
    ├── CrabeMenu/                     # Menu & UI in-game injecté via CrabeLoader
    ├── DisneyInfinityPortal/          # Émulation & gestion du portail / figurines
    └── DisneyInfinityComplete/        # Déblocage de contenu, skilltrees et personnages
```

---

## 📦 Projets Inclus

| Catégorie | Dépôt | Description |
| :--- | :--- | :--- |
| **Core** | [`core/CrabeLoader`](https://github.com/LucasLhomme/CrabeLoader) | Modloader C++ open-source exploitant le moteur Octane pour charger dynamiquement du code et des mods. |
| **Multiplayer** | [`multiplayer/DisneyInfinity-SplitScreenMods`](https://github.com/LucasLhomme/DisneyInfinity-SplitScreenMods) | Support du mode multijoueur local en écran partagé à 2 joueurs sur PC. |
| **Tools** | [`tools/DisneyInfinityCreator`](https://github.com/LucasLhomme/DisneyInfinityCreator) | Suite d'outils et scripts d'automatisation pour créer, packager et tester des mods. |
| **Mods** | [`mods/CrabeMenu`](https://github.com/LucasLhomme/CrabeMenu) | Menu overlay intégré au jeu permettant de configurer les mods et d'accéder aux fonctionnalités en temps réel. |
| **Mods** | [`mods/DisneyInfinityPortal`](https://github.com/LucasLhomme/DisneyInfinityPortal) | Gestion / émulation logicielle du portail Disney Infinity et suivi de la progression des figurines. |
| **Mods** | [`mods/DisneyInfinityComplete`](https://github.com/LucasLhomme/DisneyInfinityComplete) | Mod de complétion pour débloquer l'ensemble des personnages et arbres de compétences. |

---

## 🚀 Prise en main

### 1. Cloner le hub avec tous les sous-projets

Pour récupérer l'ensemble des dépôts d'un seul coup avec leur code :

```bash
git clone --recurse-submodules https://github.com/LucasLhomme/DIM.git
cd DIM
```

*(Si vous aviez déjà cloné sans le drapeau `--recurse-submodules`, lancez simplement `git submodule update --init --recursive`)*.

### 2. Mettre à jour tous les sous-modules sur leur dernier `main`

Chaque sous-module est configuré pour suivre sa branche `main` respective. Pour synchroniser tous les dépôts avec leur dernière version sur GitHub :

```bash
git submodule update --remote --merge
```

### 3. Travailler dans un sous-module

Pour développer dans un des sous-projets :
```bash
cd core/CrabeLoader
git checkout main
# Vous êtes directement dans le repo CrabeLoader sur sa branche de travail
```

---

## 📜 Licence & Crédits

Tous les projets réunis dans ce dépôt sont **open-source** et libres d'utilisation sous licence **MIT avec attribution obligatoire**.

> **Condition d'attribution :**
> Vous êtes libre d'utiliser, étudier, modifier et redistribuer ces projets, à la seule condition de **conserver la mention de crédit à l'auteur original : Lucas Lhomme (Crabe)** dans vos documentations, crédits ou dérivés.

Voir le fichier [`LICENSE`](LICENSE) pour le texte complet.
