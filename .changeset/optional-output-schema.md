---
"trpc-to-mcp": minor
---

Add an `outputSchema` option to `registerTrpcTools` and `createMcpServer`. Pass `{ outputSchema: false }` to register tools without an advertised `outputSchema` and return results as text content only, which keeps large output schemas out of `tools/list`. `meta.mcp.outputSchema` overrides the option per procedure. The default is unchanged.
