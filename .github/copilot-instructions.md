# Copilot Instructions — mastra-astro

Short, actionable guidance to help AI coding assistants be productive in this repository.

## Quick start 📦
- Use pnpm (repo uses a pnpm workspace).
  - Install: `pnpm install`
  - Dev: `pnpm dev` (starts Astro dev server; API routes served by `@astrojs/node` adapter)
  - Build: `pnpm build` / `pnpm preview`

## Big picture / architecture 🔭
- This is an **Astro** site with React components (see `src/pages/` and `src/components/`).
- Core app-specific logic lives under `src/mastra/`:
  - `src/mastra/index.ts` — constructs and exports the Mastra instance (`mastra`) used by API routes and workflows.
  - `src/mastra/agents/*` — Agent definitions (e.g., `weather-agent.ts`). Agents define `id`, `instructions`, `model`, `tools`, and `memory`.
  - `src/mastra/tools/*` — Tools created with `createTool` and Zod input/output schemas (e.g., `weather-tool.ts`).
  - `src/mastra/workflows/*` — Workflows made of steps via `createStep` / `createWorkflow` and committed with `.commit()`.
- UI & chat integration:
  - Frontend chat UI: `src/components/chat.tsx` uses `@ai-sdk/react`'s `useChat` and `DefaultChatTransport` which calls `/api/chat`.
  - UI components for messages/tools live in `src/components/ai-elements/` and expect message `parts` of types `text` and `tool-*`.
- API endpoints:
  - `src/pages/api/chat.ts` — handles chat streaming with `handleChatStream` from `@mastra/ai-sdk` and responds with `createUIMessageStreamResponse` (POST) and a GET to fetch memory recall.

## Conventions & patterns ✅
- Mastra is instantiated as a singleton and exported from `src/mastra/index.ts`. Use `mastra.getAgentById('...')` to access agents.
- Tools & Steps MUST declare Zod `inputSchema` and `outputSchema` for runtime validation (see `weather-tool.ts` and `weather-workflow.ts`).
- Workflows are declared with `createWorkflow(...).then(step).then(step).commit()` and use `createStep` with `execute` async functions that return typed output.
- Agents use `model` strings (e.g., `google/gemini-2.5-pro`) — ensure runtime credentials for chosen model provider are configured outside this repo (follow Mastra provider docs).
- Persistence: default `LibSQLStore` is configured with `url: ":memory:"`. To persist data change to a file DB (comment in `src/mastra/index.ts`).
- Streaming: APIs that stream UI messages should use `handleChatStream({ mastra, agentId, params })` and return `createUIMessageStreamResponse({ stream })` to keep the frontend happy.
- Memory usage: `pages/api/chat.ts` shows a pattern for scoping memory by `thread` and `resource` IDs. Reuse this pattern for threaded conversations.

## Troubleshooting & debugging 🔧
- If data doesn't persist between restarts, check `src/mastra/index.ts` storage config (currently in-memory).
- If models fail, confirm provider credentials and that the `model` string is valid for your configured provider.
- Use MSW (`msw` is in deps) for mocking external APIs in local tests or storybook scenarios.
- For local Mastra docs server, `.vscode/mcp.json` contains an npx command for `@mastra/mcp-docs-server@beta`.

## Concrete examples (copyable snippets) ✂️
- Tool (input/output schemas + execute):

```ts
// src/mastra/tools/weather-tool.ts
createTool({
  id: 'get-weather',
  inputSchema: z.object({ location: z.string() }),
  outputSchema: z.object({ temperature: z.number() }),
  execute: async ({ location }) => { /* fetch Open-Meteo */ },
});
```

- Workflow step using Mastra agent stream:

```ts
const planActivities = createStep({
  id: 'plan-activities',
  inputSchema: forecastSchema,
  execute: async ({ inputData, mastra }) => {
    const agent = mastra?.getAgent('weatherAgent');
    const response = await agent.stream([{ role: 'user', content: prompt }]);
    for await (const chunk of response.textStream) { /* accumulate */ }
  }
});
```

- Frontend -> backend chat transport:

```tsx
useChat({ transport: new DefaultChatTransport({ api: '/api/chat' }) })
```

## What not to change lightly ⚠️
- Changing `LibSQLStore` storage settings affects memory, observability, and persisted conversations.
- `agent.id` and `workflow.id` are referenced by runtime code (`handleChatStream`, Mastra lookups). Renaming requires updating all callers.

---

If anything here is unclear or you'd like more examples (e.g., how to add an agent or a test harness for tools), tell me which area to expand and I will iterate. ✨
