---
"@ai-sdk/anthropic": patch
---

Add `supportsDeferredResults: true` to web_search and webFetch provider tools to fix error when used alongside client-executed tools in multi-step agentic loops.
