# APIs: Deep Dive

An API is a contract, and most of the craft is designing a contract that's hard to misuse, easy to evolve, and honest about how it fails. This goes deep on HTTP semantics, the design decisions that matter (idempotency, versioning, pagination, auth), and how to choose between the major API styles. The thread running through all of it: design for the client's failure modes, not just the happy path.

## REST, past the buzzword

REST is a set of constraints, but in day-to-day work the useful parts are concrete:

- **Resources identified by URLs.** Nouns, not verbs. `/users/42/orders`, not `/getUserOrders`. The URL names a thing; the HTTP method says what you're doing to it.
- **HTTP methods that mean what they say.** This is the part people get wrong, and it matters because clients, proxies, and caches rely on these semantics:
  - `GET` is **safe** (no side effects) and **idempotent** (calling it twice changes nothing). Never mutate state in a GET. Caches and crawlers assume GETs are free to repeat.
  - `PUT` and `DELETE` are idempotent: doing them twice has the same effect as once. PUT replaces a resource at a known location; calling it twice with the same body leaves the same result.
  - `POST` is neither safe nor idempotent. It creates or triggers, and calling it twice may create two things. This is exactly why idempotency keys exist.
  - `PATCH` partially updates and is not guaranteed idempotent.

### Status codes carry meaning

Use the real status codes. Returning `200 OK` with `{"error": "not found"}` in the body breaks every client's error handling, because clients check the status code first. The categories:

- **2xx** success. `200` OK, `201` Created (return the new resource or its location), `204` No Content (success, nothing to return).
- **3xx** redirection.
- **4xx** the client's fault. `400` malformed request, `401` not authenticated, `403` authenticated but not allowed, `404` not found, `409` conflict, `422` semantically invalid (officially "Unprocessable Content" since RFC 9110), `429` rate limited.
- **5xx** the server's fault. `500` generic error, `503` unavailable. Never blame the client with a 5xx, and never hide your own 5xx as a 200.

The distinction between `401` and `403` trips people up: 401 means "I don't know who you are," 403 means "I know who you are and you can't do this." And 4xx vs 5xx tells the client whether retrying could possibly help.

## Idempotency: not optional for anything that mutates

Networks retry. A client sends "charge this card," the response times out, the client retries, and now you've charged twice unless you designed against it. The standard solution is an **idempotency key**: the client generates a unique key per logical operation and sends it with the request. The server records which keys it has processed and, on a repeat, returns the original result instead of doing the work again.

Any operation with side effects, payments, resource creation, anything that's expensive to do twice, should have an idempotency story. Even "create order" should consider what happens when it's delivered twice, because at scale, it will be.

The common convention is an `Idempotency-Key` request header, and the IETF is working on standardizing exactly that name. Use it rather than inventing your own. This matters even more now that AI agents call APIs. An agent that isn't sure whether its last call worked will often just try again, so assume retries are the normal case, not the rare one.

## Versioning, because your first design will be wrong

You will need to change the API, and the cardinal rule is **never break existing clients**. Decide your versioning strategy up front:

- **Version in the path** (`/v2/users`): explicit, visible, easy to route. The most common.
- **Version in a header**: keeps URLs clean, less visible, harder to test by hand.
- **Additive-only evolution**: never introduce a version, just add fields and never remove or change existing ones.

What counts as a breaking change is the part to internalize. **Safe**: adding a new optional field, adding a new endpoint, adding a new optional parameter. **Breaking**: removing a field, renaming a field, changing a field's type, making an optional field required, changing default behavior. Breaking changes need a new version and a migration window where both run, plus a deprecation timeline communicated to clients. Treating a rename as harmless is how you take down integrations you didn't know existed.

## Pagination: never return everything

Someone will eventually have a million of whatever you're listing, so never return an unbounded set. Two approaches:

- **Offset pagination** (`?page=3&size=20` or `?offset=40&limit=20`): simple and lets clients jump to any page, but it breaks under churn. If rows are inserted or deleted while a client pages through, they'll see duplicates or skip items, because offset 40 now points somewhere different. It also gets slow on large offsets, since the database must count past all skipped rows.
- **Cursor (keyset) pagination**: the client sends an opaque pointer to where it left off (typically encoding the last item's sort key), and you return the next batch after that point. Stable under inserts and deletes, and fast at any depth because it uses an indexed range scan. The right choice for anything large, real-time, or infinitely scrolled. The tradeoff is you can't jump to an arbitrary page, only forward and back.

## Authentication and authorization

Two different things, and conflating them causes real security holes. **Authentication** is "who are you." **Authorization** is "what are you allowed to do." You can be authenticated (logged in) and still not authorized (not an admin).

The mechanisms you'll meet:

- **Sessions**: the server stores session state and gives the client a cookie holding a session ID. Easy to revoke (delete the session), but requires server-side state, which complicates horizontal scaling.
- **JWT (JSON Web Tokens)**: a signed, self-contained token carrying claims (who you are, what you can do, when it expires). Stateless, so any server can validate it without a lookup, which scales beautifully. Two things to remember and people forget: a JWT is **signed, not encrypted**, so anyone can read its contents, never put secrets in it. And it's **valid until it expires**, so revocation needs a deliberate plan (short lifetimes plus refresh tokens, or a revocation list, which reintroduces the state you were trying to avoid).
- **OAuth 2.0 and 2.1**: a framework for **delegated** access, letting a user grant a third party limited access to their resources without sharing their password. "Sign in with Google" is OAuth. It's about delegation, not authentication per se, which is what OpenID Connect adds on top. OAuth 2.1 is the cleanup of a decade of lessons: PKCE is required for every client, and the implicit and password grants are gone. Even where 2.1 isn't formally final, build to it. If a tutorial tells you to use the implicit flow, it's out of date.
- **Passkeys**: the password replacement that actually caught on. Built on WebAuthn, a passkey is a key pair where the private key never leaves the user's device and the public key sits on your server. Nothing reusable to phish and nothing useful to leak in a breach. All the major platforms support them, and in 2026 offering passkeys is expected for anything consumer facing. Keep a recovery path, because people lose phones.

For authorization, models range from simple role-based access control (RBAC: roles map to permissions) to attribute-based (ABAC: policies over attributes). Whatever you use, check authorization on every request server-side. Hiding a button in the UI is not access control; a client can always call the endpoint directly.

## Rate limiting and abuse

Protect your API from being overwhelmed, intentionally or not. Return `429 Too Many Requests` with a `Retry-After` header so well-behaved clients back off correctly. Common algorithms are the token bucket (allows bursts up to a limit, refills over time) and the sliding window. Communicate limits in response headers so clients can self-regulate rather than blindly hammering and getting blocked. There's an IETF draft standardizing `RateLimit` and `RateLimit-Policy` headers, and following it beats inventing your own `X-` headers.

If you're building on top of LLM APIs, expect limits in more than one unit. Providers typically cap requests per minute and tokens per minute separately, so a few huge prompts can hit the limit while you're nowhere near the request count. Budget for both.

## Error responses that help

Good error design is a feature. Make errors:

- **Consistent in shape** across the whole API, so clients can parse them uniformly. A standard envelope with a machine-readable code, a human-readable message, and optionally a field pointing at what was invalid.
- **Machine-readable**: a stable error code clients can branch on, not just a prose message that might change.
- **Honest about retryability**: the status code and body should make clear whether retrying will help. A `429` or `503` says "try again later"; a `400` says "don't retry, fix the request."

You don't have to design the envelope from scratch. **RFC 9457 (Problem Details for HTTP APIs)**, which replaced RFC 7807 in 2023, defines a standard JSON shape with `type`, `title`, `status`, `detail`, and `instance` fields, plus room for your own. Many frameworks support it out of the box. Use it and clients get a format they may already know how to parse.

```json
{
  "type": "https://example.com/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Balance is 30.00, transfer requires 50.00.",
  "instance": "/transfers/abc123"
}
```

Never leak internal details (stack traces, SQL, internal hostnames) in error responses. That's both an information disclosure risk and useless to the client.

## Choosing a style: REST vs GraphQL vs gRPC

- **REST** is the default: simple, cacheable, universally understood, great for resource-oriented public APIs.
- **GraphQL** lets clients request exactly the fields they need in one round trip, solving over-fetching and under-fetching, which is powerful for complex frontends with varied data needs. The costs: caching is harder (it's mostly POSTs to one endpoint), you must guard against expensive nested queries, and the server is more complex. Watch for N+1 query problems in resolvers.
- **gRPC** uses Protocol Buffers over HTTP/2 for fast, strongly-typed, binary communication. Excellent for internal service-to-service calls where performance and contracts matter, and for streaming. Less friendly for public browser-facing APIs.

The reasonable default: REST for public and external APIs, gRPC for internal high-performance service meshes, GraphQL when you have many clients with divergent data needs hitting a complex graph of data.

Underneath all of these, the transport keeps moving. **HTTP/3**, which runs over QUIC on UDP instead of TCP, is now supported by every major browser and CDN and carries a big share of web traffic. You mostly get it for free from your CDN or load balancer. It helps most on flaky mobile networks, because a lost packet no longer stalls every stream on the connection.

## APIs for AI agents

The newest client of your API might not be a person or a frontend. It might be an AI agent. The **Model Context Protocol (MCP)**, introduced by Anthropic in late 2024 and now supported across the major AI tools, has become the common way to expose tools and data to agents. Plenty of teams in 2026 ship an MCP server next to their REST API.

Whether you use MCP or not, designing for agents mostly means doing the fundamentals well, because agents are unforgiving readers:

- **Descriptions matter.** An agent decides which endpoint to call from its name and description. Vague docs mean wrong calls.
- **Errors must be actionable.** "Invalid request" leaves an agent stuck. "Field `start_date` must be ISO 8601, got `11/28/2026`" lets it fix itself and retry.
- **Idempotency is mandatory.** Agents retry a lot.
- **Scope the permissions tightly.** Give an agent a token that can do exactly what the task needs. Treat anything it sends as untrusted input, because the agent itself may have been steered by text it read somewhere else (prompt injection).
- **Paginate and bound everything.** An agent will happily request every record and blow through its context window or your database.

## Webhooks: APIs in reverse

When the client needs to know about events rather than polling for them, webhooks push the event to a URL the client registers. The design concerns flip: you're now a client of their endpoint, so you need retries with backoff for when their endpoint is down, signatures so they can verify the call really came from you, and idempotency on their side because you'll sometimes deliver twice. If you build webhooks, document the retry policy and provide signature verification, or you've handed your users a reliability problem.

## The senior checklist for an API

- Do the methods and status codes mean what they say?
- Is every mutating operation safe to retry, via idempotency where needed?
- Can I add a field without breaking anyone, and do I know what changes would break them?
- Is every list endpoint paginated and bounded?
- Is authorization checked server-side on every request, separately from authentication?
- Are errors consistent, machine-readable, and honest about retryability?
- Is it documented well enough that someone can integrate without asking me?
- Could an AI agent use it correctly from the docs and error messages alone, and is its access scoped to only what it needs?

An elegant internal design means nothing if clients can't call it correctly. The contract is the product.
