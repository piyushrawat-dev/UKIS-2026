# Architecture Documentation

## Technical purpose

This directory records architecture decisions, data definitions, API boundaries, and supporting diagrams.

## Ownership boundary

It owns maintainable technical explanations. Runtime implementation belongs to `apps/` and `packages/`, and formal requirements remain in the Kiro specification.

## Validation

From the repository root, run `node scripts/validate-tree.mjs repository-tree.json`.
