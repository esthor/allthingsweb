# Trial a read-only WebMCP tool on event detail pages

## Why

A visitor with an event page open can ask a browser agent about its dates, venue or recording. The agent can get a structured answer scoped to the current page, and the visitor can use the existing links to continue to Luma or a recording.

## Change

- Start from `main` after the [public event MCP catalog](public-event-mcp.md) lands. Reuse its allowlisted public event summary in the [event details loader](../../../website/app/modules/event-details/loader.sever.ts) and [dynamic slug route](../../../website/app/routes/$slug.tsx). Start with the dynamic route. The archive pages with dedicated route modules can follow once there is trial feedback.
- Behind a default-off trial flag, register `get_current_event` with a no-argument schema on `document.modelContext`. Register after hydration in a secure context and only when the API is present and the loader has a published summary. The callback returns that summary for the current route with the canonical page and optional public Luma and recording links. It has no page mutations or external requests.
- Follow the trial API’s cleanup mechanism. Remove the registration on route change, unmount or disablement, and bind the callback lifetime to the current event. Account for React Strict Mode and transitions between slugs within the same route. Keep the regular page buttons, Luma handoff and SSR rendering available. Keep registration in the page’s own origin.

## Tests

- With a stub for `document.modelContext`, cover a published route, missing API, insecure context, disabled flag, draft event, cleanup, Strict Mode remount, and navigation between two event slugs. Verify that only the current published summary is returned and a retained callback cannot return the previous event.
- Run `make check` and `make build`. In CI or a trial-capable test environment, verify tool discovery and invocation after hydration in Chrome or Edge with the trial enabled, cleanup after client-side navigation, absence of registration on drafts, and normal event links with the API unavailable. Record browser version, trial setup, and agent surface before enabling the pilot. Leave browser runs to CI when working in a delegated sandbox.

## Process

Branch from `main` as `pop/event-page-webmcp` once the public summary is available. Commit with a message that explains the route-scoped event tool and its purpose. Open a PR against `main` with the compatibility results and trial flag instructions. Keep the trial disabled by default.
