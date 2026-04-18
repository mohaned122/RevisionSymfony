# Enonce 3 - Gestion de Commandes

## Contexte

Vous devez realiser une application Symfony de suivi de **clients** et de leurs **commandes**.

## Travail demande

1. Creer le projet :
   - `symfony new shop_exam --webapp`
2. Configurer la base :
   - Creer une base nommee `shop_exam`.
3. Creer les entites avec relation :
   - `Client` : id, nom, telephone
   - `Commande` : id, reference, montant, dateCommande
   - Relation : un client peut avoir plusieurs commandes.
4. Generer les CRUD de `Client` et `Commande`.
5. Creer un service `FacturationService` qui calcule :
   - le chiffre d affaires total,
   - le montant total des commandes d un client,
   - le nombre de commandes superieures a un montant donne.
6. Injecter ce service dans un controleur `RapportController`.
7. Creer un test unitaire de `FacturationService` avec plusieurs cas.
   - Installation : `composer require --dev symfony/test-pack`

## Partie GitHub (niveau difficile)

8. Initialiser et connecter le projet a un depot GitHub.
9. Organiser le travail avec GitHub Issues :
   - une issue par bloc (entites, CRUD, service, tests),
   - labels obligatoires (`backend`, `tests`, `documentation`, `priority:high`).
10. Mettre en place GitHub Projects (tableau Kanban) avec colonnes :

- Todo, In Progress, Review, Done.

11. Travailler avec branches dediees `feature/*` et PR vers `develop` uniquement.
12. Configurer une CI GitHub Actions avec matrice PHP (ex: 8.2 et 8.3) qui execute :

- installation des dependances,
- tests unitaires,
- verification du style via `vendor/bin/php-cs-fixer fix --dry-run --diff` (ou outil equivalent).

13. Ajouter les regles de protection :

- merge interdit sans PR,
- merge interdit sans checks CI valides,
- branche `main` en lecture seule pour les developpeurs.

14. Utiliser des tags semantiques (`v1.0.0`, `v1.1.0`) et rediger les notes de release associees.

## Bonus de revision

- Ajouter une validation sur le numero de telephone du client.
- Trier la liste des commandes par date descendante.
- Ajouter un badge CI dans le `README.md`.

## Resultat attendu

- Application Symfony fonctionnelle avec relation client/commande.
- Service metier reutilisable et teste.
- Structure de projet propre, proche d un sujet d examen.
- Collaboration GitHub complete (issues, PR, CI, protections, releases).
