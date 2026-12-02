# Project-Level Rules

> Project-specific specialisation and corrections. Loaded after `org.md` and
> `team.md` as strict-additive guidance.
> Populated by practices-discovery and the self-learning loop.
>
> Use sparingly: most teams don't need a project layer. Reach for it
> only when this specific project needs stable, durable guidance beyond the
> team practice (for example, package-specific release checks or an additional
> regression suite for a legacy component).

## Way of Working

<!-- Project-specific specialisation. Example: -->
<!-- This monorepo requires package-scoped branch names and a package owner -->
<!-- review in addition to the team's normal merge policy. -->
<!-- A project that merges into another branch than team.md names says so on its own line, read before team.md's: -->
<!-- - **Integration branch**: develop -->
- **Integration branch**: master

Polyrepo: one GitHub repository per service and infrastructure block in org `Hackathon-FIAP-SOAT-27` (`framefrog-*`), all cloned as siblings under `Hackathon-FIAP-SOAT-27/`. `master` is protected: changes enter through a PR with green CI (0 required approvals, solo developer). Commits follow Conventional Commits.

## Walking Skeleton

<!-- Project-specific specialisation. Example: -->
<!-- The walking skeleton must exercise the legacy service adapter as well -->
<!-- as the new service boundary. -->

## Testing Posture

<!-- Project-specific specialisation. -->

## Guard Policy

<!-- Project-specific. Mode: strict, relaxed, or off. Strict here holds for every intent, whatever one person asks in chat; relaxed or off here applies to every intent whose policy came from its scope, unless the person sets another; changing this line changes it. A section under the retired Change Control heading, written by an earlier release, is still read. -->

## Deployment

<!-- Project-specific specialisation. -->

## Code Style

<!-- Project-specific specialisation. -->

## Tech Stack

<!-- Technology choices locked for this project. -->

## Decided

<!-- Decisions made in earlier stages that should not be re-asked. -->
<!-- Format: DECIDED: [decision] (Stage [slug], [date]) -->

## Scope Overrides

<!-- Custom scope rules for this project. -->

## Forbidden

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: - NEVER [behavior] (affirmed [date]) -->
<!-- Example: - NEVER throw exceptions across service layer boundaries (affirmed 2026-05-17) -->

## Mandated

<!-- Populated by practices-discovery affirmation gate. -->
<!-- Format: - ALWAYS [behavior] (affirmed [date]) -->
<!-- Example: - ALWAYS use Result<T,E> for fallible operations in service layer (affirmed 2026-05-17) -->
- ALWAYS structure every Java service and the Lambda authorizer with Hexagonal Architecture (Ports and Adapters): `domain` (pure Java), `application` (ports `in`/`out` and one use case class per use case), `adapter.in.*` (web, messaging), `adapter.out.*` (persistence, messaging, storage, email), `config` (Spring wiring) (affirmed 2026-11-30)
- ALWAYS enforce the hexagonal layer rules with ArchUnit tests that fail the build (affirmed 2026-11-30)
- NEVER let `domain` or `application` depend on Spring, JPA, AWS SDK, MongoDB driver or any adapter; JPA entities and Mongo documents live only in `adapter.out.persistence` and are mapped to domain objects (affirmed 2026-11-30)

## Corrections

<!-- Project-specific corrections from human feedback. -->
<!-- Format: NEVER/ALWAYS [behavior] (learned [date]) -->
