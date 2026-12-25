---
"astro-sst": patch
---

Fix the build on Astro 6 and 7: `applyPolyfills` is no longer exported by `astro/app/node`, so call it only where it exists
