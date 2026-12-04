# CareerTwin implementation plan

Build the supplied end-to-end Career Operating System using the initialized React 19 / TypeScript / Tailwind / Express / tRPC / Drizzle stack, managed MySQL and the starter's genuine Manus OAuth sign-in/sign-up. Supabase credentials were not supplied; use available managed infrastructure rather than fake authentication. Demo mode is explicitly a sandbox, with isolated browser-local persistence and a reset control. Account mode persists owner-scoped CareerTwin state in MySQL. Public profiles are opt-in snapshots and omit education constraints, private activity and account details.

The product opens into a polished demo dashboard with an entry banner for Try CareerTwin Demo and account creation. Support a six-step onboarding, profile and skill editing, project/repository evidence, a three-stage AI/ML simulation with changeable decisions and explainable score updates, career DNA, ranked skill gaps, task roadmaps, XP and achievements, daily missions, maintenance challenges, rescue plans, What If trajectories, comparisons and switches, proof wallet, contextual mentor, and explainable demo opportunities. Shared scoring utilities own all calculations. Activity rewards are idempotent; changed simulation choices replace rather than stack rewards. Scores are estimated indicators, never validated measurements or employment probabilities.

## Project structure
- `shared/careerTypes.ts`: shared serializable domain contract.
- `shared/careerEngine.ts`: careers, demo data, scoring, projections, evidence updates and matches.
- `client/src/contexts/CareerContext.tsx`: mode-aware state persistence and mutations.
- `client/src/components/career/`: reusable charts, cards, dialogs and app navigation.
- `client/src/pages/`: dashboard, discovery, simulation, skill gaps, roadmap, projection, proof, opportunities, mentor, profile and onboarding.
- `server/careerRouter.ts`: account persistence, opt-in sharing, bounded AI mentor/project analysis and GitHub lookup.
- `drizzle/schema.ts` and migrations: owner-scoped persistent state and public profile snapshots alongside existing OAuth users.
- `client/public/manus-routes.json`: page route manifest.

## Design
Reuse the requested futuristic navy/black SaaS direction. Design movement: precision-oriented dark neo-modernism. Core principles: restrained glass depth, evidence before claims, consistent lavender navigation, and readable data hierarchy. Near-black navy backgrounds separate charcoal cards; electric periwinkle is the signature color, with mint for evidence-based improvements and amber for maintenance. Layout uses a fixed 228px rail and a left-aligned content canvas, a broad top greeting, then asymmetric dashboard panels with a larger readiness card, DNA visualization, and mission surface.

Signature motifs: a twin-orbit brand mark, fine dotted chart guides and subtle lavender halos. Buttons and completed activity transitions provide immediate feedback; animate card entrances and score updates over 180–300ms, respect reduced motion. Typography pairs Manrope headings with Inter body text. Brand essence: an evidence-based career workspace for students who want to build—not merely predict—their future; precise, encouraging, ambitious. Voice examples: “Your next chapter starts with one decision.” and “Small steps. Real evidence.” Logo uses two interlinked tilted loops and a tightly tracked CareerTwin wordmark. No decorative stock hero photos are needed in this data-centric dashboard.

Server and frontend serve together on port 3000 using `pnpm dev`, with production `pnpm build` and the provided Dockerfile. Built-in Gemini mentor calls use server-only project credentials and an explicitly selected catalog model; unavailable services fall back to context-based guidance and disclose that status. GitHub public repository lookup validates github.com URLs and treats activity as supporting evidence only. Demo opportunities never pretend to be live listings.
