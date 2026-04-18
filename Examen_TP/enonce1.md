# Enonce 1 - Gestion de Bibliotheque

## Contexte

Vous devez developper une mini application Symfony pour gerer des **auteurs** et leurs **livres**.

## Travail demande

1. Creer un projet Symfony :
   - `symfony new biblio_app --webapp`
2. Configurer la base de donnees :
   - Creer une base nommee `biblio_app`.
   - Mettre a jour la variable `DATABASE_URL`.
3. Creer deux entites avec relation :
   - `Auteur` : id, nom, email
   - `Livre` : id, titre, datePublication
   - Relation : un auteur peut avoir plusieurs livres (OneToMany / ManyToOne).
4. Generer et executer les migrations.
5. Creer les CRUD des deux entites.
6. Creer un service `StatLivreService` qui calcule :
   - le nombre total de livres,
   - le nombre de livres par auteur.
7. Injecter ce service dans un controleur `DashboardController` et afficher les resultats.
8. Ecrire un test unitaire pour `StatLivreService`.
   - Installation : `composer require --dev symfony/test-pack`

## Partie GitHub (niveau difficile)

9. Initialiser un depot Git et publier le projet sur GitHub.
10. Mettre en place une strategie de branches obligatoire :

- `main` protegee,
- `develop`,
- branches de travail `feature/*`.

11. Imposer une convention de commits de type Conventional Commits :

- exemples : `feat: add auteur crud`, `test: add StatLivreService unit tests`.

12. Travailler la fonctionnalite "service + dashboard" dans une branche `feature/stats-dashboard`, puis ouvrir une Pull Request vers `develop`.
13. Configurer une GitHub Action de CI qui execute automatiquement :

- `composer install --no-interaction --prefer-dist`,
- `php bin/phpunit`.

14. Ajouter des regles de protection sur `main` :

- 1 review minimum,
- CI verte obligatoire,
- interdiction de push direct.

15. Creer un tag de version `v1.0.0` apres merge final vers `main`, puis rediger une release note concise.

## Resultat attendu

- Navigation fonctionnelle entre CRUD Auteur et Livre.
- Relation correctement exploitee dans les formulaires.
- Service injecte et utilise dans un controleur.
- Test unitaire passant sur le service.
- Historique Git propre avec branches, PR et CI fonctionnelle.
