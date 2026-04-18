# Enonce 2 - Gestion de Cours

## Contexte

Vous construisez une application Symfony pour gerer des **professeurs** et des **cours**.

## Travail demande

1. Initialiser le projet Symfony :
   - `symfony new gestion_cours --webapp`
2. Configurer la base de donnees :
   - Creer une base nommee `gestion_cours`.
3. Creer les entites :
   - `Professeur` : id, nomComplet, specialite
   - `Cours` : id, intitule, volumeHoraire
   - Relation : un professeur enseigne plusieurs cours.
4. Mettre en place les CRUD complets :
   - listing, ajout, modification, suppression.
5. Creer un service `ChargeHoraireService` qui retourne :
   - le total des heures d un professeur,
   - la moyenne des volumes horaires des cours.
6. Injecter ce service dans un controleur `ProfesseurController` (ou `StatsController`) pour afficher ces informations.
7. Ecrire un test unitaire pour `ChargeHoraireService`.
   - Installation : `composer require --dev symfony/test-pack`

## Partie GitHub (niveau difficile)

8. Creer un depot GitHub public ou prive pour le projet.
9. Definir et appliquer le workflow de branches suivant :
   - `main` (stable),
   - `develop` (integration),
   - `feature/*` (developpement),
   - `hotfix/*` (corrections urgentes).
10. Exiger des Pull Requests avec :

- template de PR (contexte, changements, tests realises),
- au moins 1 approbation,
- references d issues dans la description (`Closes #numero`).

11. Mettre en place une integration continue via GitHub Actions :

- installation des dependances,
- execution des tests unitaires,
- echec de la PR si un test echoue.

12. Ajouter une verification de qualite supplementaire dans la CI :

- `php bin/console lint:twig templates/`.

13. Mettre en place des branch protections pour bloquer les merges si la CI est rouge.
14. Produire une release `v1.0.0` avec changelog resumant les fonctionnalites majeures.

## Contraintes

- Utiliser les repository pour recuperer les donnees.
- Respecter l architecture MVC Symfony.
- Afficher des messages flash apres creation/modification/suppression.
- Toutes les integrations sur `main` passent obligatoirement par PR.

## Resultat attendu

- CRUD operationnels pour les deux entites.
- Calculs du service corrects et affiches dans une vue Twig.
- Test unitaire vert.
- Pipeline GitHub Actions fonctionnel et protections de branches actives.
