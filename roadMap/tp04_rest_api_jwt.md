# TP04 - REST API + JWT

## Project

Expose part of TP03 as a REST API.

## Skills

- API design
- Serialization groups
- JWT authentication

## Requirements

1. Build endpoints:
   - GET /api/products
   - GET /api/products/{id}
   - POST /api/cart/items
   - GET /api/cart/summary
2. Secure endpoints with JWT.
3. Input validation and clear error payloads.
4. Add API docs (OpenAPI/Swagger if available).
5. Use DTO for write payloads.

## Tests

- API tests for happy path and invalid payloads.
- Auth tests (invalid/expired token).

## Deliverables

- Postman collection or HTTP client file
- README section with auth steps

## Hard mode

- Add rate limiting + idempotency key for cart endpoint.
