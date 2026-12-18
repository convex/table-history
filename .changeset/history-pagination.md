---
"@convex-dev/table-history": patch
---

History queries and cleanup now use Convex’s built-in pagination. To register
Table History with `convex-test` and get its typed component API, import
`register` from `@convex-dev/table-history/test` and call `register(t)`. (#41)
