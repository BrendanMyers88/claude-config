# Default Conventions

These conventions apply when project documentation does not specify otherwise.

## Priority Hierarchy

Higher tiers override lower. Cite backing source when auditing.

| Tier | Source          | Action                           |
| ---- | --------------- | -------------------------------- |
| 1    | user-specified  | Explicit user instruction: apply |
| 2    | doc-derived     | CLAUDE.md / project docs: apply  |
| 3    | default-derived | This document: apply             |
| 4    | assumption      | No backing: CONFIRM WITH USER    |

## Severity Levels

See `severity.md` for full definitions.

| Level  | Meaning                  |
| ------ | ------------------------ |
| MUST   | Unrecoverable if missed  |
| SHOULD | Maintainability debt     |
| COULD  | Auto-fixable, low impact |

---

## Structural Conventions

<default-conventions domain="god-object">
**God Object**: >15 public methods OR >10 dependencies OR mixed concerns (networking + UI + data)
Severity: SHOULD
</default-conventions>

<default-conventions domain="god-function">
**God Function**: >50 lines OR multiple abstraction levels OR >3 nesting levels
Severity: SHOULD
Exception: Inherently sequential algorithms or state machines
</default-conventions>

<default-conventions domain="duplicate-logic">
**Duplicate Logic**: Copy-pasted blocks, repeated error handling, parallel near-identical functions
Severity: SHOULD
</default-conventions>

<default-conventions domain="dead-code">
**Dead Code**: No callers, impossible branches, unread variables, unused imports
Severity: COULD
</default-conventions>

<default-conventions domain="inconsistent-error-handling">
**Inconsistent Error Handling**: Mixed exceptions/error codes, inconsistent types, swallowed errors
Severity: SHOULD
Exception: Project specifies different handling per error category
</default-conventions>

---

## File Organization Conventions

<default-conventions domain="test-organization">
**Test Organization**: Extend existing test files; create new only when:
- Distinct module boundary OR >500 lines OR different fixtures required
Severity: SHOULD (for unnecessary fragmentation)
</default-conventions>

<default-conventions domain="file-creation">
**File Creation**: Prefer extending existing files; create new only when:
- Clear module boundary OR >300-500 lines OR distinct responsibility
Severity: COULD
</default-conventions>

---

## Testing Conventions

<default-conventions domain="testing">
**Principle**: Test behavior, not implementation. Fast feedback.

**Framework**: RSpec (`rspec-rails`). TypeScript is not separately tested.

**Test Type Hierarchy** (preference order):

1. **Request/integration specs** (highest value)
   - Test end-user verifiable behavior (RSpec request specs, Capybara feature specs)
   - Use real database (no mocking ActiveRecord)
   - Verify behavior at the HTTP/controller boundary
   - This is where the real value lies

2. **Property-based / generative tests** (preferred)
   - Cover wide input space with invariant assertions (Rantly for Ruby, fast-check for TypeScript)
   - Catch edge cases humans miss
   - Use for models/services with clear input/output contracts

3. **Unit tests** (use sparingly)
   - Only for highly complex or critical logic (e.g., service objects, value objects)
   - Risk: maintenance liability, brittleness to refactoring
   - Prefer request/integration specs that cover same behavior

**Test Placement**: Tests are part of implementation milestones, not separate
milestones. A milestone is not complete until its tests pass. This creates fast
feedback during development.

**DO**:

- RSpec request specs with real database (`DatabaseCleaner` or `use_transactional_tests`)
- `shared_examples` and `shared_context` over duplicated spec bodies
- `let`/`let!` and `subject` for setup; factories via `FactoryBot`
- Descriptive example names: `it 'redirects unauthenticated users to login'`
- Test behavior observable by end users

**DON'T**:

- Test external library/dependency behavior (out of scope)
- Unit test simple CRUD code (maintenance liability exceeds value)
- Mock ActiveRecord associations or validations
- Use `expect(true).to be true` or other trivial assertions
- One `it` block per minor input variation when `shared_examples` or parameterization applies

Severity: SHOULD (violations), COULD (missed opportunities)
</default-conventions>

---

## Modernization Conventions

<default-conventions domain="version-constraints">
**Version Constraint Violation**: Features unavailable in project's documented target version
Requires: Documented target version
Severity: SHOULD
</default-conventions>

<default-conventions domain="modernization">
**Modernization Opportunity**: Legacy APIs, verbose patterns, manual stdlib reimplementations
Severity: COULD
Exception: Project requires legacy pattern
</default-conventions>

---

## Testing Strategy Defaults

<default-conventions domain="testing-strategy">
**Default Test Type Preferences** (apply when project docs silent):

| Type              | Default Strategy                                    | Rationale                 |
| ----------------- | --------------------------------------------------- | ------------------------- |
| Unit (Ruby)       | RSpec + Rantly for property-based                   | Few tests, many variables |
| Integration       | RSpec request specs, real DB, no mocks              | End-user verifiable       |
| Unit (Ruby)       | RSpec + Rantly for property-based                   | Few tests, many variables |
| E2E               | Capybara feature specs, real browser                | Deterministic replay      |

These are Tier 3 defaults. User confirmation (Tier 1) overrides.

Severity: TESTING_STRATEGY_VIOLATION (SHOULD) if contradicted without override.
</default-conventions>
