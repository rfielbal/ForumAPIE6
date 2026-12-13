# Forum — API Symfony

Projet en équipe · BTS SIO SLAM · Situation 2

[Client Flutter](https://github.com/rfielbal/ForumE6/tree/gestion-utilisateurs) · [Documentation technique et MCD](https://github.com/rfielbal/ForumE6/blob/gestion-utilisateurs/docs/Forum.md) · [API hébergée](https://4719.s3.nuage-peda.fr/forum/api)

## Gestion des comptes

La branche `gestion-utilisateurs` définit les champs disponibles à la création et à la modification du compte. L’application hébergée utilise le préfixe `/forum` devant les routes locales.

| Route locale | Fonction |
| --- | --- |
| `POST /api/users` | `user:write` accepte prénom, nom, e-mail et mot de passe. `UserStateProcessor` hache le mot de passe. |
| `POST /api/authentication_token` | Symfony vérifie les identifiants. `AuthenticationSuccessListener` complète la réponse avec `data.id`. |
| `GET /api/users/{id}` | Flutter lit le profil du membre connecté avec le jeton JWT. |
| `PATCH /api/users/{id}` | `user:profile` limite les changements au prénom, au nom et à l’e-mail. Le titulaire ou un administrateur peut modifier le compte. |

Le groupe `user:item` limite les réponses de création, de lecture et de modification aux données du profil. Ces changements ont été vérifiés en local sur MariaDB. La branche Git et le serveur hébergé ont des cycles de mise à jour distincts.

## Exécution locale

Prévoir PHP compatible avec `composer.lock`, Composer et une base MariaDB dédiée. Créer `.env.local` et y définir `DATABASE_URL`, `APP_SECRET` et `JWT_PASSPHRASE` avec des valeurs locales. Laisser les clés générées dans `config/jwt` hors du dépôt.

```sh
composer install
php bin/console lexik:jwt:generate-keypair
php bin/console doctrine:database:create --if-not-exists
php bin/console doctrine:migrations:migrate
php -S 127.0.0.1:8000 -t public public/index.php
```

Ouvrir [le catalogue local](http://127.0.0.1:8000/api). Le client Flutter de la branche utilise par défaut le serveur de la 4719.
