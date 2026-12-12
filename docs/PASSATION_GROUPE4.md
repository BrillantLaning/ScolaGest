# Fiche de passation — Groupe 4 → Groupe 5

**Thème du groupe 4 :** Git avancé (conflits, rebase, stash, cherry-pick et tags).

## 1. Ce que l'on a reçu du groupe 3

- `develop` à jour, avec la date de naissance des étudiants et la Pull Request #6 déjà fusionnée.
- La page `/etudiants`, son contrôleur, sa migration et ses tests.
- Le workflow de branches installé par le groupe 2 (`main`, `develop`, `feature/*`) et décrit dans `docs/WORKFLOW.md`.

## 2. Ce que l'on a fait

| Élément | Détail |
|---|---|
| Conflit provoqué puis résolu | Deux branches modifiaient le titre de `resources/views/students/index.blade.php`. La fusion s'est arrêtée sur un conflit, les marqueurs ont été retirés à la main et le titre retenu est **Étudiants inscrits à ScolaGest**. Le déroulé est dans `docs/THEME4_EXERCICE_PRATIQUE.md` |
| `git stash` / `git stash pop` | Le titre de l'onglet a été mis de côté, puis remis en place |
| `git cherry-pick` | Un commit de `feature/essais` a été copié seul (la légende du tableau). Le commit « Essai à ne pas garder » est resté sur la branche d'origine |
| `git rebase -i HEAD~3` | Trois commits locaux, dont deux « wip », ont été regroupés en un seul |
| Tag de version | Tag annoté `v0.1.0-demo`, poussé sur le dépôt |
| Merge / rebase, SemVer, hooks, `.gitattributes` | Résumés dans `docs/GIT_AVANCE.md` et dans la fiche du thème 4 |

## 3. Fichiers ajoutés ou modifiés

```
README.md
docs/GIT_AVANCE.md
docs/THEME4_EXERCICE_PRATIQUE.md
docs/PASSATION_GROUPE4.md
resources/views/students/index.blade.php
```

## 4. Comment récupérer le travail

```bash
git clone https://github.com/Skyl-Arch/ScolaGest.git
cd ScolaGest
git fetch --all --tags
git switch develop
git log --oneline --graph --all
git tag -n
```

Le travail du groupe 4 est sur la branche `feature/theme4-git-avance`. Elle n'est pas encore fusionnée dans `develop` : il reste à ouvrir la Pull Request. En attendant, on peut la consulter avec :

```bash
git switch feature/theme4-git-avance
```

## 5. Ce qui reste à faire pour le groupe 5

- Travailler depuis `develop`, une fois la branche du groupe 4 fusionnée.
- Créer le workflow `.github/workflows/ci.yml` et le déclencher sur `push` et `pull_request`.
- Installer PHP 8.3, lancer `composer install`, puis `php artisan test` et un contrôle de style.
- Provoquer volontairement une erreur pour montrer qu'un pipeline peut échouer et bloquer une fusion.
- Ne jamais mettre de secret dans le YAML : passer par les Secrets GitHub.

## 6. Problèmes connus

- Les tests PHP n'ont pas été relancés sur le poste de démonstration, car PHP n'y était pas installé. Le groupe 5 les exécutera dans la CI.
- Les commits du groupe 4 avaient d'abord été créés avec le nom du compte du groupe 2 (YANETI MONGLO Habib Joseph) alors qu'ils appartiennent au groupe 4. Ils ont été réattribués à MIKE KILLIAN BELINGA, ce qui a réécrit l'historique de la branche et provoqué un force push, visible dans l'onglet « Activity ». Aucune autre branche n'a été touchée.
- `v0.1.0-demo` est un tag de démonstration. La version officielle `v0.1.0` se posera sur `main` lorsque `develop` y sera fusionnée.
- La branche du groupe 4 n'est pas encore fusionnée dans `develop` (Pull Request à ouvrir).
