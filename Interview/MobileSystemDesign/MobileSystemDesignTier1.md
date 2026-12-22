# Mobile System Design — Tier 1 (Base)

Dec 7, 2026 · @Imran Hossain

## How to study this doc

Tier 1 is the base of the pyramid: the 40 mobile system design questions asked in almost every iOS system design round. Learn these before Tier 2 (real-time in depth, video, SDK design, more design prompts) and Tier 3 (collaborative editing, end-to-end encryption, cross-platform choices, lead-level scenarios).

**Every question is a study card**

1. **Answer first:** the 20–30 second answer. Say it before anything else.
2. **Remember:** a one-line hook that brings the idea back.
3. **Key points:** what proves you have really built it.
4. **Folded parts:** tap to open code, an example or a follow-up question. Answer the follow-up out loud first, then open it to check.

**A 5-day study plan**

| Day | Questions | Must-know first |
| --- | --- | --- |
| 1 | Q1–Q13: the framework, APIs and networking | Q2, Q5, Q8, Q12 |
| 2 | Q14–Q21: caching, persistence and offline sync | Q14, Q16, Q18, Q19 |
| 3 | Q22–Q32: push, background work, media, security, performance, release | Q22, Q24, Q25, Q27 |
| 4 | Q33–Q40: the classic designs and the follow-ups | Q33, Q34, Q37 |
| 5 | Cheat sheet and mock interview (Section 8) | Run Q33 or Q34 end to end in 45 minutes |

**Answer any design question in 5 steps (RADIO)**

1. **Requirements:** what's in and out, scale, offline, freshness.
2. **Architecture:** the client boxes and how they talk to the backend.
3. **Data model:** the key entities and what lives on the device.
4. **Interface:** endpoints, the real-time channel, pagination.
5. **Optimizations:** deep dives on offline, performance, security and failure.

<details>
<summary>Example: "Design a photo feed" in 5 steps</summary>

"A feed of photo posts with likes, readable offline, tens of millions of users. The screen observes a local database, a repository fills it from a cursor-paginated API, and images go through a pipeline. Posts, users and feed order are stored on the device. The API is `GET /feed?cursor=` plus idempotent `PUT` and `DELETE` for likes. For deep dives I'd offer image prefetch and downsampling, optimistic likes, and a 'new posts' pill."

</details>

**Code baseline:** Swift 6, iOS 17+ (iOS 26 APIs called out), Swift Testing (`@Test`, `#expect`). Snippets are whiteboard sketches, not full apps.

## 1. The interview and your framework

### Q1. What is a mobile system design interview, and how is it different from a backend one?

**Answer first:** You design one app or feature end to end, with the focus on the client: its architecture, data flow, networking, caching, offline behaviour, performance and the API it needs. A backend round is about servers, sharding and load balancers. A mobile round is about device constraints: bad networks, limited battery and memory, an app the OS can kill at any moment, and old app versions that stay installed for months.

**Remember:** *Backend rounds fight scale; mobile rounds fight the device, the network and old app versions.*

**Key points**

| Topic | Backend round | Mobile round |
| --- | --- | --- |
| Scale | Queries per second, sharding, replication | Requests per device, thundering herd after a push, CDN for media |
| Storage | Database choice, partitioning | Local database, cache budgets, schema migrations, eviction |
| Failure | Node failure, failover | Offline, flaky network, app killed mid-upload |
| Deploys | Continuous, instant rollback | App Review, phased release, old versions, kill switches |
| Latency | p99 server time | Time to first content, perceived speed |

- You still sketch the backend at box level (API gateway or BFF, services, CDN, push provider) and design the API contract the app needs.

<details>
<summary>Follow-up: "How deep do you go into the backend?"</summary>

Only as deep as the client design needs: endpoints, the real-time channel, the CDN and push. Say it out loud: "I'll assume a feed service with fan-out and a CDN for media, and focus on the client unless you want more on the server."

</details>

### Q2. How do you structure a 45-minute answer?

**Answer first:** I use the same order every time so I never run out of time: requirements, high-level client architecture, data model, API, deep dives, then a short wrap-up. A common name for it is **RADIO**: Requirements, Architecture, Data model, Interface, Optimizations.

**Remember:** *RADIO, on the clock.*

**Key points**

| Step | Minutes (of \~45) | What you do |
| --- | --- | --- |
| 1. Requirements | 5–8 | Functional and non-functional requirements, scope, scale |
| 2. Architecture | 8–10 | Client components and how they talk to the backend |
| 3. Data model | 5 | Key entities, local schema, what's cached |
| 4. Interface (API) | 5–8 | Endpoints, real-time channel, payloads, pagination |
| 5. Deep dives | \~15 | Offline, sync, performance, security, edge cases |
| 6. Wrap-up | 2–3 | Summary, risks, what you'd monitor and build next |

- Offer the deep dives instead of guessing: "I could go deeper into offline sync or into image loading. Which is more useful to you?"
- Wrap up with one sentence on the architecture, the two riskiest parts, how you'd ship it (feature flag, phased release) and the three metrics you'd watch.

<details>
<summary>Example: an opening you can say almost word for word</summary>

"Before I draw anything, I'd like five minutes on requirements: what's in scope, roughly how many users, whether it must work offline, and how fresh the data needs to be. Then I'll sketch the client architecture, define the API and local data model, and spend the rest on whichever deep dives you care about most."

</details>

<details>
<summary>Follow-up: "What if the interviewer jumps straight to a deep dive?"</summary>

Follow them. State your assumptions in one sentence first so the deep dive has a frame, then return to the outline when it's done.

</details>

### Q3. What clarifying questions do you ask?

**Answer first:** Scope, scale, offline, freshness and constraints. I write the answers in a small box on the board and point back to them every time I justify a decision.

**Remember:** *Ask, write it in a box, point back to the box.*

**Key points**

- **Scope:** which features are in and out? For chat: 1:1 only or groups? Images? Calls?
- **Users and scale:** daily active users, global or one region, data per user.
- **Platforms:** iPhone only, or iPad, Mac, watch? Minimum iOS version?
- **Offline:** must it work offline? Read-only, or can users write offline too?
- **Freshness:** seconds (chat), minutes (feed) or hours (catalogue)?
- **Constraints:** low-end devices, expensive data, accessibility, localisation.
- **Security:** payments, health data, end-to-end encryption?
- **Existing systems:** is there a backend already, or do we design the API too?

<details>
<summary>Example: the requirements box for a chat app</summary>

```
IN:  1:1 + groups (≤256), text + images, read receipts, typing
OUT: voice/video calls, E2EE details
Scale: 50M DAU, global, ~40 messages/user/day
Offline: read history, queue sends     Freshness: < 1 s when online
Devices: iPhone + iPad, iOS 17+        Must: no lost or duplicate messages
```

</details>

<details>
<summary>Follow-up: "Assume whatever you like."</summary>

Pick sensible defaults out loud and write them down: "I'll assume 10 million daily users, iOS 17+, readable offline, writes queued while offline."

</details>

### Q4. Which non-functional requirements matter most on mobile, and how do you estimate?

**Answer first:** Functional requirements are what the user can do (post a photo, read the feed). Non-functional ones are how well it must work. On mobile the ones that change the design most are offline behaviour, freshness, perceived speed, battery and data cost, and never losing a user's write.

**Remember:** *Every requirement must change something on the diagram.*

**Key points**

| Requirement | What it forces in the design |
| --- | --- |
| Works offline | Local database as the source of truth, an outbox for writes |
| Fresh within a second | WebSocket in the foreground, push in the background |
| Fast first screen | Show cached content first, refresh behind it, skeleton placeholders |
| No lost or duplicate writes | Client-generated IDs, idempotency keys, a durable queue |
| Low data use | Pagination, compression, right-sized images, respect Low Data Mode |
| Battery | Batch requests, no tight polling, close sockets in the background |
| Security | Tokens in the Keychain, TLS everywhere, no secrets in the binary |

- Estimate per device, not per data centre. A feed page of 20 posts at about 2 KB of JSON each is \~40 KB; 20 thumbnails at \~100 KB each is \~2 MB.
- So images dominate, which justifies a CDN, right-sized thumbnails and a capped disk cache.

<details>
<summary>Follow-up: "How much local storage will chat need?"</summary>

Do the multiplication out loud: 40 messages a day × \~1 KB × 365 days ≈ 15 MB of text a year, which is fine. Media is the problem, so cap the media cache (say 500 MB), evict least-recently-used files, and re-download on demand.

</details>

### Q5. What goes in the client architecture diagram?

**Answer first:** Four layers: UI (screens, view models, router), domain (use cases or services), data (repositories over a local store, caches, an API client and a real-time client), and shared infrastructure (sync engine, image pipeline, token store, push handler, analytics, feature flags). The arrow that matters most: the UI reads from the local store, and the network writes into it.

**Remember:** *The UI reads the database; the network writes into it.*

**Key points**

- Name boxes by responsibility (`FeedRepository`, `SyncEngine`), not by framework.
- Keep **one source of truth** per piece of data. Every screen observes it, so a like on the detail screen shows up in the feed without extra code.
- When offline matters, draw reads and writes as separate arrows: reads come from the database, writes go through the outbox.
- The UI never calls the network directly. Interviewers notice.
- Sketch the backend as a few boxes: API gateway or BFF, services, CDN, push provider (APNs).

```mermaid
flowchart TB
    subgraph App["iOS app"]
        direction TB
        subgraph UI["UI layer"]
            direction LR
            Screens["Screens"] --> VM["View models"] --> Router["Router or coordinators"]
        end
        subgraph Domain["Domain layer"]
            UC["Use cases and services"]
        end
        subgraph Data["Data layer"]
            Repo["Repositories"]
            DB[("Local database<br/>source of truth")]
            Cache["Caches<br/>memory and disk"]
            API["API client<br/>REST or GraphQL"]
            RT["Real-time client<br/>WebSocket"]
            Repo --> DB
            Repo --> Cache
            Repo --> API
            Repo --> RT
            API == "writes into" ==> DB
            RT == "writes into" ==> DB
        end
        subgraph Infra["Shared infrastructure"]
            direction LR
            SyncEngine["Sync engine and outbox"]
            Images["Image pipeline"]
            Tokens["Token store (Keychain)"]
            PushHandler["Push handler"]
            Analytics["Analytics and logging"]
            Flags["Feature flags and config"]
        end
        VM --> UC --> Repo
    end
    subgraph Backend["Backend"]
        direction LR
        Gateway["Gateway or BFF"]
        Services["Services"]
        CDN["CDN for media"]
        APNs["APNs"]
    end
    App -- "HTTPS · WebSocket · APNs" --> Backend
    style DB fill:#cce3fd,stroke:#2f6fd6,stroke-width:2px
```

Requests flow down through the layers; data flows back up from the local database, which both the API client and the real-time client write into.

<details>
<summary>Follow-up: "Why not let the view model call the API directly?"</summary>

Because each screen then holds its own copy of the truth, and they drift apart. With a repository over a local store, every screen observing the same record updates together, offline reads work for free, and the network becomes a background detail.

</details>

### Q6. Which mobile constraints should you always mention, and how do you talk about trade-offs?

**Answer first:** Network, lifecycle, resources, distribution, platform rules and UX. I raise them early and unprompted, because they're what make this a mobile interview. For every decision I use one sentence shape: options, criteria, choice, cost, mitigation.

**Remember:** *NLRDPU, then options → criteria → choice → cost → mitigation.*

**Key points**

| Constraint | What to say |
| --- | --- |
| Network | Offline, flaky, high latency, metered data and Low Data Mode, captive portals |
| Lifecycle | The app can be suspended or killed at any time; background time is limited and never guaranteed |
| Resources | Battery, memory (jetsam kills), storage, CPU and thermal limits on older phones |
| Distribution | App Review delays, users on old versions for months, no instant hotfix |
| Platform | Permissions, privacy rules, background modes |
| UX | Perceived speed, accessibility, localisation, many screen sizes |

- The memory hook spells the rows: **NLRDPU** (Network, Lifecycle, Resources, Distribution, Platform, UX).
- Tie every decision to a requirement in your box, and say how you'd measure whether it was right.

<details>
<summary>Example: a trade-off sentence with all five parts</summary>

"For live updates we could poll, use server-sent events or use a WebSocket (options). We need two-way messages in under a second (criteria), so I'd use a WebSocket in the foreground and APNs in the background (choice). The cost is connection management and some battery (cost), so I'd close the socket when backgrounded and catch up with a delta sync on reconnect (mitigation)."

</details>

<details>
<summary>Follow-up: "How would you know you chose right?"</summary>

Name the metric: for the example above, message delivery latency, reconnect success rate and battery impact from MetricKit.

</details>

## 2. APIs and networking

### Q7. REST, GraphQL or gRPC for a mobile client?

**Answer first:** REST with JSON is the pragmatic default: simple, and it gets HTTP and CDN caching for free. GraphQL helps when many screens need different shapes of the same data, because the client asks for exactly the fields it needs in one round trip. gRPC with Protocol Buffers suits high-volume or streaming APIs where compact binary payloads matter. Many teams keep REST and add a **Backend for Frontend (BFF)** that shapes one response per screen.

**Remember:** *REST by default, GraphQL for many shapes, gRPC for volume.*

**Key points**

|  | REST (JSON) | GraphQL | gRPC (Protobuf) |
| --- | --- | --- | --- |
| Fetching | Fixed response per endpoint; can over- or under-fetch | Client picks fields; nested data in one request | Typed methods, compact binary |
| Caching | Excellent: ETag, Cache-Control, CDN | Harder: one POST endpoint, needs a normalised client cache | No HTTP caching by default |
| iOS tooling | `URLSession` + `Codable` | Apollo iOS, code generation | grpc-swift, code generation |
| Evolution | URL or header versions | Add fields, deprecate old ones | Field numbers keep old clients working |
| Best for | Most apps, CDN-cacheable content | Complex nested UIs, many client types | Internal high-volume APIs, streaming |

- The same profile screen both ways: REST might need `GET /users/42`, `GET /users/42/posts` and a follower count, three round trips at roughly 100–200 ms each on cellular. GraphQL fetches it in one request, but you give up CDN caching.
- A BFF is a thin server layer for one client type. It calls the user, feed and media services and returns one payload per screen: fewer round trips, smaller payloads, server-side changes without an app release. The cost is one more service to own.

<details>
<summary>Follow-up: "JSON or Protocol Buffers?"</summary>

JSON for most APIs because it's readable and `Codable` is built in. Protobuf for chat or real-time streams, where smaller payloads, faster parsing and a strict schema pay off.

</details>

### Q8. How do you get real-time updates to the app?

**Answer first:** It depends on how fresh the data must be and which direction it flows. My usual answer is a **WebSocket while the app is in the foreground, APNs push when it isn't, and a delta sync on every reconnect** so nothing is missed in between.

**Remember:** *Socket in the foreground, push in the background, sync on reconnect.*

**Key points**

| Mechanism | How it works | Good | Bad | Use for |
| --- | --- | --- | --- | --- |
| Short polling | Request every N seconds | Simple, works everywhere | Wasteful, delayed, drains battery | Order status every 30 s |
| Long polling | Server holds the request until there's data | Near real-time over plain HTTP | Connection churn, server cost | Fallback when sockets are blocked |
| Server-sent events (SSE) | One-way stream over HTTP | Simple, plain HTTP | Server to client only | Live scores, streaming AI tokens |
| WebSocket | Persistent two-way connection | Low latency, both directions | Reconnects, heartbeats, battery | Chat, live location, collaboration |
| Push (APNs) | Apple delivers to the device | Works when the app isn't running | Not guaranteed, size- and rate-limited | Alerts, "something changed" signals |

- `URLSessionWebSocketTask` is built in. The real work is around it: reconnect with backoff, a heartbeat ping, and a resume cursor so the server can replay what you missed (Q34).
- SSE needs no library on iOS, because `URLSession` can stream a response line by line.

<details>
<summary>Code: server-sent events with URLSession</summary>

```swift
func events(from url: URL, session: URLSession = .shared) -> AsyncThrowingStream<String, any Error> {
    AsyncThrowingStream { continuation in
        let task = Task {
            do {
                var request = URLRequest(url: url)
                request.setValue("text/event-stream", forHTTPHeaderField: "Accept")
                let (bytes, _) = try await session.bytes(for: request)
                for try await line in bytes.lines where line.hasPrefix("data:") {
                    continuation.yield(String(line.dropFirst(5)).trimmingCharacters(in: .whitespaces))
                }
                continuation.finish()
            } catch {
                continuation.finish(throwing: error)
            }
        }
        continuation.onTermination = { _ in task.cancel() }
    }
}
```

</details>

<details>
<summary>Follow-up: "Why not keep the WebSocket open in the background?"</summary>

iOS suspends the app within seconds of backgrounding, so the socket dies anyway. Close it cleanly, rely on push to tell the user, and catch up with a delta sync when the app returns.

</details>

### Q9. What makes an API mobile-friendly, and how do you keep old app versions working?

**Answer first:** Few round trips, small payloads and stable contracts. One call per screen where possible, only the fields the screen shows, cursor pagination, image URLs with sizes, idempotent writes and one error format. Because old app versions stay installed for months, every change must be additive, and the client must tolerate fields and values it doesn't know.

**Remember:** *Fewer trips, smaller payloads, additive changes only.*

**Key points**

- **Payloads:** only displayed fields, gzip or Brotli, no deeply nested duplicates.
- **Round trips:** aggregate per screen (a BFF), batch endpoints. Latency costs more than bytes on cellular.
- **Lists:** cursor pagination (Q10) and delta sync (`GET /changes?since=<token>`).
- **Images:** URLs that take a width, or several renditions, plus `width` and `height` so the UI can reserve space before the image loads.
- **Writes:** idempotency keys (Q12).
- **Errors:** one shape everywhere: a stable machine-readable `code`, an optional user-facing message, `retryable`, and a `request_id` for support.
- **Versioning:** send `App-Version` and `Platform` headers, add fields rather than change them, use `/v2/` only for real breaks, and keep a minimum-supported-version switch as the last resort (Q32).

<details>
<summary>Code: a tolerant enum that survives new server values</summary>

```swift
enum PostKind: Decodable, Equatable {
    case text, image, video
    case unknown(String)          // render an "Update to view" placeholder

    init(from decoder: any Decoder) throws {
        let raw = try decoder.singleValueContainer().decode(String.self)
        switch raw {
        case "text":  self = .text
        case "image": self = .image
        case "video": self = .video
        default:      self = .unknown(raw)
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "Which errors should the client retry?"</summary>

Timeouts, dropped connections, 408, 429 and 5xx, with backoff. Never other 4xx: the request itself is wrong and will fail again.

</details>

### Q10. Offset or cursor pagination, and how do you build infinite scroll?

**Answer first:** Cursor pagination for anything that changes, like feeds, timelines and chat history. With offsets, new items arriving at the top shift every page, so the user sees duplicates or misses posts. A cursor is an opaque token pointing at the last item seen, so the next page always starts in the right place, and it's faster on the server too.

**Remember:** *Cursors for anything that moves.*

**Key points**

|  | Offset (`?offset=40&limit=20`) | Cursor (`?cursor=abc&limit=20`) |
| --- | --- | --- |
| Items inserted while scrolling | Duplicates or gaps | Stable |
| Jump to page N | Easy | Sequential only |
| Deep pages on the server | Slow (the database scans past the offset) | Fast |
| Best for | Admin tables, small static lists | Feeds, timelines, chat |

- Why offset breaks: you load items 1–20, three new posts arrive, and `offset=20` now starts at old item 18, so items 18–20 appear twice.
- A response looks like `{ "items": [...], "next_cursor": "eyJ0Ijo...", "has_more": true }`. The client never parses the cursor, so the server can change its format freely.
- Infinite scroll: load the next page a few rows before the end, allow one page request at a time, and drop duplicates by ID.

<details>
<summary>Code: an infinite-scroll view model</summary>

```swift
@MainActor @Observable
final class FeedViewModel {
    private(set) var posts: [Post] = []
    private(set) var isLoadingPage = false
    private var nextCursor: String?
    private var hasMore = true
    private let repository: any FeedRepository

    init(repository: any FeedRepository) { self.repository = repository }

    // Called from each row's .onAppear
    func rowAppeared(_ post: Post) async {
        guard let index = posts.firstIndex(where: { $0.id == post.id }),
              index >= posts.count - 5 else { return }
        await loadNextPage()
    }

    // Also called once from .task for the first page
    func loadNextPage() async {
        guard hasMore, !isLoadingPage else { return }
        isLoadingPage = true
        defer { isLoadingPage = false }
        do {
            let page = try await repository.page(after: nextCursor)
            let known = Set(posts.map(\.id))
            posts += page.items.filter { !known.contains($0.id) }
            nextCursor = page.nextCursor
            hasMore = page.nextCursor != nil
        } catch {
            // Keep what's on screen; show a "Tap to retry" row at the bottom
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "New posts arrive while I'm reading. What happens?"</summary>

Don't insert them above the user and shift what they're reading. Show a "5 new posts" pill; tapping it scrolls to the top and inserts them. Pull to refresh does the same.

</details>

### Q11. How should the client retry failed requests?

**Answer first:** Retry only failures that might succeed next time (timeouts, dropped connections, 408, 429, 5xx), only for requests that are safe to repeat, with exponential backoff plus random jitter, a cap on attempts, and the server's `Retry-After` taking priority. Jitter matters because after an outage millions of phones retrying on the same schedule would knock the backend over again.

**Remember:** *Only safe requests, only transient failures, backoff with jitter.*

**Key points**

- **Safe to repeat:** GET, PUT and DELETE, or a POST that carries an idempotency key (Q12).
- **Full jitter:** wait a random time between 0 and the exponential cap, so phones don't retry in lockstep.
- **Server first:** `Retry-After` on 429 or 503 overrides your own schedule.
- **Stop cleanly:** cap the attempts, and never retry a cancelled task.

<details>
<summary>Code: a retry policy with full jitter and Retry-After</summary>

```swift
import Foundation

enum HTTPError: Error {
    case status(Int, retryAfter: Duration?)
}

struct RetryPolicy: Sendable {
    var maxAttempts = 4
    var baseDelay = 0.5   // seconds
    var maxDelay = 20.0

    // Exponential backoff with "full jitter": a random wait between 0 and the cap
    func delay(forAttempt attempt: Int) -> Duration {
        let cap = min(maxDelay, baseDelay * pow(2, Double(attempt - 1)))
        return .seconds(Double.random(in: 0...cap))
    }

    func shouldRetry(_ error: any Error) -> Bool {
        if error is CancellationError { return false }
        if let urlError = error as? URLError {
            return [.timedOut, .networkConnectionLost, .notConnectedToInternet, .cannotConnectToHost]
                .contains(urlError.code)
        }
        if case HTTPError.status(let code, _) = error {
            return code == 408 || code == 429 || (500...599).contains(code)
        }
        return false
    }
}

/// Wrap only idempotent requests (GET, PUT, DELETE) or writes that carry an Idempotency-Key.
func withRetry<T>(_ policy: RetryPolicy = RetryPolicy(),
                  _ operation: () async throws -> T) async throws -> T {
    var attempt = 1
    while true {
        do {
            return try await operation()
        } catch {
            guard attempt < policy.maxAttempts, policy.shouldRetry(error) else { throw error }
            var wait = policy.delay(forAttempt: attempt)
            if case HTTPError.status(_, let retryAfter?) = error {
                wait = min(retryAfter, .seconds(policy.maxDelay))   // server guidance wins
            }
            try await Task.sleep(for: wait)   // throws on cancellation, so retries stop
            attempt += 1
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "What if the endpoint is down for minutes?"</summary>

Add a **circuit breaker**: after, say, five failures in a row, stop calling the endpoint for 30 seconds, show cached content, then let one probe request through to test whether it has recovered.

</details>

### Q12. What is an idempotency key, and why do mobile apps need one?

**Answer first:** On mobile, a request often succeeds on the server but the response is lost on the way back. If the client retries "place order" or "send message", the user is charged twice or the message appears twice. An idempotency key is a unique ID per user action, sent as a header. The server stores the result under that key, and a retry with the same key gets the stored result instead of running again.

**Remember:** *One key per user action, reused on every retry.*

**Key points**

- The key belongs to the **logical action**, not the HTTP attempt. Generate it once, persist it, reuse it on every retry. A new key means a new order.
- Persist it with the pending operation, so even a retry after an app restart sends the same key.

<details>
<summary>Example: the lost-response timeline</summary>

```
Tap "Place order" → key K created and saved with the pending order
POST /orders  Idempotency-Key: K  → server charges, stores K → order_77  ✗ response lost
POST /orders  Idempotency-Key: K  → server finds K, returns order_77 (no second charge)
```

</details>

<details>
<summary>Code: placing an order with an idempotency key</summary>

```swift
func placeOrder(_ pending: PendingOrder, client: APIClient) async throws -> Order {
    var request = URLRequest(url: client.baseURL.appending(path: "orders"))
    request.httpMethod = "POST"
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")
    // Created once when the user tapped, and stored with the pending order,
    // so even a retry after an app restart sends the same key
    request.setValue(pending.idempotencyKey.uuidString, forHTTPHeaderField: "Idempotency-Key")
    request.httpBody = try JSONEncoder().encode(pending.body)

    return try await withRetry { try await client.send(request, as: Order.self) }
}
```

</details>

<details>
<summary>Follow-up: "Can the client avoid duplicates without server support?"</summary>

Partly. Client-generated IDs (a UUID for each new message or post) let the server de-duplicate on insert and let the client match the server's echo to its local copy. That's the same idea applied to the resource itself.

</details>

### Q13. How do you design for flaky and expensive networks?

**Answer first:** Treat connectivity as a hint, never a precondition. Always try the request and handle failure. Use sensible timeouts, retries with backoff, `waitsForConnectivity` for non-urgent work, cached content instead of empty error screens, and respect Low Data Mode by skipping prefetch and high-resolution media.

**Remember:** *Connectivity is a hint, not a precondition.*

**Key points**

- `NWPathMonitor` tells you `status`, `isExpensive` (cellular or hotspot) and `isConstrained` (Low Data Mode). Use it for an offline banner, to pause prefetch, and to trigger a sync on reconnect. It can report "satisfied" behind a captive portal, so it never replaces handling the real error.
- Share one `URLSession` so connections are reused. HTTP/2 multiplexes requests over one connection, and HTTP/3 (QUIC) copes better with lossy networks and Wi-Fi to cellular switches; `URLSession` uses both when the server supports them.
- Prioritise: visible content first, prefetch second, analytics and uploads last. Cancel requests for screens the user has left.
- Show cached data with "Updated 5 min ago" rather than a spinner that never ends.

<details>
<summary>Code: session settings for flaky and expensive networks</summary>

```swift
let config = URLSessionConfiguration.default
config.timeoutIntervalForRequest = 15        // max gap between bytes
config.timeoutIntervalForResource = 60       // whole transfer
config.waitsForConnectivity = true           // wait for a network instead of failing at once

let prefetchConfig = URLSessionConfiguration.default
prefetchConfig.allowsConstrainedNetworkAccess = false   // no prefetch in Low Data Mode
prefetchConfig.httpMaximumConnectionsPerHost = 2        // low priority, low concurrency
```

</details>

<details>
<summary>Follow-up: "Ten cells request the same avatar at once. What happens?"</summary>

Coalesce them: keep a dictionary of in-flight tasks by URL inside an actor, and let every caller await the same task, so the network sees one request.

</details>

## 3. Caching, persistence and offline

### Q14. What caching layers does a mobile app have, and what goes in each?

**Answer first:** From fastest to slowest: in-memory (`NSCache` or a dictionary inside an actor), the local database, a disk file cache for media, the HTTP cache (`URLCache`), and finally the network, CDN and backend. Each layer differs in lifetime, size and freshness, so I say which layer each kind of data lives in.

**Remember:** *Pick a layer per kind of data.*

**Key points**

| Data | Layer | Why |
| --- | --- | --- |
| Feed posts, messages | Local database | Queryable, survives relaunch, works offline |
| Decoded images | Memory (`NSCache`) | Instant display; the system evicts under memory pressure |
| Image and video bytes | Disk file cache in `Caches/` | Large and can be downloaded again |
| Remote config | Disk JSON plus a memory copy | Must be readable synchronously at launch |
| Public catalogue JSON | HTTP cache and CDN | Server controls freshness with headers |
| Auth tokens | Keychain | A secret, not a cache |

- Memory is nanoseconds and lost on termination; the database and disk are milliseconds; the network is 100 ms to several seconds.

<details>
<summary>Follow-up: "What happens to caches on logout?"</summary>

Clear every user-scoped store: the database, private image cache, `URLCache`, in-memory repositories, cookies and the refresh token in the Keychain, and unregister the push token so the next user doesn't get this user's notifications. Send sensitive responses with `Cache-Control: no-store` so they are never written to disk in the first place.

</details>

### Q15. How does HTTP caching work, and how do you use it on iOS?

**Answer first:** The server controls it with headers. `Cache-Control: max-age=300` lets the client reuse a response for five minutes without asking. An `ETag` enables conditional requests: the client sends `If-None-Match` with the tag, and if nothing changed the server answers `304 Not Modified` with no body. `URLSession` follows these headers automatically through `URLCache`.

**Remember:** *max-age skips the trip; an ETag skips the body.*

**Key points**

- A 304 saves bandwidth but still costs a round trip; `max-age` saves the round trip too.
- `URLCache` won't store responses that are large relative to its disk size, so big media belongs in your own file cache.
- Per-user responses should be `private` (or `no-store` if sensitive), so shared caches and CDNs never keep them.
- HTTP caching suits public, URL-addressed data. For data the UI queries and edits, the local database is the cache.

<details>
<summary>Code: a session that follows server cache headers</summary>

```swift
let configuration = URLSessionConfiguration.default
configuration.urlCache = URLCache(memoryCapacity: 20 * 1024 * 1024,    // 20 MB
                                  diskCapacity: 150 * 1024 * 1024)     // 150 MB
configuration.requestCachePolicy = .useProtocolCachePolicy             // obey server headers
let session = URLSession(configuration: configuration)
```

</details>

<details>
<summary>Follow-up: "Does the ETag survive a relaunch?"</summary>

With `URLCache` on disk, yes. If you manage ETags yourself, store the tag and body in the database or on disk next to the data.

</details>

### Q16. How do you invalidate caches, and what is stale-while-revalidate?

**Answer first:** Choose a strategy per data type, based on how stale it may be: an avatar for hours, a price for seconds, a balance never without a timestamp. Stale-while-revalidate means showing cached data immediately, refreshing in the background, and updating the screen when fresh data arrives. It gives instant screens and works offline, at the cost of briefly showing old data.

**Remember:** *Show cached now, refresh behind, label what's stale.*

**Key points**

| Strategy | How | Example |
| --- | --- | --- |
| Time to live (TTL) | Expire after a fixed time | Config cached for 1 hour |
| Validation | Ask the server whether it changed (ETag) | Product details |
| Event-driven | Drop the cache on a known event | After editing the profile |
| Push-driven | Server says something changed (silent push, socket) | "Feed updated" event |
| Versioned keys | Version or hash in the URL | `avatar.jpg?v=42` |
| Manual | The user asks | Pull to refresh |

- If the refresh fails after cached data was shown, keep the data and show a small "Couldn't refresh" or "Updated 2 h ago" label instead of an error screen.

<details>
<summary>Code: stale-while-revalidate as an async stream</summary>

```swift
func articles() -> AsyncThrowingStream<[Article], any Error> {
    AsyncThrowingStream { continuation in
        let task = Task {
            if let cached = try? await store.articles(), !cached.isEmpty {
                continuation.yield(cached)                  // 1. instant cached content
            }
            do {
                let fresh = try await api.fetchArticles().map(Article.init(dto:))
                try await store.replaceAll(with: fresh)     // 2. update the source of truth
                continuation.yield(fresh)                   // 3. fresh content
                continuation.finish()
            } catch {
                continuation.finish(throwing: error)        // the screen keeps the cached data
            }
        }
        continuation.onTermination = { _ in task.cancel() }
    }
}
```

</details>

<details>
<summary>Follow-up: "When would you not use stale-while-revalidate?"</summary>

When stale data causes harm: an account balance used for a transfer, seat availability at checkout, or a price at payment time. Fetch fresh there, or label the value clearly with its time.

</details>

### Q17. Which local storage fits which data?

**Answer first:** `UserDefaults` for small preferences, the Keychain for secrets, files for media and blobs, and a database (SwiftData, Core Data or SQLite through a library like GRDB) for structured data you query. I also pick the right directory: `Application Support` for the database, `Caches` for anything that can be downloaded again.

**Remember:** *Settings → UserDefaults, secrets → Keychain, blobs → files, queries → a database.*

**Key points**

| Storage | Good for | Avoid for |
| --- | --- | --- |
| `UserDefaults` | Small flags and settings | Large or growing data, secrets |
| Keychain | Tokens, passwords, keys | Large data |
| Files | Images, video, exports, JSON blobs | Data you need to query |
| SQLite (GRDB or raw) | Large, query-heavy data; full control of SQL and migrations | Teams that want an object API |
| Core Data | Object graphs, mature tooling, CloudKit sync | Simple key-value needs |
| SwiftData | Swift-first apps on iOS 17+, tight SwiftUI integration | Older OS targets, advanced Core Data features |

| Directory | Backed up | Purged by the system | Use for |
| --- | --- | --- | --- |
| `Documents` | Yes | No | User-created files shown in the Files app |
| `Application Support` | Yes (opt out per file) | No | Databases, offline downloads |
| `Caches` | No | Yes, when storage is low | Image cache, anything re-downloadable |
| `tmp` | No | Yes | Short-lived files |

<details>
<summary>Follow-up: "How do you handle database schema changes between app versions?"</summary>

Versioned migrations that run at launch, before any screen reads the database, and are tested from every shipped schema version. For pure cache tables, it's simpler to drop and refill them.

</details>

### Q18. Online-first, offline-capable or offline-first?

**Answer first:** Online-first needs the network for everything (bank transfers, live auctions). Offline-capable reads cached data offline but needs the network to write (news, catalogues). Offline-first makes the local database the source of truth: reads and writes work offline and sync later (notes, to-dos, chat). Offline-first is the best experience but costs a sync engine, conflict handling and much more testing, so I choose it from the requirements, not by default.

**Remember:** *Choose offline-first from the requirements, not by default.*

**Key points**

- One requirement can split a feature: "Transfers are online-first because the server must check the balance, but the transaction history can be offline-capable."
- A sync architecture has five parts:

1. **The UI reads only from the local database** and observes it.
2. **A local write** updates the database immediately and appends an operation to an **outbox** table, in the same transaction.
3. **Push:** a sync engine sends outbox operations in order, each with an idempotency key, and removes each one only after the server acknowledges it.
4. **Pull:** it fetches changes since the last sync token (`GET /changes?since=<token>`), applies them, and resolves conflicts.
5. **Triggers:** launch and foreground, network restored, silent push, background refresh, and a short debounce after local edits.

```mermaid
flowchart LR
    Screens["Screens<br/>read and edit"] -- "edit" --> DB[("Local database<br/>source of truth")]
    DB -- "observe" --> Screens
    DB -- "append, same transaction" --> Outbox["Outbox<br/>pending operations"]
    Outbox -- "send in order" --> Sync["Sync engine<br/>push first, then pull"]
    Triggers["Triggers<br/>launch and foreground<br/>network restored<br/>silent push<br/>background refresh<br/>a few seconds after local edits"] -- "start a sync" --> Sync
    Sync -- "apply server changes" --> DB
    Sync -- "push: POST /operations" --> Backend["Backend<br/>change feed and store"]
    Backend -- "pull: GET /changes?since=" --> Sync
    style DB fill:#cce3fd,stroke:#2f6fd6,stroke-width:2px
```

The screen never waits for the network: edits land in the database and the outbox together, and the sync engine pushes and pulls whenever a trigger fires.

<details>
<summary>Follow-up: "Why write the database change and the outbox entry in one transaction?"</summary>

So a crash between them can't leave a local change that never syncs, or an outbox entry for a change that was never saved.

</details>

### Q19. How do you queue writes made offline?

**Answer first:** With an outbox: a persisted, ordered queue of operations in the local database. Each operation has a client-generated ID that doubles as its idempotency key. A sync engine sends them in order when the network is available, removes each one only after the server confirms it, and moves operations that can never succeed to a dead-letter list so one bad operation doesn't block the rest.

**Remember:** *Persist, send in order, remove on ack, dead-letter the poison.*

**Key points**

- **Client-generated IDs** (UUID, or a time-sortable UUIDv7) let the user create a note offline and reference it at once. Server-assigned IDs would need temporary IDs and remapping every reference after sync.
- **Order matters:** an update must never reach the server before the create it depends on.
- **Dead-letter, don't drop:** an operation the server rejects for good shows "Couldn't sync this change" in the UI.
- In production, count attempts, dead-letter after a limit, and use backoff between triggers.

<details>
<summary>Code: an outbox and the sync engine's push loop</summary>

```swift
struct PendingOperation: Codable, Sendable, Identifiable {
    enum Kind: Codable, Sendable {
        case create(NoteDTO)
        case update(id: UUID, changes: NoteChangesDTO, baseVersion: Int)
        case delete(id: UUID)
    }
    let id: UUID              // also the idempotency key
    let kind: Kind
    var attempts = 0
}

actor SyncEngine {
    private let outbox: OutboxStore      // a table in the app's database
    private let api: SyncAPI
    private var isPushing = false

    init(outbox: OutboxStore, api: SyncAPI) {
        self.outbox = outbox
        self.api = api
    }

    func pushPending() async {
        guard !isPushing else { return }   // one loop at a time, despite actor reentrancy
        isPushing = true
        defer { isPushing = false }

        while let operation = try? await outbox.oldest() {
            do {
                try await api.apply(operation, idempotencyKey: operation.id)
                try await outbox.remove(operation.id)          // only after the server confirmed
            } catch let error as SyncError where error.isPermanent {
                try? await outbox.moveToDeadLetter(operation.id) // show "Couldn't sync" in the UI
            } catch {
                return                                         // transient: retry on the next trigger
            }
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "The user edits the same note five times offline. Five operations?"</summary>

You can coalesce: merge consecutive updates to the same record into one operation before sending, as long as the order relative to other records is preserved.

</details>

### Q20. How do you implement optimistic updates with rollback?

**Answer first:** Update the UI immediately as if the request succeeded, send the request, then reconcile with the server's answer or roll back if it fails. Two details matter: use idempotent "set" endpoints (`PUT /like`, `DELETE /like`) instead of a toggle, and ignore responses from taps the user has already superseded.

**Remember:** *Update now, reconcile later, ignore superseded responses.*

**Key points**

- A toggle endpoint flips twice if a retry lands twice; a "set" endpoint ends in the state of the last tap.
- A generation counter marks the latest tap. Without it, a quick like-then-unlike sends two requests; if the first response arrives last, the screen shows the wrong state.
- Trust the server's number (the like count) once it answers.

<details>
<summary>Code: an optimistic like with rollback</summary>

```swift
@MainActor @Observable
final class PostViewModel {
    private(set) var isLiked: Bool
    private(set) var likeCount: Int
    private let postID: String
    private let api: any PostsAPI
    private var generation = 0                    // identifies the latest tap

    init(post: Post, api: any PostsAPI) {
        postID = post.id
        isLiked = post.isLiked
        likeCount = post.likeCount
        self.api = api
    }

    func toggleLike() async {
        let previous = (isLiked, likeCount)
        isLiked.toggle()                          // 1. update the UI now
        likeCount += isLiked ? 1 : -1
        generation += 1
        let myGeneration = generation

        do {
            let server = try await api.setLiked(isLiked, postID: postID)  // 2. idempotent PUT/DELETE
            guard myGeneration == generation else { return }  // a newer tap wins
            likeCount = server.likeCount                      // 3. trust the server's number
        } catch {
            guard myGeneration == generation else { return }
            (isLiked, likeCount) = previous                   // 4. roll back and tell the user
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How does this change in an offline-first app?"</summary>

The optimistic change goes into the local database and the outbox. You roll back only when the server rejects it, never just because the device is offline.

</details>

### Q21. How do you resolve sync conflicts?

**Answer first:** Pick a strategy per data type. Last-write-wins is simple but silently loses edits. Field-level merge keeps both sides when they changed different fields. Manual resolution asks the user. CRDTs or operational transforms are for real-time collaborative editing. For most apps I use a version number per record, a field-level three-way merge, and a clear rule for true conflicts.

**Remember:** *A version per record, a merge per field, a rule for true conflicts.*

**Key points**

| Strategy | How it works | Good | Bad |
| --- | --- | --- | --- |
| Last-write-wins | Latest version or timestamp wins | Simple | Loses edits silently; clock skew |
| Server or client always wins | One side wins every time | Predictable | Loses the other side's change |
| Field-level three-way merge | Compare local and remote against the common base | Keeps most edits | More code |
| Manual | Show both versions | Nothing lost silently | Interrupts the user |
| CRDT / OT | Data structures that always merge | Live collaboration | Complex; extra metadata |

- **Three-way merge:** the client sends `baseVersion` with each update. If the server's version moved on, the client fetches it and compares field by field against the base. If only one side changed a field, take that side.
- **True conflict** (both changed a field differently): for example, keep the remote value and save the local text as a "conflicted copy", as many notes apps do.
- Order by server versions or sequence numbers, not device clocks, because phones' clocks can be wrong.

<details>
<summary>Follow-up: "When would you reach for a CRDT?"</summary>

Only when several people edit the same document at the same time and expect to see each other's keystrokes. For single-user, multi-device data, a three-way merge is enough.

</details>

## 4. Push notifications and background work

### Q22. Walk through push notifications end to end.

**Answer first:** The app asks permission, registers with APNs and gets a device token, and sends that token to our backend with the user ID. When something happens, the backend sends an HTTP/2 request to APNs with the token and a small payload. APNs delivers it when the device is reachable, iOS shows it (optionally after a Notification Service Extension edits it), and a tap opens the app at a deep link. Delivery is best effort, so the app always syncs on launch as well.

**Remember:** *Token to backend, backend to APNs, best effort all the way.*

**Key points**

- **Register on every launch.** Tokens can change, and iOS returns the current one cheaply. Upload it only when the token, user, permission or app version changed.
- **Store tokens per user**, with many devices per user. Unlink the token on logout. The backend deletes tokens that APNs reports as no longer valid.
- **Nothing is guaranteed.** If the device is offline, APNs keeps only the latest notification per app for a limited time.
- **Headers:** `apns-collapse-id` replaces an older notification (a score update), `apns-expiration` drops stale ones, `apns-priority` 10 sends now while 5 saves power.
- **4 KB payload limit:** send IDs and short text; the app or the extension fetches the rest.

<details>
<summary>Example: the nine steps from permission to tap</summary>

```
1. Ask permission       UNUserNotificationCenter.requestAuthorization
2. Register             UIApplication.registerForRemoteNotifications()
3. Get the token        application(_:didRegisterForRemoteNotificationsWithDeviceToken:)
4. Send it to backend   POST /devices { token, user_id, app_version, locale }
5. Event on backend     new message for user 42
6. Backend → APNs       HTTP/2, token-based (.p8 JWT) auth, device token, payload ≤ 4 KB
7. APNs → device        when reachable; best effort
8. iOS shows it         banner, or Service Extension edits it first
9. User taps            app opens → route the deep link
```

</details>

<details>
<summary>Follow-up: "The app is open on the chat the notification is about. What do you do?"</summary>

Implement `userNotificationCenter(_:willPresent:)` and return no presentation options for the conversation already on screen, so the user isn't alerted about a message they're reading.

</details>

### Q23. What is a silent push, and when would you use a Notification Service Extension instead?

**Answer first:** A silent push has no alert; it carries `content-available: 1` and wakes the app in the background for about 30 seconds to sync. It's heavily throttled and never delivered to an app the user force-quit, so I treat it as a hint. A Notification Service Extension runs when a visible notification has `mutable-content: 1`. It can change the notification before the user sees it: download an image, decrypt an end-to-end encrypted message, or personalise the text.

**Remember:** *Silent push is a hint; the extension edits what the user sees.*

**Key points**

- **Silent push:** sent with `apns-push-type: background` and `apns-priority: 5`. Apple asks you not to send more than two or three an hour, and the system may deliver fewer, or none, depending on battery, usage and other apps.
- **Use it for** "something changed, sync when you can", never as the only way data reaches the app.
- **Service Extension:** about 30 seconds to finish, a tight memory limit, and `serviceExtensionTimeWillExpire()` as the last chance to deliver whatever you have. It shares data with the app through an App Group.

<details>
<summary>Code: a payload that triggers the Service Extension</summary>

```json
{
  "aps": {
    "alert": { "title": "Ana", "body": "New message" },
    "mutable-content": 1,
    "thread-id": "chat_81"
  },
  "message_id": "m_9f2",
  "image_url": "https://cdn.example.com/m_9f2_thumb.jpg"
}
```

</details>

<details>
<summary>Follow-up: "How does an end-to-end encrypted chat show message text in a notification?"</summary>

The server sends the ciphertext (or just a message ID). The Service Extension reads the key from a Keychain group shared with the app, decrypts, and sets the title and body. The server never sees the plaintext.

</details>

### Q24. What background execution options does iOS have, and how do you design around them?

**Answer first:** A short extension after backgrounding (`beginBackgroundTask`), scheduled tasks through `BGTaskScheduler` (app refresh and longer processing tasks), background `URLSession` transfers that the system finishes for you, silent push, and specific background modes like audio or location. None of them is guaranteed, so background work is an optimisation: every important sync also runs on launch and on return to the foreground.

**Remember:** *Background work is an optimisation; launch is the correctness path.*

**Key points**

| Mechanism | Use it for | Limits |
| --- | --- | --- |
| `beginBackgroundTask` | Finish a save or small request after the user leaves | About 30 s; you must end it |
| `BGAppRefreshTask` | Periodic refresh of a feed or inbox | The system picks the time; about 30 s |
| `BGProcessingTask` | Database clean-up, large syncs, ML work | Usually while idle and charging; minutes |
| `BGContinuedProcessingTask` (iOS 26) | Finishing work the user started in the foreground, like an export, with system progress UI | Must start from a user action and report progress |
| Background `URLSession` | Large uploads and downloads | The system runs them, even if the app is terminated |
| Silent push | Server-triggered sync | Throttled, best effort |
| Background modes | Audio, navigation, VoIP, Bluetooth | Must match a real feature, or App Review rejects it |

- **Correctness path (always):** launch or foreground → push the outbox → pull changes.
- **Optimisation paths (sometimes):** silent push, `BGAppRefreshTask`, background `URLSession` completion.
- Persist intent (the outbox, pending uploads) so work resumes whenever the app next runs, and show it in the UI: "Waiting to upload · 3 items".

<details>
<summary>Code: scheduling an app refresh in SwiftUI</summary>

The identifier also goes in `BGTaskSchedulerPermittedIdentifiers` in Info.plist.

```swift
import SwiftUI
import BackgroundTasks

let refreshID = "com.example.app.refresh"

func scheduleAppRefresh() {
    let request = BGAppRefreshTaskRequest(identifier: refreshID)
    request.earliestBeginDate = .now.addingTimeInterval(30 * 60)   // a hint, not a promise
    try? BGTaskScheduler.shared.submit(request)
}

@main
struct ExampleApp: App {
    @Environment(\.scenePhase) private var scenePhase
    let syncEngine: SyncEngine = .live

    var body: some Scene {
        WindowGroup { RootView() }
            .onChange(of: scenePhase) { _, phase in
                if phase == .background { scheduleAppRefresh() }
            }
            .backgroundTask(.appRefresh(refreshID)) { [syncEngine] in
                scheduleAppRefresh()                 // keep the chain going
                await syncEngine.pushPending()       // cancelled for you when time runs out
            }
    }
}
```

</details>

<details>
<summary>Follow-up: "The user force-quits the app. What still works?"</summary>

Background `URLSession` transfers the user started are cancelled, silent pushes stop arriving, and scheduled refreshes stop until the user opens the app again. Visible notifications still arrive. So the next launch must catch up on everything.

</details>

## 5. Media, security, performance and release

### Q25. Design an image loading pipeline.

**Answer first:** Three levels: a memory cache of decoded, downsampled images; a size-limited disk cache of the downloaded bytes; and a downloader that de-duplicates requests, supports cancellation and prioritises visible images over prefetch. Decoding and downsampling happen off the main thread, and the app asks the CDN for an image sized for the device.

**Remember:** *Memory, then disk, then network; downsample off main, cancel on reuse.*

**Key points**

- **Memory is the real limit.** A decoded image costs width × height × 4 bytes. A 4032 × 3024 photo is about 49 MB decoded; a 100 × 100 pt thumbnail at 3× (300 × 300 px) is about 0.36 MB. Never decode the full image for a thumbnail.
- **Ask the CDN for the right size**, from a few fixed width buckets (160, 320, 750, 1080…) so the CDN cache hit rate stays high, in a modern format like HEIC, WebP or AVIF.
- **Cancel** when a cell is reused or scrolls away, **prefetch** a few rows ahead, and **coalesce** duplicate URLs.

<details>
<summary>Example: the lookup order for one request</summary>

```
request(url, targetSize)
  → memory cache (decoded UIImage, key = url + size)      hit → show
  → disk cache (encoded bytes, LRU, size cap)              hit → decode + downsample off main → memory → show
  → downloader (dedupe in-flight, priority, cancel)        → CDN rendition for this size
```

</details>

<details>
<summary>Code: downsampling with ImageIO without decoding the full image</summary>

```swift
import ImageIO
import UIKit

func downsample(_ data: Data, to pointSize: CGSize, scale: CGFloat) -> UIImage? {
    let sourceOptions = [kCGImageSourceShouldCache: false] as CFDictionary  // don't decode yet
    guard let source = CGImageSourceCreateWithData(data as CFData, sourceOptions) else { return nil }
    let options = [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceShouldCacheImmediately: true,         // decode now, on this background thread
        kCGImageSourceCreateThumbnailWithTransform: true,   // respect EXIF orientation
        kCGImageSourceThumbnailMaxPixelSize: max(pointSize.width, pointSize.height) * scale
    ] as CFDictionary
    guard let image = CGImageSourceCreateThumbnailAtIndex(source, 0, options) else { return nil }
    return UIImage(cgImage: image)
}
```

</details>

<details>
<summary>Follow-up: "Why NSCache for the memory level?"</summary>

It's thread-safe, evicts automatically under memory pressure, and accepts a cost per entry (use the decoded byte size). Its eviction order isn't guaranteed, which is fine for a memory cache. The disk level needs a real LRU with a byte limit.

</details>

### Q26. How do you upload large photos and videos reliably?

**Answer first:** Compress on the device first, get a presigned upload URL from the backend, and upload straight to object storage, so big files never pass through API servers. Large files go in chunks that are retried and resumed independently. A background `URLSession` keeps the transfer going when the app is suspended. A client-generated upload ID ties the chunks and the final "complete" call together, and the upload state is saved so it resumes after a relaunch.

**Remember:** *Compress, presign, chunk, resume in the background.*

**Key points**

1. **Prepare:** resize photos (around 2048 px on the long side), transcode video to a target bitrate, strip location metadata if the user didn't opt in. Keep the processed file so retries don't redo the work.
2. **Create:** `POST /uploads` with the upload ID, size and type; the server returns presigned URLs per chunk.
3. **Transfer:** upload chunks of a few megabytes each, from files, on a background session. Record each confirmed chunk.
4. **Complete:** `POST /uploads/{id}/complete`; the server assembles the file and returns a media ID.
5. **Attach:** create the post with that media ID. The post can sit in the outbox until the upload finishes.

- Background sessions use a delegate, not the async convenience methods, and the app delegate's `handleEventsForBackgroundURLSession` hands you a completion handler to call when the events are processed.

<details>
<summary>Code: a background upload session</summary>

```swift
let configuration = URLSessionConfiguration.background(withIdentifier: "com.example.app.uploads")
configuration.isDiscretionary = false          // the user is waiting: start now
configuration.sessionSendsLaunchEvents = true  // relaunch the app when transfers finish
let uploads = URLSession(configuration: configuration, delegate: uploadDelegate, delegateQueue: nil)

var request = URLRequest(url: presignedChunkURL)
request.httpMethod = "PUT"
let task = uploads.uploadTask(with: request, fromFile: chunkFileURL)  // background uploads must come from a file
task.taskDescription = "\(uploadID)#\(chunkIndex)"                     // match results after a relaunch
task.resume()
```

</details>

<details>
<summary>Follow-up: "What does the user see?"</summary>

The post appears immediately in their feed with a progress ring and a "Posting…" state, then switches to posted. If it fails for good, it shows "Couldn't post · Retry" instead of disappearing.

</details>

### Q27. How do you handle authentication and tokens?

**Answer first:** Short-lived access tokens and longer-lived refresh tokens, both stored in the Keychain, never in `UserDefaults`. For third-party or single sign-on login, OAuth 2.0 authorization code flow with PKCE through `ASWebAuthenticationSession`. Sign in with Apple and passkeys are good first-party options. When the access token expires, many requests can fail with 401 at once, so exactly one refresh runs and the others wait for it.

**Remember:** *Tokens in the Keychain, PKCE for login, one refresh at a time.*

**Key points**

- **Keychain accessibility:** `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` lets background tasks read the token after the first unlock, and keeps it out of backups restored to another device.
- **Extensions** (like the Notification Service Extension) share tokens through a Keychain access group.
- **Keychain items survive app deletion.** On the first launch after install, clear stale tokens (a flag in `UserDefaults`, which *is* deleted, tells you it's a fresh install).
- **One refresh:** the API client asks for a valid token; on a 401 it asks for a refresh with the token it used, then retries the request once.
- **Refresh failure** (refresh token revoked or expired): clear credentials and show login, keeping the user's place.
- **Backend:** rotate refresh tokens on each use, detect reuse as possible theft, support "log out of all devices".

<details>
<summary>Code: one shared token refresh in an actor</summary>

```swift
protocol AuthAPI: Sendable {
    func refreshAccessToken() async throws -> String   // reads the refresh token from the Keychain
}

actor TokenProvider {
    private var accessToken: String?
    private var refreshTask: Task<String, any Error>?
    private let authAPI: any AuthAPI

    init(authAPI: any AuthAPI) { self.authAPI = authAPI }

    func validToken() async throws -> String {
        if let accessToken { return accessToken }
        return try await refresh(after: nil)
    }

    /// Called when a request got 401 with `rejected`
    func refresh(after rejected: String?) async throws -> String {
        if let accessToken, accessToken != rejected { return accessToken }  // someone already refreshed
        if let refreshTask { return try await refreshTask.value }           // join the refresh in flight

        let task = Task { try await authAPI.refreshAccessToken() }
        refreshTask = task
        defer { refreshTask = nil }
        let token = try await task.value
        accessToken = token
        return token
    }
}
```

</details>

<details>
<summary>Follow-up: "Why PKCE?"</summary>

A mobile app can't keep a client secret. PKCE makes the app create a random verifier and send only its hash at the start, so an attacker who intercepts the authorization code can't exchange it without the verifier.

</details>

### Q28. Can you keep API keys in the app, and should you pin certificates?

**Answer first:** Assume anything in the binary can be extracted, obfuscated or not. So the app ships no privileged secrets: third-party APIs are called through our backend, and the app gets short-lived, scoped tokens. App Attest lets the backend check that requests come from a genuine copy of the app. Certificate pinning protects against a compromised certificate authority, but a wrong pin locks every installed version out of the API, so I'd use it only for high-risk apps like banking, with backup pins and a rotation plan.

**Remember:** *Anything in the binary is public.*

**Key points**

- **Publishable keys** (a maps SDK key) are fine if they're restricted server-side by bundle ID and rate limits.
- **Pinning** can be declared in Info.plist under `NSAppTransportSecurity` → `NSPinnedDomains` (iOS 14+), pinning public-key hashes rather than whole certificates. Pin a CA or intermediate key plus a backup, and monitor before rotating.
- **Data at rest:** use file protection (`.complete` for the most sensitive files), encrypt sensitive fields with CryptoKit using a Keychain-stored key, keep personal data out of logs, and blur the app-switcher snapshot for sensitive screens.
- **Jailbreak detection** is easy to bypass. At most use it as one risk signal, never as the only protection.

<details>
<summary>Follow-up: "What privacy requirements affect the design?"</summary>

Ask permission at the moment of use, collect the minimum, declare data use in the privacy manifest and App Store privacy labels, request App Tracking Transparency before cross-app tracking, and support account deletion inside the app.

</details>

### Q29. How do you keep a long, complex list scrolling smoothly?

**Answer first:** Keep the main thread free. Each frame has about 16.7 ms at 60 Hz and 8.3 ms at 120 Hz. So I decode and downsample images in the background, compute text sizes and layout ahead of time, reuse cells, keep cell view hierarchies shallow, prefetch data and images a few rows ahead, and apply updates as diffs instead of reloading everything. Then I measure with Instruments rather than guess.

**Remember:** *Nothing heavy on the main thread; measure, don't guess.*

**Key points**

- **UIKit:** `UICollectionView` with compositional layout and a diffable data source; `prefetchDataSource` to start image loads early; cancel loads in `prepareForReuse`.
- **SwiftUI:** `List` or `LazyVStack`, stable `id`s (never array indices), small row views that read only the data they show, and `.task` for per-row work so it's cancelled when the row disappears.
- **No main-thread I/O:** no synchronous disk reads, JSON decoding or date formatter creation in cell configuration.
- **Measure:** Instruments' Time Profiler and Animation Hitches templates in development; MetricKit and the Xcode Organizer for hitch rates and hangs in production.

<details>
<summary>Follow-up: "Mixed cell types: text, images, video, ads?"</summary>

Model each as an enum case with its own cell type, give every item a stable ID, and reserve each cell's size from server-provided dimensions so loading content never makes the list jump.

</details>

### Q30. How do you make the app launch fast?

**Answer first:** Do as little as possible before the first frame. Defer SDK setup, analytics and non-critical work until after the first screen appears; never do network or heavy disk work on the main thread during launch; and show cached content immediately instead of waiting for the network. Apple's guidance is to aim for the first frame in about 400 ms.

**Remember:** *First frame first; everything else later.*

**Key points**

- **Before the first frame:** only what that screen needs, like reading the session and opening the database.
- **Right after:** start the network refresh, register for push, set up analytics.
- **Later, when idle:** prefetch, cache clean-up, low-priority SDKs.
- **Binary:** fewer dynamic frameworks and less static-initializer work speed up the pre-`main` phase.
- **Measure:** the App Launch template in Instruments, `XCTApplicationLaunchMetric` in performance tests, and launch-time metrics from MetricKit and the Xcode Organizer.

<details>
<summary>Follow-up: "What's 'time to first content' and why track it?"</summary>

The time from tap until the user sees real data, not a spinner. It's what users feel, so it's a better product metric than the system's launch time, and a cache-first design is the main way to improve it.

</details>

### Q31. What do you monitor after a feature ships?

**Answer first:** Crash-free sessions and users, hangs and launch time, the feature's own health (API error rate, sync failures, upload success), and its product metric. Everything is broken down by app version and device, with alerts, because a bad release shows up first as one version's numbers drifting.

**Remember:** *Crashes, hangs, feature health, product metric, split by version.*

**Key points**

| Signal | Source |
| --- | --- |
| Crashes, with symbols | Crash reporter (Crashlytics, Sentry) plus uploaded dSYMs; Xcode Organizer |
| Hangs, launch time, memory, battery | MetricKit payloads; Xcode Organizer |
| Network health | Client-side timing and error rates per endpoint; a request ID on every call |
| Feature health | Custom events: sync failure rate, upload success, time to first content |
| Product impact | Analytics funnel and the experiment's main metric |

- Log with `os.Logger` and mark personal data `private`. Send a request or trace ID header with every call so a support ticket can be matched to backend logs.

<details>
<summary>Follow-up: "How do you debug a bug only some users hit?"</summary>

Find the common factor in the data first (version, OS, device, region, network), then add targeted logging behind a remote flag for that group, or reproduce it with the same server data.

</details>

### Q32. How do you ship safely when you can't hotfix an app?

**Answer first:** Four tools together. Phased release in App Store Connect limits who gets a new version. Feature flags in remote config let you turn a feature off without a release. A kill switch is a flag for risky features that's checked early. A minimum-supported-version check forces an update when an old version is truly broken. New code ships dark and is enabled gradually.

**Remember:** *Phase it, flag it, keep a kill switch and a minimum version.*

**Key points**

- **Phased release:** over 7 days, App Store Connect offers the update to 1%, 2%, 5%, 10%, 20%, 50% and then 100% of users with automatic updates on. You can pause it, but anyone can still download the update manually, so it limits exposure rather than preventing it.
- **Remote config:** fetched at launch and on foreground, cached on disk, with safe defaults built into the app so it works offline and before the first fetch.
- **Kill switches** must not depend on code that runs after a crash point. Keep the launch path minimal and read the cached config early.
- **Minimum version:** the server returns `min_supported` and `latest` versions. Below the minimum, show a blocking "Please update" screen; below the latest, a dismissible prompt. Compare versions by number, not as strings, so `2.10` is newer than `2.9` and equal to `2.10.0`.

<details>
<summary>Code: comparing app versions by number</summary>

```swift
struct AppVersion: Comparable {
    let parts: [Int]

    init?(_ string: String) {
        let parsed = string.split(separator: ".").map { Int($0) }
        guard !parsed.isEmpty, !parsed.contains(nil) else { return nil }
        parts = parsed.compactMap { $0 }
    }

    static func < (lhs: AppVersion, rhs: AppVersion) -> Bool {
        for i in 0..<max(lhs.parts.count, rhs.parts.count) {
            let l = i < lhs.parts.count ? lhs.parts[i] : 0
            let r = i < rhs.parts.count ? rhs.parts[i] : 0
            if l != r { return l < r }
        }
        return false
    }

    static func == (lhs: AppVersion, rhs: AppVersion) -> Bool { !(lhs < rhs) && !(rhs < lhs) }
}
```

</details>

<details>
<summary>Follow-up: "What about server-driven UI?"</summary>

The server sends a description of a screen built from components the app already has. It lets you change layouts without a release, which suits fast-changing surfaces like a home page or promotions. The cost is weaker type safety, harder testing and accessibility, and the need for safe fallbacks for unknown components on old versions.

</details>

## 6. The classic design problems

### Q33. Design a news feed (Instagram, X, Facebook).

**Answer first:** The feed screen observes a local database of posts. A repository loads the first page from cache instantly, then fetches fresh pages from a cursor-paginated API and writes them into the database. Images go through a pipeline with prefetching and downsampling. Likes are optimistic, queued in an outbox and sent with idempotent `PUT`/`DELETE` calls. New posts show as a "New posts" pill instead of shifting the content.

**Remember:** *Cached first page, cursor pages, optimistic likes, a "new posts" pill.*

**Key points**

- **Requirements box:** feed of text, image and video posts; like; comment count; pull to refresh; infinite scroll; create a post with photos. Cached feed readable offline, likes work offline, first content under a second on a warm start, smooth scrolling, tens of millions of daily users. Out: stories, messages, ads internals.
- **Client components:** `FeedView` → `FeedViewModel` → `FeedRepository` over the local database and `FeedAPI`; `LikeService` writes to the database and the outbox; `ImagePipeline` and a small video player pool with prefetch and cancellation; `ImpressionTracker` batching view events to analytics.
- **Local data:** tables for `posts`, `users`, `feed_entries` (position, post ID) and the outbox. Keep roughly the last 200 posts and trim older ones.
- **Key flows:**
  1. **Launch:** show the cached feed, fetch the first page, replace the cached first page (ranking may have changed); the UI updates because it observes the database.
  2. **Scroll:** five rows before the end, fetch `next_cursor`, append, drop duplicate IDs.
  3. **Like:** optimistic update in the database, outbox entry, reconcile with the server's count.
  4. **New posts:** checked on foreground or signalled by push; shown as a pill.
- **Deep dives to offer:** image and video prefetch (one autoplaying video at a time, none in Low Data Mode), impressions (count a view when at least half the post is visible for 500 ms, batch the events), and deleted or edited posts ("post no longer available").

<details>
<summary>Code: the feed API</summary>

```json
GET /v1/feed?cursor=<opaque>&limit=20
{
  "posts": [{
    "id": "p_981",
    "author": { "id": "u_12", "name": "Ana", "avatar_url": "https://cdn.example.com/a/u_12?w=96" },
    "text": "Sunset in Lisbon",
    "media": [{ "type": "image", "url": "https://cdn.example.com/m/abc", "width": 1080, "height": 1350 }],
    "like_count": 120, "comment_count": 8, "viewer_has_liked": false,
    "created_at": "2026-09-30T18:20:00Z"
  }],
  "next_cursor": "eyJ0Ijo...",
  "has_more": true
}

PUT    /v1/posts/{id}/like     (idempotent)
DELETE /v1/posts/{id}/like     (idempotent)
POST   /v1/posts               (Idempotency-Key header; media uploaded first)
```

Media `width` and `height` let each cell reserve its size before the image loads, so the list never jumps.

</details>

<details>
<summary>Follow-up: "How does the backend build the feed?"</summary>

Fan-out on write puts each new post ID into every follower's feed list, so reads are fast, but a celebrity with millions of followers makes writes expensive. Fan-out on read builds the feed at request time, which makes writes cheap and reads expensive. Most large systems are hybrid: push for normal accounts, merge celebrity posts in at read time.

</details>

### Q34. Design a chat app (WhatsApp, Messenger).

**Answer first:** The local database is the source of truth for conversations and messages. Sending writes the message as pending with a client-generated ID, shows it immediately, and sends it over a WebSocket. The server assigns a per-conversation sequence number and acknowledges. Delivery is at-least-once, and the client de-duplicates by ID. On every reconnect the app runs a delta sync from its last known position, so nothing is lost. In the background, the socket closes and APNs takes over.

**Remember:** *Client ID for de-duplication, server sequence for order, sync on reconnect.*

**Key points**

- **Requirements box:** 1:1 and groups up to about 256, text and images, sent/delivered/read receipts, typing indicators, offline sending, history on a new device, push. Under 500 ms delivery when both users are online, no lost or duplicated messages, battery-friendly. Out: calls, end-to-end encryption details, server-side search.
- **Client components:** screens observe the database; `ChatService` (an actor) coordinates sends, acks and incoming messages; `RealtimeConnection` owns the WebSocket (reconnect with backoff and jitter, heartbeat pings, resume position); `SyncEngine` fills gaps with `GET /v1/sync?since=<token>`; `MediaUploader` uses presigned URLs on a background session; a push handler plus a Notification Service Extension for previews.
- **Key flows:**
  1. **Send:** insert as `pending` and add to the outbox in one transaction, show it, send it. On ack, store the sequence and mark it `sent`. No ack within a few seconds: resend with the same client ID. After a long time with no ack, mark it `failed` with "Tap to retry".
  2. **Receive:** skip if the ID already exists, insert, send a "delivered" receipt.
  3. **Reconnect:** reconnect with backoff, call `/sync?since=` to fetch everything missed, de-duplicate, then resume live events.
  4. **Background:** close the socket; APNs delivers alerts; the Service Extension fetches or decrypts the preview; on open, delta sync.
- **Deep dives to offer:** ordering by server sequence, not device clocks; receipts as "read up to sequence N" per conversation rather than per message; history loaded with `?before_seq=` when scrolling up; groups with server fan-out and throttled typing events; multi-device read state so notifications clear everywhere.

<details>
<summary>Code: the message model</summary>

```swift
struct Message: Identifiable, Codable, Sendable {
    enum Status: String, Codable, Sendable { case pending, sent, delivered, read, failed }

    let id: UUID              // client-generated: de-duplication and idempotency
    let conversationID: String
    let senderID: String
    var sequence: Int64?      // assigned by the server; nil while pending
    let body: String
    let createdAt: Date       // device clock, for display only
    var status: Status
}
// Order: messages with a sequence by sequence, then pending ones by createdAt
```

</details>

<details>
<summary>Code: the socket protocol</summary>

```json
→ { "type": "send", "client_id": "8F2E…", "conversation_id": "c_42", "body": "Hi!" }
← { "type": "ack", "client_id": "8F2E…", "sequence": 1057 }
← { "type": "message", "message": { "client_id": "77AB…", "sequence": 1058, "sender_id": "u_7", "body": "Hello" } }
← { "type": "receipt", "conversation_id": "c_42", "up_to_sequence": 1058, "status": "read", "user_id": "u_7" }
```

</details>

<details>
<summary>Follow-up: "The WebSocket is blocked on a corporate network."</summary>

Fall back to long polling for receiving and `POST /v1/messages` (idempotent by client ID) for sending. The rest of the design doesn't change, because the outbox and sync don't care how bytes travel.

</details>

### Q35. Design an image loading and caching library (like Kingfisher, Nuke or SDWebImage).

**Answer first:** A pipeline with a small public API: give it a URL and a target size, get back an image. Inside: a memory cache of decoded images, a disk cache of bytes with LRU eviction and a size limit, a downloader that de-duplicates identical requests and supports priority and cancellation, and a decoder that downsamples off the main thread. Plus a prefetcher for lists and a view-level helper for SwiftUI and UIKit.

**Remember:** *One URL, one download, many waiting callers.*

**Key points**

- **Requirements box:** load remote images into lists and detail views; fast and smooth; memory-safe on old devices; works offline for already-seen images; configurable cache sizes; easy to test. Out: animated GIF editing, video.

| Component | Job |
| --- | --- |
| `ImagePipeline` | Public entry point; checks caches, starts loads |
| Memory cache | `NSCache` of decoded images keyed by URL + target size; cost = decoded bytes |
| Disk cache | Files in `Caches/` named by a hash of the URL; LRU by last access; byte limit |
| Downloader | One shared `URLSession`, coalesces identical URLs, priorities, cancellation |
| Decoder | ImageIO downsampling (Q25) on a background thread |
| Prefetcher | Starts low-priority loads for upcoming rows; cancels when they scroll away |

<details>
<summary>Code: the pipeline core with request coalescing</summary>

Ten cells asking for one URL cause one download:

```swift
import UIKit

actor ImagePipeline {
    private let memory = NSCache<NSString, UIImage>()
    private let disk: DiskCache                    // an actor: files in Caches/, LRU, byte limit
    private let session: URLSession
    private var inFlight: [String: Task<UIImage, any Error>] = [:]

    init(disk: DiskCache, session: URLSession = .shared) {
        self.disk = disk
        self.session = session
        memory.totalCostLimit = 100 * 1024 * 1024  // ~100 MB of decoded pixels
    }

    func image(for url: URL, pointSize: CGSize, scale: CGFloat) async throws -> UIImage {
        let key = "\(url.absoluteString)#\(Int(pointSize.width))x\(Int(pointSize.height))@\(scale)"
        if let cached = memory.object(forKey: key as NSString) { return cached }
        if let running = inFlight[key] { return try await running.value }   // join the same load

        // Detached so decoding doesn't block the actor
        let task = Task.detached { [disk, session] () async throws -> UIImage in
            let data: Data
            if let stored = await disk.data(for: url) {
                data = stored
            } else {
                data = try await session.data(from: url).0
                await disk.store(data, for: url)
            }
            guard let image = downsample(data, to: pointSize, scale: scale) else {
                throw URLError(.cannotDecodeContentData)
            }
            return image
        }
        inFlight[key] = task
        defer { inFlight[key] = nil }

        let image = try await task.value
        let cost = image.cgImage.map { $0.bytesPerRow * $0.height } ?? 0
        memory.setObject(image, forKey: key as NSString, cost: cost)
        return image
    }
}
```

</details>

<details>
<summary>Follow-up: "A cell scrolls away. Do you cancel the shared download?"</summary>

Only if nobody else wants it. Count subscribers per in-flight key and cancel the underlying task when the count drops to zero. Otherwise one cell's cancellation would break another cell showing the same avatar.

</details>

### Q36. Design search with typeahead suggestions.

**Answer first:** Debounce keystrokes (about 250 ms) and require a minimum length, so typing "lisbon" sends one or two requests, not six. Cancel the previous request on every keystroke so a slow old response can never overwrite newer suggestions. Cache suggestions by prefix for instant backspacing, keep recent searches locally for offline use, and make the suggest endpoint CDN-cacheable for popular prefixes.

**Remember:** *Debounce, cancel, cache by prefix.*

**Key points**

- **API:** `GET /v1/search/suggest?q=lis&limit=8&locale=en-US` with `Cache-Control: max-age=300`.
- **Languages with an input method** (Chinese, Japanese): don't query while text is still being composed (in UIKit, while `markedTextRange` isn't `nil`).
- **Highlight** the matched prefix locally with `AttributedString`.
- **Analytics:** log which suggestion position was tapped, so the backend can improve ranking.

<details>
<summary>Code: a debounced search view model</summary>

```swift
@MainActor @Observable
final class SearchViewModel {
    var query = "" { didSet { scheduleSuggestions() } }
    private(set) var suggestions: [Suggestion] = []

    private let api: any SearchAPI
    private var cache: [String: [Suggestion]] = [:]   // cap it, or use an LRU, in production
    private var task: Task<Void, Never>?

    init(api: any SearchAPI) { self.api = api }

    private func scheduleSuggestions() {
        task?.cancel()                                 // the newest keystroke wins
        let prefix = query.trimmingCharacters(in: .whitespaces).lowercased()
        guard prefix.count >= 2 else { suggestions = []; return }
        if let cached = cache[prefix] { suggestions = cached; return }  // instant on backspace

        task = Task {
            do {
                try await Task.sleep(for: .milliseconds(250))          // debounce
                let results = try await api.suggest(prefix: prefix, limit: 8)
                try Task.checkCancellation()                          // a newer query arrived meanwhile
                cache[prefix] = results
                suggestions = results
            } catch {
                // Cancelled or failed: keep the previous suggestions
            }
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you test the debounce?"</summary>

Inject a clock instead of calling `Task.sleep` directly, type "li" then "lis", advance the test clock by 250 ms, and assert that the API received only "lis".

</details>

## 7. Follow-ups and recovery

### Q37. "What happens if the user is offline for a week?"

**Answer first:** Reads still work from the local database, labelled with when they were last updated. Writes wait in the outbox. When the user is back online, the app runs a delta sync from its last token; if that token has expired, it does a full resync and merges in the unsynced local changes. Some queued writes may no longer be valid, so the server rejects them with clear errors and the app explains what happened instead of silently dropping them.

**Remember:** *Read stale, queue writes, resync, explain what failed.*

**Key points**

- **Stale data:** label it where it matters (prices, availability, balances).
- **Invalid writes:** an expired coupon or a sold-out item goes to the dead-letter list with a message and a fix ("Item no longer available · Remove").
- **Expired login:** the refresh token may have expired too. Keep the queued data, ask the user to sign in again, and resume sync only if it's the same account. Never upload one user's queue into another user's account.
- **Storage:** keep the outbox bounded, and queue large media for Wi-Fi.

<details>
<summary>Follow-up: "How do you keep data consistent across the user's devices?"</summary>

The server is the authority. Each device keeps its own sync token and applies the change feed; real-time hints (socket events, silent push) trigger syncs, and launch and foreground always sync. Promise eventual consistency within seconds when online, not instant consistency.

</details>

### Q38. "What if the backend goes down, or traffic grows 10×?"

**Answer first:** For an outage: cached content keeps the app usable, writes queue in the outbox, retries back off with jitter, a circuit breaker stops the app hammering a dead endpoint, and launch never blocks on non-essential services. For 10× traffic: each phone still serves one user, but client behaviour drives backend load, so I cut and spread requests with caching, conditional requests, delta sync, batching and jitter, and push public content to the CDN.

**Remember:** *Clients cause the herd; cache, batch and jitter to calm it.*

**Key points**

- Jitter background refresh and config fetches, so a new release doesn't make every phone call home at once.
- During incidents, use remote-config banners and kill switches for non-critical features.
- Handle load shedding gracefully: a 429 with `Retry-After` means wait, and show cached content meanwhile.

<details>
<summary>Example: a push-campaign spike you can work out loud</summary>

```
Push campaign to 20M users at 18:00 → most open the app within ~2 minutes
→ ~170k launches/s × 4 calls per launch ≈ 680k requests/s
Mitigations: stagger the sends over 15 min, launch from cache,
             one aggregated BFF call per launch, campaign content on the CDN
```

</details>

<details>
<summary>Follow-up: "How would you halve the app's data usage?"</summary>

Measure bytes by category first (images, video, API, analytics) using `URLSessionTaskMetrics`. Images and video are usually the biggest share, so right-size them, use modern formats and stop autoplay in Low Data Mode. Then trim API fields, compress, use delta sync and conditional requests, and batch analytics. Validate with an experiment.

</details>

### Q39. "How would you test this system?"

**Answer first:** In layers. Unit tests for the logic that's easy to get wrong: view models, the sync engine, conflict merging, retry policy and mappers, with injected clocks and fake APIs. Integration tests for the API client with stubbed responses and for database migrations from every shipped schema. A few UI tests for critical flows. And deliberate failure testing: bad networks, airplane mode mid-request, the app killed mid-sync.

**Remember:** *Fake the network, inject the clock, break the network on purpose.*

**Key points**

| Layer | What to test | How |
| --- | --- | --- |
| Unit | View models, sync engine, merge, retry, mappers | Swift Testing, fakes, injected clock |
| Integration | API client, error decoding | `URLProtocol` stubs |
| Persistence | Queries, migrations | In-memory store; fixture databases from old versions |
| Contract | Client and server agree on the schema | Tests against the API schema |
| Network conditions | Slow, lossy, offline, flapping | Network Link Conditioner, airplane mode |
| Lifecycle | Background, termination, relaunch mid-operation | Manual and UI tests |
| Release | Real users, real devices | TestFlight, phased release, monitoring |

<details>
<summary>Code: a sync-engine test with fakes</summary>

Uses the `SyncEngine` from Q19:

```swift
import Testing

@Test func outboxKeepsOrderAndSurvivesFailure() async {
    let api = ScriptedSyncAPI(results: [.failure(URLError(.timedOut)), .success, .success])
    let outbox = InMemoryOutbox(operations: [.update("n1"), .update("n2")])
    let engine = SyncEngine(outbox: outbox, api: api)

    await engine.pushPending()                 // times out: nothing removed
    #expect(await outbox.count == 2)

    await engine.pushPending()                 // next trigger: both sent, in order
    #expect(await outbox.count == 0)
    #expect(await api.appliedIDs == ["n1", "n2"])
}
```

</details>

<details>
<summary>Follow-up: "How do you test something that depends on time, like debounce or token expiry?"</summary>

Inject a `Clock` (or a "now" function) instead of calling `Date()` or `Task.sleep` directly, and drive it from the test.

</details>

### Q40. What are the common mistakes, and what do you do when you're stuck or challenged?

**Answer first:** The common mistakes are jumping into solutions before clarifying requirements, designing only the backend, drawing boxes without an API or data model, ignoring failure (no retries, idempotency or conflicts), over-engineering without a requirement behind it, never naming trade-offs, and running out of time. When stuck or challenged, I restate the requirement, think out loud, list the options with their costs, and treat the challenge as collaboration.

**Remember:** *Tie every box to a requirement; phase what you can't justify yet.*

**Key points**

- **Under-engineering signals:** no offline story for chat or notes, no pagination for a feed, no duplicate handling for payments or messages.
- **Over-engineering signals:** CRDTs, GraphQL federation or microservices with no requirement asking for them; designing for a scale the interviewer ruled out.
- **The fix for both:** tie every component to a requirement, and phase it: "For v1 I'd do X. If we see Y, we evolve to Z."
- **Don't know an API name?** Describe the concept and how you'd find it: "the platform's background transfer API; on iOS that's a background `URLSession`."

<details>
<summary>Example: phrases worth having ready</summary>

- "Let me make sure I'm solving the right problem: …"
- "There are two options. I'll pick X because of requirement Y; the cost is Z."
- "Good point. With several devices, last-write-wins would lose edits, so I'll switch to version-based conflict detection."
- "I'll park that and come back to it if we have time."
- "We have about ten minutes left. Would you rather go deeper on sync or on the media pipeline?"

</details>

<details>
<summary>Follow-up: "What would you build in two weeks versus six months?"</summary>

Two weeks: online-first with a simple cache, polling or basic push, an off-the-shelf image library, crash reporting. Six months: offline-first sync with an outbox, WebSocket plus gap fill, a tuned media pipeline with resumable uploads, full observability and experiments. Even in the MVP, take care over the decisions that are hard to reverse: the API contract, the data model and client-generated IDs.

</details>

## 8. Cheat sheet and mock interview

Read the cheat sheet the night before. Then run the mock interview: answer each question out loud (2 minutes for a concept, 10 for a design prompt), then open it to check the points you should have hit.

**Cheat sheet: framework and APIs**

- RADIO: Requirements, Architecture, Data model, Interface, Optimizations. Write the requirements in a box and point back to it.
- The UI reads the local database; the network writes into it.
- Constraints: NLRDPU. Trade-offs: options → criteria → choice → cost → mitigation.
- REST by default, GraphQL for many shapes, gRPC for volume; a BFF shapes one response per screen.
- Real-time: WebSocket in the foreground, APNs in the background, delta sync on reconnect.
- Cursor pagination; load 5 rows early; de-duplicate by ID; a "new posts" pill.
- Retries: only safe requests, only transient failures, full jitter, honour `Retry-After`, circuit breaker.
- Idempotency: one key per user action, persisted, reused on every retry.

**Cheat sheet: data and offline**

- Pick a cache layer per kind of data; stale-while-revalidate for instant screens.
- HTTP caching: `max-age` skips the trip; an ETag and 304 skip the body.
- Storage: settings → `UserDefaults`, secrets → Keychain, blobs → files, queries → a database; re-downloadable data in `Caches/`.
- Offline-first only when the requirements ask for it; write the data and the outbox entry in one transaction.
- Outbox: persisted, ordered, idempotent, removed on ack, dead-letter after N tries.
- Optimistic updates: "set" endpoints, a generation counter, roll back only when the server rejects.
- Conflicts: a version per record, a three-way field merge; CRDTs only for live co-editing; order by server sequence, not device clocks.

**Cheat sheet: platform**

- Push: best effort, 4 KB, latest-only when offline, never the only channel.
- Silent push is a hint (no more than 2–3 an hour); the Service Extension edits visible notifications.
- Background work is an optimisation; launch and foreground are the correctness path.
- Images: device-sized renditions, downsample off main, coalesce, cancel on reuse.
- Uploads: compress, presign, chunk, background session, idempotent publish.
- Security: Keychain, PKCE, one token refresh at a time, App Attest, nothing secret in the binary.
- Performance: keep the main thread free, first frame in about 400 ms, measure with Instruments and MetricKit.
- Release: phased release, feature flags, kill switches, minimum version; old versions live for months.

**Numbers worth remembering**

| Fact | Value |
| --- | --- |
| APNs payload limit | 4 KB (5 KB for VoIP) |
| Silent push | About 30 s of runtime; Apple asks for no more than 2–3 an hour |
| `beginBackgroundTask`, app refresh, Service Extension | About 30 s each |
| App Store phased release | 7 days: 1, 2, 5, 10, 20, 50, 100% |
| Frame budget | 16.7 ms at 60 Hz, 8.3 ms at 120 Hz |
| Launch target | First frame in about 400 ms |
| Decoded image memory | width × height × 4 bytes |
| Feed page | About 20 items |
| Typeahead | About 250 ms debounce, at least 2 characters |

**Failure modes to raise unprompted** (tick them off as you rehearse each design)

- [ ] Request succeeded but the response was lost → idempotency key
- [ ] App killed mid-operation → persisted outbox and upload state
- [ ] Offline for a week → stale labels, expired tokens, full resync
- [ ] Duplicate events → de-duplicate by client ID
- [ ] Events out of order → server sequence numbers, generation counters
- [ ] Backend outage → cache, circuit breaker, kill switch, jitter
- [ ] Old app versions → tolerant decoding, minimum-version gate
- [ ] Shared device or logout → clear user-scoped caches, unlink the push token

**Mock interview**

<details>
<summary>1. "Design Instagram's feed."</summary>

Hit these: a requirements box; the database as the source of truth; cursor pagination and a "new posts" pill; an image pipeline with prefetch and downsampling; optimistic likes through the outbox; fan-out only if asked. (Q2, Q5, Q10, Q20, Q25, Q33)

</details>

<details>
<summary>2. "Design WhatsApp."</summary>

Hit these: a pending message with a client ID; send and ack over a WebSocket with a server sequence; at-least-once delivery plus de-duplication; delta sync on reconnect; push and the Service Extension in the background; receipts as "read up to sequence N". (Q8, Q12, Q19, Q34)

</details>

<details>
<summary>3. "How would your app work offline?"</summary>

Hit these: choose online-first, offline-capable or offline-first from the requirements; the database as the source of truth; the outbox written in the same transaction; sync triggers; a conflict rule; what happens after a week offline. (Q18–Q21, Q37)

</details>

<details>
<summary>4. "The request timed out. Is it safe to retry?"</summary>

Hit these: the server may already have acted, so retry only idempotent requests or ones with an idempotency key; backoff with jitter; honour `Retry-After`; cap the attempts. (Q11, Q12)

</details>

<details>
<summary>5. "How do real-time updates reach the app?"</summary>

Hit these: compare polling, SSE, WebSocket and push; socket in the foreground, APNs in the background; silent push is throttled; delta sync on reconnect. (Q8, Q22, Q23)

</details>

<details>
<summary>6. "Design an image loading library."</summary>

Hit these: memory, disk, network levels; `NSCache` with decoded-byte cost; a disk LRU with a byte limit; ImageIO downsampling off main; coalesced in-flight requests; cancellation by subscriber count; CDN size buckets. (Q25, Q35)

</details>

<details>
<summary>7. "How do you keep the user signed in securely?"</summary>

Hit these: access and refresh tokens in the Keychain (`AfterFirstUnlockThisDeviceOnly`); PKCE through `ASWebAuthenticationSession`; one shared refresh on 401; nothing secret in the binary; the pinning trade-off. (Q27, Q28)

</details>

<details>
<summary>8. "Upload a 2 GB video reliably."</summary>

Hit these: compress or transcode first; presigned, chunked upload; a background `URLSession` uploading from files; persisted upload state and an upload ID; "Posting…" and "Retry" in the UI. (Q24, Q26)

</details>

<details>
<summary>9. "The feed stutters on older iPhones. What do you do?"</summary>

Hit these: the frame budget; downsampling off main; precomputed sizes; prefetch and cancel; stable IDs and diffs; measure with Instruments and MetricKit before and after. (Q25, Q29)

</details>

<details>
<summary>10. "A release crashes for 5% of users. How would you have limited the damage?"</summary>

Hit these: phased release you can pause; a kill switch read early from cached config; crash and hang monitoring by version; a minimum-version gate as the last resort. (Q31, Q32)

</details>

<details>
<summary>11. "Design typeahead search."</summary>

Hit these: 250 ms debounce and a 2-character minimum; cancel the previous request; a prefix cache; a CDN-cacheable endpoint; no queries on uncommitted input-method text; testing with an injected clock. (Q36)

</details>

## Sources

- [Mobile System Design Interview Q&A (iOS Survival Guide)](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/9.MobileSystemDesign.md): the base question bank. Tier 1 picks the questions and design prompts that recur most across interview reports.
- [Mobile System Design Interview: The 20 Most Asked Questions (Design Gurus)](https://www.designgurus.io/blog/mobile-system-design-interview-questions): cross-check of which prompts are asked most; news feed, chat, photo upload and the image loading library top its lists.
- [Pushing background updates to your App (Apple)](https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app): silent push headers, the 30-second window, and the two-or-three-an-hour guidance.
- [BGContinuedProcessingTask (Apple)](https://developer.apple.com/documentation/backgroundtasks/bgcontinuedprocessingtask): the iOS 26 task for finishing user-started work in the background.
- [Release a version update in phases (App Store Connect Help)](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases): the 7-day phased release schedule.
