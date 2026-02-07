<!--
Sync Impact Report:
Version: 0.0.0 → 1.0.0 (Initial constitution)
Modified principles: N/A (new constitution)
Added sections:
  - Core Principles: 3 principles defined
  - Development Standards: Quality and simplicity guidelines
  - Testing Strategy: Test-recommended approach
  - Governance: Amendment and compliance rules
Removed sections: N/A
Templates requiring updates:
  ✅ .specify/templates/plan-template.md - Constitution Check section verified
  ✅ .specify/templates/spec-template.md - Requirements alignment verified
  ✅ .specify/templates/tasks-template.md - Task categorization verified
Follow-up TODOs: None
-->

# My Project Constitution

## Core Principles

### I. Simplicity First

Every solution MUST choose the simplest approach that meets current requirements. Complexity MUST be justified.

- Start with the most straightforward implementation
- Reject abstractions until duplication proves painful (rule of three)
- Avoid frameworks, libraries, or patterns unless clearly beneficial
- No feature flags, repository patterns, or architectural layers without proven need
- Validate external inputs at boundaries only; trust internal code
- Three similar code blocks beat one premature abstraction

**Rationale**: Premature optimization and over-engineering create maintenance burden. Simple code is easier to understand, test, and change. Complexity should only be introduced to solve actual problems, not hypothetical ones.

### II. Modular Components

Applications MUST be organized into logical, loosely-coupled components with clear responsibilities.

- Frontend and backend MUST be separate deployable units
- Each component MUST have a single, well-defined purpose
- Shared code MUST be extracted only when used by 3+ components
- Components communicate via explicit contracts (APIs, interfaces)
- Direct cross-component file imports are PROHIBITED
- Each component MUST be independently testable

**Rationale**: Clear separation enables parallel development, independent testing, easier debugging, and flexible deployment. Well-defined boundaries prevent tangled dependencies that make changes risky.

### III. Testing Discipline

Critical paths and integrations MUST have tests. Simple features MAY omit tests if risk is low.

**Test-Required Scenarios**:
- New API endpoints and their contracts
- Authentication and authorization flows
- Data persistence and migrations
- Integration points between frontend/backend
- Business logic with multiple branches
- State management and data transformations

**Test-Optional Scenarios**:
- Simple CRUD operations with no custom logic
- UI components with no state or logic
- Straightforward data formatters
- Configuration files

**Test Approach**:
- Integration tests over unit tests (test behavior, not implementation)
- Contract tests for API boundaries
- Tests may be written before, during, or after implementation
- Focus on user-facing behavior and edge cases
- Avoid testing framework internals or trivial code

**Rationale**: Pragmatic testing balances confidence with velocity. Critical paths need safety nets; trivial code doesn't. Integration tests catch real issues while avoiding brittle implementation-coupled unit tests.

## Development Standards

### Code Quality

- Code MUST be self-explanatory; add comments only for non-obvious decisions
- Functions SHOULD do one thing and be under 50 lines
- Naming MUST clearly express intent (no abbreviations unless standard)
- Error messages MUST be actionable and include context
- Security: Validate at boundaries, sanitize user input, no secrets in code

### Performance & Scale

- Optimize only when measurements prove a problem exists
- Target platform-appropriate performance (e.g., <200ms API responses, 60fps UI)
- Document any known performance constraints in plan.md

## Testing Strategy

### Test Organization

```
backend/tests/
├── contract/       # API contract tests (required for endpoints)
├── integration/    # Feature integration tests (required for critical flows)
└── unit/           # Unit tests (optional, use when helpful)

frontend/tests/
├── integration/    # User journey tests (required for critical paths)
└── unit/          # Component tests (optional)
```

### Test Coverage Expectations

- **Contract tests**: 100% of API endpoints
- **Integration tests**: All critical user journeys (auth, checkout, etc.)
- **Unit tests**: Optional, add when complexity warrants

## Governance

### Amendment Process

This constitution supersedes all other development practices. To amend:

1. Propose change with rationale and impact analysis
2. Update version following semantic versioning:
   - **MAJOR**: Backward-incompatible principle changes or removals
   - **MINOR**: New principles or expanded guidance
   - **PATCH**: Clarifications, wording fixes, non-semantic updates
3. Update Sync Impact Report in this file's HTML comment
4. Verify and update dependent templates in `.specify/templates/`
5. Document amendment date

### Compliance

- All pull requests MUST verify compliance with constitution principles
- plan.md MUST include "Constitution Check" gate before Phase 0
- Violations MUST be justified in plan.md Complexity Tracking section
- This constitution is the source of truth for project development standards

### Runtime Guidance

For runtime development decisions not covered here, agents SHOULD refer to `.specify/templates/agent-file-template.md` if it exists, or apply engineering best practices with bias toward simplicity.

---

**Version**: 1.0.0 | **Ratified**: 2026-02-07 | **Last Amended**: 2026-02-07
