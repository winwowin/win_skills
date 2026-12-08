# Source video: 31 performance techniques

Source: user-provided video `266985.mp4` (approximately 86 seconds), associated with https://www.instagram.com/reel/DfMYnLZyQOE/ . All 31 numbered on-screen recommendations were inspected in the uploaded video. The list below paraphrases the visible recommendations in their original order. The application column is additional engineering guidance for this skill, not a claim made by the video creator. The advertised separate app-performance toolkit was not supplied and is not included.

Use only relevant techniques after inspecting the page and baseline. Priorities depend on the observed bottleneck, not the order in the video.

| # | Recommendation from video (paraphrased) | Application and guardrail (added guidance) |
|---:|---|---|
| 1 | Skeleton loading screens | Use content-shaped placeholders only for meaningful waits; reserve dimensions and resolve to success, empty or error. Keep already usable sections visible. |
| 2 | WebP or AVIF images | Resize and encode appropriate raster assets; preserve necessary quality, compatibility and original source files. |
| 3 | Eliminate duplicate API requests | Share identical in-flight reads within the same identity and parameter scope; avoid conflating distinct writes. |
| 4 | Debounce search and autocomplete | Reduce remote calls; cancel or discard superseded results. Do not delay local input feedback. |
| 5 | Paginated API results | Filter and page on the server; keep stable ordering, bounded response size, permission checks and accurate totals. |
| 6 | CDN for static assets | Consider for geographically distributed public traffic; not a default for LAN or offline ERP. Never expose private assets. |
| 7 | Background queue for slow tasks | Queue genuinely asynchronous work such as exports; report queued/running/completed/failed status. Preserve transaction semantics and retry safety. |
| 8 | Fix N+1 queries | Measure query count; batch or join safely while preserving permissions and results. |
| 9 | Brotli or Gzip compression | Check existing web-server compression and actual network benefit; avoid redundant compression of already compressed assets. |
| 10 | Redis caching for frequently read data | Reuse existing cache only for suitable data; define key scope, invalidation and freshness. Do not use stale stock or permission data as authoritative. |
| 11 | Remove unused dependencies | Prove a dependency is unused in the supported build and runtime paths; run tests. Do not remove framework requirements. |
| 12 | Timeouts for external APIs | Bound waiting; handle failure and cancellation. Retry safe operations only; no blind repeated writes. |
| 13 | Stream AI output incrementally | Use for AI features only; surface partial text without implying final completion or correctness. |
| 14 | Update interface before server response | Use reversible optimistic UI where safe; pending feedback instead for consequential ERP writes. Reconcile or roll back on server response. |
| 15 | Lazy-load images below the visible area | Do not lazy-load the critical above-the-fold/LCP image; reserve space and avoid layout shifts. |
| 16 | Parallelize independent requests | Only independent calls, with bounded concurrency and cancellation; check contention and total latency. |
| 17 | Index common database queries | Inspect execution plans first; consider write/storage cost and safe schema migration. |
| 18 | Trace slow backend calls with OpenTelemetry | Prefer existing instrumentation first. Add tracing only when evidence warrants; avoid secrets or sensitive business data in telemetry. |
| 19 | Keep app servers near their database | Check network latency and existing placement; do not relocate infrastructure without approval. |
| 20 | Render on the server or at build time | Consider existing SSR/static features for content pages. Do not rebuild ERP Desk or statically generate private, dynamic data. |
| 21 | Load third-party scripts after the page | Defer noncritical scripts without breaking required functionality, consent or security. Avoid adding new third-party calls. |
| 22 | Split JavaScript by page | Use the existing bundler and route boundaries; measure bundle size, waterfall and extra request costs. |
| 23 | Virtualize long lists | Render only needed rows if DOM/rendering is the bottleneck; preserve keyboard navigation, focus, accessibility and selection. Paginate at server too. |
| 24 | Select only needed database columns | Return only permitted fields necessary for the view; retain fields required for business rules and rendering. |
| 25 | Database connection pooling | Inspect existing framework connection management and limits; do not add a new pool blindly. |
| 26 | Avoid unnecessary re-renders | Profile first; remove redundant state updates or listeners. Avoid blanket memoization and duplicate stores. |
| 27 | Browser caching of static files | Reuse versioned asset URLs/cache headers; do not apply shared or long-lived caching to private or changing data. |
| 28 | Load balancing among application instances | Consider only demonstrated saturation and capacity needs; verify session, queue and deployment behavior. Not a page-level default. |
| 29 | Self-host fonts and limit font weights | Reuse locally served, licensed fonts; preserve Thai and other required glyphs. Limit extra weights and check layout stability. |
| 30 | Monitor performance experienced by real users | Use privacy-conscious existing metrics where available; distinguish real-user data from synthetic tests. No external telemetry by default. |
| 31 | Test on slow phones and networks | Test representative weaker devices/CPU/network plus normal desktop/LAN conditions and large data; report reproducible settings. |

## Additional perceived-performance decision rules (not a separate source claim)

- Prefer immediate local acknowledgement and useful content over a full-page loading overlay. If sections are independent, a slow chart should not block a ready list or navigation.
- Prefer no skeleton for very fast requests. For slower requests match layout, avoid excessive motion, and retain accessible status text. Use real progress only when measurable; otherwise use honest indeterminate or queued states.
- A page that feels fast but completes a critical transaction later is not necessarily faster. Measure both user-visible feedback and confirmed completion; do not count a skeleton as meaningful content.
- Use a single existing performance workflow for root-cause profiling and deeper server optimization; do not repeat a global audit if a baseline is already available.
