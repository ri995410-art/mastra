---
'@mastra/server': patch
---

Fixed Studio dropping a custom gateway when it reads or saves an agent's model list. A model such as `example-gateway/example-provider/example-model` stays on that gateway after a reload, instead of falling back to the default gateway.
