# Conventions de l'équipe

Le détail est dans `CONTRIBUTING.md` à la racine du dépôt. Voici l'essentiel.

## Branches (GitFlow)

- `main` : versions publiées, chaque version porte un tag `vX.Y.Z`.
- `develop` : intégration du travail en cours.
- `feature/<n°>-<sujet>` ou `fix/<n°>-<sujet>` : une issue, créée depuis `develop`.
- `release/<version>` : préparation d'une version, depuis `develop`.
- `hotfix/<version>` : correctif en production, depuis `main`.
- Personne ne pousse sur `main` ni sur `develop` : tout passe par une pull request relue par un autre membre.
- Jamais de `git push --force` sur une branche partagée.

## Commits

Format Conventional Commits : `type(portée): description`, par exemple `feat(notes): moyenne pondérée`.
Un commit = une modification logique. Pas de « wip », pas de « correction typo » : on nettoie avec `git rebase -i develop` avant la revue.

## Pull requests et revue

- La pull request vise `develop` et contient `Closes #<numéro>`.
- Un autre membre relit et commente pour de vrai ; au moins une approbation et une CI verte.
- Les conflits se résolvent en local, puis on pousse.
- L'usage d'une IA est signalé dans la description de la pull request.

## Versions

`release/X.Y.Z` depuis `develop`, numéro de version changé, pull request vers `main`, tag annoté `vX.Y.Z`, puis report dans `develop`.
La release GitHub et le site se mettent à jour automatiquement (GitHub Actions).

## Incidents

Une issue, une branche `hotfix/<version>` depuis `main`, une nouvelle version publiée si nécessaire, et un récit dans le [Journal des incidents](Journal-des-incidents).
