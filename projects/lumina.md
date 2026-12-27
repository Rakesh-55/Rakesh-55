# Lumina — AI Floor Planner · [View Project ↗](https://vastu-ai-planner.vercel.app)

## Overview

Lumina is an independent residential planning application built to translate plot dimensions, orientation and room requirements into validated architectural previews. It combines rule-based geometry and AI-assisted workflows with interactive architectural visualization.

![Lumina live application — public landing page](../assets/lumina-landing.jpg)

## The engineering problem

A plausible-looking drawing is not necessarily a usable layout. The planning pipeline must consider room dimensions, access, adjacencies, plot boundaries and orientation. Lumina separates deterministic geometry and validation from AI assistance so invalid layouts can be declined instead of silently displayed.

## Architecture

```mermaid
flowchart TD
  A[Plot dimensions, facing, room requirements] --> B[Planning and spatial rules]
  B --> C[Deterministic layout generation]
  C --> D{Structural validation}
  D -->|Fails| E[Explain constraints and decline]
  D -->|Passes| F[Validated plan and findings]
  F --> G[Dimensioned 2D plan]
  F --> H[Interactive 3D and walkthrough]
  F --> I[Authenticated save]
  I --> J[(PostgreSQL)]
```

AI integration complements the planning pipeline; geometric validity depends on deterministic constraints and validation rather than unrestricted model output.

## Technical implementation

| Area | Approach |
| --- | --- |
| Frontend | React, Next.js, TypeScript and Tailwind CSS; composable planning and viewer interfaces |
| Planning | Rule-driven room placement, dimensional constraints, adjacency and circulation checks |
| Visualization | Shared plan geometry rendered in 2D and interactive 3D using Three.js |
| Persistence | PostgreSQL, Prisma and Supabase; authenticated ownership and saved plans |
| Quality | Automated geometry checks, validation tests and browser-based end-to-end testing |

### Validation and explainability

The engine checks for overlapping rooms, plot-boundary violations, minimum room sizes and room reachability. It also reports orientation-related Vastu findings and furniture-fit limitations. A plan may be rejected if its structural constraints cannot be satisfied.

### From preview to saved plan

The application separates an unsaved preview from authenticated persistence. The viewer can present a generated plan before it is saved, while ownership and access controls protect saved plans.

## Real sample: east-facing 2 BHK

The following screenshots were captured from the deployed application using its 30 × 40 ft full-plot sample.

| Sample input or result | Value |
| --- | --- |
| Plot area | 1,200 sq ft |
| Configuration | 2 BHK |
| Facing | East |
| Rooms placed | 11 |
| Reported carpet area | 1,051 sq ft |
| Engine-reported Vastu score | 95/100 |

The application also reported one furniture-fit item requiring attention. The score is an internal assessment for this specific sample, not an independently certified claim.

### 2D plan

![Dimensioned 2D floor plan with room labels and validation score](../assets/lumina-2d.jpg)

### Interactive 3D preview

![Interactive 3D rendering of the same plan, free-preview watermark visible](../assets/lumina-3d.jpg)

### First-person walkthrough

Explore the same generated layout at eye level, with room-scale navigation, lighting controls and a minimap. The free-preview watermark is visible in the captured application.

![First-person interior walkthrough of the same plan](../assets/lumina-walkthrough.jpg)

## Engineering decisions

- **Deterministic geometry:** Explicit constraints make generation and validation testable.
- **Shared spatial model:** Rendering the same plan in different view modes helps maintain consistency.
- **Transparent results:** The application shows warnings and refuses unsuitable layouts rather than concealing failed checks.
- **Incremental performance work:** Browser rendering quality, scene complexity and interactive usability require ongoing trade-offs.

## Scope and limitations

This is a public engineering case study, not a source-code release. Lumina is an independent planning and visualization tool; its output is not a substitute for professional architectural, structural or regulatory approval. Photorealistic rendering remains an area of development.

[Explore the live application ↗](https://vastu-ai-planner.vercel.app)
