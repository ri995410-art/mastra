---
'@mastra/core': patch
---

Fixed `getWebRequest()` so `SimpleAuth`'s `authorizeUser` callback can pass its request through. The documented authorization example now type-checks. (#32512)
