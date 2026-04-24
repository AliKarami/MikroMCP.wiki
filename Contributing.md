# Contributing

Contributions are welcome. The project is young — there's a lot of surface area to cover.

## Adding a Tool

1. Create a file in `src/domain/tools/` (or add to an existing one).
2. Define the tool using the `ToolDefinition` interface from `tool-definition.ts`.
3. Export it and add it to the `allTools` array in `src/domain/tools/index.ts`.
4. Add unit tests in `test/unit/`.

A minimal tool skeleton:

```typescript
import { z } from "zod";
import type { ToolDefinition, ToolContext, ToolResult } from "./tool-definition.js";

const inputSchema = z.object({
  routerId: z.string().describe("Target router identifier"),
  // ... your params
}).strict();

const myTool: ToolDefinition = {
  name: "my_tool",
  title: "My Tool",
  description: "What this tool does for the AI.",
  inputSchema,
  annotations: {
    readOnlyHint: true,       // true = auto-retry enabled
    destructiveHint: false,   // true = requires extra caution
    idempotentHint: true,
    openWorldHint: false,
  },
  async handler(params, context: ToolContext): Promise<ToolResult> {
    const parsed = inputSchema.parse(params);
    const data = await context.routerClient.get("your/ros/path");
    return {
      content: "Human-readable summary",
      structuredContent: { routerId: context.routerId, data },
    };
  },
};

export const myTools: ToolDefinition[] = [myTool];
```

## Guidelines

- **Idempotency first** — write tools must check for existing state before acting.
- **Always support `dryRun`** on write tools.
- **Never log credentials** — they pass through `secrets.ts` and must stay there.
- **Enrich errors** — use `enrichError()` or throw `MikroMCPError` with a `recoverability` block.
- **Keep handlers focused** — adapter concerns (HTTP, retry) belong in `src/adapter/`, not in tool handlers.
- Match the existing code style; run `npm run format` and `npm run lint` before opening a PR.

## Pull Request Checklist

- [ ] `npm run typecheck` passes
- [ ] `npm run lint` passes
- [ ] `npm test` passes
- [ ] New tool documented in the [Available Tools](Available-Tools) wiki page
- [ ] Dry-run mode included (write tools)
- [ ] Idempotency check included (write tools)
