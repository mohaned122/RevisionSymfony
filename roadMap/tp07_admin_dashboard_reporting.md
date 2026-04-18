# TP07 - Admin Dashboard + Reporting

## Project

Create an admin dashboard with business metrics.

## Skills

- Aggregation queries
- Charts integration
- Caching for expensive stats

## Requirements

1. Create DashboardController and admin route prefix.
2. KPIs:
   - total users
   - total products
   - orders per day (last 30 days)
   - top 5 categories by sales
3. Build repository methods for aggregates.
4. Add chart rendering in Twig.
5. Cache heavy stats for 5 minutes.

## Tests

- Unit tests for KPI calculator service.
- Functional test for admin access control.

## Deliverables

- Dashboard screenshots and explanation of metrics

## Hard mode

- Export report to CSV.
