
<!--
Sync Impact Report
Version change: 1.0.0 → 1.1.0
Modified principles:
	- Principle 1: Library-First → Full-Stack Modularity
	- Principle 2: CLI Interface → Supabase-Driven Data & Auth
	- Principle 3: Test-First → Test-First Development
	- Principle 4: Integration Testing → Integration & E2E Testing
	- Principle 5: Observability, Simplicity → Observability & Simplicity
Added sections:
	- Technology Stack & Deployment
	- Development Workflow & Quality Gates
Removed sections: None
Templates requiring updates:
	- .specify/templates/plan-template.md ✅ updated
	- .specify/templates/spec-template.md ✅ updated
	- .specify/templates/tasks-template.md ✅ updated
Follow-up TODOs:
	- TODO(RATIFICATION_DATE): original adoption date unknown
-->

# Resource Planning Constitution

## Core Principles

### I. Full-Stack Modularity
Every feature is implemented as a modular component, usable in both frontend and backend. Components must be independently testable and documented. Rationale: Ensures maintainability and reusability across the Next.js app.

### II. Supabase-Driven Data & Auth
All authentication and data storage must use Supabase. No direct database access outside Supabase APIs. Rationale: Centralizes security and simplifies integration.

### III. Test-First Development (NON-NEGOTIABLE)
All code must be covered by automated tests before merging. Red-Green-Refactor cycle is strictly enforced. Rationale: Guarantees reliability and supports rapid iteration.

### IV. Integration & E2E Testing
Critical flows (auth, data ops, deployment) require integration and end-to-end tests. Rationale: Ensures system-wide reliability, especially for Netlify deployment and Supabase integration.

### V. Observability & Simplicity
Structured logging and error reporting are required. Simplicity is prioritized: avoid unnecessary complexity. Rationale: Facilitates debugging and maintainability.

## Technology Stack & Deployment
All code must use Next.js (TypeScript), Supabase (database/auth), and deploy via Netlify. TailwindCSS is required for UI. All environment variables must be documented. Rationale: Ensures consistency and leverages modern best practices.

## Development Workflow & Quality Gates
All changes require code review and must pass automated tests. Deployment to Netlify is gated by successful CI. Feature branches must follow the plan/spec/tasks template conventions. Rationale: Maintains quality and traceability.

## Governance
The constitution supersedes all other practices. Amendments require documentation, approval, and a migration plan. All PRs/reviews must verify compliance with principles. Complexity must be justified. Use project documentation for runtime guidance.

**Version**: 1.1.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date unknown | **Last Amended**: 2025-09-29