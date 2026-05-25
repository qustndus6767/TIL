# Frontend Performance

Notes and utilities focused on measurable, production-proven optimizations.

## Files

### [`performance-utils.ts`](./performance-utils.ts)

Six TypeScript utilities, each tied to a real performance problem:

| Utility | Problem it solves | Key metric |
|---------|-------------------|------------|
| `memoize` | Re-computing expensive pure functions on every render | CPU time |
| `debounce` | Firing API calls on every keystroke | Network requests |
| `createIntersectionObserver` | N observer instances for N elements | Memory |
| `processInChunks` | Long tasks blocking main thread | TBT / INP |
| `preloadImages` | Uncontrolled preload concurrency racing critical requests | LCP |
| `measurePerformance` | Unpaired `performance.mark()` calls | Observability |

## Key Concepts

**Core Web Vitals targets (2024):**
- LCP < 2.5s (Largest Contentful Paint)
- INP < 200ms (Interaction to Next Paint — replaced FID)
- CLS < 0.1 (Cumulative Layout Shift)

**The non-obvious thing about INP:**
INP measures *all* interactions over the page lifetime, not just the first one. A slow click handler on a rarely-used button still tanks your score if a user happens to click it during a lab test.

`processInChunks` directly addresses this by keeping each task under one animation frame (~16 ms at 60 fps).
