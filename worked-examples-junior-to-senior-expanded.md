# Worked Examples - Junior to Mid/Senior Expanded Workbook

This workbook turns production engineering principles into concrete code examples. Each
section shows a common junior pattern, a production-oriented version, why the difference
matters, reviewer questions, and practice tasks.

Do not only read this document. Work it:

1. Cover the production version.
2. Read the flawed version.
3. Write your own fix.
4. Compare with the production version.
5. Write a test that catches the flawed behavior.
6. Ask an AI agent to review your fix, then review the AI's review.

The goal is not memorizing snippets. The goal is building the review reflex that spots
missing validation, missing authorization, hidden race conditions, unsafe async code,
bad state modeling, and weak tests.

## Table of Contents

1. JavaScript Examples
2. TypeScript Examples
3. React Examples
4. Node and API Examples
5. Data and SQL Examples
6. Security Examples
7. Testing Examples
8. Operations Examples
9. AI-Assisted Engineering Examples
10. Capstone Drills

---

## 1. JavaScript Examples

### 1.1 Floating promise in a request handler

Flawed:

```js
app.post("/signup", async (req, res) => {
  const user = await createUser(req.body);
  sendWelcomeEmail(user.email);
  res.status(201).json(user);
});
```

What is wrong:

- `sendWelcomeEmail` returns a promise that is not awaited or handled.
- If it rejects, the failure is disconnected from the request.
- The reviewer cannot tell whether the missing `await` is intentional.
- Email delivery is now part of request timing by accident or a hidden failure by accident.

Production version:

```js
app.post("/signup", async (req, res) => {
  const user = await createUser(req.body);

  void sendWelcomeEmail(user.email).catch((err) => {
    logger.error({ err, userId: user.id }, "welcome email failed");
  });

  res.status(201).json(user);
});
```

Better production version:

```js
app.post("/signup", async (req, res) => {
  const user = await createUser(req.body);
  await jobs.enqueue("welcome-email", { userId: user.id });
  res.status(201).json(user);
});
```

Why this matters:

Request handlers should not hide failures. If the side effect matters, enqueue it durably.
If the side effect is intentionally non-blocking, make that intent visible and handle errors.

Reviewer questions:

- Is this side effect required before the response?
- What happens if the email provider is down?
- Is this safe to retry?
- Should this be a job instead?

Practice:

- Write a test where `sendWelcomeEmail` rejects.
- Verify that signup still returns 201 but logs the failure.
- Then redesign it with a job queue and test that the job is enqueued.

---

### 1.2 Sequential awaits that should be parallel

Flawed:

```js
async function getDashboard(userId) {
  const user = await getUser(userId);
  const invoices = await getInvoices(userId);
  const notifications = await getNotifications(userId);

  return { user, invoices, notifications };
}
```

What is wrong:

- The three calls appear independent.
- Total latency becomes the sum of all calls.
- A 100ms + 120ms + 80ms set of calls becomes about 300ms instead of about 120ms.

Production version:

```js
async function getDashboard(userId) {
  const [user, invoices, notifications] = await Promise.all([
    getUser(userId),
    getInvoices(userId),
    getNotifications(userId),
  ]);

  return { user, invoices, notifications };
}
```

But not always:

```js
async function getDashboard(userId) {
  const user = await getUser(userId);

  if (!user.canViewBilling) {
    return { user, invoices: [], notifications: await getNotifications(userId) };
  }

  const [invoices, notifications] = await Promise.all([
    getInvoices(user.id),
    getNotifications(user.id),
  ]);

  return { user, invoices, notifications };
}
```

Why this matters:

Performance work often starts by removing accidental waterfalls. But parallelism is only
correct when calls are truly independent and safe to run together.

Reviewer questions:

- Does call B need the result of call A?
- Can these overload a dependency if run together?
- What should happen if one call fails?
- Is partial data acceptable?

Practice:

- Add timers and compare sequential vs parallel behavior.
- Change one call so it depends on `user.role`, then decide what stays parallel.

---

### 1.3 Unbounded parallelism

Flawed:

```js
async function importRows(rows) {
  await Promise.all(rows.map((row) => processRow(row)));
}
```

What is wrong:

- For 10 rows, fine.
- For 100,000 rows, it can exhaust memory, DB connections, API quotas, or file handles.
- One failure rejects the whole promise while other operations continue running.

Production version:

```js
import pLimit from "p-limit";

async function importRows(rows) {
  const limit = pLimit(20);

  const results = await Promise.allSettled(
    rows.map((row) => limit(() => processRow(row))),
  );

  const failed = results.filter((result) => result.status === "rejected");

  if (failed.length > 0) {
    logger.warn({ failed: failed.length, total: rows.length }, "some rows failed");
  }

  return {
    imported: rows.length - failed.length,
    failed: failed.length,
  };
}
```

Why this matters:

Production systems are bounded. If your code scales concurrency with input size, a large
input becomes a denial-of-service event.

Reviewer questions:

- What is the maximum number of concurrent operations?
- What is the dependency limit?
- Does partial failure abort the import or produce a report?
- Are failures visible?

Practice:

- Simulate 10,000 rows with a fake `processRow`.
- Track max concurrency.
- Add retry only for retryable errors.

---

### 1.4 Timeout on outbound fetch

Flawed:

```js
async function chargeCustomer(payload) {
  const response = await fetch("https://payments.example/charges", {
    method: "POST",
    body: JSON.stringify(payload),
  });

  return response.json();
}
```

What is wrong:

- The call can hang until infrastructure gives up.
- No idempotency key is included.
- The response status is not checked.
- Retrying this manually could double-charge.

Production version:

```js
async function chargeCustomer(payload, idempotencyKey) {
  const response = await fetch("https://payments.example/charges", {
    method: "POST",
    headers: {
      "content-type": "application/json",
      "idempotency-key": idempotencyKey,
    },
    body: JSON.stringify(payload),
    signal: AbortSignal.timeout(5000),
  });

  if (!response.ok) {
    const body = await response.text().catch(() => "");
    throw new AppError("PAYMENT_PROVIDER_FAILED", "payment provider failed", {
      statusCode: 502,
      details: { status: response.status, body: body.slice(0, 500) },
    });
  }

  return response.json();
}
```

Why this matters:

Every outbound call needs a deadline. Every money-shaped mutation needs idempotency. Without
both, dependency slowness becomes your outage and retries become dangerous.

Reviewer questions:

- Is there a timeout?
- Is the operation safe to retry?
- What status codes does the provider return?
- Are provider errors logged internally but hidden from users?

Practice:

- Fake a hanging provider.
- Verify timeout behavior.
- Fake a 500 provider response.
- Verify that your API returns a safe 502-style error.

---

### 1.5 `||` default corrupting valid values

Flawed:

```js
function normalizeDiscount(input) {
  return {
    percent: input.percent || 10,
  };
}
```

Bug:

```js
normalizeDiscount({ percent: 0 }); // { percent: 10 }
```

Production version:

```js
function normalizeDiscount(input) {
  return {
    percent: input.percent ?? 10,
  };
}
```

Even better: validate range explicitly.

```js
function normalizeDiscount(input) {
  const percent = input.percent ?? 10;

  if (!Number.isInteger(percent) || percent < 0 || percent > 100) {
    throw new Error("discount percent must be an integer from 0 to 100");
  }

  return { percent };
}
```

Why this matters:

Truthiness bugs silently change data. They are especially common with quantity, page size,
discount, retry count, and feature flags.

Reviewer questions:

- Are `0`, `false`, and `""` valid?
- Is this defaulting or validating?
- Should invalid values be rejected instead of replaced?

Practice:

- Write table tests for `undefined`, `null`, `0`, `5`, `100`, `101`, and `"10"`.

---

### 1.6 Money with floating point

Flawed:

```js
function total(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

total([{ price: 0.1, quantity: 3 }]); // 0.30000000000000004
```

Production version:

```js
function totalCents(items) {
  return items.reduce(
    (sum, item) => sum + item.priceCents * item.quantity,
    0,
  );
}

const total = totalCents([{ priceCents: 10, quantity: 3 }]); // 30
```

Display only at the edge:

```js
function formatUsd(cents) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(cents / 100);
}
```

Why this matters:

Money is domain data, not display data. Store exact units. Format for humans last.

Reviewer questions:

- Does the column name include units?
- Does the API field name include units?
- Are calculations exact?
- Where does formatting happen?

Practice:

- Refactor an `amount` field into `amountCents`.
- Add tests for quantity 0, discounts, and rounding behavior.

---

### 1.7 Mutating shared state

Flawed:

```js
const defaultOptions = {
  retries: 3,
  headers: {},
};

function buildOptions(options = {}) {
  const merged = defaultOptions;
  Object.assign(merged, options);
  merged.headers["x-request-id"] = crypto.randomUUID();
  return merged;
}
```

What is wrong:

- `merged` points to `defaultOptions`.
- Each call mutates global shared defaults.
- Headers from one request can leak into another.

Production version:

```js
const defaultOptions = {
  retries: 3,
  headers: {},
};

function buildOptions(options = {}) {
  return {
    ...defaultOptions,
    ...options,
    headers: {
      ...defaultOptions.headers,
      ...options.headers,
      "x-request-id": crypto.randomUUID(),
    },
  };
}
```

Why this matters:

Shared mutable objects create spooky production bugs. A helper called by many places should
not silently change global state.

Reviewer questions:

- Is this function pure?
- Does it mutate arguments?
- Are nested objects copied too?
- Could request-specific data leak between calls?

Practice:

- Write a test that calls `buildOptions` twice with different headers.
- Verify the first result does not change after the second call.

---

## 2. TypeScript Examples

### 2.1 `as User` on an API response

Flawed:

```ts
type User = {
  id: string;
  email: string;
  role: "owner" | "admin" | "member";
};

async function getUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  return (await response.json()) as User;
}
```

What is wrong:

- The cast does not validate anything.
- If the API changes, the compiler cannot help.
- Runtime data is treated as trusted.

Production version:

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["owner", "admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

async function getUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new AppError("USER_FETCH_FAILED", "failed to fetch user", {
      statusCode: response.status,
    });
  }

  return UserSchema.parse(await response.json());
}
```

Why this matters:

TypeScript protects code you wrote. Runtime validation protects data you received.

Reviewer questions:

- Where does unknown data become typed?
- Does this parse or assert?
- What happens when validation fails?
- Is the schema shared with the server or generated from a contract?

Practice:

- Mock an API response missing `role`.
- Verify that the function throws a validation error.

---

### 2.2 Boolean soup state

Flawed:

```ts
type InvoiceLoadState = {
  loading: boolean;
  error: string | null;
  invoices: Invoice[] | null;
};
```

Invalid but allowed:

```ts
const state: InvoiceLoadState = {
  loading: true,
  error: "failed",
  invoices: [{ id: "inv_1" }],
};
```

Production version:

```ts
type InvoiceLoadState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; invoices: Invoice[] }
  | { status: "error"; error: string };

function renderInvoices(state: InvoiceLoadState) {
  switch (state.status) {
    case "idle":
      return null;
    case "loading":
      return <Spinner />;
    case "success":
      return <InvoiceTable invoices={state.invoices} />;
    case "error":
      return <ErrorBox message={state.error} />;
    default: {
      const exhaustive: never = state;
      return exhaustive;
    }
  }
}
```

Why this matters:

The type system should encode the domain. If a state should never exist, make it impossible
to represent.

Reviewer questions:

- Can this type represent impossible states?
- Does the switch handle every case?
- What happens when a new state is added?

Practice:

- Add a `refreshing` state that keeps old invoices.
- Update the renderer and observe the compiler errors.

---

### 2.3 Caught error typed as `any`

Flawed:

```ts
try {
  await createInvoice(input);
} catch (err: any) {
  logger.error(err.message);
  throw err;
}
```

What is wrong:

- `err` can be anything, not necessarily an Error.
- `any` disables safety exactly where the code is already failing.
- Logging only the message may lose stack/context.

Production version:

```ts
try {
  await createInvoice(input);
} catch (err: unknown) {
  if (err instanceof AppError) {
    logger.warn({ code: err.code, err }, err.message);
    throw err;
  }

  const message = err instanceof Error ? err.message : String(err);
  logger.error({ err }, `unexpected invoice failure: ${message}`);

  throw new AppError("INVOICE_CREATE_FAILED", "failed to create invoice", {
    statusCode: 500,
    cause: err,
  });
}
```

Why this matters:

Error paths are production paths. Treat them with more discipline, not less.

Reviewer questions:

- Is the error narrowed before use?
- Are operational and programmer errors distinguished?
- Is the original error preserved as `cause`?

Practice:

- Throw a string from a fake dependency.
- Verify the handler does not crash while reading `err.message`.

---

### 2.4 Branded IDs

Flawed:

```ts
function refundOrder(userId: string, orderId: string) {
  // ...
}

refundOrder(orderId, userId);
```

The compiler allows it because both are strings.

Production version:

```ts
type Brand<T, Name extends string> = T & { readonly __brand: Name };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

function refundOrder(userId: UserId, orderId: OrderId) {
  // ...
}

refundOrder(orderId, userId); // compile error
```

Safe construction at the boundary:

```ts
const UserIdSchema = z.string().uuid().transform((value) => value as UserId);
const OrderIdSchema = z.string().uuid().transform((value) => value as OrderId);
```

Why this matters:

Branded types are cheap protection in ID-heavy code.

Reviewer questions:

- Are same-shaped values easy to swap?
- Is branding applied after validation?
- Is this worth the complexity for this domain?

Practice:

- Brand `TenantId`, `UserId`, and `InvoiceId`.
- Refactor repo functions to require `TenantId` first.

---

### 2.5 Generic that lies

Flawed:

```ts
function parseJson<T>(value: string): T {
  return JSON.parse(value) as T;
}

const user = parseJson<User>(body);
```

What is wrong:

- Caller can request any type.
- No validation occurs.
- The generic creates false confidence.

Production version:

```ts
function parseJson(value: string): unknown {
  return JSON.parse(value);
}

function parseWithSchema<T>(value: string, schema: z.ZodSchema<T>): T {
  return schema.parse(JSON.parse(value));
}

const user = parseWithSchema(body, UserSchema);
```

Why this matters:

Generics should preserve type information, not manufacture it.

Reviewer questions:

- Does the generic appear in both input and output?
- Does the function validate or just cast?
- Could the caller lie?

Practice:

- Replace a generic parse helper with schema-based parsing.
- Add tests for invalid JSON and invalid shape.

---

### 2.6 Unsafe indexed access

Flawed:

```ts
function firstInvoiceTotal(invoices: Invoice[]) {
  return invoices[0].amountCents;
}
```

Bug:

- `invoices[0]` can be undefined.

Production version:

```ts
function firstInvoiceTotal(invoices: Invoice[]) {
  const first = invoices[0];

  if (!first) {
    return 0;
  }

  return first.amountCents;
}
```

With `noUncheckedIndexedAccess`, TypeScript forces this check.

Why this matters:

Empty lists happen constantly: new users, filtered searches, deleted data, permissions.

Reviewer questions:

- Can this array be empty?
- Is the empty case designed?
- Does the type checker enforce the check?

Practice:

- Enable `noUncheckedIndexedAccess`.
- Fix every new compile error without using `!`.

---

## 3. React Examples

### 3.1 Fetching in `useEffect`

Flawed:

```tsx
function Invoices({ customerId }: { customerId: string }) {
  const [invoices, setInvoices] = useState<Invoice[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);

    fetch(`/api/customers/${customerId}/invoices`)
      .then((res) => res.json())
      .then(setInvoices)
      .finally(() => setLoading(false));
  }, [customerId]);

  if (loading) return <Spinner />;
  return <InvoiceTable invoices={invoices} />;
}
```

What is wrong:

- No error state.
- No empty state.
- No response validation.
- Race condition if `customerId` changes quickly.
- State update after unmount risk in older patterns.
- No cache, dedupe, or refetch behavior.

Production version:

```tsx
function Invoices({ customerId }: { customerId: string }) {
  const query = useQuery({
    queryKey: ["invoices", customerId],
    queryFn: () => fetchInvoices(customerId),
  });

  if (query.isPending) return <InvoiceTableSkeleton />;
  if (query.isError) return <ErrorBox error={query.error} retry={query.refetch} />;
  if (query.data.length === 0) return <EmptyState title="No invoices yet" />;

  return <InvoiceTable invoices={query.data} />;
}
```

Why this matters:

Server state has more states than "loading or data." A library or framework primitive handles
the repeated hard parts.

Reviewer questions:

- Are all four states rendered: pending, error, empty, success?
- Is the query key complete?
- Is the response parsed/validated?
- Does navigation create stale UI?

Practice:

- Add MSW handlers for success, error, and empty response.
- Test all four rendered states.

---

### 3.2 Derived state stored separately

Flawed:

```tsx
const [items, setItems] = useState<Item[]>([]);
const [selectedCount, setSelectedCount] = useState(0);

useEffect(() => {
  setSelectedCount(items.filter((item) => item.selected).length);
}, [items]);
```

Production version:

```tsx
const [items, setItems] = useState<Item[]>([]);
const selectedCount = items.filter((item) => item.selected).length;
```

If expensive:

```tsx
const selectedCount = useMemo(
  () => items.filter((item) => item.selected).length,
  [items],
);
```

Why this matters:

Duplicated state becomes inconsistent state. Most "sync this state with that state" effects
are bugs waiting to happen.

Reviewer questions:

- Can this value be computed during render?
- Is there more than one source of truth?
- Is `useMemo` proven necessary?

Practice:

- Find a component with derived state.
- Remove the extra state and its effect.
- Confirm behavior with a test.

---

### 3.3 Index as key

Flawed:

```tsx
{rows.map((row, index) => (
  <EditableRow key={index} row={row} />
))}
```

Bug:

- Delete or reorder rows and local input state sticks to positions instead of records.

Production version:

```tsx
{rows.map((row) => (
  <EditableRow key={row.id} row={row} />
))}
```

Why this matters:

Keys are identity. Index is position. Dynamic lists need identity.

Reviewer questions:

- Can items be inserted, deleted, sorted, filtered, or reordered?
- Does each item have a stable ID?
- Could local state bleed between rows?

Practice:

- Build a list of editable inputs.
- Type into the second row.
- Delete the first row.
- Observe the bug with index keys and fix it with stable keys.

---

### 3.4 URL state for filters

Flawed:

```tsx
const [status, setStatus] = useState("all");
const [page, setPage] = useState(1);
```

Problems:

- Refresh loses the filter.
- Back button does not work as expected.
- Links cannot be shared.
- Query cache keys may not match the URL.

Production version:

```tsx
function useInvoiceFilters() {
  const searchParams = useSearchParams();
  const router = useRouter();

  const status = searchParams.get("status") ?? "all";
  const page = Number(searchParams.get("page") ?? "1");

  function setStatus(nextStatus: string) {
    const next = new URLSearchParams(searchParams);
    next.set("status", nextStatus);
    next.delete("page");
    router.push(`?${next.toString()}`);
  }

  return { status, page, setStatus };
}
```

Add validation:

```ts
const InvoiceStatus = z.enum(["all", "draft", "sent", "paid", "overdue"]);
const status = InvoiceStatus.catch("all").parse(searchParams.get("status"));
```

Why this matters:

The URL is part of the product. Treat it as user-visible state and user-provided input.

Reviewer questions:

- Should this state survive refresh?
- Should users be able to share this view?
- Are query params validated?
- Does changing filters reset pagination?

Practice:

- Move search, status, and page into URL state.
- Add tests for invalid query params.

---

### 3.5 Form with one `useState` per field

Flawed:

```tsx
function InvoiceForm() {
  const [amount, setAmount] = useState("");
  const [dueDate, setDueDate] = useState("");
  const [customerId, setCustomerId] = useState("");

  async function submit() {
    await fetch("/api/invoices", {
      method: "POST",
      body: JSON.stringify({ amount, dueDate, customerId }),
    });
  }

  return (
    <form onSubmit={submit}>
      <input value={amount} onChange={(e) => setAmount(e.target.value)} />
      <input value={dueDate} onChange={(e) => setDueDate(e.target.value)} />
      <input value={customerId} onChange={(e) => setCustomerId(e.target.value)} />
      <button>Create</button>
    </form>
  );
}
```

What is wrong:

- No labels.
- No validation.
- Wrong event handling; form submit refresh risk.
- Money is a string with unclear units.
- Double-submit possible.
- Errors are not displayed.

Production version:

```tsx
const InvoiceFormSchema = z.object({
  customerId: z.string().uuid("Choose a customer"),
  amountCents: z.number().int().positive("Amount must be positive"),
  dueDate: z.coerce.date(),
});

type InvoiceFormInput = z.infer<typeof InvoiceFormSchema>;

function InvoiceForm() {
  const form = useForm<InvoiceFormInput>({
    resolver: zodResolver(InvoiceFormSchema),
  });

  const createInvoice = useMutation({
    mutationFn: postInvoice,
  });

  return (
    <form onSubmit={form.handleSubmit((data) => createInvoice.mutate(data))}>
      <label htmlFor="amountCents">Amount</label>
      <input
        id="amountCents"
        type="number"
        {...form.register("amountCents", { valueAsNumber: true })}
      />
      {form.formState.errors.amountCents && (
        <p role="alert">{form.formState.errors.amountCents.message}</p>
      )}

      <button type="submit" disabled={createInvoice.isPending}>
        {createInvoice.isPending ? "Creating..." : "Create invoice"}
      </button>
    </form>
  );
}
```

Why this matters:

Forms are boundary code. They need accessibility, validation, pending state, and clear units.

Reviewer questions:

- Are fields labeled?
- Are errors visible and accessible?
- Is duplicate submission blocked?
- Does client validation match server validation?

Practice:

- Add server error display.
- Add a test using `getByLabelText`.
- Confirm the submit button disables while pending.

---

### 3.6 Stale closure in an interval

Flawed:

```tsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds(seconds + 1);
    }, 1000);

    return () => clearInterval(id);
  }, []);

  return <p>{seconds}</p>;
}
```

Bug:

- The interval closes over the initial `seconds` value.
- It repeatedly sets `seconds` to `1`.

Production version:

```tsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds((current) => current + 1);
    }, 1000);

    return () => clearInterval(id);
  }, []);

  return <p>{seconds}</p>;
}
```

Why this matters:

State updates based on previous state should use the updater form.

Reviewer questions:

- Does the callback depend on stale state?
- Should this dependency be in the array?
- Would functional state update remove the dependency?

Practice:

- Write a fake-timer test for 3 seconds.
- Verify the flawed version shows 1 and the fixed version shows 3.

---

### 3.7 Modal without focus management

Flawed:

```tsx
function Modal({ open, children }) {
  if (!open) return null;

  return (
    <div className="overlay">
      <div className="modal">{children}</div>
    </div>
  );
}
```

What is wrong:

- No dialog role.
- No accessible name.
- Focus is not moved into the modal.
- Escape key may not close.
- Background may still be reachable by keyboard/screen reader.

Production direction:

Use a proven accessible dialog primitive from your design system or a library. If you build
one, implement the full behavior:

```tsx
function Modal({ open, title, onClose, children }) {
  if (!open) return null;

  return (
    <div className="overlay" onMouseDown={onClose}>
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        className="modal"
        onMouseDown={(event) => event.stopPropagation()}
      >
        <h2 id="modal-title">{title}</h2>
        {children}
        <button type="button" onClick={onClose}>
          Close
        </button>
      </div>
    </div>
  );
}
```

This still omits focus trapping and restoration. That is why a library primitive is often
the production choice.

Reviewer questions:

- Can keyboard users open, use, and close it?
- Is focus trapped and restored?
- Is the dialog named?
- Is background interaction blocked?

Practice:

- Replace a custom modal with an accessible primitive.
- Add a Playwright test for keyboard open/close.

---

## 4. Node and API Examples

### 4.1 Route reaches directly into the database

Flawed:

```ts
router.post("/invoices", requireAuth, async (req, res) => {
  const invoice = await db
    .insertInto("invoices")
    .values({
      customer_id: req.body.customerId,
      amount_cents: req.body.amountCents,
      tenant_id: req.user.tenantId,
    })
    .returningAll()
    .executeTakeFirstOrThrow();

  res.status(201).json(invoice);
});
```

What is wrong:

- No validation.
- Business rules live in route.
- Route knows SQL shape.
- Hard to test business logic without HTTP.
- Authorization is unclear.

Production version:

```ts
router.post(
  "/invoices",
  requireAuth,
  requireRole(["owner", "admin"]),
  validate({ body: CreateInvoiceBody }),
  async (req, res) => {
    const invoice = await invoiceService.create(req.ctx, req.body);
    res.status(201).json(invoice);
  },
);
```

Service:

```ts
export async function create(ctx: RequestContext, input: CreateInvoiceInput) {
  const customer = await customerRepo.findById(ctx.tenantId, input.customerId);

  if (!customer) {
    throw new AppError("CUSTOMER_NOT_FOUND", "customer not found", {
      statusCode: 404,
    });
  }

  if (customer.status === "suspended") {
    throw new AppError("CUSTOMER_SUSPENDED", "customer is suspended", {
      statusCode: 409,
    });
  }

  return invoiceRepo.insert(ctx.tenantId, {
    customerId: customer.id,
    amountCents: input.amountCents,
    dueDate: input.dueDate,
    status: "draft",
  });
}
```

Why this matters:

Layering keeps HTTP, business rules, and data access separate enough to test and review.

Reviewer questions:

- Does the route do only HTTP work?
- Are business rules in the service?
- Does data access require tenant scope?
- Can the service be tested without Express?

Practice:

- Move one route's business logic into a service.
- Add service tests with fake repos or integration tests through HTTP.

---

### 4.2 Missing central error middleware

Flawed:

```ts
router.get("/invoices/:id", async (req, res) => {
  try {
    const invoice = await invoiceService.find(req.params.id);
    res.json(invoice);
  } catch (err) {
    res.status(500).json({ message: String(err) });
  }
});
```

What is wrong:

- Every route invents its own error format.
- Internal errors may leak.
- Status codes are inaccurate.
- Repeated boilerplate hides real logic.

Production version:

```ts
app.use((err: unknown, req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof ZodError) {
    return res.status(400).json({
      error: {
        code: "VALIDATION",
        message: "invalid request",
        details: err.flatten(),
      },
    });
  }

  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message,
      },
    });
  }

  req.log.error({ err }, "unhandled error");

  return res.status(500).json({
    error: {
      code: "INTERNAL",
      message: "internal server error",
    },
  });
});
```

Why this matters:

API consumers need consistency. Attackers should not receive internals. Developers need rich
logs.

Reviewer questions:

- Are errors translated in one place?
- Are unknown errors logged with context?
- Are sensitive details hidden from responses?
- Do tests assert the error envelope?

Practice:

- Remove route-level `try/catch` from one feature.
- Add tests for validation, app error, and unknown error.

---

### 4.3 Validation without bounds

Flawed:

```ts
const CreateInvoiceBody = z.object({
  customerId: z.string(),
  amountCents: z.number(),
  lineItems: z.array(
    z.object({
      description: z.string(),
      amountCents: z.number(),
    }),
  ),
});
```

What is wrong:

- `customerId` is not validated as an ID.
- Negative amounts allowed.
- Huge amounts allowed.
- Empty line items allowed.
- Unlimited line items allowed.
- Unlimited description length allowed.

Production version:

```ts
const CreateInvoiceBody = z.object({
  customerId: z.string().uuid(),
  amountCents: z.number().int().positive().max(10_000_000),
  dueDate: z.coerce.date(),
  lineItems: z
    .array(
      z.object({
        description: z.string().min(1).max(500),
        amountCents: z.number().int().positive().max(10_000_000),
      }),
    )
    .min(1)
    .max(100),
});
```

Why this matters:

Validation is not only type checking. Bounds protect business rules and system resources.

Reviewer questions:

- Are strings length-bounded?
- Are arrays length-bounded?
- Are numbers range-bounded?
- Are dates coerced intentionally?
- Are unknown keys handled?

Practice:

- Add tests for too many line items, negative amount, invalid UUID, and huge description.

---

### 4.4 IDOR in a GET endpoint

Flawed:

```ts
router.get("/invoices/:id", requireAuth, async (req, res) => {
  const invoice = await db
    .selectFrom("invoices")
    .where("id", "=", req.params.id)
    .selectAll()
    .executeTakeFirst();

  if (!invoice) {
    return res.status(404).json({ error: "not found" });
  }

  res.json(invoice);
});
```

What is wrong:

- Any logged-in user can access any invoice if they know or guess the ID.
- Authentication is present, but resource authorization is missing.

Production version:

```ts
router.get(
  "/invoices/:id",
  requireAuth,
  validate({ params: InvoiceParams }),
  async (req, res) => {
    const invoice = await invoiceRepo.findById(req.ctx.tenantId, req.params.id);

    if (!invoice) {
      throw new AppError("INVOICE_NOT_FOUND", "invoice not found", {
        statusCode: 404,
      });
    }

    res.json(invoice);
  },
);
```

Repository:

```ts
export function findById(tenantId: TenantId, invoiceId: InvoiceId) {
  return db
    .selectFrom("invoices")
    .where("id", "=", invoiceId)
    .where("tenant_id", "=", tenantId)
    .selectAll()
    .executeTakeFirst();
}
```

Why return 404 instead of 403:

If the user should not know whether the invoice exists, 404 avoids confirming existence.

Reviewer questions:

- Does every resource query include tenant/owner scope?
- Is the scope structurally required by the repo function?
- Is cross-tenant access tested?
- Does the response reveal existence?

Practice:

- Create invoice as tenant A.
- Fetch it as tenant B.
- Assert 404.
- Delete the tenant filter and verify the test fails.

---

### 4.5 Idempotency key for a POST

Flawed:

```ts
router.post("/charges", requireAuth, async (req, res) => {
  const charge = await chargeService.create(req.ctx, req.body);
  res.status(201).json(charge);
});
```

What is wrong:

- Client retry can create duplicate charges.
- Network timeout leaves client unsure whether charge succeeded.

Production version:

```ts
router.post("/charges", requireAuth, async (req, res) => {
  const key = req.header("Idempotency-Key");

  if (!key) {
    throw new AppError("IDEMPOTENCY_KEY_REQUIRED", "idempotency key required", {
      statusCode: 400,
    });
  }

  const existing = await idempotencyRepo.find(req.ctx.tenantId, key);

  if (existing) {
    return res.status(existing.statusCode).json(existing.body);
  }

  const charge = await chargeService.create(req.ctx, req.body, { idempotencyKey: key });

  await idempotencyRepo.save(req.ctx.tenantId, key, {
    statusCode: 201,
    body: charge,
  });

  res.status(201).json(charge);
});
```

Important refinement:

The create and idempotency save should be designed so there is no race between two identical
requests. Use a unique constraint on `(tenant_id, key)` and carefully handle conflicts.

Reviewer questions:

- What happens if the client retries?
- What happens if two identical requests arrive concurrently?
- Is the key scoped to tenant/user?
- Is the response replayed exactly?

Practice:

- Send two concurrent requests with the same idempotency key.
- Assert only one charge is created.

---

### 4.6 Webhook without signature verification

Flawed:

```ts
router.post("/webhooks/payment", express.json(), async (req, res) => {
  await paymentWebhookService.handle(req.body);
  res.sendStatus(204);
});
```

What is wrong:

- Anyone can POST fake payment events.
- JSON parsing may destroy the raw body needed for signature verification.
- Duplicate events are not deduped.

Production direction:

```ts
router.post(
  "/webhooks/payment",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const signature = req.header("payment-signature");

    if (!signature) {
      throw new AppError("MISSING_SIGNATURE", "missing signature", {
        statusCode: 400,
      });
    }

    const event = paymentProvider.verifyWebhook({
      rawBody: req.body,
      signature,
      secret: env.PAYMENT_WEBHOOK_SECRET,
    });

    await paymentWebhookService.enqueue(event);
    res.sendStatus(204);
  },
);
```

Handler:

```ts
async function handlePaymentEvent(event: PaymentEvent) {
  const inserted = await webhookEventRepo.tryInsert(event.id);

  if (!inserted) {
    logger.info({ eventId: event.id }, "duplicate webhook ignored");
    return;
  }

  await processPaymentEvent(event);
}
```

Why this matters:

Webhooks are public endpoints. Treat them as hostile until verified.

Reviewer questions:

- Is the signature verified?
- Is the raw body preserved?
- Are duplicate events ignored?
- Are events processed asynchronously?
- Are out-of-order events handled?

Practice:

- Test invalid signature.
- Test duplicate event ID.
- Test out-of-order events.

---

## 5. Data and SQL Examples

### 5.1 Two writes without a transaction

Flawed:

```ts
await accountRepo.debit(fromAccountId, amountCents);
await accountRepo.credit(toAccountId, amountCents);
await ledgerRepo.recordTransfer(fromAccountId, toAccountId, amountCents);
```

What is wrong:

- If the process crashes after debit, money disappears.
- If ledger write fails, account balances and audit trail diverge.

Production version:

```ts
await db.transaction().execute(async (trx) => {
  await accountRepo.debit(trx, fromAccountId, amountCents);
  await accountRepo.credit(trx, toAccountId, amountCents);
  await ledgerRepo.recordTransfer(trx, {
    fromAccountId,
    toAccountId,
    amountCents,
  });
});
```

Database backstop:

```sql
ALTER TABLE accounts
ADD CONSTRAINT balance_non_negative CHECK (balance_cents >= 0);
```

Why this matters:

Multi-write invariants need atomicity. Application checks alone are not enough.

Reviewer questions:

- What invalid state exists if line 2 fails?
- Does every repo call use the transaction client?
- Are database constraints supporting the invariant?

Practice:

- Force `ledgerRepo.recordTransfer` to throw.
- Assert balances rollback.

---

### 5.2 Transaction uses the global DB client by mistake

Flawed:

```ts
await db.transaction().execute(async (trx) => {
  await accountRepo.debit(trx, fromId, amountCents);
  await accountRepo.credit(db, toId, amountCents);
});
```

What is wrong:

- The credit uses `db`, not `trx`.
- It commits outside the transaction.
- Rollback does not undo everything.

Production pattern:

```ts
type DbExecutor = Database | Transaction<Database>;

async function debit(executor: DbExecutor, accountId: AccountId, amountCents: number) {
  return executor
    .updateTable("accounts")
    .set((eb) => ({ balance_cents: eb("balance_cents", "-", amountCents) }))
    .where("id", "=", accountId)
    .executeTakeFirstOrThrow();
}
```

Pass the executor through every repo function inside the transaction.

Reviewer questions:

- Does any function called inside the transaction close over the global DB?
- Can repo functions accept either db or trx?
- Are transaction rollback tests present?

Practice:

- Search a codebase for `db.` inside transaction callbacks.
- Refactor to pass the executor.

---

### 5.3 Race condition in invoice number generation

Flawed:

```ts
async function nextInvoiceNumber(tenantId: string) {
  const latest = await db
    .selectFrom("invoices")
    .where("tenant_id", "=", tenantId)
    .select("number")
    .orderBy("number", "desc")
    .executeTakeFirst();

  return (latest?.number ?? 0) + 1;
}
```

What is wrong:

- Two requests can read the same latest number and both insert the next number.

Production options:

Option A: database unique constraint plus retry:

```sql
CREATE UNIQUE INDEX invoices_tenant_number_unique
ON invoices (tenant_id, number);
```

```ts
async function createInvoiceWithRetry(input: CreateInvoiceInput) {
  for (let attempt = 1; attempt <= 3; attempt += 1) {
    try {
      return await createInvoice(input);
    } catch (err) {
      if (isUniqueViolation(err) && attempt < 3) continue;
      throw err;
    }
  }
}
```

Option B: counter row locked in a transaction:

```ts
await db.transaction().execute(async (trx) => {
  const counter = await trx
    .selectFrom("invoice_counters")
    .where("tenant_id", "=", tenantId)
    .forUpdate()
    .select("next_number")
    .executeTakeFirstOrThrow();

  await trx
    .updateTable("invoice_counters")
    .set({ next_number: counter.next_number + 1 })
    .where("tenant_id", "=", tenantId)
    .execute();

  await invoiceRepo.insert(trx, {
    tenantId,
    number: counter.next_number,
    ...input,
  });
});
```

Why this matters:

Race conditions pass in local testing and fail under real concurrency.

Reviewer questions:

- Is there a unique constraint?
- Are concurrent requests tested?
- Is locking necessary?
- Is gapless numbering legally required or merely nice?

Practice:

- Fire 20 concurrent invoice creates.
- Assert unique numbers.

---

### 5.4 N+1 query

Flawed:

```ts
const invoices = await invoiceRepo.list(tenantId);

for (const invoice of invoices) {
  invoice.customer = await customerRepo.findById(tenantId, invoice.customerId);
}
```

Production version:

```ts
const invoices = await invoiceRepo.list(tenantId);
const customerIds = [...new Set(invoices.map((invoice) => invoice.customerId))];
const customers = await customerRepo.findByIds(tenantId, customerIds);
const customersById = new Map(customers.map((customer) => [customer.id, customer]));

return invoices.map((invoice) => ({
  ...invoice,
  customer: customersById.get(invoice.customerId) ?? null,
}));
```

Alternative with join:

```ts
const rows = await db
  .selectFrom("invoices")
  .innerJoin("customers", "customers.id", "invoices.customer_id")
  .where("invoices.tenant_id", "=", tenantId)
  .select([
    "invoices.id as invoice_id",
    "invoices.amount_cents",
    "customers.id as customer_id",
    "customers.name as customer_name",
  ])
  .execute();
```

Why this matters:

N+1 turns data growth into latency growth.

Reviewer questions:

- How many queries does this endpoint run for 1, 10, and 100 rows?
- Should this be a join or batch fetch?
- Is query logging available in development?

Practice:

- Add query counting to an integration test.
- Assert the endpoint uses no more than two queries for 50 invoices.

---

### 5.5 Unsafe migration

Flawed migration:

```sql
ALTER TABLE invoices ADD COLUMN due_date timestamptz NOT NULL;
```

What is wrong:

- Existing rows have no value.
- Large table rewrite/lock risk depending on database/version/details.
- App code may not yet write the column.

Production expand/backfill/contract:

Migration 1:

```sql
ALTER TABLE invoices ADD COLUMN due_date timestamptz;
```

Deploy code that writes `due_date` for new rows.

Backfill:

```sql
UPDATE invoices
SET due_date = created_at + interval '30 days'
WHERE due_date IS NULL;
```

Verify:

```sql
SELECT count(*) FROM invoices WHERE due_date IS NULL;
```

Migration 2:

```sql
ALTER TABLE invoices ALTER COLUMN due_date SET NOT NULL;
```

Why this matters:

Safe migrations respect existing data and production traffic.

Reviewer questions:

- What happens to existing rows?
- Does old code still work during deploy?
- Is there a backfill?
- Is the table large?
- Can the constraint be validated separately?

Practice:

- Write an expand/backfill/contract plan for changing `amount` to `amount_cents`.

---

### 5.6 Offset pagination on a growing table

Flawed:

```ts
const invoices = await db
  .selectFrom("invoices")
  .where("tenant_id", "=", tenantId)
  .orderBy("created_at", "desc")
  .limit(50)
  .offset(page * 50)
  .selectAll()
  .execute();
```

Problems:

- Large offsets get slower.
- New rows can shift pages.
- Users may see duplicates or miss items.

Production cursor pagination:

```ts
const rows = await db
  .selectFrom("invoices")
  .where("tenant_id", "=", tenantId)
  .$if(cursor !== undefined, (qb) =>
    qb.where((eb) =>
      eb.or([
        eb("created_at", "<", cursor.createdAt),
        eb.and([
          eb("created_at", "=", cursor.createdAt),
          eb("id", "<", cursor.id),
        ]),
      ]),
    ),
  )
  .orderBy("created_at", "desc")
  .orderBy("id", "desc")
  .limit(limit + 1)
  .selectAll()
  .execute();

const hasNextPage = rows.length > limit;
const pageRows = rows.slice(0, limit);
const nextCursor = hasNextPage
  ? encodeCursor(pageRows[pageRows.length - 1])
  : null;
```

Why this matters:

Cursor pagination is more stable for large, changing datasets.

Reviewer questions:

- Is the sort order stable and unique?
- Is there an index matching the filter/order?
- Is the cursor opaque?
- Does pagination handle new rows?

Practice:

- Add cursor pagination to a list endpoint.
- Insert new rows between page fetches and verify no duplicates.

---

## 6. Security Examples

### 6.1 Authorization only checks role, not resource

Flawed:

```ts
router.delete("/projects/:id", requireAuth, requireRole("admin"), async (req, res) => {
  await projectRepo.delete(req.params.id);
  res.sendStatus(204);
});
```

What is wrong:

- Admin of tenant A may delete project in tenant B if ID is known.
- Role check is not resource authorization.

Production version:

```ts
router.delete(
  "/projects/:id",
  requireAuth,
  requireRole("admin"),
  validate({ params: ProjectParams }),
  async (req, res) => {
    const deleted = await projectRepo.deleteById(req.ctx.tenantId, req.params.id);

    if (!deleted) {
      throw new AppError("PROJECT_NOT_FOUND", "project not found", {
        statusCode: 404,
      });
    }

    res.sendStatus(204);
  },
);
```

Reviewer questions:

- Does role check include tenant/resource scope?
- Does repo require tenant ID?
- Is wrong-tenant deletion tested?

Practice:

- Add a test where tenant B admin tries to delete tenant A project.

---

### 6.2 Dynamic SQL order-by injection

Flawed:

```ts
const sort = req.query.sort ?? "created_at";

const rows = await db.raw(`
  SELECT * FROM invoices
  ORDER BY ${sort}
`);
```

What is wrong:

- Query parameters cannot safely become SQL identifiers.
- Parameterization protects values, not column names.

Production version:

```ts
const allowedSorts = {
  createdAt: "created_at",
  amount: "amount_cents",
  dueDate: "due_date",
} as const;

const sortKey = SortKeySchema.catch("createdAt").parse(req.query.sort);
const sortColumn = allowedSorts[sortKey];

const rows = await db
  .selectFrom("invoices")
  .orderBy(sortColumn, "desc")
  .selectAll()
  .execute();
```

Why this matters:

Allowlist dynamic identifiers. Do not interpolate user input into SQL.

Reviewer questions:

- Is user input used as a column/table name?
- Is there an allowlist?
- Is direction validated too?

Practice:

- Add sort direction with an enum of `asc` and `desc`.
- Test invalid sort values.

---

### 6.3 Leaking secrets in logs

Flawed:

```ts
logger.info({ headers: req.headers, body: req.body }, "incoming request");
```

What is wrong:

- Logs may contain authorization headers, cookies, passwords, tokens, PII.

Production version:

```ts
function redactRequest(req: Request) {
  return {
    method: req.method,
    path: req.path,
    requestId: req.id,
    userId: req.ctx?.userId,
    tenantId: req.ctx?.tenantId,
  };
}

logger.info(redactRequest(req), "incoming request");
```

For structured loggers, configure redaction:

```ts
const logger = pino({
  redact: [
    "req.headers.authorization",
    "req.headers.cookie",
    "password",
    "*.token",
    "*.secret",
  ],
});
```

Reviewer questions:

- Could this log contain secrets?
- Is redaction configured centrally?
- Are errors logging provider payloads safely?

Practice:

- Add a test or snapshot that verifies authorization headers are redacted.

---

### 6.4 XSS through rendered Markdown

Flawed:

```tsx
function Comment({ html }: { html: string }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

What is wrong:

- If `html` is user-controlled, scriptable content may execute.

Production direction:

```tsx
import DOMPurify from "dompurify";

function Comment({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html, {
    USE_PROFILES: { html: true },
  });

  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

Even better:

- Store Markdown.
- Render with a safe Markdown pipeline.
- Sanitize resulting HTML.
- Validate allowed links.

Reviewer questions:

- Who controls the HTML?
- Is it sanitized?
- Are URLs validated?
- Is a Content Security Policy present?

Practice:

- Try rendering `<img src=x onerror=alert(1)>`.
- Verify sanitizer removes dangerous attributes.

---

## 7. Testing Examples

### 7.1 Mock-heavy service test that proves little

Flawed:

```ts
it("creates invoice", async () => {
  invoiceRepo.insert = vi.fn().mockResolvedValue({ id: "inv_1" });

  const invoice = await invoiceService.create(ctx, input);

  expect(invoiceRepo.insert).toHaveBeenCalled();
  expect(invoice.id).toBe("inv_1");
});
```

What is weak:

- It mostly tests that the mock returns what it was told to return.
- It may miss validation, middleware, SQL, serialization, constraints, and auth.

Better integration test:

```ts
it("creates an invoice and fetches it back", async () => {
  const { agent, tenantId } = await seedTenantAndLogin(app);
  const customerId = await seedCustomer(db, tenantId);

  const create = await agent.post("/invoices").send({
    customerId,
    amountCents: 5000,
    dueDate: "2026-08-01",
    lineItems: [{ description: "Consulting", amountCents: 5000 }],
  });

  expect(create.status).toBe(201);

  const fetch = await agent.get(`/invoices/${create.body.id}`);

  expect(fetch.status).toBe(200);
  expect(fetch.body.amountCents).toBe(5000);
});
```

Add security invariant:

```ts
it("does not leak invoices across tenants", async () => {
  const tenantA = await seedTenantAndLogin(app);
  const tenantB = await seedTenantAndLogin(app);
  const customerId = await seedCustomer(db, tenantA.tenantId);
  const invoiceId = await seedInvoice(db, tenantA.tenantId, { customerId });

  const response = await tenantB.agent.get(`/invoices/${invoiceId}`);

  expect(response.status).toBe(404);
});
```

Why this matters:

Integration tests catch the real boundaries where CRUD apps fail.

Reviewer questions:

- Does the test use real routing/middleware/DB where needed?
- Does it cover security invariants?
- Would it fail if tenant scope were removed?

Practice:

- Delete the tenant filter and confirm the test fails.

---

### 7.2 React test against implementation details

Flawed:

```tsx
expect(wrapper.state("isOpen")).toBe(true);
expect(component.find(".modal-title").text()).toBe("New Invoice");
```

Production test:

```tsx
it("opens the new invoice dialog", async () => {
  const user = userEvent.setup();

  render(<InvoicePage />, { wrapper: TestProviders });

  await user.click(screen.getByRole("button", { name: /new invoice/i }));

  expect(
    screen.getByRole("dialog", { name: /new invoice/i }),
  ).toBeInTheDocument();
});
```

Why this matters:

Tests should describe user-visible behavior. Role and label queries also pressure your UI
toward accessibility.

Reviewer questions:

- Would this test still pass after a safe refactor?
- Does it interact like a user?
- Does it query accessible output?

Practice:

- Replace class-name queries with role/label queries.

---

### 7.3 Test only happy path

Flawed:

```ts
it("creates a customer", async () => {
  const res = await agent.post("/customers").send({ name: "Acme" });
  expect(res.status).toBe(201);
});
```

Production set:

```ts
it("creates a customer", async () => {
  const res = await agent.post("/customers").send({ name: "Acme" });
  expect(res.status).toBe(201);
});

it("rejects empty name", async () => {
  const res = await agent.post("/customers").send({ name: "" });
  expect(res.status).toBe(400);
  expect(res.body.error.code).toBe("VALIDATION");
});

it("rejects duplicate name in same tenant", async () => {
  await agent.post("/customers").send({ name: "Acme" });
  const res = await agent.post("/customers").send({ name: "Acme" });
  expect(res.status).toBe(409);
});

it("allows same name in different tenants", async () => {
  const other = await seedTenantAndLogin(app);
  await agent.post("/customers").send({ name: "Acme" });
  const res = await other.agent.post("/customers").send({ name: "Acme" });
  expect(res.status).toBe(201);
});
```

Why this matters:

The happy path is often the least interesting test. Bugs live in invalid input, conflicts,
permissions, and boundaries.

Reviewer questions:

- What is the most important invariant?
- Which failure would be expensive?
- Does the test cover that?

Practice:

- For one endpoint, add three failure-path tests.

---

## 8. Operations Examples

### 8.1 No graceful shutdown

Flawed:

```ts
app.listen(env.PORT);
```

What is wrong:

- On deploy, in-flight requests may be killed.
- DB pools may not close cleanly.
- Workers may stop mid-job.

Production version:

```ts
const server = app.listen(env.PORT, () => {
  logger.info({ port: env.PORT }, "server listening");
});

async function shutdown(signal: string) {
  logger.info({ signal }, "shutdown started");

  server.close(async () => {
    await worker.close();
    await db.destroy();
    logger.info("shutdown complete");
    process.exit(0);
  });

  setTimeout(() => {
    logger.error("forced shutdown");
    process.exit(1);
  }, 25_000).unref();
}

process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));
```

Reviewer questions:

- Does the server stop accepting new requests?
- Are queues and DB pools closed?
- Is there a hard timeout?
- Are shutdown paths logged?

Practice:

- Start a slow request.
- Send SIGTERM.
- Verify the request finishes or is handled predictably.

---

### 8.2 No request ID in logs

Flawed:

```ts
logger.info("creating invoice");
logger.info("invoice created");
```

What is wrong:

- In concurrent traffic, logs cannot be tied to one request.
- Debugging requires guessing.

Production version:

```ts
app.use((req, res, next) => {
  req.id = req.header("x-request-id") ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader("x-request-id", req.id);
  next();
});

req.log.info({ invoiceId }, "invoice created");
```

Reviewer questions:

- Can I trace one request through logs?
- Is request ID returned to clients?
- Is it propagated to outbound calls?

Practice:

- Add request ID middleware.
- Confirm every log line in a request includes it.

---

### 8.3 Retry without idempotency

Flawed:

```ts
async function sendInvoiceEmail(invoiceId: string) {
  return retry(() => mailer.sendInvoice(invoiceId), { attempts: 3 });
}
```

What is wrong:

- If the mailer sends the email and then times out, retry may send duplicates.

Production direction:

```ts
async function sendInvoiceEmail(invoiceId: string) {
  const invoice = await invoiceRepo.findById(invoiceId);

  if (invoice.emailSentAt) {
    return;
  }

  await mailer.sendInvoice(invoice);
  await invoiceRepo.markEmailSent(invoiceId);
}
```

More robust for high-value effects:

- Provider idempotency key if available.
- Outbox table.
- Unique event key.
- State machine with explicit transitions.

Reviewer questions:

- Is retry safe?
- What if the side effect happened but acknowledgement failed?
- Is duplicate acceptable?
- Is there a natural idempotency check?

Practice:

- Simulate send succeeds but mark fails.
- Decide if duplicates are acceptable for this domain.

---

## 9. AI-Assisted Engineering Examples

### 9.1 Vague prompt vs scoped prompt

Weak prompt:

```text
Add tests for invoices.
```

Better prompt:

```text
Add integration tests for the invoice create and fetch flow in tests/invoices.test.ts.
Follow the existing app factory and Testcontainers pattern. Cover:
1. create invoice happy path,
2. validation error for negative amount,
3. suspended customer returns 409 CUSTOMER_SUSPENDED,
4. tenant B cannot fetch tenant A invoice and receives 404.
Do not mock the database. Run npm test -- invoices and report the result.
```

Why this matters:

The better prompt names files, patterns, cases, constraints, and verification.

Reviewer questions:

- Does the prompt define done?
- Does it constrain scope?
- Does it demand evidence?
- Does it include the important failure path?

Practice:

- Rewrite three vague prompts into scoped prompts.

---

### 9.2 AI-generated diff missing authorization

AI diff:

```ts
router.patch("/invoices/:id/status", requireAuth, async (req, res) => {
  const invoice = await invoiceRepo.updateStatus(req.params.id, req.body.status);
  res.json(invoice);
});
```

Review findings:

- Missing params/body validation.
- Missing role/permission check.
- Missing tenant scope in repo call.
- Status transition may violate state machine.
- No test for wrong tenant.

Production direction:

```ts
router.patch(
  "/invoices/:id/status",
  requireAuth,
  requireRole(["owner", "admin"]),
  validate({ params: InvoiceParams, body: UpdateInvoiceStatusBody }),
  async (req, res) => {
    const invoice = await invoiceService.updateStatus(
      req.ctx,
      req.params.id,
      req.body.status,
    );

    res.json(invoice);
  },
);
```

Service:

```ts
const allowedTransitions = {
  draft: ["sent", "void"],
  sent: ["paid", "overdue", "void"],
  overdue: ["paid", "void"],
  paid: [],
  void: [],
} as const;

function assertTransitionAllowed(current: InvoiceStatus, next: InvoiceStatus) {
  if (!allowedTransitions[current].includes(next as never)) {
    throw new AppError("INVALID_STATUS_TRANSITION", "invalid status transition", {
      statusCode: 409,
    });
  }
}
```

Reviewer questions:

- Did AI follow the route/service/repo architecture?
- Did it validate all inputs?
- Did it preserve tenant scope?
- Did it model business rules?
- Did it add tests for authorization and invalid transitions?

Practice:

- Ask AI to implement this endpoint.
- Then use this checklist to review the diff.

---

### 9.3 AI writes tests that only test mocks

AI-generated weak test:

```ts
it("calls invoice service", async () => {
  invoiceService.create = vi.fn().mockResolvedValue({ id: "inv_1" });
  const res = await request(app).post("/invoices").send(validBody);
  expect(invoiceService.create).toHaveBeenCalled();
  expect(res.status).toBe(201);
});
```

Problem:

- It does not test database behavior.
- It does not test validation.
- It does not test tenant isolation.
- It may pass even if service internals are broken.

Correction prompt:

```text
These tests mock the service and do not cover the production path. Replace them with
integration tests that use the real app, real middleware, and real test database. Cover
happy path, validation error, wrong tenant, and suspended customer. Do not mock invoiceService.
```

Reviewer questions:

- Would this test fail if the SQL were wrong?
- Would it fail if validation middleware were missing?
- Would it fail if tenant scope were removed?
- Is the mock hiding the behavior we care about?

Practice:

- Convert one mock-heavy route test into an integration test.

---

### 9.4 AI over-refactors outside the ticket

Ticket:

```text
Fix invoice list pagination bug where page size is ignored.
```

Bad AI behavior:

- Rewrites the invoice service.
- Renames files.
- Changes response shape.
- Adds a new pagination library.
- Reformats unrelated modules.

Better instruction:

```text
Fix only the page-size bug in invoice listing. Do not change response shape, file names,
or unrelated formatting. Read the existing invoice list tests first and add a regression
test for pageSize=10 returning 10 rows. Keep the current pagination style.
```

Review checklist:

- Does the diff only touch relevant files?
- Is there a regression test?
- Did the public API stay compatible?
- Were unrelated formatting changes avoided?

Practice:

- Take an overbroad diff and split it into "bug fix" and "unrelated cleanup."

---

## 10. Capstone Drills

### Drill 1: The tenant leak

Setup:

An endpoint fetches `/projects/:id/tasks`. It authenticates the user and checks that the user
has role `member`, but tasks from another tenant are visible when IDs are guessed.

Your tasks:

- Find the missing scope.
- Refactor repo functions to require `tenantId`.
- Add cross-tenant integration tests.
- Decide whether to return 403 or 404.
- Ask AI to review for other IDOR risks.

Done when:

- Wrong-tenant access returns 404.
- Tests fail if the tenant filter is removed.
- Repo API makes unscoped calls harder to write.

### Drill 2: The double charge

Setup:

A client times out while creating a charge and retries the same request. Two charges are
created.

Your tasks:

- Add idempotency key requirement.
- Store request result by tenant/key.
- Add unique constraint.
- Test concurrent duplicate requests.
- Propagate provider idempotency key.

Done when:

- Same key returns same response.
- Concurrent requests create one charge.
- Different key creates a new charge.

### Drill 3: The flaky job

Setup:

A background job sends invoice emails. Some customers receive duplicates after worker
restarts.

Your tasks:

- Identify the at-least-once delivery assumption.
- Add natural idempotency using `emailSentAt` or an outbox event.
- Decide whether duplicate email is acceptable.
- Add logging with job ID, tenant ID, invoice ID.
- Add retry/backoff and final failure handling.

Done when:

- Duplicate jobs do not send duplicate emails.
- Failed jobs are visible.
- Logs can trace one job.

### Drill 4: The slow dashboard

Setup:

A dashboard loads in 4 seconds for customers with many invoices.

Your tasks:

- Inspect network waterfall.
- Count API calls.
- Enable query logging.
- Find N+1 queries.
- Add appropriate joins or batch loading.
- Add index if query plan proves it.
- Add test or performance guard where practical.

Done when:

- Query count is bounded.
- `EXPLAIN ANALYZE` supports the index.
- No UI loading state regresses.

### Drill 5: The AI diff review

Setup:

Ask an AI agent to implement recurring invoices.

Your review checklist:

- Schema migration safety.
- Tenant scope.
- Status state machine.
- Job idempotency.
- Timezone correctness.
- Validation bounds.
- Integration tests.
- UI empty/error/pending states.
- Feature flag if risky.
- Logs for generated invoices.

Done when:

- You can explain every changed file.
- Tests cover the main invariants.
- A fresh-context review finds no correctness blockers.

---

## How to Use This Workbook Weekly

Monday:

- Pick one section.
- Recreate the flawed code in a toy repo.
- Write a failing test.

Tuesday:

- Fix it yourself.
- Compare with the production version.

Wednesday:

- Ask AI to implement the same fix from a vague prompt.
- Review what it missed.

Thursday:

- Rewrite the prompt with better constraints.
- Ask AI to try again.

Friday:

- Write a one-page review note:
  - What was the bug?
  - Why did the flawed version look plausible?
  - What test catches it?
  - What reviewer question would catch it fastest?

Repeat until these patterns become boring. Boring is the goal. Boring means your review
reflex is working.

