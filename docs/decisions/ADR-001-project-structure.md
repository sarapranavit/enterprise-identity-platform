# ADR-001: Project Structure

## Status: Accepted

## Context

The application is expected to grow into a large multi-tenant identity platform.

## Decision

Use a domain-based package structure instead of organizing code by technical layers.

## Consequences

Advantages:
- Easier navigation
- Better modularity
- Improved maintainability

Trade-offs:
- Slightly more planning required at the beginning.