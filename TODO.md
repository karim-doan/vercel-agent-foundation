# To-Do: Store Agents Assignment

Sources: `plan.md` (certification summary) and `Assignment Store Agents.md` (full brief). Working rules are in `CLAUDE.md`.
Deliverable: a **public GitHub repo** (`karim-doan/vercel-agent-foundation`) with a shopping agent and an admin agent in the Vercel Ship Shop template.

Legend: `[x]` done · `[ ]` todo · **(R)** explicit requirement from the brief.

---

## Status snapshot (2026-12-22)
- Done: tooling, gh login, starter copied in, deps installed, `.env.local` created, storefront verified locally.
- Vercel: logged in, project `vercel-agent-foundation` created and linked, env vars set on all environments, `.env.local` pulled (includes `VERCEL_OIDC_TOKEN`).
- Not committed or pushed yet. GitHub is not connected to the Vercel project (the Vercel GitHub app is not installed).
- Verified: Vercel Sandbox works (create, run, stop). AI Gateway authenticates but is **blocked until a credit card is added** (unlocks free credit).
- Next step: add the card in the Vercel dashboard, re-run the Gateway check, then baseline commit, then Phase 2.
- Needs the user: install the Vercel GitHub app, revoke the old token, do the three Academy courses.

---

## Phase 0 — Prerequisites and coursework
- [x] Node, pnpm, git, gh installed; gh logged in as `karim-doan`
- [x] Vercel CLI installed
- [x] `vercel login`
- [ ] Complete Academy: **Builders Guide to the AI SDK** (streaming chat, tool calling, AI Elements, generative UI)
- [ ] Complete Academy: **Workflow Foundations** (durable workflows, steps, retries, resume)
- [ ] Complete Academy: **Vercel Sandbox** (create/run/persist sandboxes)
- [ ] Read the workshop docs linked from the stubs (`ship-sf-agent-foundations-docs.vercel.app`: chat-agent, tools, workflow, admin-setup)
- [ ] Skim the [store API reference](https://vercel-agentic-swag-store-api.vercel.app/api/docs): schemas, filters, pagination, money values, and whether `/returns` is idempotent
- [ ] Take notes on design decisions. The brief says to "be ready to explain your implementation decisions".

## Phase 1 — Template setup
- [x] Copy the starter (`vercel-certification-shop` @ `014abbb`) into this repo; local `main` tracks `origin/main`
- [x] Clean the `origin` URL (the embedded token was removed)
- [x] `pnpm install`
- [x] Create `.env.local` with `API_BASE_URL` and `BYPASS_SECRET` (gitignored)
- [x] Verify locally: products load, search works, `/admin` redirects to login (dev runs on the next free port, e.g. 3002)
- [x] Merge starter `CLAUDE.md` with working rules
- [ ] Revoke the old GitHub token that was embedded in the remote URL (github.com/settings/tokens)
- [ ] Decide on the Next.js-generated `AGENTS.md` (keep, or add to `.gitignore`)
- [ ] Baseline commit and push to `origin/main` (confirm first)
- [x] `vercel link` (new project `vercel-agent-foundation`); `API_BASE_URL` and `BYPASS_SECRET` set for Production, Preview and Development
- [x] `vercel env pull .env.local` (adds `VERCEL_OIDC_TOKEN`; it expires every 12h, so re-pull, or use `AI_GATEWAY_API_KEY`)
- [ ] Install the Vercel GitHub app on `karim-doan` (https://github.com/apps/vercel), then `vercel git connect` so pushes to `main` redeploy (the first attempt failed: app not installed)
- [ ] Check `.env.example` documents every variable (names and descriptions only)
- [ ] **Unblock AI Gateway (user):** add a credit card at https://vercel.com/kim-doans-projects/~/ai-gateway?modal=add-credit-card, then re-run the one-call check. The first attempt failed with "To use free AI Gateway credit, add a credit card".
- [x] **Verify Vercel Sandbox:** created a sandbox, ran `echo ok` (exit 0), and stopped it
- [ ] Install the extra AI Elements (tool, terminal/code output) needed for tool results and sandbox output

## Phase 2 — Shared foundations
What the starter already gives us (reuse, don't rewrite):
- `lib/api.ts`: `getProducts`, `getProductById`, `getCategories`, `getProductStock`, `getOrder`, `createReturn`, `notifyReturnInProcess` (a `console.log` stub), `preauthorizeRefund`, `getBackOfficeReturns`, `getBackOfficeSupportTickets`, `getBackOfficeStock`, `getBackOfficeSales`
- `lib/types.ts` types, `lib/format.ts` `formatPrice(cents, currency)` (**API prices are cents**)
- Stubs: `lib/agent.ts`, `lib/tools.ts`, `lib/workflows/` (empty), `app/api/chat/route.ts`, `app/api/chat/[id]/stream/route.ts`, `app/api/admin/chat/route.ts` (all return 501)
- Chat shells: `components/agent-chat.tsx` (storefront, inside `agent-sidebar.tsx`) and `components/admin-agent-chat.tsx` (has 3 placeholder suggestions)
- AI Elements installed: `conversation`, `message`, `prompt-input`, `suggestion` only

Todo:
- [ ] Choose a model through **AI Gateway** (`"provider/model"` string) that supports tool use; keep it in one config constant **(R)**
- [ ] Separate routes and separate agents for shopping and admin; never share conversation, tools, or system prompt **(R)**
- [ ] **Admin API auth (security):** the admin cookie is set with `path: "/admin"` and `proxy.ts` only matches `/admin/*`, so `/api/admin/chat` neither receives the cookie nor is guarded. Fix by scoping the cookie to cover the API route and verifying it inside the route handler (return 401, not a redirect). Keep the login flow working. **(R)**
- [ ] Shared tool error convention: return `{ ok: false, error }` for invalid input, missing record, empty result, and service failure. Never fabricate success. **(R)**
- [ ] Validate every tool input with zod
- [ ] Secrets stay server-side; never return `BYPASS_SECRET`, the admin password, or env values in tool results or chat **(R)**
- [ ] Do not copy the admin password into new code paths or prompts

## Phase 3 — Shopping agent (storefront chat)

### 3a. Chat and tools
- [ ] Define the agent in `lib/agent.ts` (model, instructions, tools): products and returns only, redirect off-topic requests, use tools instead of guessing **(R)**
- [ ] Implement `app/api/chat/route.ts` (stub currently returns 501)
- [ ] Wire `components/agent-chat.tsx` to `useChat`: streaming, follow-ups, progress states **(R)**
- [ ] `searchProducts`: text plus category, and browse the full catalog when no filters are given **(R)**
- [ ] `getAllCategories`: live from the API, not a fixed list. Note that `CATEGORY_SLUGS` in `lib/types.ts` is a hardcoded tuple, so do not reuse it for the tool. **(R)**
- [ ] `getProductDetails`: description, price, images, options, stock (`getProductById` plus `getProductStock`) **(R)**
- [ ] `returnOrder`: order ID and reason; `getOrder` → `notifyReturnInProcess` → `preauthorizeRefund` → `createReturn` **(R)**

### 3b. Generative UI
- [ ] Product search results component: images, names, `formatPrice`, links to `/products/[param]` **(R)**
- [ ] Product details component: description, options, stock **(R)**
- [ ] Tool states: loading, error, "product not found", empty results **(R)**
- [ ] Return confirmation component (filed or failed)
- [ ] Responsive in the sidebar and on mobile; keyboard and ARIA accessible **(R)**

### 3c. Durable workflow
- [ ] Wrap `next.config.mjs` with the Workflow plugin (it is **not** configured yet; confirm the exact setup in the course/docs)
- [ ] Run the shopping agent's model calls and tools in a durable workflow (`lib/workflows/`), each LLM/tool call a retryable step **(R)**
- [ ] Separate `returnOrder` workflow so the chat doesn't block. Confirm "return filed" to the shopper as soon as the workflow starts. **(R)**
- [ ] Idempotent steps: lookup, notify, pre-authorize, and file are separate steps; a retry must not repeat completed ones (no double notification or refund) **(R)**
- [ ] Implement `app/api/chat/[id]/stream/route.ts` for reconnecting to an existing run (stub returns 501) **(R)**
- [ ] Client reconnect: persist the run/chat ID, resume after refresh or dropped connection without duplicate output or restarting **(R)**
- [ ] Test: drop the connection mid-stream, refresh mid-response, force a tool failure and watch the retry

## Phase 4 — Admin agent (`/admin`)

### 4a. Chat and back-office tools
- [ ] Define a **separate** admin agent: read-only; never claim to change inventory, resolve tickets, or issue refunds; name products, numbers, and date ranges; format money; state assumptions and data limits **(R)**
- [ ] Implement `app/api/admin/chat/route.ts` (stub returns 501), guarded by the admin auth from Phase 2
- [ ] Wire `components/admin-agent-chat.tsx` to `useChat`: stream, keep context; replace the placeholder suggestions with operational prompts (and make them send) **(R)**
- [ ] `getSupportTickets`: date, status, priority, category, assignee, limit (wraps `getBackOfficeSupportTickets`) **(R)**
- [ ] `getReturnsHistory`: date, status, decision, limit; include order and refund info (wraps `getBackOfficeReturns`) **(R)**
- [ ] `getInventoryStock`: product, low-stock, availability; paginated (wraps `getBackOfficeStock`) **(R)**
- [ ] `getSalesAnalytics`: date range plus optional product (wraps `getBackOfficeSales`) **(R)**
- [ ] Catalog context: product search and category tools to resolve product names to IDs **(R)**
- [ ] Surface result metadata (pagination, totals, date ranges) in tool outputs
- [ ] Explain failures in the chat

### 4b. Durable workflow
- [ ] Workflow in `lib/workflows/admin-chat-flow.ts`, started from the route; model calls and tools as retryable steps that resume after interruption **(R)**

## Phase 5 — Vercel Sandbox: computation
- [ ] Check how sandbox auth works locally (OIDC token) and when deployed
- [ ] `bash` tool that runs commands in Vercel Sandbox; admin-only, **not** registered on the shopping agent **(R)**
- [ ] Flow for cross-tool questions: fetch data with the tools, write it to the sandbox as JSON, compute aggregates and joins with a script, then report **(R)**
- [ ] Prompt: never do arithmetic in the model; always compute in the sandbox **(R)**
- [ ] Must-pass scenarios: **highest product return rates** and **low-stock top sellers** **(R)**
- [ ] Execution feedback UI: command, running state, output, failure state **(R)**
- [ ] Handle timeouts and non-zero exit codes without faking results

## Phase 6 — Persistent memory
- [ ] One persistent sandbox environment for both memory and computation (check the course for named/persistent sandboxes and snapshots) **(R)**
- [ ] Memory is a file in the sandbox (e.g. `memory.md`) **(R)**
- [ ] App code (not the model) reads the file at the start of each admin conversation and gives its contents to the agent; a missing file means an empty-memory start with no error **(R)**
- [ ] `saveMemory` tool (append) for preferences, corrections, and business context **(R)**
- [ ] Prompt rules: save durable context only; apply it later; re-fetch store data instead of trusting memory for facts **(R)**
- [ ] Test: save a preference, start a new conversation, and confirm recall. Also test a fresh start with no memory.
- [ ] Never store secrets in memory

## Phase 7 — Quality pass
- [ ] Walk through the Shared requirements table row by row
- [ ] Both chats work at mobile and desktop widths; keyboard-navigable; screen-reader labels
- [ ] Storefront cart/search and admin login still work; the shopping agent cannot reach admin tools or the sandbox; `/api/admin/chat` rejects unauthenticated requests
- [ ] Error paths: invalid order ID, unknown product, empty search, API down, sandbox failure
- [ ] Search the repo and client bundle for leaked secrets (`BYPASS_SECRET`)
- [ ] `pnpm build` passes (no lint script or tests exist in the starter); `pnpm build` output keeps `/` static, `/products/[param]` SSG, and `/search` dynamic
- [ ] Deploy to Vercel and re-test everything on the production URL (set Production env vars; redeploy after changing them)

## Phase 8 — Repository and submission
- [ ] README (currently the starter's): overview, architecture (two agents, workflows, sandbox, memory), setup steps, env var table (names and descriptions, no values), and how to run and test
- [ ] Note key design decisions (workflow boundaries, idempotency, memory strategy, admin auth fix) for the review conversation
- [ ] Final check: no secrets committed, `.env.local` ignored
- [ ] Repo `karim-doan/vercel-agent-foundation` is **public**
- [ ] Submit at `/courses/agent-foundations/submit`

---

## Suggested order
1. Finish Phase 1 (login, link, env pull, baseline commit)
2. Phase 2 foundations, including the admin auth fix
3. Shopping chat + tools + generative UI (3a, 3b), working before any workflow
4. Admin chat + back-office tools (4a)
5. Sandbox `bash` + the two must-pass analyses (5)
6. Memory (6)
7. Workflows over both agents, recovery, and the idempotent return flow (3c, 4b), done last so the logic is proven first
8. Quality pass, deploy, README, submit (7–8)

## Risks to watch
- Workflow and sandbox-persistence details may differ from what's noted here; confirm against the courses and docs before building.
- OIDC token expires in 12h locally; re-pull if the gateway returns auth errors.
- Money is in cents; pagination and date-range metadata differ per back-office endpoint. Read the API docs first.
- Retry safety on `returnOrder` is the most subtle requirement; design the step boundaries deliberately. `notifyReturnInProcess` is a stub that only logs.
- The admin gate is demo-grade (password stored as the cookie value). Keep it working, and do not weaken it.
