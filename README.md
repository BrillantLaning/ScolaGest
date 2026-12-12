# ScolaGest

ScolaGest est une application de gestion scolaire écrite avec Laravel. Pour le moment, elle affiche la liste des étudiants enregistrés en base avec leur date de naissance. Les notes, les bulletins et la gestion des comptes viendront plus tard.

Le dépôt sert de support à la partie III du cours LIG524 (Git avancé, collaboration et CI/CD).

## Prérequis

- PHP 8.3 ou supérieur
- Composer
- Node.js et npm

## Installation

```bash
git clone https://github.com/Skyl-Arch/ScolaGest.git
cd ScolaGest
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
```

Pour lancer le projet en local :

```bash
php artisan serve
npm run dev
```

L'application est disponible sur http://localhost:8000. La liste des étudiants se trouve sur `/etudiants`.

## Tests

Les tests utilisent PHPUnit :

```bash
php artisan test
```

La page des étudiants est couverte par `tests/Feature/StudentListTest.php`.

## Organisation du code

- `app/Models/Student.php` : le modèle des étudiants
- `app/Http/Controllers/StudentController.php` : le contrôleur de la page `/etudiants`
- `database/migrations` : les tables `students`, `users`, `cache` et `jobs`
- `resources/views/students/index.blade.php` : l'affichage de la liste
- `routes/web.php` : les routes de l'application

## Branches

Le dépôt fonctionne avec deux branches permanentes : `main` pour la version stable et `develop` pour l'intégration. Le travail se fait sur des branches `feature/...` ou `fix/...`, puis passe par une pull request vers `develop`.

C'est détaillé dans `docs/WORKFLOW.md`.

## Règles du dépôt

Ne pas mettre de mot de passe ni de clé API dans le dépôt, et ne pas réécrire l'historique d'une branche partagée.
