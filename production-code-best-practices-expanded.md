# Production Code Best Practices - Expanded Guide

This guide is a practical reference for writing, reviewing, and shipping production-grade
JavaScript, TypeScript, React, Node, and API code with AI assistance. It is written for a
developer moving from "I can build features" toward "I can own features in a real codebase."

The theme is simple: production code is code that survives bad input, strange timing,
partial failures, changing requirements, tired humans, and future refactors.

Use this as:

- A checklist before opening a pull request.
- A review rubric when reading human or AI-written diffs.
- A study map for concepts you need to practice in real repos.
- A source of prompts for AI-assisted development.

## Table of Contents

1. Production Mindset
2. JavaScript
3. TypeScript
4. React and Frontend Engineering
5. Node Services and API Design
6. Data, SQL, and Persistence
7. Security
8. Testing Strategy
9. Operations and Reliability
10. Codebase Architecture
11. Performance
12. AI-Assisted Engineering
13. Pull Request Rubric
14. Study Roadmap
15. Further Reading

---

## 1. Production Mindset

### 1.1 The difference between working code and production code

Working code passes the demo. Production code keeps behaving when:

- Input is missing, malformed, huge, duplicated, or malicious.
- Two users do the same thing at the same time.
- A network call times out after the database write already happened.
- A job runs twice.
- A deploy interrupts in-flight requests.
- A teammate changes a type, table, or API response six months from now.
- An AI agent produces plausible code that skips one invariant.

Production code is not "more complex code." Often it is simpler code with clearer
boundaries, better checks, and fewer hidden assumptions.

### 1.2 The production question stack

Before merging any meaningful change, ask:

- Correctness: Does it do the right thing for the normal case and the edge cases?
- Safety: What is the worst input, worst timing, or worst dependency failure?
- Scope: Did the change touch only what the ticket requires?
- Observability: If it fails in production, can we see why?
- Recoverability: If it partially succeeds, can we retry or repair safely?
- Testability: Is the important behavior covered by a test at the right level?
- Maintainability: Can the next developer understand the shape of the solution?
- Security: Could a user access data or actions they should not?
- Performance: Does the code scale with realistic data volume?
- AI risk: If AI wrote this, what assumption might it have made too confidently?

### 1.3 The mid-level bar

A mid-level engineer is trusted not because they know every library, but because they can:

- Read an unfamiliar codebase without panic.
- Trace a request from UI to API to database and back.
- Make a scoped change without disturbing unrelated behavior.
- Write tests that catch real regressions.
- Explain tradeoffs in review.
- Debug from symptoms instead of guessing randomly.
- Notice when code is missing authorization, validation, transactions, or cleanup.
- Use AI as a tool while still owning the result.

---

## 2. JavaScript

### 2.1 Language defaults

Use modern JavaScript deliberately:

- Prefer `const`; use `let` only for reassignment; avoid `var`.
- Use strict equality, `===` and `!==`.
- Prefer nullish coalescing, `??`, when `0`, `false`, or `""` are valid values.
- Use optional chaining, `?.`, for optional object paths.
- Prefer `Map` for dynamic keys and `Set` for membership.
- Use `URL` and `URLSearchParams` for URL parsing and construction.
- Use `structuredClone` when you actually need a deep clone.
- Avoid mutating function arguments.

Reviewer check:

- Are truthiness checks accidentally rejecting valid values like `0`?
- Is a plain object being used as a dictionary with arbitrary user-controlled keys?
- Is string parsing being used where a real parser exists?
- Is a value copied shallowly when nested mutation still leaks through?

### 2.2 Equality and truthiness

Truthiness is convenient, but it hides bugs.

Common bug:

```js
const pageSize = req.query.pageSize || 50;
```

If `pageSize` is `0`, `""`, or `false`, that code replaces it with `50`.
Sometimes that is fine. Often it is data corruption.

Prefer:

```js
const pageSize = req.query.pageSize ?? 50;
```

Then validate whether the value is allowed.

Use explicit comparisons when intent matters:

```js
if (items.length === 0) {
  return emptyResult();
}
```

The one common team convention worth knowing is `value == null`, which catches both
`null` and `undefined`. If your team allows it, use it only for that purpose and document
the convention. Otherwise prefer explicit `value === null || value === undefined`.

### 2.3 Objects, arrays, maps, and sets

Arrays are ordered lists. Objects are records. Maps are dynamic dictionaries. Sets are
membership collections.

Use `Map` when:

- Keys are not known ahead of time.
- Keys are not strings.
- You need frequent insert/delete/lookups.
- You want to avoid prototype-related surprises.

Use `Set` when:

- You need uniqueness.
- You repeatedly ask "is this value present?"
- You are deduplicating IDs.

Avoid:

```js
const seen = {};
seen[userInput] = true;
```

Prefer:

```js
const seen = new Set();
seen.add(userInput);
```

### 2.4 Mutation and references

Mutation is not evil. Hidden mutation is evil.

Bad patterns:

- Mutating an input object inside a utility function.
- Mutating React state in place.
- Reusing a shared object as a default value.
- Modifying cached data without invalidating the cache.

Better pattern:

```js
function withDisplayName(user) {
  return {
    ...user,
    displayName: user.name.trim(),
  };
}
```

When mutation is intentional, keep it local and obvious.

### 2.5 Async and promises

Async code is where many production bugs live because failures happen later and elsewhere.

Rules:

- Await promises or explicitly handle rejections.
- Treat every awaited operation as something that can throw.
- Use `Promise.all` for independent work.
- Use bounded concurrency for large batches.
- Use timeouts for outbound calls.
- Use cancellation when the result is no longer needed.
- Know whether retrying is safe.

Floating promises are dangerous:

```js
sendEmail(user.email);
```

If the promise rejects, it can become an unhandled rejection. In current Node docs,
an unhandled rejection is emitted when a promise is rejected without a handler within a
turn of the event loop, and if unhandled it can be raised as an uncaught exception depending
on runtime flags and configuration. The operational habit is simple: do not leave important
promises floating.

Explicit fire-and-forget:

```js
void sendEmail(user.email).catch((err) => {
  logger.error({ err, userId: user.id }, "welcome email failed");
});
```

Better for durable side effects:

```js
await emailJobs.enqueue("welcome-email", { userId: user.id });
```

### 2.6 Parallelism and bounded concurrency

This is slow when the calls are independent:

```js
const user = await getUser(id);
const orders = await getOrders(id);
const prefs = await getPrefs(id);
```

This is faster:

```js
const [user, orders, prefs] = await Promise.all([
  getUser(id),
  getOrders(id),
  getPrefs(id),
]);
```

But this is dangerous:

```js
await Promise.all(rows.map(processRow));
```

If `rows` has 50,000 items, you just started 50,000 operations.

Use a limiter:

```js
import pLimit from "p-limit";

const limit = pLimit(10);
await Promise.all(rows.map((row) => limit(() => processRow(row))));
```

Reviewer questions:

- Are these operations independent?
- Is order required?
- Is partial failure acceptable?
- Is the concurrency bounded?
- What happens if one item fails?

### 2.7 Timeouts and cancellation

The default timeout for many operations is "forever." Forever is not a production value.

For fetch:

```js
const response = await fetch(url, {
  signal: AbortSignal.timeout(5000),
});
```

For libraries without built-in timeout support, wrap or configure them explicitly.

Retry only when:

- The operation is idempotent.
- You have backoff and jitter.
- You cap the number of attempts.
- You understand whether the dependency may have completed the operation anyway.

Never blindly retry a payment, charge, email send, or external mutation unless the provider
supports idempotency keys or you have another safe deduplication mechanism.

### 2.8 Error handling

Error handling is not sprinkling `try/catch` everywhere. It is deciding what each layer is
responsible for.

At each layer, do one of three things:

- Handle: recover and continue.
- Translate: add context and rethrow.
- Propagate: let the caller handle it.

Avoid:

```js
try {
  await syncInventory();
} catch (err) {
  console.log(err);
}
```

That swallows the failure.

Prefer:

```js
try {
  await syncInventory();
} catch (err) {
  throw new AppError("INVENTORY_SYNC_FAILED", "inventory sync failed", {
    statusCode: 502,
    cause: err,
  });
}
```

### 2.9 Dates and time

Date bugs are expensive because they often affect money, schedules, renewals, reports, and
legal deadlines.

Rules:

- Store instants in UTC.
- Convert to user time zones at the edge.
- Do not hand-roll date math.
- Distinguish date-only values from timestamp values.
- Test around daylight saving transitions.
- Be explicit about time zones in recurring jobs.

`Temporal` is a better modern API than `Date`, but support is still not universal in all
major environments. Use it where your runtime supports it, or use a maintained library or
polyfill. The important rule is not "always use one named tool"; the rule is "do not invent
calendar math yourself."

### 2.10 Numbers, money, and precision

JavaScript numbers are floating-point. This is not safe for money:

```js
0.1 + 0.2; // 0.30000000000000004
```

Rules:

- Money should be integer minor units: cents, pence, yen, etc.
- Use decimal libraries for domains that require decimal precision beyond minor units.
- Use `BigInt` for integer values beyond `Number.MAX_SAFE_INTEGER`.
- Never parse currency display strings as business data.

### 2.11 Modules and package boundaries

Modern JavaScript uses ESM, but old packages and tooling still create CJS/ESM friction.

Rules:

- Pick ESM or CJS per package and be consistent.
- Avoid mixing import styles randomly.
- Understand package `exports` fields.
- Keep side effects out of module top-level initialization when possible.
- Avoid circular dependencies.

Top-level side effects make tests and AI-assisted refactors harder because importing a file
can connect to databases, read env vars, start timers, or register global listeners.

---

## 3. TypeScript

### 3.1 What TypeScript is for

TypeScript is not there to make JavaScript verbose. It is there to make impossible states,
invalid calls, and forgotten cases visible before runtime.

Good TypeScript:

- Preserves information.
- Narrows unknown data.
- Models domain states.
- Makes invalid states hard or impossible to represent.
- Keeps runtime validation and static types aligned.

Bad TypeScript:

- Adds `any` to silence errors.
- Casts API responses with `as`.
- Duplicates schemas manually.
- Uses types as decorative comments.
- Makes simple code generic for no reason.

### 3.2 Compiler configuration

Recommended baseline:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true
  }
}
```

You may phase these in for legacy code, but new production projects should start strict.

`strict` enables a family of checks. `noUncheckedIndexedAccess` is especially useful because
array and record access can actually return `undefined`. `exactOptionalPropertyTypes`
separates "property absent" from "property present with undefined."

### 3.3 Avoid `any`; use `unknown`

`any` says: "turn off the checker here, and wherever this value flows."

`unknown` says: "we do not know yet; narrow before use."

Use `unknown` for:

- `JSON.parse`.
- HTTP request bodies.
- Queue payloads.
- Webhook payloads.
- LLM output.
- Caught errors.
- Third-party responses before validation.

### 3.4 Runtime boundaries

TypeScript types disappear at runtime. Every boundary must be validated.

Boundary examples:

- HTTP request body.
- HTTP query params.
- Path params.
- Env vars.
- Database rows if not generated/typed.
- File contents.
- Queue messages.
- Webhooks.
- Browser storage.
- LLM tool outputs.

Pattern:

```ts
const CreateInvoice = z.object({
  customerId: z.string().uuid(),
  amountCents: z.number().int().positive().max(10_000_000),
});

type CreateInvoice = z.infer<typeof CreateInvoice>;

const input = CreateInvoice.parse(req.body);
```

The schema validates runtime input and derives the static type.

### 3.5 Discriminated unions

Discriminated unions are one of the highest-leverage TypeScript patterns.

Instead of:

```ts
type FetchState<T> = {
  loading: boolean;
  error?: Error;
  data?: T;
};
```

Use:

```ts
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };
```

Now the compiler knows that `data` only exists in the success state.

Use this for:

- Fetch states.
- Payment states.
- Job states.
- Subscription states.
- Onboarding flows.
- Wizard steps.
- Import pipelines.

### 3.6 Exhaustiveness

When switching on a union, force yourself to handle every case:

```ts
function assertNever(value: never): never {
  throw new Error(`Unhandled case: ${String(value)}`);
}

function label(state: InvoiceState): string {
  switch (state.status) {
    case "draft":
      return "Draft";
    case "sent":
      return "Sent";
    case "paid":
      return "Paid";
    default:
      return assertNever(state);
  }
}
```

If someone adds a new state, the build breaks until every switch is updated.

### 3.7 Branded types

CRUD apps are full of string IDs. Branded types prevent mixing them up.

```ts
type Brand<T, Name extends string> = T & { readonly __brand: Name };

type UserId = Brand<string, "UserId">;
type InvoiceId = Brand<string, "InvoiceId">;

function getInvoice(id: InvoiceId) {}
```

Do not overuse brands everywhere. Use them where argument mixups would be expensive:

- User IDs vs tenant IDs.
- Public IDs vs internal IDs.
- Cents vs dollars.
- Raw strings vs sanitized strings.

### 3.8 Generics

Use generics to preserve relationships between inputs and outputs.

Good:

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```

Questionable:

```ts
function parseThing<T>(value: string): T {
  return JSON.parse(value) as T;
}
```

That generic does not validate anything. It lets the caller lie.

Reviewer check:

- Is the generic type parameter used more than once?
- Does it preserve information or just let callers pick any output type?
- Would a concrete type be clearer?

### 3.9 `satisfies`, `as const`, and precise inference

Use `satisfies` to validate shape without widening useful literals:

```ts
const routes = {
  home: "/",
  invoices: "/invoices",
} satisfies Record<string, `/${string}`>;
```

Use `as const` for readonly literal data:

```ts
const ROLES = ["owner", "admin", "member"] as const;
type Role = (typeof ROLES)[number];
```

### 3.10 Public function types

Public functions should be easy to call correctly and hard to call incorrectly.

Guidelines:

- Type public inputs and outputs explicitly.
- Let local variables infer when obvious.
- Prefer object parameters when a function has several same-type arguments.
- Return domain-specific errors or results when callers need to branch.

Instead of:

```ts
createInvoice(customerId, amount, dueDate, tenantId, userId);
```

Prefer:

```ts
createInvoice({
  tenantId,
  requestedBy: userId,
  customerId,
  amountCents,
  dueDate,
});
```

### 3.11 Type-level complexity

Advanced TypeScript can become its own problem.

Avoid:

- Huge conditional types no one can debug.
- Type puzzles that produce unreadable errors.
- Runtime logic encoded only in types.
- Clever abstractions for one use case.

Prefer:

- Simple discriminated unions.
- Schema-derived types.
- Generated types from DB/API contracts.
- Plain functions with clear inputs and outputs.

---

## 4. React and Frontend Engineering

### 4.1 The React mental model

React rendering should be a pure calculation of UI from props, state, and context.

Rules:

- Do not cause side effects during render.
- Do not mirror values into state if they can be derived.
- Keep state as close as possible to where it is used.
- Use stable keys based on identity, not array index.
- Treat effects as synchronization with external systems.

### 4.2 State categories

Most React bugs come from putting state in the wrong place.

Server state:

- Data from an API.
- Has caching, revalidation, loading, error, and stale states.
- Use TanStack Query, SWR, framework loaders, or server components/actions.

URL state:

- Filters, search, tabs, pagination, selected view.
- Belongs in query params or route params.

Form state:

- Input values before submission.
- Use React Hook Form, framework forms/actions, or controlled state for simple forms.
- Validate with schema shared or aligned with the API.

Local UI state:

- Modal open/closed, selected row, expanded panel.
- Use `useState` or `useReducer`.

Global client state:

- Auth session snapshot, theme, temporary cross-route UI state.
- Use context or a small store. Avoid making server state global client state.

### 4.3 Effects

Use effects for external synchronization:

- Subscriptions.
- Timers.
- DOM APIs.
- Analytics.
- Imperative third-party widgets.
- Browser APIs.

Avoid effects for:

- Deriving values from props/state.
- Handling user events.
- Resetting state that could be controlled by a key or route.
- Fetching when your framework or server-state library provides a better primitive.

React's official docs call effects an escape hatch. If there is no external system, you
probably do not need an effect.

### 4.4 Server state

Do not hand-roll caching unless you are building a cache library.

Server-state libraries solve:

- Request deduplication.
- Refetch on focus.
- Stale data.
- Loading states.
- Error states.
- Cache invalidation.
- Race conditions.
- Optimistic updates.

Reviewer questions:

- Is the query key complete and stable?
- Does the mutation invalidate or update all affected queries?
- Does the UI show pending, error, empty, and success states?
- Are API responses validated at the boundary?
- What happens if the user navigates quickly?

### 4.5 URL state

Good URL state makes the app feel professional:

- Refresh keeps the same view.
- Back/forward buttons behave.
- Links are shareable.
- Browser history makes sense.

Put these in the URL:

- Search query.
- Sort.
- Filters.
- Current page or cursor.
- Selected tab.
- Date range.
- Entity ID for detail panel when useful.

Validate query params. URLs are user input.

### 4.6 Forms

Forms fail in production because of:

- Missing labels.
- Inconsistent client/server validation.
- Double submits.
- Lost dirty state.
- Poor error placement.
- Optimistic UI without rollback.
- Dates and money parsed incorrectly.

Rules:

- Every input has a label.
- Error messages are associated with fields.
- Submit buttons show pending state.
- Disable or guard duplicate submissions.
- Validate on the server even if client validation exists.
- Use integer cents or decimal-safe values for money.
- Include accessible success and error feedback.

### 4.7 Accessibility

Accessibility is part of correctness.

Minimum bar:

- Semantic HTML first.
- Buttons for actions, links for navigation.
- Labels for inputs.
- Keyboard navigation works.
- Focus is managed in modals and after route changes where needed.
- Color is not the only signal.
- Error text is connected to invalid fields.
- Dynamic messages use appropriate live regions when necessary.

Testing Library queries by role and label help because they test what assistive tech sees.

### 4.8 Component design

Healthy component patterns:

- Components own markup.
- Hooks own reusable stateful logic.
- Plain functions own pure transformations.
- Feature folders own domain-specific components.
- Shared components are boring and truly reusable.

Avoid:

- 300-line components with data fetching, transformation, modal state, and markup interleaved.
- Mega-components with 20 boolean props.
- Premature design-system abstraction.
- Components that know too much about API response shape.

### 4.9 Performance

React performance starts with data shape and rendering boundaries.

Measure first:

- React DevTools Profiler.
- Browser performance panel.
- Web vitals.
- Network waterfall.

Common fixes:

- Remove unnecessary effects.
- Avoid derived state rerender loops.
- Split large lists with virtualization.
- Fix unstable keys.
- Fix waterfalls by parallelizing data fetching.
- Code-split heavy routes.
- Memoize only proven hot paths.

Manual memoization is not a hygiene ritual. It is an optimization with costs.

### 4.10 Framework boundaries

Modern React often means a framework: Next.js, Remix, TanStack Start, Astro, or similar.

Know:

- What runs on the server.
- What runs in the browser.
- What data can cross the serialization boundary.
- Where secrets are allowed.
- How redirects and errors work.
- How caching and revalidation work.
- How mutations are performed.

Hydration errors often come from rendering different output on server and client:

- `Date.now()` in render.
- `Math.random()` in render.
- Browser-only APIs during server render.
- Timezone-dependent formatting.
- User-specific data in static output.

---

## 5. Node Services and API Design

### 5.1 Service architecture

Use boring layers:

```text
HTTP route/controller -> service/use case -> repository/data access
```

Rules:

- Routes handle HTTP concerns.
- Services handle business rules.
- Repositories handle database access.
- Routes do not query the database directly.
- Services do not know about `req` and `res`.
- Repositories require tenant/user scope where relevant.

The point is not ceremony. The point is preventing business rules from leaking everywhere.

### 5.2 Feature-based structure

For real apps, organize by feature/domain more than file type.

Example:

```text
src/
  invoices/
    invoice.routes.ts
    invoice.service.ts
    invoice.repo.ts
    invoice.schemas.ts
    invoice.test.ts
  customers/
  auth/
  shared/
```

Feature folders make it easier to understand the vertical slice.

### 5.3 API resource design

REST basics:

- Use nouns for resources: `/invoices`, `/customers`.
- Use HTTP methods for actions: GET, POST, PATCH, DELETE.
- Nest sparingly: `/customers/:id/invoices` is fine; five levels is not.
- Use consistent error envelopes.
- Version intentionally.
- Document with OpenAPI when external or cross-team.

Status codes:

- 200: success with body.
- 201: created.
- 204: success without body.
- 400: malformed request.
- 401: not authenticated.
- 403: authenticated but not allowed.
- 404: not found or intentionally hidden.
- 409: conflict with current state.
- 422: semantically invalid if your API distinguishes it.
- 429: rate limited.
- 500: unexpected server error.

### 5.4 Request pipeline

Every endpoint should have a recognizable pipeline:

```text
parse/validate -> authenticate -> authorize -> execute use case -> shape response
```

Validation:

- Body.
- Query.
- Params.
- Headers when relevant.

Authorization:

- Not just "is logged in."
- Must answer "can this actor do this action to this resource?"

### 5.5 Error handling in APIs

Use one central error handler.

Goals:

- Consistent response shape.
- Rich internal logs.
- Safe external messages.
- Proper status codes.
- No stack traces sent to users.

Example envelope:

```json
{
  "error": {
    "code": "CUSTOMER_NOT_FOUND",
    "message": "customer not found",
    "details": {}
  }
}
```

For public APIs, consider Problem Details style responses.

### 5.6 Idempotency

Idempotency means repeating the same operation has the same effect as doing it once.

Naturally idempotent:

- GET.
- PUT when replacing a resource.
- DELETE when deleting the same resource repeatedly returns a stable result.

Not naturally idempotent:

- POST that creates a charge.
- POST that sends an email.
- POST that creates an order.

Use idempotency keys for money-shaped or user-visible side effects.

### 5.7 Background jobs

Use jobs for:

- Email.
- Webhooks.
- PDF generation.
- Image processing.
- Slow third-party calls.
- Scheduled work.
- Retryable side effects.

Job rules:

- Handlers must be idempotent.
- Retries need backoff.
- Poison jobs need a dead-letter path or alert.
- Payloads should be validated.
- Store enough state to resume safely.
- Do not put secrets in job payloads.
- Include tenant/user/resource IDs for logs.

### 5.8 Webhooks

Webhook handlers need special care:

- Verify signatures using the raw body.
- Reject old timestamps to prevent replay.
- Store event IDs to dedupe.
- Process asynchronously if work is slow.
- Return quickly.
- Treat payload as unknown until validated.
- Be prepared for out-of-order events.

### 5.9 File uploads

File upload risks:

- Huge files.
- Wrong content types.
- Malware.
- Path traversal.
- Public access by mistake.
- Long-running processing.

Rules:

- Set size limits.
- Validate MIME type and extension, but do not trust either blindly.
- Store outside the app filesystem in object storage when possible.
- Generate random object keys.
- Use signed URLs.
- Scan or quarantine when needed.
- Process in background jobs.

### 5.10 Configuration

Config rules:

- Validate env vars at boot.
- Keep one typed config module.
- Do not read `process.env` throughout the codebase.
- Fail fast on missing required config.
- Do not log secrets.
- Keep development defaults safe.

---

## 6. Data, SQL, and Persistence

### 6.1 The database is part of your application

The database is not just storage. It enforces invariants, provides transactions, and is often
the last line of defense against application bugs.

Use:

- NOT NULL constraints.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Indexes matched to query patterns.
- Transactions around multi-write invariants.

### 6.2 Schema design

Good schema design names the domain clearly.

Rules:

- Use stable primary keys.
- Use foreign keys for relationships.
- Avoid ambiguous nullable columns.
- Store timestamps consistently.
- Name money columns with units, e.g. `amount_cents`.
- Name booleans as predicates, e.g. `is_active`.
- Store audit-relevant fields when needed: `created_at`, `updated_at`, `created_by`.

### 6.3 Migrations

Migrations are code and must be reviewed.

Rules:

- Never edit applied migrations.
- Make migrations reversible in principle, even if down migrations are not always run.
- Avoid long locks on large tables.
- Use expand/backfill/contract for risky changes.
- Test migrations on realistic data volume.
- Separate schema changes from code assumptions when needed.

Expand/backfill/contract:

1. Expand: add new nullable column/table/index.
2. Deploy code that writes both old and new shapes.
3. Backfill existing data.
4. Verify.
5. Deploy code that reads new shape.
6. Contract: remove old column/code.

### 6.4 Transactions

Use transactions when multiple writes must succeed or fail together.

Common mistakes:

- Starting a transaction but calling a repository that uses the global DB client.
- Doing slow network calls inside a transaction.
- Forgetting isolation requirements.
- Assuming transactions solve all race conditions.

Rule:

```text
If one write without the other creates invalid business state, use a transaction.
```

### 6.5 Race conditions

Application-level checks can race.

Bad:

```text
Check if invoice number exists -> insert invoice number
```

Two requests can pass the check and insert duplicates.

Better:

- Unique constraint in the database.
- Transaction with appropriate locking.
- Retry on unique violation when safe.

### 6.6 N+1 queries

N+1 means:

- One query gets a list.
- Then one query per item gets related data.

Detection:

- Turn on query logging.
- Count queries per request.
- Watch logs for repeated similar queries.
- Use tracing.

Fixes:

- Join.
- Batch fetch.
- DataLoader pattern.
- Preload/include carefully.

### 6.7 Indexes

Indexes speed reads but cost writes and storage.

Create indexes for:

- Foreign keys used in joins.
- Common filters.
- Common sort patterns.
- Unique business constraints.

Validate with `EXPLAIN ANALYZE`.

Do not index every column. Index the queries you run.

### 6.8 Pagination

Offset pagination is simple but degrades on large data and can shift under concurrent writes.

Use cursor pagination for growing user-facing lists.

Cursor principles:

- Stable sort order.
- Unique tie-breaker, usually ID.
- Opaque cursor for clients.
- Forward and sometimes backward navigation.

### 6.9 Caching

Cache only when you know:

- What is slow.
- How fresh data must be.
- How invalidation works.
- What happens when cache is down.

Common cache patterns:

- Cache-aside.
- Read-through.
- Write-through.
- TTL-based.
- Event-based invalidation.

The hardest part is invalidation. Document it.

---

## 7. Security

### 7.1 Security mindset

Security is not a final checklist. It is part of every boundary and permission check.

Ask:

- Who is the actor?
- What resource are they touching?
- What action are they attempting?
- Does ownership or tenant scope apply?
- Is the input trusted?
- Could the response reveal information?
- Could this be repeated quickly?
- Could the operation be replayed?

### 7.2 Authentication vs authorization

Authentication: who are you?

Authorization: are you allowed to do this?

Authenticated is not authorized.

Every resource action needs authorization:

- Read.
- Create.
- Update.
- Delete.
- Export.
- Invite.
- Change role.
- Trigger side effect.

### 7.3 IDOR and tenant isolation

IDOR means insecure direct object reference. A user changes an ID and accesses another user's
resource.

Dangerous:

```sql
SELECT * FROM invoices WHERE id = $1;
```

Safer:

```sql
SELECT * FROM invoices WHERE id = $1 AND tenant_id = $2;
```

Structural prevention:

- Repository functions require `tenantId`.
- Tests assert cross-tenant isolation.
- Database row-level security where appropriate.
- Review checklist includes tenant scoping.

### 7.4 Input validation

Validate all external input:

- Body.
- Query.
- Params.
- Headers.
- Files.
- Webhooks.
- Job payloads.
- LLM outputs.

Validation should include:

- Type.
- Format.
- Min/max bounds.
- Array length bounds.
- Allowed values.
- Unknown key behavior.

Bounds are security. An unbounded array can become a denial-of-service vector.

### 7.5 SQL injection

Use parameterized queries or ORM query builders correctly.

Never:

```js
db.query(`SELECT * FROM users WHERE email = '${email}'`);
```

Prefer:

```js
db.query("SELECT * FROM users WHERE email = $1", [email]);
```

Beware dynamic order-by or column names. Parameters protect values, not identifiers. Use
allowlists for identifiers.

### 7.6 XSS

React escapes text by default, but XSS still happens through:

- `dangerouslySetInnerHTML`.
- Markdown rendering.
- HTML from CMS.
- URLs in links.
- Third-party widgets.
- DOM APIs.

Rules:

- Sanitize HTML with a maintained sanitizer.
- Validate URLs.
- Do not allow `javascript:` URLs.
- Use a Content Security Policy where possible.

### 7.7 CSRF, CORS, and cookies

If using cookies for auth:

- Understand CSRF.
- Use SameSite appropriately.
- Use CSRF tokens when needed.
- Use HttpOnly and Secure cookies.

CORS is not auth. CORS controls browser access from origins; it does not protect your API
from non-browser clients.

### 7.8 Secrets

Rules:

- Never commit secrets.
- Never log secrets.
- Rotate leaked secrets.
- Use a secret manager in production.
- Keep `.env.example` without real values.
- Scan git history if a secret was committed.

### 7.9 Rate limiting and abuse

Rate limit:

- Login.
- Password reset.
- Invite sending.
- File upload.
- Search.
- Expensive exports.
- AI calls.
- Webhook endpoints if appropriate.

Rate limits should be keyed carefully:

- IP.
- User ID.
- Tenant ID.
- API key.
- Combination depending on endpoint.

### 7.10 Dependency risk

Rules:

- Keep dependencies updated.
- Remove unused packages.
- Audit in CI.
- Pin or lock versions.
- Be careful with install scripts.
- Prefer maintained, popular packages for security-sensitive work.

---

## 8. Testing Strategy

### 8.1 Testing pyramid, trophy, and reality

Useful test levels:

- Unit tests for pure logic.
- Integration tests for API/database behavior.
- Component tests for UI behavior.
- End-to-end smoke tests for critical flows.
- Contract tests for service boundaries.

For CRUD apps, integration tests against a real database often catch the most meaningful
bugs.

### 8.2 What to test

Test:

- Happy path.
- Validation errors.
- Permission failures.
- Cross-tenant isolation.
- Empty states.
- Not found.
- Conflicts.
- Transaction rollback.
- Idempotent retry.
- Race condition prevention.
- Serialization and date/money handling.

### 8.3 What not to over-test

Avoid tests that only repeat implementation:

- Mocking the function under test.
- Asserting private state.
- Snapshotting huge markup.
- Testing library internals.
- Testing every getter/setter.

The test should fail when behavior breaks, not when implementation is refactored safely.

### 8.4 Real database tests

Use a real Postgres instance when testing SQL behavior:

- Testcontainers.
- Docker Compose in CI.
- Disposable schema per test file.

Mocking the database cannot catch:

- Bad SQL.
- Missing migrations.
- Constraint violations.
- Transaction mistakes.
- Serialization issues.
- Middleware ordering.

### 8.5 Frontend tests

Use Testing Library principles:

- Query by role, label, text.
- Interact like a user.
- Avoid implementation details.
- Mock network at the boundary with MSW.

Test:

- Loading, error, empty, success.
- Form validation.
- Disabled pending submits.
- Accessible labels.
- Keyboard paths for important interactions.

### 8.6 End-to-end tests

E2E tests are expensive but valuable for critical flows:

- Signup/login.
- Create core resource.
- Payment or checkout.
- Invite user.
- Permissions.
- Export/report generation.

Keep them few and reliable.

### 8.7 Test data

Good test data is intentional:

- Builders/factories for domain objects.
- Seed helpers for tenants/users.
- Clear names.
- Avoid huge shared fixtures.
- Each test owns the data it needs.

### 8.8 CI

CI should run:

- Format check.
- Lint.
- Typecheck.
- Unit/integration tests.
- Build.
- Security/dependency checks where appropriate.

For PRs, optimize for signal and speed. For main branch/nightly, run broader suites.

---

## 9. Operations and Reliability

### 9.1 Observability

If you cannot see it, you cannot operate it.

Need:

- Structured logs.
- Request IDs.
- Error tracking.
- Metrics.
- Traces for important flows.
- Health checks.
- Dashboards.
- Alerts tied to user impact.

### 9.2 Logging

Use structured JSON logs in production.

Include:

- Request ID.
- User ID when safe.
- Tenant ID when safe.
- Resource ID.
- Operation name.
- Duration.
- Error object.

Do not log:

- Passwords.
- Tokens.
- Secret keys.
- Full payment details.
- Sensitive PII unless explicitly allowed and protected.

### 9.3 Metrics

Basic service metrics:

- Request count.
- Error rate.
- Latency percentiles.
- Queue depth.
- Job failure rate.
- DB connection pool usage.
- Cache hit rate.

Latency percentiles matter more than averages. Users live in the tail.

### 9.4 Health checks

Separate:

- Liveness: is the process alive?
- Readiness: can it serve traffic?

Readiness may check:

- Database connection.
- Required migrations.
- Queue connectivity.
- Critical dependencies.

Do not make health checks so expensive that they become the outage.

### 9.5 Graceful shutdown

On shutdown:

- Stop accepting new requests.
- Let in-flight requests drain.
- Stop taking new jobs.
- Close queues.
- Close database pools.
- Exit before orchestrator hard-kills you.

### 9.6 Retries

Retries need:

- A reason.
- A max attempt count.
- Exponential backoff.
- Jitter.
- Idempotency.
- Logging after final failure.

Retries without idempotency duplicate side effects.

### 9.7 Feature flags

Use feature flags for:

- Risky rollout.
- Gradual tenant/user exposure.
- Kill switches.
- Experiments.

Rules:

- Remove stale flags.
- Test both paths while flag exists.
- Document owner and removal date.
- Do not let flags create permanent unreadable branching.

### 9.8 Incident practice

After an incident:

- Write a timeline.
- Identify detection, impact, root cause, resolution, and prevention.
- Avoid blame.
- Add tests/alerts/runbooks where useful.
- Track action items.

---

## 10. Codebase Architecture

### 10.1 Boring architecture wins

Most business apps do not need exotic architecture. They need:

- Consistent boundaries.
- Clear dependency direction.
- Testable services.
- Explicit data access.
- Centralized validation and error handling.
- Few magical global behaviors.

### 10.2 Dependency direction

High-level business logic should not depend on framework details.

Good:

```text
route -> service -> repo -> database
```

Bad:

```text
service imports Express request
repo calls service
route builds SQL
shared utility imports app config and starts timers
```

### 10.3 Shared code

Shared folders become junk drawers unless governed.

Before putting something in `shared`:

- Is it used by multiple features now?
- Does it have a stable abstraction?
- Is the name domain-neutral?
- Would duplication be cheaper?

### 10.4 Refactoring

Safe refactoring requires:

- Characterization tests for legacy behavior.
- Small steps.
- No unrelated formatting churn.
- Clear before/after architecture.
- Same public behavior unless intentionally changed.

Do not mix large refactors with feature changes unless the refactor is necessary for the
feature and reviewed as part of the plan.

### 10.5 Documentation

Useful docs:

- README: how to run the project.
- ARCHITECTURE: system shape and boundaries.
- CODEBASE_TOUR: one request lifecycle.
- DECISIONS: important tradeoffs and why.
- RUNBOOK: common operational tasks.
- CONTRIBUTING: local workflow, tests, PR expectations.

Docs rot. Keep docs tied to code review.

---

## 11. Performance

### 11.1 Measure first

Performance work without measurement is guessing.

Measure:

- Network waterfall.
- Server latency.
- DB query time.
- Number of queries.
- CPU profiles.
- Memory growth.
- Bundle size.
- Render time.

### 11.2 Backend performance

Common backend bottlenecks:

- N+1 queries.
- Missing indexes.
- Slow external dependencies.
- CPU-heavy work on request path.
- Unbounded concurrency.
- Large JSON payloads.
- Synchronous file or crypto operations in hot paths.

Fixes:

- Query optimization.
- Caching with invalidation.
- Background jobs.
- Pagination.
- Streaming.
- Connection pool tuning.
- Rate limits.

### 11.3 Frontend performance

Common frontend bottlenecks:

- Large JS bundles.
- Waterfall data fetching.
- Rendering huge lists.
- Unoptimized images.
- Too much client-side state.
- Expensive derived calculations every render.

Fixes:

- Code splitting.
- Server rendering for data-heavy pages.
- Image optimization.
- Virtualization.
- Query prefetching.
- Avoid unnecessary client components.

### 11.4 Performance budgets

Create budgets for:

- Bundle size.
- Page load.
- API latency.
- Query count.
- Job duration.

Budgets make performance visible in review.

---

## 12. AI-Assisted Engineering

### 12.1 The accountable engineer model

AI can draft code. You own the merge.

Your job:

- Scope the task.
- Provide context.
- Review the plan.
- Constrain the implementation.
- Demand tests.
- Inspect the diff.
- Verify behavior.
- Decide what ships.

### 12.2 Good prompts

Good prompts include:

- Goal.
- Files or areas to inspect.
- Constraints.
- Existing patterns to follow.
- Definition of done.
- Tests to run.
- What not to touch.
- Expected output.

Example:

```text
Implement the invoice cancel endpoint following the existing invoice routes.
Read src/invoices first. Do not change billing provider code. Validate params
with the existing Zod middleware. Authorization must require tenant scope and
admin or owner role. Add integration tests for success, not found, wrong tenant,
and insufficient role. Run npm test -- invoices and report the result.
```

### 12.3 Bad prompts

Weak prompts:

- "Fix auth."
- "Make this better."
- "Add tests."
- "Refactor this file."
- "Find bugs."

They create broad context, vague success criteria, and plausible but mis-scoped changes.

### 12.4 AI review checklist

When reviewing AI code, check:

- Did it implement the actual acceptance criteria?
- Did it modify unrelated files?
- Did it invent patterns instead of following local ones?
- Did it skip validation?
- Did it skip authorization?
- Did it use `any` or unsafe casts?
- Did it add dependencies unnecessarily?
- Did it weaken tests?
- Did it update docs/config/migrations where needed?
- Did it pass real verification?

### 12.5 Fresh-context review

For meaningful changes, use a fresh review pass:

```text
Review this diff against TICKET.md. Ignore style unless it affects correctness.
Check authorization, validation, transaction safety, tests, and scope creep.
Report concrete gaps with file/line references.
```

Fresh context helps because the reviewer did not participate in the implementation and is
less biased toward it.

### 12.6 Context management

AI performance depends heavily on context quality.

Rules:

- Start fresh between unrelated tasks.
- Keep repo instructions short.
- Point to relevant files.
- Avoid dumping giant logs.
- Ask for summaries from exploration before implementation.
- Interrupt early when the path is wrong.

### 12.7 Verification

Do not accept "looks good." Ask for evidence:

- Command run.
- Exit code.
- Test output summary.
- Screenshot if UI.
- Migration result.
- Manual reproduction steps.

Machine checks beat confidence.

### 12.8 AI failure patterns

Common AI mistakes:

- Plausible APIs that do not exist.
- Missing edge cases.
- Skipped authorization.
- Overbroad refactors.
- Tests that assert mocks instead of behavior.
- Silent type casts.
- Inconsistent local style.
- Fixing symptoms instead of root cause.
- Not updating related docs or generated files.
- Stopping after implementation without verification.

---

## 13. Pull Request Rubric

Use this before requesting review.

### 13.1 Scope

- The PR maps to one ticket or one coherent change.
- Unrelated formatting/refactors are excluded.
- Public behavior changes are documented.
- Risky changes are split where possible.

### 13.2 Correctness

- Edge cases are handled.
- Empty states exist.
- Errors are translated consistently.
- Concurrency/race behavior is considered.
- Date/time/money handling is explicit.

### 13.3 Types and validation

- No new `any` without justification.
- No unsafe `as` at boundaries.
- Runtime input is validated.
- Env/config changes are typed and documented.
- Types model domain state accurately.

### 13.4 Security

- Auth and authorization are present.
- Tenant/resource scoping is enforced.
- Inputs have bounds.
- Secrets are not logged or committed.
- Error messages do not leak internals.

### 13.5 Data

- Migrations are safe.
- Constraints support invariants.
- Transactions wrap multi-write changes.
- Indexes support new query patterns.
- Backfills are planned for existing data.

### 13.6 Tests

- Happy path is covered.
- Important failure paths are covered.
- Security invariant is covered.
- Tests run against realistic dependencies where needed.
- Tests fail before the fix when practical.

### 13.7 Operations

- Logs are useful.
- Metrics/alerts are updated if needed.
- Feature flags are used for risky rollouts.
- Runbooks/docs are updated.
- Failure modes are recoverable.

### 13.8 AI-specific

- AI-generated code was read line by line.
- The diff was reviewed against local architecture.
- Verification output exists.
- No invented dependency or pattern slipped in.

---

## 14. Study Roadmap

### Stage 1: Foundation

Practice:

- Async/await.
- Promises and errors.
- HTTP basics.
- SQL CRUD and joins.
- TypeScript strict mode.
- React state basics.
- Git branching.

Deliverable:

- Small CRUD app with auth, validation, tests, and deployment.

### Stage 2: Production habits

Practice:

- Runtime validation.
- Central error handling.
- Integration tests.
- Authorization checks.
- Transactions.
- Logging.
- CI.

Deliverable:

- Multi-tenant app feature shipped through PR with tests.

### Stage 3: Codebase reading

Practice:

- Trace request lifecycle.
- Draw architecture.
- Fix bugs in unfamiliar code.
- Write onboarding docs.
- Add characterization tests.

Deliverable:

- Onboarding guide and safe bugfix PR for a legacy repo.

### Stage 4: Judgment

Practice:

- Design alternatives.
- Tradeoff writing.
- Security review.
- Performance investigation.
- AI diff review.

Deliverable:

- Decision record, red-team review, and polished portfolio repo.

---

## 15. Further Reading

Prefer official docs for precise behavior:

- MDN JavaScript reference, including Temporal support notes.
- TypeScript TSConfig reference.
- React docs, especially "You Might Not Need an Effect."
- Node.js process and error handling docs.
- OWASP Top 10 and API Security Top 10.
- PostgreSQL documentation for indexes, transactions, and constraints.
- OpenAPI specification.
- Testing Library guiding principles.
- Playwright documentation.

For deeper practice:

- Build a CRUD app with multi-tenancy and background jobs.
- Seed it with intentional bugs.
- Review AI-written diffs against this guide.
- Keep a personal "bugs I missed" notebook and turn each miss into a checklist item.

