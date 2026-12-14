# Deploying / Serving Agents over HTTP (Beta)

> **Beta / preview API.** Uses `genkitRouter` from `genkit/beta/http`,
> `actionHandler` from `genkit/http`, and `serve` / `toNodeHandler` from
> `genkit/http/node` (Genkit v2 replaced `@genkit-ai/express`,
> `@genkit-ai/next`, and `@genkit-ai/fetch`). Read [agents.md](agents.md) first.

`genkitRouter` from `genkit/beta/http` serves both flows (`.add(...)`) and
agents (`.addAgent(...)`) using standard Fetch API `Request`/`Response`. Every
route requires an explicit access policy: either a `contextProvider` (per-route
or router default) or `public: true`.

`.addAgent(agent, options)` automatically mounts the paths `remoteAgent` expects
based on the agent's store capabilities, all under the same access policy:

- `POST <basePath>/<name>` — runs a streaming turn (always mounted).
- `POST <basePath>/<name>/getSnapshot` and
  `POST <basePath>/<name>/waitForSnapshot`
  — mounted when the agent has server-managed state (disable with
  `hideGetSnapshot: true` or `hideWaitForSnapshot: true`).
- `POST <basePath>/<name>/abort` — mounted when the agent's store supports abort
  (disable with `hideAbort: true`).

- [Serving multiple agents with genkitRouter](#serving-multiple-agents-with-genkitrouter): Lines 32-61
- [CORS for browser clients](#cors-for-browser-clients): Lines 63-76
- [Mounting in Express and serving a static web UI](#mounting-in-express-and-serving-a-static-web-ui): Lines 78-110
- [Registering agents/flows](#registering-agentsflows): Lines 112-123
- [Other host frameworks](#other-host-frameworks): Lines 125-190

---

## Serving multiple agents with `genkitRouter`

```ts
import { genkitRouter } from 'genkit/beta/http';
import { serve } from 'genkit/http/node';

// Mount flows and agents behind one router (companions auto-mounted per store):
export const api = genkitRouter({ basePath: '/api', cors: true })
  .addAgent(weatherAgent, { public: true })
  .addAgent(branchingAgent, { public: true })
  .addAgent(backgroundAgent, { public: true })
  .add(listWorkspaceFiles, { path: '/workspace/files', public: true });

// Standalone Node / Cloud Run server (defaults to 0.0.0.0:$PORT, fallback 3400):
const server = await serve(api);
process.on('SIGTERM', () => server.close());
```

Pass a router-level `contextProvider` (e.g.
`genkitRouter({ basePath: '/api', contextProvider: bearerAuth })`)
to protect every route by default and override individual routes with
`{ public: true }` or a custom `contextProvider`.

Which companion routes `.addAgent()` mounts:

| Agent capability                                    | `getSnapshot` / `waitForSnapshot` | `abort` |
| --------------------------------------------------- | --------------------------------- | ------- |
| Plain chat (client-managed state, no `store`)       | –                                 | –       |
| Server `store` / [branching](agents-branching.md)   | ✓                                 | –       |
| [Background](agents-background.md) / abortable store | ✓                                | ✓       |

## CORS for browser clients

Pass `cors: true` (or a `CorsOptions` object with `origin`, `credentials`,
`allowedHeaders`, `exposedHeaders`, `maxAge`) to `genkitRouter(...)`. By default
it handles `OPTIONS` preflight requests and exposes `x-genkit-trace-id`,
`x-genkit-span-id`, and `x-genkit-stream-id` so browser `remoteAgent` streaming
works cross-origin:

```ts
const api = genkitRouter({
  basePath: '/api',
  cors: { origin: 'http://localhost:5173' },
}).addAgent(weatherAgent, { public: true });
```

## Mounting in Express and serving a static web UI

Use `toNodeHandler` from `genkit/http/node` to mount a `genkitRouter` or single
`actionHandler` inside Express (`express.json()` is optional—if present,
`toNodeHandler` reuses `req.body`; unmatched `/api/*` paths fall through to
`next()`). Omit `basePath` on the router when Express strips `/api` via
`app.use('/api', ...)`:

```ts
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import express from 'express';
import { genkitRouter } from 'genkit/beta/http';
import { toNodeHandler } from 'genkit/http/node';

const api = genkitRouter({ cors: true }).addAgent(weatherAgent, {
  public: true,
});

const app = express();
app.use('/api', toNodeHandler(api));

const webDist = join(__dirname, '..', 'web', 'dist');
if (existsSync(webDist)) {
  app.use(express.static(webDist));
  // SPA fallback - send index.html for any non-API GET request.
  app.get(/^\/(?!api\/).*/, (_req, res) => {
    res.sendFile(join(webDist, 'index.html'));
  });
}

app.listen(process.env.PORT ? parseInt(process.env.PORT) : 8080);
```

## Registering agents/flows

Agents and flows must be imported so they register with Genkit. Side-effect
imports work, but explicitly referencing them makes the available actions clear:

```ts
import { weatherAgent } from './weather-agent.js';
import { backgroundAgent } from './background-agent.js';

// Force-reference so the modules' top-level defineAgent/defineFlow run.
void [weatherAgent, backgroundAgent];
```

## Other host frameworks

`genkit/http` uses only the standard Web Fetch API (`Request` / `Response`), so
`actionHandler` and `api.fetch` work directly in Next.js, Hono, Bun, Deno,
Cloudflare Workers, and edge runtimes.

### Next.js App Router (`genkit/http`)

`actionHandler` returns a `(request: Request) => Promise<Response>` handler
directly compatible with Next.js App Router route files:

```ts
// app/api/weatherAgent/route.ts
import { actionHandler } from 'genkit/http';
import { weatherAgent } from '@/lib/agents';

export const POST = actionHandler(weatherAgent, { public: true });

// app/api/weatherAgent/getSnapshot/route.ts
export const POST = actionHandler(weatherAgent.getSnapshotDataAction, {
  public: true,
});
```

Or mount a whole `genkitRouter({ basePath: '/api' })` in a catch-all route
`app/api/[...genkit]/route.ts` with
`export const POST = api.fetch; export const OPTIONS = api.fetch;`.

### Web Fetch / Hono / Bun / Deno (`genkit/http` & `genkit/beta/http`)

```ts
import { genkitRouter } from 'genkit/beta/http';
import { Hono } from 'hono';
import { weatherAgent } from './agents.js';

const api = genkitRouter().addAgent(weatherAgent, { public: true });

const app = new Hono();
app.mount('/api', api.fetch);
```

### Fastify (`@genkit-ai/fastify`)

`@genkit-ai/fastify` is a thin adapter over `genkit/http`. Pass a router (with
`basePath` matching the wildcard prefix) or a single action with access options:

```ts
import Fastify from 'fastify';
import { fastifyHandler } from '@genkit-ai/fastify';
import { genkitRouter } from 'genkit/beta/http';
import { weatherAgent } from './agents.js';

const api = genkitRouter({ basePath: '/api' }).addAgent(weatherAgent, {
  public: true,
});

const app = Fastify();
app.all('/api/*', fastifyHandler(api));
// Or a single action:
// app.post('/api/weatherAgent', fastifyHandler(weatherAgent, { public: true }));
await app.listen({ port: 8080 });
```

> The `@genkit-ai/vercel-ai` plugin additionally offers a `GenkitChatTransport`
> for the Vercel AI SDK's `useChat`, which tracks the `chatId → snapshotId`
> mapping for you (no client `SessionStore` needed).
