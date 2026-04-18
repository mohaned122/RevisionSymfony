# Roadmap Symfony Mastery by Projects

## Goal

Master Symfony by building real projects from beginner to advanced level.

## How to use this roadmap

- Do TP01 to TP08 in order.
- For each TP: code, test, document, and push to GitHub.
- Do not skip tests and migrations.

## Progression

1. TP01 - Blog Core CRUD
2. TP02 - Auth, Security, Roles
3. TP03 - E-commerce Catalog + Cart
4. TP04 - REST API + JWT + Postman tests
5. TP05 - Services, Events, and Mailer
6. TP06 - Advanced Testing and Quality
7. TP07 - Admin Dashboard + Reporting
8. TP08 - Final Capstone Project

## Global rules (all TP)

- Start project: `symfony new <project_name> --webapp`
- Database: configure `.env` and run migrations
- Git workflow: `main`, `develop`, `feature/*`
- CI minimum: install + tests in GitHub Actions

## Git Strategy (Git Flow)

### Branch model

- **main**: production-ready code, protected, tagged with version.
- **develop**: integration branch for features.
- **feature/\***: work on a single feature or fix.
- **hotfix/\***: urgent fixes on main.

### Branch naming

```
feature/add-user-authentication
feature/fix-cart-calculation
feature/add-newsletter-service
hotfix/fix-payment-bug
bugfix/validate-email-input
refactor/extract-cart-service
```

### Commits: Conventional Commits

Format: `<type>(<scope>): <subject>`

Types:

- `feat`: new feature
- `fix`: bug fix
- `refactor`: code refactoring without feature/bug changes
- `test`: tests added or modified
- `docs`: documentation
- `chore`: dependencies, config, tooling
- `style`: formatting only

Examples:

```
feat(auth): add jwt token validation
fix(cart): calculate tax correctly
test(order-service): add edge case tests
docs(readme): update installation steps
chore: upgrade symfony to 7.0
```

### Pull Request workflow

1. Create branch from `develop`: `git checkout -b feature/your-feature develop`
2. Code and test locally.
3. Commit with Conventional Commits.
4. Push branch: `git push origin feature/your-feature`
5. Open PR on GitHub with template:
   - Title: summary of changes
   - Description: context, what was changed, why
   - Tests: what tests were added
   - Reference issues: `Closes #123` or `Fixes #456`
6. Request review (min 1).
7. CI must be green before merge.
8. Merge to `develop` with squash or rebase (keep history clean).

### Merge strategy

- Use **Squash & Merge** for features (cleaner history).
- Use **Rebase & Merge** for hotfixes (maintain commit chain).
- Delete branch after merge.

### Tags & Releases

Use **Semantic Versioning**: `v<MAJOR>.<MINOR>.<PATCH>`

Examples:

- `v1.0.0` - first stable release
- `v1.1.0` - new features
- `v1.1.1` - bug fix
- `v2.0.0` - breaking changes

Tag from main:

```bash
git tag -a v1.0.0 -m "Release 1.0.0: initial stable version"
git push origin v1.0.0
```

Create release note on GitHub with:

- Features added
- Bugs fixed
- Breaking changes (if any)
- Contributors

### GitHub branch protection rules

Set on `main`:

- Require PR before merge
- Require CI checks to pass
- Require 1 approval minimum
- Dismiss stale review when new commits pushed
- Require branches to be up to date before merge

### CI requirements

Every PR must pass:

1. `composer install --no-interaction`
2. `php bin/phpunit`
3. Optional: php-cs-fixer, phpstan

### Local commands reference

```bash
# Start new feature
git checkout -b feature/my-feature develop

# Commit
git commit -m "feat(controller): add user listing"

# Push
git push origin feature/my-feature

# After merge, clean up
git checkout develop
git pull origin develop
git branch -d feature/my-feature
git fetch -p  # remove deleted remote branches locally
```

## Done criteria

You are ready for exam/pro level when:

- You can model entities and relations quickly.
- You can generate and customize CRUD safely.
- You can write services and inject them correctly.
- You can test business logic and controllers.
- You can build and secure an API.
