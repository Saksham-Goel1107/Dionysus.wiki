# Project Structure

This page explains the layout and organization of the Dionysus codebase. Understanding this structure will help you quickly find files, understand project responsibilities, and contribute efficiently.

---

## Root Layout

```
├── prisma/                # Database schema & migrations
├── public/                # Static assets (images, icons, manifest)
├── src/
│   ├── app/               # Next.js app directory (routing, layouts, pages)
│   │   ├── (protected)/   # Authenticated routes & features (dashboard, etc.)
│   │   ├── api/           # API route handlers
│   │   ├── components/    # UI components (navbar, footer, etc.)
│   │   ├── docs/          # Documentation pages
│   │   ├── privacy/       # Privacy policy
│   │   ├── sign-in/       # Sign-in pages
│   │   ├── sign-up/       # Sign-up pages
│   │   ├── sync-user/     # User sync page
│   │   ├── terms/         # Terms of service
│   │   ├── types/         # TypeScript types
│   │   └── utils/         # Utility functions (e.g., redis)
│   ├── components/        # Shared UI components (feedback, UI, updates)
│   ├── hooks/             # Custom React hooks
│   ├── lib/               # Library code (AI, GitHub, cloudinary, stripe, etc.)
│   ├── pages/             # (Legacy) Next.js pages
│   ├── server/            # Server-side logic (db, API)
│   ├── styles/            # Global styles (Tailwind, CSS)
│   ├── trpc/              # tRPC client/server setup
│   └── types/             # Shared types
├── .env*                  # Environment variables (not included)
├── package.json           # Project metadata & scripts
├── README.md              # Project documentation
└── ...                    # Other configs & docs
```

---

## Key Directories and Their Responsibilities

- **prisma/**  
  Contains database schema definitions and migration files for Prisma ORM.

- **public/**  
  All static assets such as images, favicons, and manifest files.

- **src/app/**  
  Main Next.js application directory:
  - **(protected)/**: Authenticated user routes and features, e.g., dashboards.
  - **api/**: API route handlers.
  - **components/**: Page-level UI components.
  - **docs/**: Documentation pages for in-app help.
  - **privacy/**, **terms/**: Static legal pages.
  - **sign-in/**, **sign-up/**: Authentication UIs.
  - **sync-user/**: Page for syncing user info.
  - **types/**: Shared TypeScript types for the app.
  - **utils/**: Utility functions, e.g., Redis helpers.

- **src/components/**  
  Shared UI components reused across the application (e.g., feedback widgets, update banners).

- **src/hooks/**  
  Custom React hooks to encapsulate logic and stateful behavior.

- **src/lib/**  
  Core libraries for business logic:
  - **github.ts**: GitHub API, commit handling, and summarization.
  - **github-loader.ts**: GitHub repo indexing, code embedding, and file counting.
  - **cloudinary, stripe, etc.**: Integrations with third-party services.

- **src/pages/**  
  (Legacy) Next.js page-based routing.

- **src/server/**  
  Server-side logic, including API routers and database access.

- **src/styles/**  
  Global stylesheets and Tailwind CSS configs.

- **src/trpc/**  
  tRPC setup for client-server communication.

- **src/types/**  
  Shared TypeScript type definitions.

---

## Configuration & Metadata

- **.env***  
  Environment variable definitions (not committed to version control).

- **package.json**  
  Project metadata, scripts, and dependencies.

- **README.md**  
  High-level documentation and usage instructions.

- **Other configs (e.g., tsconfig.json, next.config.js)**  
  Build, lint, and deployment configurations.

---

## Additional Notes

- All backend and AI logic (e.g., commit summarization) lives in `src/lib/`.
- Protected and role-based routes are under `src/app/(protected)/`.
- Contribution and license guidelines are in `CONTRIBUTING.md` and `LICENSE.md` at the root.

---

For further details, see the [README](../blob/main/README.md) or explore the source folders directly.
