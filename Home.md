# Bienvenue sur le wiki d'advent_calendar

Ce wiki explique **comment travailler dans ce dépôt et dans l'organisation**, pour que n'importe quel contributeur (y compris futur toi) sache où aller et quoi faire.

## Sommaire

- [Organisation du projet](#organisation-du-projet)
- [Workflow Git : de l'issue à la mise en production](#workflow-git--de-lissue-à-la-mise-en-production)
- [Issues, Milestones et Projects](#issues-milestones-et-projects)
- [Sécurité](#sécurité)
- [Environnement de développement](#environnement-de-développement)
- [Échéance du projet](#échéance-du-projet)

## Organisation du projet

`advent_calendar` est un calendrier de l'avent interactif : un défi/mini-projet par jour, du 1er au 24 décembre. L'application est coupée en deux parties :

- `front/` — application React + Vite
- `back/` — API Express + Node.js + better-sqlite3
- `k8s/` — manifestes Kubernetes (déploiement alternatif à Docker Compose)
- `docker-compose.yml` — lance front + back ensemble
- `.github/` — workflows CI/CD, Dependabot, templates d'issues et de pull requests

Voir le [README](https://github.com/MP329COde/advent_calendar#readme) pour l'installation et le déploiement en détail.

## Workflow Git : de l'issue à la mise en production

1. **Partir d'une issue.** Toute nouvelle fonctionnalité, tout jour du calendrier, tout correctif doit avoir une issue associée (utiliser les templates disponibles dans *Issues → New issue*).
2. **Créer une branche dédiée** depuis `main` :
   - `jour-XX-description` pour un jour du calendrier (ex. `jour-03-formulaire-contact`)
   - `fix-description` pour un correctif
   - `feature-description` pour une amélioration transverse
3. **Développer** dans `front/` et/ou `back/`, en respectant le lint (`npm run lint` côté `front/`).
4. **Ouvrir une pull request** vers `main` avec le template fourni, en liant l'issue correspondante (`Closes #XX`).
5. **Attendre que la CI passe** : les deux checks obligatoires sont *Front - lint & build* et *Back - install & test*.
6. **Merger** une fois la PR approuvée et la CI verte. La branche `main` est protégée : impossible de pousser directement dessus, pas de force-push, pas de suppression de branche.

Aucun développement ne doit se faire directement sur `main`.

## Issues, Milestones et Projects

- **Issues** = les tickets individuels (une tâche, un bug, un jour du calendrier). Chaque jour du calendrier (Jour 01 à Jour 24) a sa propre issue.
- **Milestones** = un objectif avec une échéance, qui regroupe toutes les issues à terminer pour cette échéance. Ici, un seul milestone : *Prêt pour le 15 novembre 2026*, qui regroupe l'infrastructure ET les 24 jours de contenu.
- **Projects** = le tableau de bord (Kanban) qui donne une vue d'ensemble de l'avancement de toutes les issues/PRs (colonne *Todo / In Progress / Done*). Le projet **Advent Calendar 2026** ajoute automatiquement toute nouvelle issue ou pull request ouverte dans ce dépôt.

En résumé : une **Issue** décrit *quoi faire*, un **Milestone** dit *pour quand*, un **Project** montre *où on en est*.

## Sécurité

Ce dépôt applique en continu :

- **Dependabot** (mises à jour + alertes de sécurité automatiques)
- **Secret scanning + push protection** (blocage des secrets avant qu'ils soient poussés)
- **CodeQL** (analyse statique du code à chaque push/PR)
- **Protection de la branche `main`** (PR obligatoire, CI obligatoire, pas de force-push, pas de suppression)

Voir [SECURITY.md](https://github.com/MP329COde/advent_calendar/blob/main/SECURITY.md) pour signaler une vulnérabilité.

Ne jamais committer de fichier `.env` réel : se baser uniquement sur les fichiers `.env.example`.

## Environnement de développement

```bash
# Backend
cd back
npm install
cp .env.example .env
npm run dev

# Frontend
cd front
npm install
npm run dev
```

Déploiement local complet avec Docker Compose :

```bash
docker compose up --build -d
```

Détails complets (Kubernetes inclus) dans le [README](https://github.com/MP329COde/advent_calendar#readme).

## Échéance du projet

Contrainte du projet : **tout doit être prêt le 15 novembre 2026**, infrastructure et 24 jours de contenu inclus. Aucun développement n'est prévu pendant le mois de décembre : le calendrier doit tourner automatiquement du 1er au 24 décembre sans intervention.

Suivre l'avancement sur le [Project "Advent Calendar 2026"](https://github.com/users/MP329COde/projects/1) et le [Milestone](https://github.com/MP329COde/advent_calendar/milestones).
