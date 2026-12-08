# Mini-CMS

## Description

Mini-CMS est le projet fil rouge de l'Atelier Framework Côté Serveur (Laravel 13, PHP 8.3+), 3e année MDW, ISET Sidi Bouzid.

**Auteur :** Dhouha Hamdi
**Groupe :** MDW33

C'est une petite plateforme de publication : des pages publiques, un back-office authentifié pour écrire des articles, et une API JSON protégée par des jetons. Le projet est construit session après session ; chaque étape est marquée par un tag Git.

## Fonctionnalités

- Pages publiques : accueil, à propos, heure du serveur.
- Liste paginée des articles publiés, détail d'un article, archives par année, articles d'une catégorie et articles d'un tag.
- Comptes : inscription, connexion, déconnexion (session et formulaire CSRF).
- Deux rôles : `admin` et `author`. Un auteur ne peut modifier ou supprimer que ses propres articles ; un administrateur peut gérer tous les articles.
- Un brouillon n'est visible que par son auteur et les administrateurs.
- Back-office des catégories et des tags réservé aux administrateurs.
- Messages de validation, pages 404 et 503 en français, dans le layout du site.
- API JSON en lecture publique (articles, catégories, tags) et en écriture protégée par un jeton Sanctum.
- Suite de tests Pest couvrant les pages, l'authentification, les autorisations et l'API.

## Installation

Prérequis :

* PHP 8.3 ou plus, avec les extensions `curl`, `fileinfo`, `mbstring`, `openssl`, `pdo_sqlite`, `sqlite3` et `zip` activées dans `php.ini`.
* Composer.
* Node.js LTS et npm.
* Git.

La base de données par défaut est SQLite (`DB_CONNECTION=sqlite` dans `.env.example`). Si Artisan propose de créer `database/database.sqlite`, répondez oui.

### Bash

```bash
git clone https://github.com/dhouhahamdi93-byte/mini-cms.git
cd mini-cms
composer install
npm install
npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
php artisan test
composer run dev
```

### PowerShell

```powershell
git clone https://github.com/dhouhahamdi93-byte/mini-cms.git
cd mini-cms
composer install
npm install
npm run build
copy .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
php artisan test
composer run dev
```

Ouvrir ensuite http://localhost:8000 (adresse de l'application, différente de l'adresse de Vite sur le port 5173).

`npm run build` est indispensable : sans le manifeste Vite, les pages échouent avec `Vite manifest not found`.

## Comptes de test

Le seeder crée un administrateur et deux auteurs. Tous les comptes ont le mot de passe `password`.

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | `test@example.com` | `password` |
| Auteur | e-mail généré aléatoirement | `password` |

Pour retrouver l'e-mail d'un auteur :

```bash
php artisan tinker --execute="echo App\Models\User::where('role', 'author')->value('email');"
```

## API

Toutes les réponses sont en JSON. Envoyez l'en-tête `Accept: application/json` avec `curl.exe` pour obtenir les erreurs en JSON.

### Endpoints

| Méthode | URI | Accès | Description |
|---|---|---|---|
| GET | `/api/posts` | Public | Articles publiés, paginés ; `?per_page=` de 1 à 50 (5 par défaut), filtres `?category=<slug>` et `?tag=<slug>`. |
| GET | `/api/posts/{post}` | Public | Un article publié ; un brouillon renvoie 403 et un identifiant inconnu 404. |
| GET | `/api/categories` | Public | Catégories triées par nom, avec `posts_count` (articles publiés). |
| GET | `/api/categories/{category}` | Public | Une catégorie, avec `posts_count`. |
| GET | `/api/tags` | Public | Tags triés par nom, avec `posts_count` (articles publiés). |
| GET | `/api/tags/{tag}` | Public | Un tag, avec `posts_count`. |
| POST | `/api/login` | Public | Renvoie un jeton Sanctum (`token`, `token_type`). |
| POST | `/api/logout` | Jeton | Révoque le jeton courant (204, sans corps). |
| GET | `/api/user` | Jeton | Compte associé au jeton. |
| POST | `/api/posts` | Jeton | Crée un article appartenant au porteur du jeton. |
| PUT/PATCH | `/api/posts/{post}` | Jeton + `PostPolicy` | Modifie un article ; l'auteur ne peut modifier que le sien. |
| DELETE | `/api/posts/{post}` | Jeton + `PostPolicy` | Supprime un article ; l'auteur ne peut supprimer que le sien. |

Les réponses passent par `PostResource`, `CategoryResource` et `TagResource` : ni e-mail ni rôle des auteurs, dates au format ISO 8601 et pagination `data` / `links` / `meta` pour la liste des articles.

### Authentification par jeton

Le groupe de routes `api` n'utilise ni session ni cookie. Un client présente donc un jeton à chaque requête :

1. `POST /api/login` avec `email` et `password` renvoie un jeton `Bearer`.
2. Envoyez ce jeton dans l'en-tête `Authorization: Bearer <jeton>` sur les routes protégées.
3. `POST /api/logout` révoque le jeton courant, sans toucher aux autres jetons du compte.

Un mot de passe faux renvoie 422 avec le message « Ces identifiants ne correspondent à aucun compte. » (message neutre, qui ne dit pas si l'e-mail existe).

### Codes d'erreur

| Code | Signification |
|---|---|
| 200 | Lecture réussie. |
| 201 | Article créé ou jeton émis. |
| 204 | Suppression ou déconnexion réussie, sans corps. |
| 401 | Jeton absent, invalide ou révoqué (`Unauthenticated.`). |
| 403 | Action interdite : brouillon demandé par un visiteur, ou article d'un autre auteur. |
| 404 | Article, catégorie ou tag inconnu, en JSON. |
| 422 | Validation échouée, avec les messages en français (`errors`). |

### Exemple curl.exe

Connexion, puis déconnexion avec le jeton obtenu (remplacez seulement `VOTRE_JETON` ; la déconnexion répond 204 et n'affiche aucun corps) :

```bat
curl.exe -X POST -H "Accept: application/json" -H "Content-Type: application/json" -d "{\"email\":\"test@example.com\",\"password\":\"password\"}" http://localhost:8000/api/login

curl.exe -X POST -H "Accept: application/json" -H "Authorization: Bearer VOTRE_JETON" http://localhost:8000/api/logout
```

## Captures d'écran

### Page d'accueil

![Page d'accueil de Mini-CMS](screenshots/s01-accueil.png)

### Page Bienvenue

![Page Bienvenue](screenshots/s01-bienvenue.png)

### Liste des routes

![Sortie de php artisan route](screenshots/s01-route-list.png)

### Page À propos

![Page À propos](screenshots/s02-a-propos.png)

### Accueil avec le layout

![Page d'accueil avec le layout](screenshots/s03-accueil.png)

### Liste des articles

![Liste des articles](screenshots/s03-articles.png)

### Détail d'un article

![Détail d'un article](screenshots/s03-article.png)

### Session 04

![Liste des articles](screenshots/s04-articles.png)

### Session 05

![Liste paginée des articles](screenshots/s05-articles.png)

![Formulaire avec erreurs de validation](screenshots/s05-formulaire.png)

### Session 06

![Formulaire de modification prérempli](screenshots/s06-modification.png)

![Confirmation de suppression](screenshots/s06-suppression.png)

### Session 07

![Liste des articles avec leur catégorie, leur auteur et leurs tags](screenshots/s07-liste-relations.png)

![Page d'un article avec ses tags et les articles de la même catégorie](screenshots/s07-detail-tags.png)

### Session 08

![Formulaire de modification avec la catégorie et les tags](screenshots/s08-formulaire-relations.png)

![Page des articles d'une catégorie](screenshots/s08-page-categorie.png)

### Session 09

![Page d'un article avec le message flash « Article créé. »](screenshots/s09-message-flash.png)

![Page Article introuvable pour un identifiant inexistant](screenshots/s09-article-introuvable.png)

### Session 10

Back-office des catégories et des tags, messages de validation en français, pages 404 et 503 dans le layout du site.

![Formulaire de catégorie envoyé vide, avec les messages de validation en français](screenshots/s10-validation.png)

![Page 404 du site pour une adresse inconnue](screenshots/s10-404.png)

### Session 11

![Barre de navigation d'un utilisateur connecté, avec le message « Vous êtes connecté. »](screenshots/s11-connexion.png)

![Page 403 quand un auteur ouvre la modification de l'article d'un autre auteur](screenshots/s11-interdit.png)

### Session 12

![Page 403 « Réservé aux administrateurs. » pour un compte auteur sur /admin/tags](screenshots/s12-admin-interdit.png)

![Barre de navigation d'un compte auteur, sans les liens Catégories et Tags](screenshots/s12-menu-auteur.png)

### Session 13

![Postman : réponse JSON de GET /api/posts?per_page=2, avec data, links et meta](screenshots/s13-postman-liste.png)

![Postman : réponse 422 de GET /api/posts?per_page=500, avec le message en français](screenshots/s13-postman-422.png)

### Session 14

![Postman : POST /api/posts avec un jeton Bearer, onglet Body, réponse 201 Created](screenshots/s14-postman-201.png)

![Postman : PUT sur l'article d'un autre auteur, réponse 403](screenshots/s14-postman-403.png)

### Session 15

![Postman : réponse JSON de GET /api/tags, avec data et posts_count pour chaque tag](screenshots/s15-postman-tags.png)

![Postman : réponse 404 pour un tag inconnu, avec la clé message](screenshots/s15-postman-tag-404.png)

## Choix d'architecture

### Pourquoi les écritures de l'API passent par PostPolicy

L'API et le site utilisent la même PostPolicy, comme ça la règle sur qui peut modifier un article est écrite à un seul endroit.

### Pourquoi preventLazyLoading est activé

preventLazyLoading est activé pour voir tout de suite quand j'oublie with(), sinon le site fait trop de requêtes sans que je m'en rende compte.

### Pourquoi l'API utilise des jetons et non la session

L'API utilise des jetons parce qu'un client comme Postman n'a pas de cookie de session.

## Comparaison avec le starter kit Livewire

| Critère | Mini-CMS (authentification manuelle) | Starter kit Livewire |
|---|---|---|
| Routes d'authentification | Écrites à la main dans `routes/web.php` (`register`, `login`, `logout`). | Déclarées par Fortify dans `vendor` : `/login` n'apparaît pas avec `route:list --except-vendor`. |
| Inscription | `app/Http/Controllers/Auth/RegisterController.php` (`create`, `store`) et son formulaire Blade. | Page Livewire du kit, avec vérification de l'e-mail. |
| Connexion | `app/Http/Controllers/Auth/LoginController.php` (`store`) : `Auth::attempt` puis régénération de la session. | Page Livewire/Fortify, session régénérée par le paquet. |
| Déconnexion | `app/Http/Controllers/Auth/LoginController.php` (`destroy`) : `invalidate()` et `regenerateToken()`. | Déconnexion Fortify, mêmes protections de session. |
| Limitation des tentatives | Absente : aucun `RateLimiter` dans `routes/web.php` ni dans `app/Providers/AppServiceProvider.php`. | Assurée par Fortify (`RateLimiter`). |
| Mot de passe oublié | Absent : aucune route correspondante dans `routes/web.php`. | Pages et e-mails fournis par Fortify. |
| Vérification de l'e-mail | Absente : `app/Models/User.php` n'implémente pas `MustVerifyEmail`. | Fournie (`MustVerifyEmail`, lien signé). |
| Double authentification | Absente : aucun code 2FA dans `app/Http/Controllers/Auth/LoginController.php`. | Fournie par Fortify (2FA et codes de récupération). |
| Rôles et autorisations | Écrits à la main dans `app/Models/User.php` (`role`, `isAdmin()`), `app/Providers/AppServiceProvider.php` (Gates), `app/Policies/PostPolicy.php` et `app/Http/Middleware/EnsureUserIsAdmin.php`. | Non fournis : Fortify ne gère que l'authentification. |
| Tests | Pest : `tests/Feature/AuthTest.php`, `AuthorizationTest.php`, `AdminAccessTest.php` et `PostVisibilityTest.php`. | Tests d'authentification du kit ; autorisations à tester soi-même. |

Ce que je garderais du kit dans un vrai projet : la vérification de l'e-mail et le mot de passe oublié, car ce sont des mécanismes longs à écrire et faciles à rater, et une erreur peut laisser quelqu'un prendre le contrôle d'un compte.
