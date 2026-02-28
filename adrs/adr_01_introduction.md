# ADR-001: Modular Monolith Architecture

## Status
Accepted

## Context
The platform is a B2B system expected to grow nationally and internationally.
Early over-fragmentation (microservices) would increase operational complexity
and cost.

## Decision
Adopt a Modular Monolith architecture using Clean Architecture principles.
Modules are logically separated but deployed as a single unit.

## Consequences
### Positive
- Lower operational cost
- Easier initial development
- Clear separation of business logic

### Negative
- Requires strict discipline to avoid tight coupling
- Future service extraction must be planned carefully