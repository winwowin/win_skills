---
name: perceived-web-performance
description: Improve how quickly existing web pages feel and actually become usable, especially list views, dashboards, search, forms, navigation and data-heavy ERPNext/Frappe interfaces. Use for slow-feeling loading, blank screens, delayed click feedback, layout shifts, janky rendering, redundant requests or a requested perceived-performance audit. Prioritize meaningful content and immediate honest feedback; select only relevant optimizations from the 31-point source-video checklist. Do not use for unrelated visual redesign, general refactoring or infrastructure tuning without evidence.
---

# Perceived Web Performance

Make the next useful action available sooner. Reduce actual waiting and make unavoidable waiting understandable; never simulate completion.

## 1. Inspect before changing

- Read applicable `AGENTS.md`, the target page, its data-loading path, and the existing UI/loading components. Check the installed framework version. Reuse native behavior before adding code.
- Identify the user's critical path: navigation to meaningful content, input to visible feedback, or action to confirmed completion. Separate initial load, interaction, and data readiness.
- Capture a baseline when possible using existing browser DevTools, network waterfall, performance traces, and server timings. Record cold/warm cache, dataset size, device/network and relevant concurrency. If unavailable, label observations and hypotheses; never invent timings.
- For a broad audit, read [the 31-point video checklist](references/video-checklist.md). For a focused issue, select the relevant checks only. Do not treat all 31 as mandatory changes.

## 2. Fix the critical path first

Apply the smallest evidenced changes in this order; skip steps already satisfied.

1. **Show useful content first.** Render the existing page shell, headings, navigation and critical content without waiting for optional widgets. Load independent sections progressively. Preserve the current layout; do not rebuild the page to add a loading pattern.
2. **Provide immediate, truthful feedback.** Show a local pending state when an action is accepted by the UI. Use shape-matched skeletons only for expected content during a meaningful wait; reserve space to avoid layout shifts, avoid flicker on fast requests, and respect reduced-motion settings. Keep controls usable where safe. Replace loading states on success, empty results, failure or cancellation; never leave an endless spinner. Keep stale data only when safe, visibly identify it and refresh it.
3. **Avoid unnecessary work.** Deduplicate identical in-flight reads within the same permission/data scope. Debounce remote search/autocomplete; cancel or ignore superseded responses so old results cannot overwrite new results. Fetch only needed fields and one bounded page at a time. Run independent reads concurrently only when bounded and beneficial. Avoid unnecessary re-renders; virtualize long lists only if normal pagination is insufficient.
4. **Reduce critical payload.** Size/compress images appropriately, eagerly load the critical image and defer offscreen images. Reuse existing asset caching and bundling; defer nonessential scripts, split page-specific JavaScript only if useful, and limit font weights. Verify that the first usable screen actually arrives sooner.
5. **Fix actual backend delay.** Inspect API and database timing; remove N+1 reads and excessive fields. Evaluate indexes, scoped cache, timeouts and background jobs only when measurements justify them. If a deeper database, profiling, or deployment change is required, report the evidence and hand off that scoped task to the existing performance-optimization workflow. Do not run a second full audit or install another stack.

## 3. Protect correctness (especially ERP)

- Use optimistic UI only for reversible, low-risk actions with rollback, error feedback and reconciliation. Do not mark an invoice, payment, approval, stock movement or document submission as successful until the server confirms it. Use pending/queued labels and actual job status instead.
- Preserve server validation, permissions, transactions, audit trails, stock/accounting semantics and document lifecycle. Do not bypass permission-aware APIs or fetch more data than authorized. Do not cache private responses across users or roles; define freshness and invalidation.
- Do not retry writes blindly. Guard against double submit and duplicate jobs. Do not move transaction-critical work to a queue just to make the button feel fast. Use after-commit scheduling where appropriate and supported.
- Prefer existing Frappe list views, server-side filters/pagination, asset pipeline, cache and background workers if present. For LAN/offline deployments, do not introduce CDN, cloud fonts, external analytics or new services without an explicit need and approval. Do not modify upstream core or production settings without authorization.
- No fake progress, artificial delays, hidden errors, misleading success messages, unnecessary animations, new dependencies or architecture changes merely to satisfy a checklist. Follow existing UI and accessibility conventions; preserve keyboard focus and announce meaningful status accessibly.

## 4. Verify and stop

- Compare the same flow and workload before/after. Check time to meaningful content, input-to-feedback, request count/payload, and server-confirmed completion. Where available, measure LCP, INP, CLS, long tasks and API p95; label lab vs real-user measurements and don't infer field INP from a single lab run.
- Test cold and warm navigation, slow CPU/network, representative large data, empty/error/timeout states, repeated clicks, rapid search changes, and stale responses where relevant. For business actions also test restricted roles and server rejection. Use existing tests and tools; do not install monitoring infrastructure just to verify a small change.
- Report what changed, which checklist numbers apply, measured before/after results or unmeasured limitations, correctness checks, and any deferred bottleneck. If asked for an audit only, return prioritized findings rather than editing files. Otherwise implement only the approved/requested scope.
- Stop when the agreed critical path is measurably improved or remaining issues are identified as separate work. Do not optimize unrelated modules or chase perfect scores.

## Scope ownership

Own perceived responsiveness and the page's critical loading path. Defer general code cleanup, UX redesign, backend-wide performance, infrastructure and requirements interviewing to the relevant existing workflows only when needed. Do not automatically chain other skills. If invoked with another performance skill, share one baseline, one scope and one verification pass rather than repeating work.
