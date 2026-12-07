# Suivi d'avancement du binôme

> Fichier à remplir au fil du projet et à rendre au format Markdown.
> Garder la structure telle quelle : remplacer uniquement les champs `…` et cocher les cases `[x]`.

## Identité du binôme

| Champ | Valeur |
|---|---|
| Membre 1 (nom, prénom) | Herman-555 |
| ETU 1 (numéro étudiant du membre 1) | 4024|
| Membre 2 (nom, prénom) | kingcoder22 |
| ETU 2 (numéro étudiant du membre 2) | 3954|
| Contexte choisi (gargote, papeterie, autre) | Autre : concession automobile |
| Nom du projet | Concession Voiture (`concessionvoiture`) |
| Adresse du dépôt Git | https://github.com/Herman-555/concessionvoiture.git |

**Légende des statuts :** `À faire` · `En cours` · `Terminé` · `Bloqué`

---

## Vue d'ensemble

| # | Étape | Statut | Date de fin |
|---|---|---|---|
| 1 | Organisation du binôme | En cours | 2026-12-05 |
| 2 | Environnement installé | Terminé | 2026-12-05 |
| 3 | Premier « Hello » avec Flight | Terminé | 2026-12-05 |
| 4 | Cahier des charges lu et note de recherche commencée | Terminé | 2026-12-07 |
| 5 | Modèle de données et base SQLite | En cours | 2026-12-07 |
| 6 | Première entité de bout en bout (clients) | Terminé | 2026-12-07 |
| 7 | Authentification et rôles | Terminé | 2026-12-07 |
| 8 | Maquettes et retours visuels | Terminé | 2026-12-07 |
| 9 | Jalon de fin de séance | En cours | … |

---

## Étape 1 : Organisation du binôme

- [x] Contexte et nom du projet choisis
- [x] Dépôt Git partagé créé, les deux membres y ont accès
- [x] `.gitignore` en place (au minimum `vendor/`)
- [ ] Règles de travail écrites (branches, messages de commit)

**Répartition du travail pour cette étape :** Membre 1 a créé le dépôt, le `.gitignore` et les branches. Membre 2 a travaillé sur la branche `liste` et les Pull Requests `#1` et `#2`.

**Difficultés rencontrées :

---

## Étape 2 : Environnement

- [x] PHP installé (version : PHP 8.2.12)
- [x] Composer installé (version : Composer 2.10.3)
- [x] Extension `pdo_sqlite` présente 
- [x] Environnement identique ou comparable chez les deux membres

**Difficultés rencontrées et solutions trouvées : Lors de l'ajout de la table `roles` et de `user_roles`, il a fallu supprimer l'ancienne base SQLite locale et relancer `php database/migrate.php` pour réappliquer proprement le schéma initial.

---

## Étape 3 : Premier « Hello » avec Flight

- [x] FlightPHP installé
- [x] Une première route répond dans le navigateur
- [x] Choix de départ : ~~minimal~~ / squelette (barrer la mention inutile)
- [x] Le rôle de chaque dossier ou fichier principal est compris

**Explication, en 3 lignes, du chemin parcouru par une requête (navigateur, route, réponse) :**

Le navigateur appelle `public/index.php`, qui charge la configuration et les routes. Flight trouve le bon contrôleur. Celui-ci vérifie les droits, récupère les données et renvoie une page HTML ou du JSON ou autre .

---

## Étape 4 : Cahier des charges et note de recherche

- [x] Cahier des charges lu par les deux membres
- [x] Rôles et droits de chaque rôle définis (tableau ci-dessous)
- [x] Réponses aux pistes de recherche commencées

**Droits par rôle :**

| Action | Visiteur (non connecté) | Membre (`membre`) | Responsable financier (`responsable financier`) | Gestionnaire (`gestionnaire`) | Directeur (`directeur`) |
|---|---|---|---|---|---|
| Connexion / Inscription / Réinit. mot de passe | Autorisé (`/login`, `/signup`, `/forgot-password`, `/reset-password`) | Autorisé (session & `/account`) | Autorisé (session & `/account`) | Autorisé (session & `/account`) | Autorisé (session & `/account`) |
| Lister, trier, filtrer, paginer les voitures (`/voitures`) | Refusé (redirection `/login` ou `401` JSON) | Autorisé (lecture seule) | Autorisé (lecture, tri, pagination, filtres) | Autorisé | Autorisé |
| Voir le détail d'une voiture + historique des prix (`/voitures/@id`) | Refusé (`/login`) | Autorisé (sans journal d'actions) | Autorisé (avec journal d'actions) | Autorisé (avec journal d'actions) | Autorisé (avec journal d'actions) |
| Consulter l'historique global des actions (`/historique`) | Refusé (`/login`) | Refusé (`403`) | Autorisé (lecture & filtre par action) | Autorisé | Autorisé |
| Créer / Modifier / Supprimer logiquement des voitures, marques et modèles | Refusé (`/login`) | Refusé (`403`) | Refusé (`403`) | Autorisé | Autorisé |
| Gérer la corbeille (restaurer / supprimer définitivement) (`/corbeille`) | Refusé (`/login`) | Refusé (`403`) | Refusé (`403`) | Autorisé | Autorisé |
| CRUD Utilisateurs et changement des rôles (`/utilisateurs`) | Refusé (`/login`) | Refusé (`403`) | Refusé (`403`) | Refusé (`403`) | Autorisé (sauf auto-suppression et retrait/suppression du dernier directeur) |

**Pistes de recherche traitées :**

| Piste | Réponse en 3 à 5 lignes | Source consultée |
|---|---|---|
| Routage MVC et injection de dépendances avec FlightPHP 3 | Flight associe une URL à un contrôleur. Les services comme la base de données sont enregistrés une fois et réutilisés dans l'application. | Documentation officielle FlightPHP 3, README du projet |
| Hachage sécurisé des mots de passe et gestion de session JWT | Les mots de passe sont hachés avec `password_hash`. À la connexion, un JWT est créé et la session est enregistrée en base. Un cookie `HttpOnly` et une limite de tentatives protègent aussi la connexion. | Documentation PHP, `AuthService.php`, `JwtService.php` |
| Migrations SQLite et suppression logique avec traçabilité | Les scripts de migration sont exécutés une seule fois. Les voitures vont d'abord dans une corbeille pour pouvoir être restaurées. Les actions sont gardées dans un journal. | Documentation SQLite & PHP PDO, `database/migrate.php`, `sql/*.sql` |
| Contrôle d'accès par rôle (RBAC) et sécurité côté serveur | Les droits sont vérifiés côté serveur avec le rôle de l'utilisateur. Si l'accès n'est pas autorisé, le site renvoie une erreur `403`. Les liens interdits ne sont pas affichés non plus. | OWASP Access Control Cheat Sheet, `AuthMiddleware.php`, `_nav.php` |

---

## Étape 5 : Modèle de données et base SQLite

- [x] Attributs, types, clés et contraintes définis pour chaque entité
- [x] Schéma du modèle dessiné (image ou fichier ajouté au dépôt)
- [x] Fichier `schema.sql` écrit
- [x] Fichier `seed.sql` avec des données de démonstration
- [x] Base SQLite créée à partir des scripts
- [x] Connexion PDO fonctionnelle

**Entités retenues et choix importants (clés, contraintes, suppression logique ou non) :**

- **Authentification & RBAC** : `roles` (`id`, `nom` contraint par `CHECK` sur `'directeur'`, `'gestionnaire'`, `'responsable financier'`, `'membre'`), `users` (`id`, `nom`, `email UNIQUE`, `password`, `telephone`), `user_roles` (`user_id UNIQUE` en `ON DELETE CASCADE`, `role_id DEFAULT 1` en `ON DELETE RESTRICT`), `sessions_utilisateur` (hash de jeton JWT, expiration, révocation), `reinitialisations_mdp` et `tentatives_connexion`.
- **Catalogue automobile** : `categorie`, `marque`, `modele` (liens FK `marque_id` et `categorie_id`), `modele_specs_moteur` (relation 1-1 avec `modele_id UNIQUE ON DELETE CASCADE`), `voiture` (contrainte `CHECK (etat IN ('neuf', 'occasion'))`, `stock NOT NULL`, colonne `supprime_le` ajoutée par migration pour la suppression logique) et `voiture_prix_historique` (`ON DELETE CASCADE`).
- **Traçabilité** : `journal_actions_voiture` conserve les actions sur les voitures avec `user_id` et `auteur`, même après suppression définitive d'une voiture.
- **Organisation des scripts SQL** : le schéma initial et les données de démonstration (4 comptes de test, catégorie, marques Toyota/Ford, modèle Camry, voiture initiale, specs et historique de prix) sont regroupés dans `sql/2026-12-05-01-authentification.sql`, complétés par les migrations incrémentales `sql/2026-12-05-02-corbeille-voitures.sql` et `sql/2026-12-07-01-historique-actions.sql`, exécutées automatiquement par `database/migrate.php` dans `var/concession_voiture.db`.

**Difficultés rencontrées :** Lors de l'insertion de nouvelles voitures, la contrainte `NOT NULL` sur `voiture.stock` provoquait un échec car le formulaire ne transmettait pas encore le champ `stock` (corrigé en `54aa5af`). Il reste également à ajouter un schéma visuel du modèle de données dans le dépôt (et, si demandé par le barème, à scinder `schema.sql` et `seed.sql` ou conserver l'organisation `sql/`).

---

## Étape 6 : Première entité de bout en bout (clients)

*(Contexte appliqué aux entités principales du projet : **Voitures** + **Utilisateurs** par le directeur)*

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Liste | [x] | 2026-12-05 | Les deux (Membre 2 pour `Voiture`, Membre 1 pour `Utilisateur` + filtres) |
| Pagination | [x] | 2026-12-05 | Les deux (`VoitureController::liste`, `CorbeilleController::afficher`, `UtilisateurController::liste`) |
| Détail | [x] | 2026-12-05 | Les deux (`VoitureController::detail`, `UtilisateurController::detail`) |
| Page 404 pour un identifiant inexistant | [x] | 2026-12-05 | Les deux (réponse HTTP `404` JSON sur ID invalide/introuvable) |
| Formulaire de création avec validation côté serveur | [x] | 2026-12-07 | Les deux (base par Membre 2, correctif `stock`/erreurs par Membre 1, création utilisateur par Membre 1) |
| Modification | [x] | 2026-12-07 | Membre 1 (`VoitureController::modifier`, `UtilisateurController::modifier`) |
| Suppression avec confirmation | [x] | 2026-12-07 | Les deux (suppression logique + corbeille/restauration/suppression définitive avec `confirm()` JS) |

**Choix techniques justifiés (organisation du code, gestion des erreurs, validation) :**

On a séparé le code en contrôleurs, modèles, services et vues. Les requêtes sont préparées et les formulaires vérifient les erreurs côté serveur. Les suppressions passent par `POST` et une confirmation. Une mauvaise adresse renvoie une erreur `404`.

---

## Étape 7 : Authentification et rôles

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Inscription | [x] | 2026-12-05 | Membre 1 (`AuthController::signup`, `AuthService::inscrire`, rôle `membre` par défaut) |
| Connexion avec mot de passe haché | [x] | 2026-12-05 | Membre 1 (`AuthService::connecter` avec `PASSWORD_DEFAULT` et JWT cookie `HttpOnly`) |
| Déconnexion | [x] | 2026-12-07 | Membre 1 (`AuthController::logout`, révocation en base + suppression cookie) |
| Protection des pages selon le rôle | [x] | 2026-12-07 | Membre 1 (`AuthMiddleware::exigerRole` + vues `_nav.php`, `voitures.php`, `voiture-detail.php`, `account.php`) |
| Contrôle des droits sur chaque route | [x] | 2026-12-07 | Membre 1 (vérification serveur en entrée de chaque méthode de contrôleur) |

**Test de sécurité réalisé (exemple : changer l'identifiant dans l'adresse) et résultat :**

On a testé les pages avec plusieurs rôles et en changeant directement l'URL. Les visiteurs sont renvoyés vers la connexion, et les rôles qui n'ont pas les droits reçoivent `403`. Le directeur ne peut pas supprimer son propre compte ni le dernier directeur.

---

## Étape 8 : Maquettes et retours visuels

- [x] Croquis ou maquettes des écrans principaux ajoutés au dépôt
- [x] Messages de succès et d'erreur présents
- [x] État « liste vide » présent
- [x] Indicateur de chargement ou retour après une action

**Décisions de design prises (couleurs, polices, composants) :** Wireframes basse fidélité en Markdown/ASCII ajoutés dans `docs/wireframes.md` pour tous les écrans principaux. Les pages d'authentification utilisent un gabarit centré minimaliste (`Arial, sans-serif`, fond `#fff`, bordure `#ddd`, erreurs `#8b0000`, `public/assets/auth.js`), tandis que `public/assets/style.css` définit `system-ui, sans-serif` et `color-scheme: light dark`. Les pages métier privilégient des vues HTML sémantiques et accessibles (bandeau flash `_notification.php`, états vides explicites « Aucune voiture trouvée. » / « La corbeille est vide. » / « Aucun utilisateur trouvé. », et indicateurs `role="status"` / `data-chargement` / `#chargement-recherche` pendant les soumissions et filtrages AJAX).

---

## Étape 9 : Jalon de fin de séance

- [ ] Dépôt Git propre, avec un historique de commits lisible
- [x] `README` expliquant comment installer et lancer le projet
- [x] Base SQLite créée par script
- [x] Liste des clients affichée depuis la base *(listes des voitures et des utilisateurs affichées depuis la base SQLite)*

**Adresse du dernier commit : `https://github.com/Herman-555/concessionvoiture/commit/a4b562271fd265a2f4ed0736446b77e47bf6dbc4` (commit `a4b5622` sur `dev` / `54aa5af` sur `liste` ; les ajouts RBAC et CRUD utilisateurs sont prêts en copie de travail locale en attente de commit)**

---

## Journal de séance

Une ligne par séance de travail.

| Date | Durée | Réalisé | Reste à faire | Blocages |
|---|---|---|---|---|
| 2026-12-05 | … | Initialisation du squelette FlightPHP, configuration PDO/SQLite, authentification complète (`login`, `signup`, `forgot/reset password`, JWT + sessions), et première implémentation de la gestion voitures/marques/modèles/corbeille (`liste` + merges PR `#1`/`#2`). | Correction de la création de voitures (`stock`), édition de voiture, historique global, RBAC complet et CRUD utilisateurs. | Conflit/annulation temporaire sur PR `#1` (`dc14335`), résolu sur PR `#2`. |
| 2026-12-07 | … | Correction de la création de voiture + ajout modification voiture + journalisation/historique d'actions (`54aa5af` / `a4b5622`) ; ajout `roles`/`user_roles` avec `PASSWORD_DEFAULT` ; implémentation RBAC serveur, menu `_nav.php`, CRUD utilisateurs (`directeur`), wireframes `docs/wireframes.md` et tests d'intégration. | Commiter les modifications locales (RBAC + CRUD utilisateurs + wireframes + suivi) sur `dev`, ajouter le schéma visuel du modèle de données et finaliser les ETU/noms du binôme. | Aucun blocage technique (problème initial de contrainte `NOT NULL` sur `voiture.stock` et liaison `PDO::PARAM_INT` sur `role_id` corrigés). |

---

## Répartition globale du travail

| Membre | Principales contributions |
|---|---|
| Membre 1 (`Herman-555`) | Squelette FlightPHP, configuration `.env`/services/migrations, module d'authentification complet (`AuthService`, `JwtService`, `AuthMiddleware`), rôles (`roles`, `user_roles`), correction création voiture, modification voiture, historique des actions, sécurisation RBAC de toutes les routes/vues, CRUD utilisateurs (`/utilisateurs`), wireframes et tests d'intégration. |
| Membre 2 (`Randriamirado Alan Solofoniaina`) | Module catalogue & stock initial (`Voiture`, `Modele`, `Marque`, `Categorie`), vues de liste avec recherche/tri/pagination AJAX, détail voiture, création marque/modèle en 2 étapes, corbeille et service `Flash`. |

---

## Bilan du binôme

**Points réussis :** L'application fonctionne avec FlightPHP, l'authentification et les rôles sont en place, ainsi que la gestion des voitures et des utilisateurs.

**Difficultés principales du projet :** On a eu quelques problèmes avec les migrations SQLite, les merges Git et le champ `stock` des voitures.

**Notions apprises sur les fondamentaux du web (routes, données envoyées, accès à la base) :** On a appris à utiliser les routes, les formulaires, la base SQLite, les requêtes préparées et les droits selon les utilisateurs.

**Points à reprendre avec l'enseignant :** …
