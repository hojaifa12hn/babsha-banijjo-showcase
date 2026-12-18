# High-Level Architecture

This is a deliberately high-level product overview. It omits private source paths, database schema, security helper names, internal endpoints, secrets, and deployment configuration.

## Client applications

- Web client: a Next.js application using React and TypeScript.
- Android client: an Expo / React Native application using TypeScript.

## Shared product concepts

The applications represent common business workflows such as catalog, sales, purchase, inventory, customer payments, reporting, team membership, and outlet context. Interface details can differ by platform while product behavior is intended to remain consistent.

## Backend and data

The private implementation uses Supabase services for authentication, database access, and application data. The public showcase intentionally does not disclose schema, access policies, RPC names, internal URLs, or environment configuration.

## Security principles

- Keep application source repositories private.
- Never publish environment files, tokens, private test data, or local backups.
- Treat authorization as a backend-enforced rule, not just a hidden UI control.
- Review dependency licenses and asset provenance before redistribution.
- Keep public demonstrations free of real customer or business information.

This document is an overview, not a security design review or certification.
