# TP01 - Blog Core CRUD

## Project

Build a blog with categories and posts.

## Skills

- Entities and relations (Category 1..n Post)
- CRUD generation and Twig customization
- Basic validation

## Requirements

1. Create entities:
   - Category: id, name, slug
   - Post: id, title, content, createdAt, published
2. Relation: one category has many posts.
3. Generate migrations and apply.
4. Generate CRUD for Category and Post.
5. Add filters in list page:
   - by category
   - by publication state
6. Add pagination.

## Tests

- Unit test for slug generation service.
- Functional test for Post list page.

## Deliverables

- GitHub repo with README
- Screenshots of CRUD pages
- Passing tests

## Hard mode

- Add search with query + category + date range.
