<!--
  SYNC IMPACT REPORT
  ==================
  Version Change: [None - Initial Constitution] → 1.0.0

  Modified Principles:
  - Created: I. Test-First Development (NON-NEGOTIABLE)
  - Created: II. Code Quality Standards
  - Created: III. UX Consistency

  Added Sections:
  - Core Principles (all 3 principles)
  - Quality Assurance
  - Development Workflow
  - Governance

  Removed Sections: None (initial creation)

  Templates Status:
  ✅ spec-template.md - Reviewed, aligns with user story testing requirements
  ✅ plan-template.md - Reviewed, Constitution Check section ready for these principles
  ✅ tasks-template.md - Reviewed, test-first workflow supported
  ✅ checklist-template.md - Reviewed, compatible with quality standards

  Follow-up TODOs: None

  Version Bump Rationale: MINOR version (1.0.0) - Initial constitution establishing
  foundational governance principles for code quality, testing, and UX consistency.
-->

# My-Project Constitution

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)

All features MUST follow Test-Driven Development (TDD):

- Tests are written BEFORE implementation code
- User acceptance scenarios MUST be approved before test creation
- Red-Green-Refactor cycle is strictly enforced:
  1. Write failing tests that validate requirements
  2. Implement minimal code to pass tests
  3. Refactor while maintaining green tests
- Every feature MUST have independently testable user stories
- Integration tests are REQUIRED for:
  - New service contracts
  - Contract changes affecting multiple components
  - Inter-service communication
  - Shared schemas or data models

**Rationale**: Test-first development ensures requirements are clear before implementation, prevents regressions, enables confident refactoring, and guarantees features deliver verified value. This is non-negotiable because testing after implementation leads to brittle tests that validate code rather than requirements.

### II. Code Quality Standards

Code MUST maintain high quality through:

- Consistent formatting and linting (automated via pre-commit hooks)
- Meaningful naming conventions (descriptive, not abbreviated)
- Maximum function complexity limits (cyclomatic complexity ≤ 10)
- Code review approval REQUIRED before merging
- Zero tolerance for:
  - Security vulnerabilities (OWASP Top 10)
  - Exposed secrets or credentials
  - Deprecated APIs without migration plans
- Documentation MUST include:
  - Public API/function contracts
  - Complex algorithm explanations
  - Non-obvious design decisions

**Rationale**: Consistent quality standards reduce cognitive load, prevent bugs, accelerate onboarding, and ensure maintainability. Poor code quality creates technical debt that compounds exponentially over time.

### III. UX Consistency

User experience MUST be consistent across all features:

- Visual design follows established component library/design system
- Interaction patterns are predictable and familiar
- Error messages are clear, actionable, and user-friendly (not technical stack traces)
- Loading states and feedback are consistent
- Accessibility standards (WCAG 2.1 AA minimum) are enforced
- User flows are validated against acceptance scenarios
- Performance targets MUST be specified and met:
  - Response times (e.g., API <200ms p95)
  - Render performance (e.g., 60fps animations)
  - Resource usage (memory, CPU, network)

**Rationale**: UX consistency reduces user confusion, builds trust, and accelerates feature adoption. Inconsistent interfaces force users to relearn patterns, increasing support burden and decreasing satisfaction.

## Quality Assurance

**Test Coverage Requirements**:

- Unit tests for all business logic (target: ≥80% coverage)
- Integration tests for all API endpoints and service boundaries
- Contract tests for all external dependencies
- End-to-end tests for critical user journeys

**Testing Standards**:

- Tests MUST be deterministic (no flaky tests tolerated)
- Tests MUST be isolated (no shared state between tests)
- Tests MUST be fast (unit tests <100ms, integration tests <5s)
- Test data MUST NOT contain production data or PII

**Quality Gates**:

All pull requests MUST pass:

1. Automated test suite (100% pass rate)
2. Linting and formatting checks
3. Security scanning (dependency vulnerabilities, secret detection)
4. Code review approval (minimum 1 reviewer)
5. Constitution compliance verification

## Development Workflow

**Feature Development Process**:

1. Specification Phase:
   - Create feature spec with prioritized user stories (P1, P2, P3)
   - Each user story MUST be independently testable
   - Define acceptance scenarios in Given-When-Then format
   - Identify edge cases and error handling requirements

2. Planning Phase:
   - Document technical approach and architecture
   - Verify Constitution Check (gates must pass)
   - Identify dependencies and integration points
   - Define success criteria and performance targets

3. Implementation Phase:
   - Write failing tests for acceptance scenarios
   - Get user approval on test coverage
   - Implement minimal code to pass tests
   - Refactor while maintaining green tests
   - Review against quality standards

4. Review Phase:
   - Submit PR with test results and documentation
   - Pass all automated quality gates
   - Address reviewer feedback
   - Merge only when all checks pass

**Branch Strategy**:

- Feature branches follow pattern: `###-feature-name`
- Main branch is always deployable (protected)
- No direct commits to main (PRs required)

## Governance

**Constitution Authority**:

This constitution supersedes all other development practices. When conflicts arise, constitution principles take precedence.

**Amendment Process**:

Amendments REQUIRE:

1. Written proposal with rationale
2. Review by project stakeholders
3. Documentation of migration plan (if breaking changes)
4. Approval by project leadership
5. Version increment following semantic versioning:
   - MAJOR: Breaking changes to existing principles or removal of principles
   - MINOR: New principles added or material expansion of guidance
   - PATCH: Clarifications, wording improvements, non-semantic changes

**Compliance Verification**:

- All PRs/reviews MUST verify compliance with constitution principles
- Violations MUST be justified in writing (documented in Complexity Tracking)
- Repeated violations trigger architecture review
- Constitution review occurs quarterly or when:
  - Project scale/scope changes significantly
  - Team composition changes
  - Technology stack changes
  - Quality metrics degrade

**Version**: 1.0.0 | **Ratified**: 2025-11-08 | **Last Amended**: 2025-11-08
