# Agent protocol opportunities for All Things Web

December 11, 2026 · Proposal for allthings.dev

Start with a public, read-only MCP event catalog. Follow it with a WebMCP trial on the event detail page. The catalog lets an assistant look up an event without an open tab. The page trial lets a browser agent answer questions about the event the visitor already has open. Both can use the same allowlisted event summary. Keep registration and waitlist handoffs on Luma.

Protocol status and documented support come from the supplied December 11 research brief (esthor/research#384, draft pending independent review). Treat host names as candidates to verify against the required revision, extension, and delivery mode before launch. Effort is relative to this SSR app. S is a contained change, M spans app boundaries or requires host integration, and L adds durable infrastructure or a separately operated service.

## Ranked opportunities

### 1. MCP core · Public event catalog · M

**Value.** Assistants can answer “What’s coming up?” and “Where’s the recording for this meetup?” with structured results and canonical links. Pilot two read-only tools for upcoming events and detail by slug. The existing RSS feed already serves readers following announcements.

**Repository evidence.** [The landing route](../../website/app/routes/_index.tsx) reads upcoming and past events and displays a featured event. [The detail route](../../website/app/routes/$slug.tsx) provides the single-event entry point. [The RSS route](../../website/app/routes/rss.ts) lists published events using `getEvents`. [The PocketBase client](../../website/app/modules/pocketbase/api.server.ts) uses server-side admin authentication, and past-list and expanded slug reads lack a draft filter. [The Express entry point](../../website/server/index.ts) provides a place to mount a Streamable HTTP endpoint ahead of the Remix catch-all.

**Dependencies and risks.** Filter for published records at the data boundary and return an allowlist with title, dates, short location, canonical page, and eligible public links. Expanded records contain fields outside this contract, including speaker email. Keep the endpoint independent of Luma guest lookups and the homepage photo assembly. Confirm a compatible server library and host before rollout, and bound result size, requests, and backend work. Preserve RSS and page URLs so existing consumers can keep using them.

**Maturity and support.** The research identifies 2026-07-28 as the current core revision. It uses JSON-RPC over stdio or Streamable HTTP, with request metadata and `server/discover`. The 2025-11-25 era uses an initialization handshake. The research identifies Inspector and Claude Code v2 and points to Codex and VS Code capability documentation. Verify actual remote transport and revision support for the pilot host.

[Delegate brief](agent-protocols-2026-12/public-event-mcp.md)

### 2. WebMCP · Read the event on the open page · S

**Value.** A browser agent can answer questions about the current event or find its recording or Luma link through a named, structured tool. The visitor can follow those same links directly.

**Repository evidence.** [The dynamic detail route](../../website/app/routes/$slug.tsx) consumes the [event details loader](../../website/app/modules/event-details/loader.sever.ts). [The detail components](../../website/app/modules/event-details/components.tsx) render the recording and Luma buttons and show whether an event is a draft, past, or at capacity. [The Remix client entry](../../website/app/entry.client.tsx) hydrates the app, making route-scoped registration after hydration feasible.

**Dependencies and risks.** Reuse the allowlisted summary from rank 1 and gate the trial. Register only for the current published event on the dynamic route and unregister on navigation. Require a secure context and API feature detection. Preserve the page origin boundary and keep the callback read-only. Check that stale callbacks cannot return data from the previous route.

**Maturity and support.** WebMCP is a Community Group draft with Chrome and Edge trials. The research lists Opera AI and ChatGPT Desktop and records Mozilla as neutral and WebKit as opposed. The pilot targets `document.modelContext`. The research says Chrome removed the older `navigator.modelContext` in 152.

[Delegate brief](agent-protocols-2026-12/event-page-webmcp.md)

### 3. MCP Apps · Upcoming event cards in the host · M

**Value.** When a host supports the extension, it can render the catalog as a compact list or card view with dates, locations, and links to compare events in the conversation.

**Repository evidence.** [The event carousel](../../website/app/modules/event-carousel/components.tsx) already establishes the site’s event card fields. [The detail components](../../website/app/modules/event-details/components.tsx) provide the existing link labels and Luma handoff.

**Dependencies and risks.** Build on rank 1 and verify that plain structured results meet the discovery need before investing in UI. Attach a small `ui://` HTML resource to the list tool. Use the host’s bridge and sandbox, render event content as text, and mediate external links through the host. Test keyboard access and the plain structured result when a host cannot render the app.

**Maturity and support.** Stable extension. The research lists Claude web and Desktop, ChatGPT, VS Code, Cursor and Goose among supporting hosts. The host loads the UI resource in a sandboxed iframe and uses JSON-RPC over `postMessage`; CSP and host policy govern access.

### 4. MCP core subscriptions · Refresh a live catalog view · M

**Value.** A connected client watching an upcoming-events resource can refetch when a published listing changes. This becomes useful once a client keeps the catalog open or caches it across requests.

**Repository evidence.** [The sitemap route](../../website/app/routes/sitemap[.xml].ts) uses event update timestamps. [The PocketBase client](../../website/app/modules/pocketbase/api.server.ts) already enumerates published events, and [the cache](../../website/app/modules/cache.tsx) is an in-process LRU. [The PocketBase entry point](../../pocketbase/main.go) starts PocketBase with no site-specific change handler wired there.

**Dependencies and risks.** Add an explicit catalog resource and a shared change detector before subscribing. Compare published snapshots to account for edits, unpublishing, deletion, or an event ending. Invalidate the resource cache before notifying, coalesce bursts, and test reconnects and multi-instance behavior. Notifications tell the host to refetch.

**Maturity and support.** Core `subscriptions/listen` is specified for opt-in catalog and resource invalidations over the core transports. The research lists Inspector and Claude Code v2 for core subscriptions. Request progress is correlated to a call and serves a separate purpose.

### 5. MCP Events extension · Wake an organizer review for a published change · L

**Value.** A host can wake an organizer review workflow when an upcoming event is published or its date, venue label, or public link changes. The review can catch stale descriptions and links before an organizer shares them.

**Repository evidence.** [The RSS route](../../website/app/routes/rss.ts) announces events using creation dates. [The sitemap route](../../website/app/routes/sitemap[.xml].ts) exposes modification timestamps. [The detail loader](../../website/app/modules/event-details/loader.sever.ts) reads cached event data and obtains a capacity count from [the Luma client](../../website/app/modules/luma/api.server.ts). These files provide a read path. An event producer and delivery store would be new.

**Dependencies and risks.** Start only when an organizer workflow and compatible host are identified. Derive a named event from committed changes to the published projection, with a stable event ID, cursor, retention and gap recovery. Start with polling to validate value. If callbacks are needed, authenticate subscription and delivery, verify signatures and replay windows, and deduplicate deliveries before waking a review. Send public-field changes only and keep the result as a review item.

**Maturity and support.** SEP-3415 is Final and the Events extension is Beta. The research describes polling, streaming and signed HTTPS callbacks and identifies ChatGPT webhook and OpenCode push support. Check the host’s delivery mode before selecting one.

### 6. Agent Client Protocol · Coding-agent workflow for event page changes · S

**Value.** A maintainer using a compatible editor can hand a coding agent a site change, review the diff in the editor, and run the existing checks locally. Try it on one archived event page maintenance task if a maintainer requests that workflow.

**Repository evidence.** [The hand-authored hackathon route](../../website/app/routes/2024-10-05-hackathon-at-sentry.tsx) is a concrete editing surface. [The README](../../README.md) and [Makefile](../../Makefile) define the Bun setup and checks the agent would use.

**Dependencies and risks.** Use a compatible editor and agent adapter, a clean worktree, and fixtures for data-dependent edits. The editor can mediate file and terminal requests, and the subprocess retains its OS permissions. Keep the setup local to the maintainer workflow.

**Maturity and support.** Agent Client Protocol has a v1 specification for bidirectional JSON-RPC over stdio. The research lists Zed and JetBrains IDEs and agents or adapters including OpenCode, Junie and the Codex adapter. An editor can pass MCP server configuration to the agent.

### 7. A2A · Delegate public event link review to an independent agent · L

**Value.** If the site team already operates a separate review agent, an organizer workflow could send it a published event URL and get back a review artifact covering the canonical page, recording, and registration links. Defer until an independently operated agent or cross-service ownership makes this handoff worthwhile.

**Repository evidence.** [The detail components](../../website/app/modules/event-details/components.tsx) render Luma and recording links. [The short-link route](../../website/app/routes/r_.$id.ts) resolves stored links and returns a redirect. [Website CI](../../.github/workflows/website.yaml) runs formatting and build with a placeholder test step, so there is no existing event-link review integration to reuse.

**Dependencies and risks.** Requires a separate agent, Agent Card discovery, service identity, authorization, timeout and artifact handling. Send public URLs only and return findings to a maintainer for review.

**Maturity and support.** The historical BeeAI Agent Communication Protocol used REST/HTTP and merged into A2A. BeeAI Framework offers an A2A adapter. For this workflow, evaluate A2A’s Agent Card, message, task and artifact flow.
