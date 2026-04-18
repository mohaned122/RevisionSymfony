# TP05 - Services, Events, Mailer

## Project

Build business workflows with services and event-driven logic.

## Skills

- Service layer and dependency injection
- EventDispatcher and subscribers
- Mailer integration

## Requirements

1. Create OrderService that validates and creates an order summary.
2. Dispatch event OrderCreatedEvent after order creation.
3. Subscriber actions:
   - write audit log
   - send confirmation email
4. Add retry-safe behavior for mail sending.
5. Add admin page for event history (simple table).

## Tests

- Unit tests for OrderService.
- Unit tests for subscriber behavior with mocks.

## Deliverables

- Clear separation: controller vs business logic
- Test coverage report in README

## Hard mode

- Add Messenger async transport for emails.
