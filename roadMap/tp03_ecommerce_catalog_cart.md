# TP03 - E-commerce Catalog + Cart

## Project

Create a mini shop with products, categories, and a session cart.

## Skills

- Rich entity model
- Custom repository queries
- Session-based service

## Requirements

1. Entities:
   - Category: id, name
   - Product: id, name, sku, price, stock, active
   - CartItem (optional entity) or session structure
2. Product CRUD with image upload.
3. Public catalog page with filters:
   - category, min/max price, in-stock only
4. Cart service:
   - add/remove/update quantity
   - calculate subtotal, tax, total
5. Checkout simulation page (no payment gateway).

## Tests

- Unit tests for CartService calculations.
- Functional test for add-to-cart flow.

## Deliverables

- Clean architecture for cart logic in service layer
- Edge cases handled (stock, negative qty)

## Hard mode

- Add coupon system with strategy pattern.
