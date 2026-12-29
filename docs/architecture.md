# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Implement each route with React components that use `src/api/client.ts` for `/api` requests. Preserve loading, success, empty, and accessible error states, and keep navigation in `App.tsx`.
- Logic tier decision: Keep HTTP handling in `src/routes/api.ts` and validation plus business behavior in `octofitService.ts`. Express deliberately maps invalid input and missing resources to 4xx responses instead of generic 500 errors.
- Data tier decision: Use Mongoose required-field schema validation and shared database configuration. Seed stable demo users, teams, activities, and workouts with upserts, without deleting unrelated application data or leaving a moved demo user in the previous team's members.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds, confirm both referenced documents exist, validate `type` and positive `minutes`, then set `points` equal to submitted minutes and set `occurredAt` to the creation time.
- Team management approach: Require a non-empty `name` and `mascot`, default `members` to an empty array, validate submitted member IDs and their existence, and keep user team references synchronized when team members are supplied.
- Leaderboard approach: Aggregate activity `points` by team, add zero totals for teams without activities, sort descending by points with a stable name tie-breaker, and assign 1-based ranks.
- Workout suggestions approach: Resolve the user by normalized email, return 404 for unknown users, match a workout by fitness goal or the user's most recent activity type, and add an explanatory reason based on the goal or recent activity.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Failure means Mongoose validation or seed behavior does not satisfy the data contract.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Failure means one or more `/api` routes, service behaviors, validations, or response shapes do not satisfy the API contract.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Failure means a React route, API integration, or loading/empty/error state does not satisfy the presentation contract.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Failure means backend TypeScript compilation must be corrected before the implementation is complete.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Failure means frontend TypeScript or Vite production compilation must be corrected before the implementation is complete.

Executed verification: all 5 data tests, 4 API tests, and 15 frontend tests pass. Both backend and frontend builds pass.
