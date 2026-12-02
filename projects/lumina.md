# Lumina — AI Floor Planner

## Product overview

Lumina is an independent project exploring automated residential floor planning and interactive visualization. It combines deterministic spatial rules with AI-assisted application workflows.

## Architecture

```mermaid
flowchart TD
  A[Planning inputs] --> B[Deterministic planning engine]
  B --> C[Spatial and Vastu validation]
  C --> D[Plan preview]
  D --> E[2D visualization]
  D --> F[Interactive 3D scene]
  F --> G[Virtual walkthrough]
  D --> H[Authenticated save]
  H --> I[(PostgreSQL)]
```

AI integration complements the planning pipeline; geometric validity depends on deterministic constraints and validation rather than unrestricted model output.

## Technical focus

- Next.js, React and TypeScript application architecture
- Three.js-based interactive visualization
- PostgreSQL persistence through Prisma and Supabase
- Authentication and plan ownership
- Automated plan validation and browser testing

## Engineering challenges

- Generating usable layouts while respecting spatial constraints.
- Keeping 2D plans and 3D representations consistent.
- Separating preview state from saved application data.
- Balancing interactive rendering quality with browser performance.

## Scope

This is a public project overview, not a source-code release or an assertion of independently certified architectural compliance. Photorealistic rendering remains an area of development. No private source files, service credentials, customer data or internal deployment details are included.
