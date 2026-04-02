# Automobile Dealer SaaS Dashboard — Implementation Plan

## Architecture Decision: Single Next.js App

Not a monorepo. The internal component library lives inside `src/components/ui/` — no separate package, no publishing overhead. This keeps things accessible to non-coders and vibe coders.

---

## Tech Stack

| Layer | Package | Notes |
|---|---|---|
| Framework | Next.js 15 + TypeScript 5 (strict) | App Router |
| Primary UI | `reshaped` | Preferred aesthetic |
| Icons | `@tabler/icons-react` + internal SVG sprite | Tabler covers 95% |
| Data/Forms | React Query + react-hook-form + Zod | |
| Charts | Recharts | React-native, no D3 required |
| Catalog | Storybook 8 (`@storybook/nextjs-vite`) | |
| Enforcement | ESLint + Stylelint + Husky + lint-staged | |

**No second UI library.** Adding Material/shadcn alongside Reshaped recreates the exact inconsistency problem. Reshaped has 60+ components — it covers everything.

---

## Folder Structure

```
dealer-dashboard/
├── .claude/
│   └── CLAUDE.md                    ← AI coding rules (non-negotiable)
├── .storybook/
│   ├── main.ts
│   └── preview.ts
├── public/icons/sprite.svg          ← Internal SVG sprite
└── src/
    ├── app/
    │   ├── layout.tsx               ← Imports token CSS, sets data-rs-theme
    │   ├── providers.tsx            ← Reshaped + React Query (client)
    │   ├── globals.css              ← CSS custom property overrides ONLY
    │   ├── (auth)/login/
    │   └── (dashboard)/
    │       ├── layout.tsx           ← Sidebar + topbar shell
    │       ├── inventory/
    │       ├── procurement/
    │       ├── sales/
    │       ├── crm/
    │       ├── finance/
    │       ├── service/
    │       ├── marketing/
    │       ├── reports/
    │       └── settings/
    ├── design-system/               ← SOURCE OF TRUTH for all tokens
    │   ├── tokens/
    │   │   ├── colors.css
    │   │   ├── typography.css
    │   │   ├── spacing.css
    │   │   ├── radius.css
    │   │   ├── shadows.css
    │   │   ├── z-index.css
    │   │   ├── index.css            ← Barrel import
    │   │   └── ts/                  ← TypeScript mirrors of all tokens
    │   │       ├── colors.ts
    │   │       ├── typography.ts
    │   │       ├── spacing.ts
    │   │       └── index.ts
    │   └── theme/
    │       └── reshaped-theme.css   ← --rs-* brand overrides
    ├── components/
    │   ├── ui/                      ← Internal component library
    │   │   ├── _registry.ts         ← Master list of all custom components
    │   │   ├── VehicleCard/
    │   │   ├── StatCard/
    │   │   ├── DataGrid/
    │   │   ├── PageHeader/
    │   │   ├── SidebarNav/
    │   │   ├── FilterBar/
    │   │   ├── StatusBadge/
    │   │   └── EmptyState/
    │   └── icons/
    │       └── SpriteIcon.tsx       ← Renders from sprite.svg
    ├── modules/                     ← Feature modules
    │   └── <name>/
    │       ├── components/          ← Module-specific compositions
    │       ├── hooks/               ← React Query hooks
    │       ├── api/
    │       ├── types.ts
    │       ├── constants.ts
    │       └── schema.ts            ← Zod schemas (forms + API)
    ├── lib/
    ├── hooks/
    └── types/
```

---

## Design Token System (Two-Layer Architecture)

**Layer 1** — Reshaped's `--rs-*` tokens: you override these to rebrand components.
**Layer 2** — Your `--dealer-*` tokens: everything in your codebase uses these.

```css
/* src/design-system/tokens/colors.css */
:root {
  /* Semantic surface tokens */
  --dealer-color-page-bg:         var(--rs-color-background-page);
  --dealer-color-surface:         var(--rs-color-background-elevation-base);
  --dealer-color-surface-raised:  var(--rs-color-background-elevation-raised);

  /* Text */
  --dealer-color-text-primary:    var(--rs-color-foreground-neutral);
  --dealer-color-text-secondary:  var(--rs-color-foreground-neutral-faded);

  /* Brand */
  --dealer-color-brand:           var(--rs-color-brand);

  /* Status (map to Reshaped semantic tones) */
  --dealer-color-success:         var(--rs-color-foreground-positive);
  --dealer-color-warning:         var(--rs-color-foreground-warning);
  --dealer-color-danger:          var(--rs-color-foreground-critical);

  /* Domain-specific (dealer journey states) */
  --dealer-color-status-available:  var(--rs-color-background-positive);
  --dealer-color-status-reserved:   var(--rs-color-background-warning);
  --dealer-color-status-sold:       var(--rs-color-background-neutral);
  --dealer-color-status-in-transit: var(--rs-color-background-primary);
  --dealer-color-lead-hot:          var(--rs-color-background-critical);
  --dealer-color-lead-warm:         var(--rs-color-background-warning);
  --dealer-color-lead-cold:         var(--rs-color-background-neutral-faded);
}
```

### Typography Tokens

```css
/* src/design-system/tokens/typography.css */
:root {
  --dealer-font-family-sans:    "Inter", system-ui, -apple-system, sans-serif;
  --dealer-font-family-mono:    "JetBrains Mono", "Fira Code", monospace;

  --dealer-font-size-xs:   0.75rem;   /* 12px */
  --dealer-font-size-sm:   0.875rem;  /* 14px */
  --dealer-font-size-md:   1rem;      /* 16px */
  --dealer-font-size-lg:   1.125rem;  /* 18px */
  --dealer-font-size-xl:   1.25rem;   /* 20px */
  --dealer-font-size-2xl:  1.5rem;    /* 24px */
  --dealer-font-size-3xl:  1.875rem;  /* 30px */
  --dealer-font-size-4xl:  2.25rem;   /* 36px */

  --dealer-font-weight-regular:   400;
  --dealer-font-weight-medium:    500;
  --dealer-font-weight-semibold:  600;
  --dealer-font-weight-bold:      700;

  --dealer-line-height-tight:   1.25;
  --dealer-line-height-normal:  1.5;
  --dealer-line-height-relaxed: 1.75;

  --dealer-letter-spacing-tight:  -0.02em;
  --dealer-letter-spacing-normal:  0em;
  --dealer-letter-spacing-wide:    0.05em;
  --dealer-letter-spacing-wider:   0.1em;
}
```

### Spacing Tokens

```css
/* src/design-system/tokens/spacing.css */
:root {
  /* Based on Reshaped's 4px base unit */
  --dealer-space-0:   0;
  --dealer-space-1:   var(--rs-unit-x1);   /* 4px  */
  --dealer-space-2:   var(--rs-unit-x2);   /* 8px  */
  --dealer-space-3:   var(--rs-unit-x3);   /* 12px */
  --dealer-space-4:   var(--rs-unit-x4);   /* 16px */
  --dealer-space-5:   var(--rs-unit-x5);   /* 20px */
  --dealer-space-6:   var(--rs-unit-x6);   /* 24px */
  --dealer-space-8:   var(--rs-unit-x8);   /* 32px */
  --dealer-space-10:  var(--rs-unit-x10);  /* 40px */
  --dealer-space-12:  calc(var(--rs-unit-x1) * 12); /* 48px */
  --dealer-space-16:  calc(var(--rs-unit-x1) * 16); /* 64px */
  --dealer-space-20:  calc(var(--rs-unit-x1) * 20); /* 80px */
}
```

### Other Tokens

```css
/* src/design-system/tokens/radius.css */
:root {
  --dealer-radius-none: 0;
  --dealer-radius-sm:   var(--rs-radius-small);
  --dealer-radius-md:   var(--rs-radius-medium);
  --dealer-radius-lg:   var(--rs-radius-large);
  --dealer-radius-full: 9999px;
}

/* src/design-system/tokens/shadows.css */
:root {
  --dealer-shadow-none:    none;
  --dealer-shadow-raised:  var(--rs-shadow-raised);
  --dealer-shadow-overlay: var(--rs-shadow-overlay);
}

/* src/design-system/tokens/z-index.css */
:root {
  --dealer-z-base:     0;
  --dealer-z-raised:   10;
  --dealer-z-dropdown: 100;
  --dealer-z-sticky:   200;
  --dealer-z-overlay:  300;
  --dealer-z-modal:    400;
  --dealer-z-toast:    500;
  --dealer-z-tooltip:  600;
}
```

### TypeScript Token Mirror

```typescript
// src/design-system/tokens/ts/colors.ts
export const ColorTokens = {
  pageBg:          "var(--dealer-color-page-bg)",
  surface:         "var(--dealer-color-surface)",
  surfaceRaised:   "var(--dealer-color-surface-raised)",
  surfaceOverlay:  "var(--dealer-color-surface-overlay)",
  textPrimary:     "var(--dealer-color-text-primary)",
  textSecondary:   "var(--dealer-color-text-secondary)",
  textDisabled:    "var(--dealer-color-text-disabled)",
  textOnBrand:     "var(--dealer-color-text-on-brand)",
  brand:           "var(--dealer-color-brand)",
  brandBg:         "var(--dealer-color-brand-bg)",
  brandBgFaded:    "var(--dealer-color-brand-bg-faded)",
  success:         "var(--dealer-color-success)",
  successBg:       "var(--dealer-color-success-bg)",
  warning:         "var(--dealer-color-warning)",
  warningBg:       "var(--dealer-color-warning-bg)",
  danger:          "var(--dealer-color-danger)",
  dangerBg:        "var(--dealer-color-danger-bg)",
  statusAvailable: "var(--dealer-color-status-available)",
  statusReserved:  "var(--dealer-color-status-reserved)",
  statusSold:      "var(--dealer-color-status-sold)",
  statusInTransit: "var(--dealer-color-status-in-transit)",
  statusService:   "var(--dealer-color-status-service)",
  leadHot:         "var(--dealer-color-lead-hot)",
  leadWarm:        "var(--dealer-color-lead-warm)",
  leadCold:        "var(--dealer-color-lead-cold)",
} as const;

export type ColorToken = typeof ColorTokens[keyof typeof ColorTokens];
```

The `as const` assertion means passing `"#FF0000"` where a `ColorToken` is expected fails at compile time.

Path alias: `import { ColorTokens } from "@tokens/colors"` — short and memorable for everyone.

---

## Component Hierarchy

```
TIER 1 — Reshaped (use first, always)
  Button, Card, Modal, Table, Badge, Input, Tabs, Toast, etc.
  import { Button } from "reshaped"

       ↓ compose / extend

TIER 2 — Internal Library (src/components/ui/)
  VehicleCard, StatCard, DataGrid, PageHeader, etc.
  import { VehicleCard } from "@ui/VehicleCard"
  *** MARKED: @custom tag + Storybook badge + dev visual indicator ***

       ↓ compose

TIER 3 — Module Components (src/modules/*/components/)
  DealPipeline, LeadScoreCard, InventoryFilterBar, etc.
  *** MARKED: same @custom tag ***
```

**Forbidden:** Installing MUI, Ant Design, Chakra, shadcn, Headless UI, or any other UI library.

### Icons

```
TIER A — @tabler/icons-react
  General UI icons (navigation, actions, common patterns)
  import { IconCar, IconUser } from "@tabler/icons-react"

TIER B — Internal SVG Sprite (public/icons/sprite.svg)
  Domain icons not in Tabler: dealer-specific vehicle types,
  custom status symbols, brand-specific imagery
  import { SpriteIcon } from "@icons"
  <SpriteIcon name="dealer-vehicle-suv" size={24} />
```

---

## Custom Component Badge System (4 Signals)

When a component is built specifically for this project — not from Reshaped — it must be identifiable in every developer context.

### Signal 1 — JSDoc Tag

```typescript
/**
 * @custom
 * @description Vehicle card for inventory grid and list views.
 * @tier internal
 * @module inventory
 */
export function VehicleCard({ ... }) { ... }
```

### Signal 2 — Storybook Badge

```typescript
// VehicleCard.stories.tsx
export default {
  title: "Internal/VehicleCard",
  component: VehicleCard,
  tags: ["custom"],   // triggers purple "CUSTOM" badge in Storybook
} satisfies Meta<typeof VehicleCard>;
```

Configured in `.storybook/preview.ts` with `@storybook/addon-badges` — a purple `CUSTOM` pill appears on all tagged stories.

### Signal 3 — Dev Visual Indicator

```tsx
{process.env.NODE_ENV === "development" && (
  <span
    data-custom-component
    style={{ position: "absolute", top: 4, right: 4, fontSize: 10,
             background: "#6366f1", color: "#fff", padding: "1px 4px",
             borderRadius: 3, pointerEvents: "none",
             zIndex: "var(--dealer-z-tooltip)" }}
  >
    CUSTOM
  </span>
)}
```

Zero production impact. The only place inline styles/hex values are acceptable because this is a dev tool, not production UI.

### Signal 4 — Component Registry

```typescript
// src/components/ui/_registry.ts
export const INTERNAL_COMPONENTS = [
  { name: "VehicleCard", module: "inventory", tier: "internal" },
  { name: "StatCard",    module: "shared",    tier: "internal" },
  { name: "DataGrid",    module: "shared",    tier: "internal" },
  // ...
] as const;
```

---

## Enforcement

### ESLint — blocks hex colors in JSX

```json
"no-restricted-syntax": ["error",
  {
    "selector": "JSXAttribute[name.name='style'] > JSXExpressionContainer > ObjectExpression > Property[key.name='color'] > Literal[value=/^#[0-9a-fA-F]/]",
    "message": "Hardcoded hex colors forbidden. Use ColorTokens from @tokens/colors."
  },
  {
    "selector": "JSXAttribute[name.name='style'] > JSXExpressionContainer > ObjectExpression > Property[key.name='backgroundColor'] > Literal[value=/^#[0-9a-fA-F]/]",
    "message": "Hardcoded hex colors forbidden. Use ColorTokens from @tokens/colors."
  }
]
```

### Stylelint — blocks hex in CSS modules

```json
"color-no-hex": [true, {
  "message": "Use --dealer-* CSS custom properties. See src/design-system/tokens/colors.css"
}],
"color-named": ["never", {
  "message": "Use CSS custom properties instead of named colors."
}]
```

### Pre-commit hook (Husky + lint-staged)

```json
"lint-staged": {
  "*.{ts,tsx}": ["eslint --fix --max-warnings 0", "prettier --write"],
  "*.css": ["stylelint --fix", "prettier --write"],
  "*.{json,md}": ["prettier --write"]
}
```

`--max-warnings 0` means any warning blocks the commit. No exceptions.

### Import restrictions

```json
"no-restricted-imports": ["error", {
  "patterns": [{
    "group": ["@mui/*", "antd", "@chakra-ui/*"],
    "message": "Only Reshaped and the internal library are approved. See CLAUDE.md."
  }]
}]
```

### TypeScript (tsconfig.json — strict)

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "exactOptionalPropertyTypes": true,
    "allowJs": false,
    "paths": {
      "@/*":       ["./src/*"],
      "@tokens/*": ["./src/design-system/tokens/ts/*"],
      "@ui/*":     ["./src/components/ui/*"],
      "@icons/*":  ["./src/components/icons/*"]
    }
  }
}
```

---

## Module Breakdown — Dealer Journey Stages

Each module maps to a stage in the dealer lifecycle. Module directory structure is identical across all modules for predictability:

```
src/modules/<name>/
├── components/     # Composed UI — module-specific only
├── hooks/          # React Query hooks
├── api/            # API route definitions + fetch functions
├── types.ts        # Module-specific TypeScript types/interfaces
├── constants.ts    # Enums, lookup tables, status maps
├── schema.ts       # Zod schemas for forms and API validation
└── index.ts        # Barrel export (types + hooks only, not components)
```

| Module | Route | Key Entities | Core Internal Components |
|---|---|---|---|
| **Inventory** | `/inventory` | Vehicle, VehicleStatus, Photo | VehicleCard, VehicleStatusBadge, VINDecoder, InventoryFilterBar |
| **Procurement** | `/procurement` | PurchaseOrder, TradeInAppraisal, AuctionBid, Supplier | AppraisalCard, BidTracker, ReconCostBreakdown |
| **Sales** | `/sales` | Deal, DeskLog, SalesPerson, Desk | DealCard, DealPipeline (Kanban), FIProductSelector |
| **CRM** | `/crm` | Lead, Customer, Activity, LeadSource | LeadScoreIndicator, ActivityTimeline, FollowUpCard |
| **Finance** | `/finance` | Lender, FundingRequest, Reserve, Chargeback | FundingStatusBadge, LenderCard, ReserveCalculator |
| **Service** | `/service` | RepairOrder, Technician, LabourOp, Part | ROCard, TechEfficiencyBar, ServiceStatusBoard |
| **Marketing** | `/marketing` | Campaign, Listing, Channel | CampaignCard, ListingSyncStatus, ROIWidget |
| **Reports** | `/reports` | Cross-module KPIs | SalesVelocityChart, GrossProfitChart |
| **Settings** | `/settings` | Dealership, User, Role, Integration | PermissionMatrix |

---

## CLAUDE.md — Key Rules

Full file lives at `.claude/CLAUDE.md`. Core rules for all contributors (human and AI):

### 1. Approved Component Sources — Absolute Rule

Components may ONLY come from these three sources, in this order:

**A. Reshaped** — `import { Button } from "reshaped"` — use first, always.
Full list: Button, Alert, Autocomplete, Avatar, Badge, Breadcrumbs, Calendar, Card,
Carousel, Checkbox, ContextMenu, Divider, Dropdown, FileUpload, Hotkey, Link, Loader,
MenuItem, Modal, NumberField, Pagination, PinField, Popover, Progress, Radio, Select,
Skeleton, Slider, Stepper, Switch, Table, Tabs, TextArea, TextField, Timeline, Toast,
ToggleButton, Tooltip, Accordion, Actionable, Container, Flyout, FormControl, Grid,
Icon, Image, Overlay, Resizable, ScrollArea, Text, Theme, View

**B. Internal Library** — `import { VehicleCard } from "@ui/VehicleCard"`

**C. Module Components** — `import { DealPipeline } from "@/modules/sales/components/..."`

FORBIDDEN: Installing any new UI library.

### 2. Color Tokens — Absolute Rule

```typescript
// FORBIDDEN
style={{ color: "#1a1a1a" }}
className="text-[#abc]"

// CORRECT — TypeScript
import { ColorTokens } from "@tokens/colors"
style={{ color: ColorTokens.textPrimary }}

// CORRECT — CSS Modules
color: var(--dealer-color-text-primary);

// CORRECT — Reshaped handles status colors internally
<Badge tone="positive">Available</Badge>
```

### 3. Spacing — Use Tokens

```typescript
// FORBIDDEN
margin: "16px"

// CORRECT
margin: "var(--dealer-space-4)"
// or let Reshaped handle it:
<View gap={4} padding={6}>...</View>
```

### 4. Typography — Use Text Component

```typescript
// CORRECT
<Text variant="title-3" weight="bold">Inventory</Text>
<Text variant="body-2" color="neutral-faded">32 vehicles</Text>

// FORBIDDEN
<h1 style={{ fontSize: 24 }}>Inventory</h1>
```

### 5. Building New Components

1. Check Storybook catalog first: `npm run storybook`
2. If truly missing, create in `src/components/ui/YourComponent/`
3. Add `/** @custom */` JSDoc tag
4. Add to `src/components/ui/_registry.ts`
5. Write Storybook story with `tags: ["custom"]`
6. Component must use only Reshaped + `--dealer-*` tokens internally

### 6. State Management

- Server state: React Query
- Form state: react-hook-form + Zod resolver
- Local UI state: useState / useReducer
- Global: React Context (auth + theme only)
- FORBIDDEN: Redux, Zustand, Jotai, MobX, any other state library

### 7. TypeScript

- `any` is FORBIDDEN — use `unknown` and narrow it
- All component props must have explicit interfaces
- All API responses must have types in `src/types/api.ts` or module `types.ts`

---

## Key Configuration Files

### next.config.ts

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  transpilePackages: ["reshaped"],  // Required — Reshaped ships as ESM
  experimental: {
    typedRoutes: true,              // Type-safe Link hrefs
  },
};

export default nextConfig;
```

### src/app/layout.tsx (Server Component)

```typescript
import type { Metadata } from "next";
import Providers from "./providers";
import "@/design-system/tokens/index.css";

export const metadata: Metadata = {
  title: "Dealer Dashboard",
  description: "Automobile dealer management platform",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" data-rs-theme="dealer" data-rs-color-mode="light">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

### src/app/providers.tsx (Client Component)

```typescript
"use client";

import { Reshaped } from "reshaped";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import "reshaped/themes/slate/theme.css";           // base theme
import "@/design-system/theme/reshaped-theme.css";  // brand overrides

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 60_000, retry: 1 },
  },
});

export default function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      <Reshaped theme="dealer">
        {children}
      </Reshaped>
    </QueryClientProvider>
  );
}
```

### .storybook/preview.ts

```typescript
import type { Preview } from "@storybook/react";
import "../src/design-system/tokens/index.css";
import "../src/design-system/theme/reshaped-theme.css";

const preview: Preview = {
  parameters: {
    nextjs: { appDirectory: true },
    backgrounds: {
      default: "surface",
      values: [
        { name: "surface", value: "var(--dealer-color-surface)" },
        { name: "page",    value: "var(--dealer-color-page-bg)" },
        { name: "dark",    value: "#0a0a0a" },
      ],
    },
  },
  decorators: [
    (Story) => (
      <div data-rs-theme="dealer" data-rs-color-mode="light"
           style={{ fontFamily: "var(--dealer-font-family-sans)" }}>
        <Story />
      </div>
    ),
  ],
};

export default preview;
```

### Storybook Organization

- `Reshaped/` — wrapper stories showing Reshaped components with dealer theme (docs only)
- `Internal/` — all `src/components/ui/` components, tagged `custom`
- `Modules/<Name>/` — module-level component stories, tagged `custom`

---

## Setup Order (Phased)

| Phase | Timeline | Work | Exit Criterion |
|---|---|---|---|
| **1 — Scaffold** | Day 1 | `create-next-app`, install all packages, configure `next.config.ts` + `tsconfig.json` | `npm run dev` starts without errors |
| **2 — Design System** | Days 2–3 | All token CSS + TS files, Reshaped theme override, Storybook with token stories | Token color palette renders in Storybook; zero hex values in codebase |
| **3 — Enforcement** | Day 3 | ESLint + Stylelint + Husky config, `CLAUDE.md` | Commit with `#FF0000` is rejected by pre-commit hook |
| **4 — Internal Library** | Days 4–5 | `PageHeader`, `StatCard`, `SidebarNav`, `DataGrid`, `EmptyState` with stories | Five components in Storybook with CUSTOM badge, tests passing |
| **5 — App Shell** | Days 5–6 | Dashboard layout, auth pages, sidebar nav, route guards | All module routes accessible, auth redirect works |
| **6 — Modules** | Week 2+ | Inventory first (sets the pattern), then Sales → CRM → Procurement → Finance → Service → Marketing → Reports → Settings | Inventory fully functional end-to-end |

---

## Key Architectural Decisions

| Decision | Choice | Why |
|---|---|---|
| Monorepo vs single app | Single app | Reduces complexity; internal library stays co-located |
| Second UI library | None | Reshaped alone prevents the shadcn inconsistency problem |
| CSS approach | CSS custom properties only | Works in RSC, zero runtime cost, IDE autocomplete |
| Token layers | `--rs-*` → `--dealer-*` | Rebranding Reshaped cascades to all your components automatically |
| Charts | Recharts | React-native, no D3 required, good TypeScript types |
| Forms | react-hook-form + Zod | Same Zod schema for API validation and form validation |
| State | React Query + useState only | No global state library needed for a dashboard |
| Strict mode | TypeScript `strict: true` + `noUncheckedIndexedAccess` | Prevents entire categories of runtime errors before they reach production |

---

## Critical Files (Implementation Reference)

- `src/design-system/tokens/colors.css` — Master color token file; every color in the entire project derives from here
- `src/design-system/tokens/ts/colors.ts` — TypeScript constants mirroring CSS tokens; enforces token usage at compile time
- `src/app/providers.tsx` — Reshaped provider setup; must be correct before any component renders
- `.claude/CLAUDE.md` — AI coding rules; the primary control mechanism for all contributors
- `.eslintrc.json` — Enforcement layer; hex color bans and import restrictions
- `src/components/ui/_registry.ts` — Authoritative list of all custom components
