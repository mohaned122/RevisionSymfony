# TP02 - Auth, Security, Roles

## Project

Upgrade TP01 with authentication and role-based access.

## Skills

- Symfony Security
- User entity and password hashing
- Access control per route

## Requirements

1. Create User entity:
   - id, email, roles, password, fullName
2. Implement registration + login + logout.
3. Roles:
   - ROLE_USER: read posts
   - ROLE_EDITOR: create/edit posts
   - ROLE_ADMIN: full access
4. Restrict CRUD actions by role.
5. Add voter for post edit/delete:
   - author can edit own post
   - admin can edit all

## Tests

- Unit tests for voter logic.
- Functional tests for protected routes.

## Deliverables

- Security config documented in README
- Seed data for 3 users with different roles

## Hard mode

- Add email verification and reset password flow.
