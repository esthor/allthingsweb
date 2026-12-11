# Pilot a read-only MCP catalog for public events

## Why

An assistant should be able to find the next All Things Web event or resolve a meetup and its recording from a slug. The published PocketBase catalog and canonical event URLs already provide the data.

## Change

- Add a small server-side published-event read service in the Remix app. Use the published list read in [the PocketBase client](../../../website/app/modules/pocketbase/api.server.ts) and add a slug lookup constrained to published records with parameterized filtering. Reuse the site's end-time rule for upcoming events, include in-progress events, and sort by start time with a stable tiebreaker.
- Define an allowlisted public summary and output schema with slug, title, tagline, ISO start and end, short location, canonical event URL, and optional validated HTTPS Luma and recording links. Derive canonical URLs from the configured site origin. Keep unpublished records, contact fields, street addresses, internal identifiers, raw relations, and guest data out of the result.
- Mount a read-only Streamable HTTP `/mcp` endpoint in [the Express entry point](../../../website/server/index.ts), ahead of the Remix handler. Expose `list_upcoming_events` with a default of 10 items and a maximum of 25, and `get_event` with a validated slug. Return the same generic missing result for unknown and unpublished slugs. Provide a short text result alongside the schema-checked structured output.
- Before selecting a library, verify Bun compatibility and the advertised 2026-07-28 discovery and request flow against Inspector and one intended remote host. Record the tested revisions. If the library or pilot host cannot support the current revision, report the compatibility gap before deciding on an older-revision pilot.
- Gate deployment with an explicit server-side opt-in. Validate origin per transport requirements, enforce request limits and bounded backend work, and reuse public results where caching fits. Hosts should be able to use the pilot without website session credentials. Keep all mutations and the Luma guest API outside the endpoint. Continue using regular pages and RSS for existing readers.

## Tests

- Use Bun tests with fixtures for ordering and the end-time boundary, empty results, list-limit validation, invalid slugs, unknown events, unpublished past and upcoming events, partial optional fields, link validation, and exclusion of private fields. Use synthetic data and assert that no Luma guest lookup runs.
- Exercise the HTTP entry point with a supported client and verify discovery, tool listing, both calls, schema validation, invalid Origin handling, disabled-endpoint behavior, and failure responses. Use a fixture-backed environment and record the exact host and revision verified.
- Run `make check` and `make build`. Verify the homepage, event detail and RSS entry points with fixture-backed HTTP requests.

## Process

Branch from `main` as `pop/public-event-mcp`. Commit with a message that explains the public catalog and why it helps event discovery. Open a PR against `main` with the schema, client compatibility results, and opt-in deployment instructions. Leave activation for a separate deployment decision.
