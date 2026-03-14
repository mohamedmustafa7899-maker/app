# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── alshakreen-clinic/  # Expo mobile app - Dr. Basaffar Eye Clinic
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## Mobile App: عيادات د.باصفار للعيون

Expo Router app for Dr. Salem Basaffar Eye Clinic Center (مركز د.سالم باصفار لطب العيون).

### Branding
- **Colors**: Navy blue #0000BF (primary), #0052CC (accent)
- **Font**: Cairo (Arabic)
- **Logo**: assets/images/basaffar_logo.jpg (local file)
- **Theme**: Professional medical blue

### Screens
- **Home** `(tabs)/index` - Hero slider, features, quick links, doctors/services preview
- **Services** `(tabs)/services` - All 8 eye care services in grid
- **Doctors** `(tabs)/doctors` - Searchable doctor list with profiles
- **Contact** `(tabs)/contact` - Contact info, booking CTA, social links
- **Booking** `/booking` - Full appointment booking form (modal)
- **Doctor Detail** `/doctor/[id]` - Individual doctor profile
- **Service Detail** `/service/[id]` - Individual service detail

### Data
All clinic data is in `constants/data.ts`:
- CLINIC_INFO: name, phone, address, working hours, social links
- FEATURES: 4 clinic feature highlights
- SERVICES: 8 ophthalmology services
- DOCTORS: 9 doctors with specialties
- QUICK_LINKS: digital services quick access

### Key Dependencies
- `@expo-google-fonts/cairo` - Arabic Cairo font
- `expo-linear-gradient` - Gradient backgrounds
- `expo-image` - Optimized image component
- `expo-haptics` - Touch feedback
- `expo-blur` - Tab bar blur effect
