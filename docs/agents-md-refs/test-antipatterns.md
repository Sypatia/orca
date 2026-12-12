# Test anti-patterns

A regression test must fail on revert. Keep it at the cheapest owning layer (shared, IPC, renderer, mobile or CLI), with hardcoded expectations independent of production code, mocks and locale data. Use one case per distinct behavior.

## Exclusions

- Copy, translations, constants, defaults, versions, schema values, registry counts, inventories and third-party behavior such as Radix focus or Zustand selectors.
- CSS classes, Tailwind tokens, `data-slot` or simulated DOM as evidence of layout, pixels or interaction. Use a rendered fixture for these claims.
- Private state, implementation calls, work counts and wall-clock thresholds. Performance changes get correctness tests. Use controlled clocks and network boundaries.
- Duplicate coverage per layer, client, agent or locale. Avoid Cartesian test matrices, conditional cases and unused parameters.
- Assertions that accept any result or error, verify only mock wiring or check capabilities without delivery. Exercise the real entry point and actual persistence path.

## Fixtures

Use shared typed fakes matching producer behavior, React effect dependencies and cleanup. Keep locks, queries, argument validation and output generation in the system under test. Exclude test-only exports, globals, wrappers, overrides and production branches.
