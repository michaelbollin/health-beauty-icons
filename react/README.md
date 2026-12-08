# health-beauty-icons / React

Lucide-style components generated from the free Classic SVGs.

```tsx
import { DentalChair, ClayMask } from "health-beauty-icons/react";

<DentalChair size={32} color="#0e7490" />
```

## Props

| Prop | Default | Description |
|------|---------|-------------|
| `size` | `24` | Width and height |
| `color` | `currentColor` | Fill color for icon paths |
| … | | Other `SVGSVGElement` props (`className`, `aria-label`, etc.) |

## Duplicate names

If a filename appears in more than one specialty, the export is prefixed with the specialty (for example `DentistryX` / `ClinicX`).

## Build

From repo root:

```bash
npm run build:react
```

Output: `react/dist/` (published to npm on `npm publish`).
