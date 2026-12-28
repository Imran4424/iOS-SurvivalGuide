# Swift Concurrency — Tier 1 (Base): Most Commonly Asked Interview Questions

Dec 25, 2026 · @Imran Hossain

## How to study this doc

Tier 1 is the base of the pyramid: the 43 Swift Concurrency questions that come up most in iOS interviews. Learn these before Tier 2 (cancellation handlers, custom async sequences, global actors, `sending`, retries and timeouts) and Tier 3 (executors, runtime internals, large Swift 6 migrations, distributed actors).

**Every question is a study card**

1. **Answer first:** the 20–30 second answer. Say it before anything else.
2. **Remember:** a one-line hook that brings the idea back.
3. **Key points:** what proves you have really used it.
4. **Folded parts:** tap to open code or a follow-up question. Answer the follow-up out loud first, then open it to check.

**A 5-day study plan**

| Day | Questions | Must-know first |
| --- | --- | --- |
| 1 | Q1–Q12: async/await, tasks, structured concurrency | Q3, Q8, Q9, Q12 |
| 2 | Q13–Q24: cancellation, errors, continuations, actors | Q13, Q16, Q20, Q23 |
| 3 | Q25–Q34: main actor, Sendable, Swift 6 and 6.2 | Q25, Q27, Q29, Q34 |
| 4 | Q35–Q43: app code, live coding, output questions | Q35, Q37, Q40, Q43 |
| 5 | Cheat sheet and mock interview (Section 10) | Write Q40 from memory |

**Answer any concurrency question in 4 steps**

1. **Define** it in one sentence.
2. **Name the problem** it solves: a blocked thread, a data race, or work that never stops.
3. **Show** a small example: code, or a screen you built.
4. **Name the catch:** cancellation, reentrancy, or where the code really runs.

<details>
<summary>Example: "What is an actor?" in 4 steps</summary>

"An actor is a reference type that lets only one task at a time touch its state. It solves data races without hand-written locks. I used one for an image cache that many cells read at once. The catch is reentrancy: at every `await` inside the actor, other calls can run, so I store the running download before I await it."

</details>

**Code baseline:** Swift 6 language mode, iOS 17+, Swift Testing (`@Test`, `#expect`). `Mutex` needs iOS 18 and `@concurrent` needs Swift 6.2. Where a Swift 6.2 build setting changes the answer, the card says so.

## 1. Async/await fundamentals

### Q1. What is Swift Concurrency, and what problem does it solve?

**Answer first:** It's Swift's built-in way to write asynchronous and parallel code: `async`/`await`, tasks, actors and `Sendable`. It replaces nested completion handlers with code that reads top to bottom, and it lets the compiler catch data races before the app ships.

**Remember:** *Reads like synchronous code, checked like types.*

| Piece | Problem it solves |
| --- | --- |
| `async` / `await` | Nested callbacks and completion handlers that never get called |
| Tasks | Starting, grouping and cancelling work |
| Actors, `@MainActor` | Two threads changing the same state |
| `Sendable` | Passing unsafe values between threads |

**Key points**

- With completion handlers, nothing forces you to call back on every path. An `async throws` function must return or throw, so the compiler checks it for you.
- Errors travel through `try`/`catch` instead of a `Result` in every callback.

<details>
<summary>Code: the same load with completion handlers and with async/await</summary>

```swift
// ❌ Nested, and every path must remember to call back
func loadProfile(completion: @escaping (Result<Profile, Error>) -> Void) {
    fetchUser { result in
        switch result {
        case .failure(let error):
            completion(.failure(error))
        case .success(let user):
            fetchAvatar(for: user) { result in
                completion(result.map { Profile(user: user, avatar: $0) })
            }
        }
    }
}

// ✅ Top to bottom
func loadProfile() async throws -> Profile {
    let user = try await fetchUser()
    let avatar = try await fetchAvatar(for: user)
    return Profile(user: user, avatar: avatar)
}
```

</details>

<details>
<summary>Follow-up: "Which iOS versions can use it?"</summary>

The language features run back to iOS 13. Some APIs need a newer system: `.task` in SwiftUI needs iOS 15, `Task.sleep(for:)` needs iOS 16 and `Mutex` needs iOS 18.

</details>

### Q2. What do `async` and `await` mean?

**Answer first:** `async` marks a function that can pause while it waits. `await` marks each place where it might pause. While it's paused, its thread is free to do other work.

**Remember:** *`async` = can pause. `await` = might pause here.*

**Key points**

- `await` means *might*. If the result is ready, the function carries on without pausing.
- Code between two `await`s runs without pausing. Anything you read before an `await` may be out of date after it (Q23).
- You can call an async function only from async code: another async function, a `Task`, or SwiftUI's `.task`.
- An async function can call normal functions freely, but a slow normal function still holds its thread.

<details>
<summary>Code: one pause point, then plain code</summary>

```swift
func price(for id: String) async throws -> Decimal {                      // may pause, may fail
    let (data, _) = try await URLSession.shared.data(from: url(for: id))  // can pause here
    return try JSONDecoder().decode(Price.self, from: data).amount        // plain code: no pause
}
```

</details>

<details>
<summary>Follow-up: "Does async make a function run in the background?"</summary>

No. `async` says the function can pause, not where it runs. Where it runs depends on its isolation (Q4). A main-actor async function with a heavy loop still freezes the UI (Q27).

</details>

### Q3. What is the difference between suspending and blocking?

**Answer first:** Blocking keeps the thread and does nothing with it until the wait ends. Suspending saves the function's state and gives the thread back, so other work can run. On the main thread, that is the difference between a frozen UI and a smooth one.

**Remember:** *Blocking holds the thread hostage; suspending hands it back.*

```mermaid
flowchart TB
    subgraph B["<b>Blocking</b>: semaphore.wait()"]
        direction LR
        B1["Your code"] -- wait starts --> B2["<b>Thread stuck</b><br/>UI frozen"]
        B2 -- data arrives --> B3["Your code"]
    end
    subgraph S["<b>Suspending</b>: await"]
        direction LR
        S1["Your code"] -- wait starts --> S2["<b>Thread is free</b><br/>Runs taps and scrolling"]
        S2 -- data arrives --> S3["Your code resumes"]
    end
    B ~~~ S
```

*The main thread, from left to right over time. Blocking wastes it during the wait; suspending frees it for other work.*

|  | Blocking | Suspending |
| --- | --- | --- |
| Examples | `semaphore.wait()`, `Thread.sleep`, `queue.sync` | `await`, `Task.sleep` |
| The thread meanwhile | Stuck | Runs other work |
| On the main thread | UI freezes | UI stays responsive |
| What can go wrong | Deadlock, too many threads | State may change before you resume |

### Q4. Which thread does async code run on?

**Answer first:** You don't pick a thread; you pick an isolation. Code on the main actor runs on the main thread. Other code runs on a shared pool with about one thread per CPU core, and it can resume on a different thread after an `await`.

**Remember:** *Think actors, not threads.*

**Key points**

- `@MainActor` code always comes back to the main actor after an `await`. You don't hop back by hand.
- An actor isn't a thread. It can run on different pool threads over time, but only one task at a time.
- The pool is small on purpose, so never block it with semaphores or long waits. A few blocked threads can stall every task in the app.
- Don't rely on `Thread.current` or thread-local storage across an `await`.
- Where a plain `nonisolated` async function runs depends on a build setting since Swift 6.2 (Q34).

<details>
<summary>Follow-up: "Can you use a lock in async code?"</summary>

Yes, if you lock and unlock with no `await` in between, for example inside `withLock { }`. Holding a lock across an `await` can deadlock: the task may resume on another thread, and pool threads can end up waiting for the lock.

</details>

### Q5. How does async/await compare with GCD, completion handlers and Combine?

**Answer first:** Use async/await for new asynchronous work. Keep Combine where you already have value pipelines, and GCD for old code and low-level needs. Over GCD you gain readable code, built-in cancellation and thread safety that the compiler checks.

**Remember:** *GCD manages queues; Swift Concurrency manages work.*

|  | GCD + completion handlers | Combine | Swift Concurrency |
| --- | --- | --- | --- |
| Reads like | Nested callbacks | Operator chains | Normal top-to-bottom code |
| Errors | `Result` by hand | Typed failure that ends the stream | `throws` and `try`/`catch` |
| Cancellation | By hand | `AnyCancellable` | Built in, passed to child tasks |
| Thread safety | You remember the queue | You pick the scheduler | Actors, checked by the compiler |
| Best for | Old code, some SDK callbacks | Existing reactive pipelines | Most new async work |

<details>
<summary>Follow-up: "What is thread explosion?"</summary>

When GCD blocks sit waiting, the system adds more threads to keep other work moving. Dozens of blocked threads waste memory and time on switching. Swift's pool stays at about the number of CPU cores, because a waiting task gives its thread back.

</details>

<details>
<summary>Follow-up: "Is GCD still worth knowing?"</summary>

Yes. Lots of production code and SDK callbacks still use it. Know the mapping: main queue → `@MainActor`, serial queue → actor, `DispatchGroup` → `async let` or a task group, `asyncAfter` → `Task.sleep` (full table in Q39).

</details>

### Q6. How do you call an async function from synchronous code?

**Answer first:** Wrap the call in a `Task`. The synchronous function returns right away and the task runs on its own. In SwiftUI, prefer `.task` for work that belongs to a screen, because SwiftUI cancels it when the view goes away.

**Remember:** *`Task` is the door from sync to async.*

**Key points**

- Open the `Task` at the edge: a button action, a delegate callback. Below that, make functions `async`.
- A `Task { }` deep inside business logic hides errors, ordering and cancellation from the caller.
- Keep the handle if you may need to cancel the work (Q36).

<details>
<summary>Code: a UIKit action and a SwiftUI view</summary>

```swift
// UIKit: the action is synchronous, so open a Task
@objc private func refreshTapped() {
    Task { await viewModel.refresh() }
}

// SwiftUI: tie screen work to the view
var body: some View {
    OrdersList(orders: model.orders)
        .task { await model.load() }
}
```

</details>

<details>
<summary>Follow-up: "Can you block until the async call finishes?"</summary>

Don't. This version hangs forever: the task needs the main actor, and the main thread is stuck waiting for the task.

```swift
@MainActor
func loadSync() -> [Order] {
    let semaphore = DispatchSemaphore(value: 0)
    var orders: [Order] = []
    Task {                              // inherits the main actor...
        orders = await fetchOrders()    // ...but the main thread is stuck below
        semaphore.signal()
    }
    semaphore.wait()                    // never returns
    return orders
}
```

Make the caller `async`, or start the work and update the state when it arrives.

</details>

## 2. Tasks and structured concurrency

### Q7. What is a `Task`?

**Answer first:** A task is one unit of asynchronous work, and every async function runs inside one. A task has a priority and a cancellation flag, and you can wait for its result with `await task.value`.

**Remember:** *Every async function runs in some task.*

**Key points**

- A single task does one thing at a time. To do two things at once you need two tasks.
- It starts when you create it; there is no `resume()` to call.
- Dropping the handle doesn't cancel it, unlike Combine's `AnyCancellable`.
- Several callers can await the same task's `value`, and the work runs only once (Q40).
- Kinds: child tasks (`async let`, task groups) and unstructured tasks (`Task { }`, `Task.detached { }`).

<details>
<summary>Code: start, wait, cancel</summary>

```swift
let task = Task { try await api.fetchConfig() }   // starts now

let config = try await task.value                 // wait, rethrow any error
let outcome = await task.result                   // Result<Config, any Error>, never throws
task.cancel()                                     // asks it to stop (Q13)
```

</details>

### Q8. What is structured concurrency?

**Answer first:** Structured concurrency means child tasks live inside the scope that created them. The function can't return until they finish, cancelling the parent cancels them, and their errors reach the parent. `async let` and task groups are structured; `Task { }` isn't.

**Remember:** *Children can't outlive their parent.*

```mermaid
flowchart TB
    subgraph ST["<b>Structured</b>: all finish before the function returns"]
        T["<b>Task: loadDashboard()</b>"]
        A["async let profile"]
        G["task group"]
        P1["photo 1"]
        P2["photo 2"]
        T == "cancel()" ==> A
        T == "cancel()" ==> G
        G == "cancel()" ==> P1
        G == "cancel()" ==> P2
    end
    subgraph UN["<b>Unstructured</b>: on its own"]
        U["Task { sendStats() }<br/>Keeps running until<br/>you cancel it yourself"]
    end
    T -. "started, not a child" .-> U
```

*Cancelling a task reaches its children, not the tasks it only started.*

|  | Structured: `async let`, task group | Unstructured: `Task { }`, `Task.detached` |
| --- | --- | --- |
| Lifetime | Ends before its scope ends | Runs until it finishes |
| Cancellation | Comes from the parent | Only when you call `cancel()` |
| Errors | Reach the parent when awaited | Stay in the task until someone reads `value` |
| Use it for | Parallel work inside an async function | Starting async work from synchronous code |

The benefit in one line: when the function returns, all its work is done. Nothing leaks.

### Q9. What is the difference between sequential `await`s and `async let`?

**Answer first:** Two `await`s in a row run one after the other. `async let` starts each call right away as a child task and you `await` the values later. So the total time is about the slowest call, not the sum.

**Remember:** *`await` waits now. `async let` starts now, waits later.*

**Key points**

- Use it only for independent work. If the second call needs the first result, keep it sequential.
- It suits a small, fixed number of calls. For an array, use a task group (Q10).

<details>
<summary>Code: 2 seconds vs 1 second</summary>

```swift
// Each call takes about 1 second

// Sequential: about 2 seconds
let profile = try await api.profile()
let orders = try await api.orders()

// Concurrent: about 1 second
func loadDashboard() async throws -> Dashboard {
    async let profile = api.profile()      // starts now
    async let orders = api.orders()        // starts now, runs alongside
    return try await Dashboard(profile: profile, orders: orders)
}
```

</details>

<details>
<summary>Follow-up: "What if you never await an async let?"</summary>

At the end of the scope Swift cancels the child and then waits for it to finish. Its result or error is dropped. So `async let` is not fire-and-forget, and a child that ignores cancellation still delays the return.

</details>

### Q10. What is a task group, and when do you use it?

**Answer first:** A task group runs a number of child tasks that you only know at runtime, such as one download per URL. You add work with `addTask` and loop over results as they finish. Use `withThrowingTaskGroup` when the children can throw.

**Remember:** *Unknown count? Use a group.*

**Key points**

- Results arrive in completion order, not start order. Return an ID or index with each result.
- Children can't change a captured `var`. Each child returns a value and the parent combines them.
- In a throwing group, an error that leaves the group body cancels the remaining children.
- There is no built-in limit. To cap concurrency, add the next task when one finishes (Q41).

<details>
<summary>Code: one child task per ID</summary>

```swift
func thumbnails(for ids: [String]) async throws -> [String: Thumbnail] {
    try await withThrowingTaskGroup(of: (String, Thumbnail).self) { group in
        for id in ids {
            group.addTask { (id, try await fetchThumbnail(id)) }
        }
        var result: [String: Thumbnail] = [:]
        for try await (id, thumbnail) in group {    // completion order
            result[id] = thumbnail                  // only the parent writes
        }
        return result
    }
}
```

</details>

<details>
<summary>Follow-up: "Can you use await inside map or forEach instead?"</summary>

No. `map` and `forEach` take synchronous closures, so `await` inside them doesn't compile. Use a `for` loop to run the calls one by one, or a task group to run them together.

</details>

### Q11. When do you use `async let`, a task group, or `Task`?

**Answer first:** `async let` for a few known calls, a task group for a list, and `Task { }` only to enter async code from synchronous code. If you're already in an async function, prefer the structured options.

**Remember:** *Few → `async let`. Many → group. From sync → `Task`.*

| Situation | Use |
| --- | --- |
| Two or three known calls for a dashboard | `async let` |
| One call per item in an array | Task group |
| Button tap or delegate callback | `Task { }` |
| Work tied to a SwiftUI view | `.task { }` (Q35) |
| Heavy CPU work off the main actor | `@concurrent` function (Q27) |
| Work that must not inherit the actor or priority | `Task.detached`, rarely (Q12) |

### Q12. What is the difference between `Task` and `Task.detached`?

**Answer first:** `Task { }` inherits the current actor, priority and task-local values. `Task.detached { }` inherits none of them and runs on the shared pool. Both are unstructured, so neither is cancelled when the code that created it is cancelled.

**Remember:** *`Task` inherits; `detached` forgets.*

|  | `Task { }` | `Task.detached { }` |
| --- | --- | --- |
| Actor | Inherited; inside an `actor`, only if the closure uses `self` | None |
| Priority | Inherited | Default, unless you pass one |
| Task-local values | Copied | None |
| Cancellation | Not inherited | Not inherited |

**Key points**

- Default to `Task { }`. Reach for `detached` only when inheriting would be wrong.
- Since Swift 6.2, a `@concurrent` function says "run off this actor" more clearly than `detached`.

<details>
<summary>Code: the actor is what changes</summary>

```swift
@MainActor
final class HeaderModel {
    private(set) var title = ""
    func setTitle(_ new: String) { title = new }

    func start() {
        Task {
            title = "Loading"                  // still on the main actor: direct access
        }
        Task.detached {
            await self.setTitle("Loading")     // off the main actor: hop back with await
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "What does task priority do?"</summary>

It's a hint to the scheduler, not a guarantee of order. If a high-priority task awaits a low-priority one, the runtime raises the lower task so it doesn't hold the other up. That is called priority escalation.

</details>

## 3. Cancellation and errors

### Q13. How does task cancellation work?

**Answer first:** Cancellation is cooperative. `task.cancel()` only sets a flag; nothing is stopped by force. The code has to notice, by calling `try Task.checkCancellation()`, reading `Task.isCancelled`, or awaiting an API that checks for it.

**Remember:** *Cancel is a request, not a kill.*

**Key points**

- `Task.sleep` throws `CancellationError` right away.
- `URLSession` cancels the request but throws `URLError(.cancelled)`, not `CancellationError`. Handle both.
- A `for await` loop over an `AsyncStream` ends.
- Your own CPU loop never stops unless you check inside it.
- Cancellation isn't a failure. Don't show an alert for it (code in Q28).

<details>
<summary>Code: a loop that can be cancelled</summary>

```swift
func hashAll(_ files: [URL]) async throws -> [String] {
    var hashes: [String] = []
    for file in files {
        try Task.checkCancellation()        // stop between units of work
        hashes.append(try hash(of: file))
    }
    return hashes
}
```

Use `checkCancellation()` to throw. Use `if Task.isCancelled` when you want to return what you have so far.

</details>

<details>
<summary>Follow-up: "What is wrong with try? await Task.sleep(...)?"</summary>

`try?` swallows the cancellation error, so a cancelled task carries on to the next line. Use `try` and let the error end the task, or check `Task.isCancelled` right after the sleep.

</details>

<details>
<summary>Follow-up: "How do you clean up when a task is cancelled?"</summary>

`defer` runs on every exit, including a thrown `CancellationError`. Swift 6.4 lets `defer` contain `await`. It also adds `withTaskCancellationShield` (iOS 27), which hides the cancelled flag so async cleanup can finish.

</details>

### Q14. If you cancel a task, what happens to the tasks it started?

**Answer first:** Child tasks from `async let` and task groups are cancelled too, all the way down the tree. A `Task { }` created inside isn't a child, so it keeps running until you cancel it yourself.

**Remember:** *Cancellation flows down the tree, and only to children.*

**Key points**

- It never flows up. A cancelled child doesn't cancel its parent, although the error it throws may end the parent.
- For an unstructured task, store the handle and call `cancel()` (Q36).
- SwiftUI's `.task` cancels for you (Q35).
- When new work replaces old work, cancel the old task first (Q42).

<details>
<summary>Code: a child and a non-child</summary>

```swift
func report(_ label: String) async {
    try? await Task.sleep(for: .seconds(1))
    print("\(label) cancelled: \(Task.isCancelled)")
}

let parent = Task {
    Task { await report("unstructured") }     // not a child
    async let child: Void = report("child")   // a child
    await child
}
parent.cancel()

// child cancelled: true            (at once: the sleep throws)
// unstructured cancelled: false    (a second later)
```

</details>

### Q15. How do errors work in async code?

**Answer first:** An `async throws` function throws like any other, and you catch it with `do`/`catch` around `try await`. The trap is `Task { }`: an error inside it goes nowhere unless you catch it there or await the task's `value`.

**Remember:** *An unwatched `Task` swallows its error.*

| Where it is thrown | When you see it |
| --- | --- |
| `try await load()` | Right there |
| `async let` | When you await that value, not before |
| Throwing task group | When you read the result, in completion order |
| `Task { }` | Only at `try await task.value` |

**Key points**

- Swift 6.4 warns when you ignore a `Task` that can throw. Older compilers stay silent.
- To allow partial failures, catch inside each child and return an optional or a `Result`.

<details>
<summary>Code: catch inside the task</summary>

```swift
// ❌ If this fails, nobody finds out
Task { try await api.deleteAccount() }

// ✅ Handle it where it happens
Task {
    do {
        try await api.deleteAccount()
    } catch {
        showError(error)
    }
}
```

</details>

<details>
<summary>Follow-up: "Two async lets: the first takes 2 seconds, the second fails at once. When do you see the error?"</summary>

If you await the slow one first, after 2 seconds. `async let` shows an error only when you await that value. To fail fast, use a throwing task group and read results as they finish: the error arrives first and the other child is cancelled.

</details>

## 4. Bridging old code: continuations and streams

### Q16. How do you convert a completion-handler API to async/await?

**Answer first:** Wrap the call in `withCheckedThrowingContinuation`. It pauses the async function and hands you a continuation. The callback resumes it with a value or an error, exactly once on every path.

**Remember:** *Pause, take a ticket, call it once.*

**Key points**

- If the API can't fail, use `withCheckedContinuation`.
- Resume with `resume(returning:)`, `resume(throwing:)`, or `resume(with:)` for a `Result`.
- Check for an async version first. Swift already gives many Apple completion-handler methods one.
- If the callback fires many times, use `AsyncStream` instead (Q18).

<details>
<summary>Code: wrap a completion handler</summary>

```swift
func user(id: Int) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        legacyClient.fetchUser(id: id) { result in
            continuation.resume(with: result)       // once, on every path
        }
    }
}
```

</details>

<details>
<summary>Code: wrap a one-shot delegate</summary>

Store the continuation, resume it from the delegate method, then set it to `nil`.

```swift
@MainActor
final class PhotoPickerBridge: PhotoPickerDelegate {
    private var continuation: CheckedContinuation<Photo?, Never>?

    func pickPhoto(with picker: PhotoPicker) async -> Photo? {
        guard continuation == nil else { return nil }   // one request at a time
        picker.delegate = self
        return await withCheckedContinuation { continuation in
            self.continuation = continuation
            picker.present()
        }
    }

    func picker(_ picker: PhotoPicker, didPick photo: Photo) { finish(with: photo) }
    func pickerDidCancel(_ picker: PhotoPicker) { finish(with: nil) }

    private func finish(with photo: Photo?) {
        continuation?.resume(returning: photo)
        continuation = nil                              // a second callback is ignored
    }
}
```

</details>

<details>
<summary>Follow-up: "Does cancelling the task cancel the old request?"</summary>

Not by itself; a continuation knows nothing about cancellation. Wrap it in `withTaskCancellationHandler` and cancel the underlying request in `onCancel`. The code is a Tier 2 topic.

</details>

### Q17. What are the rules for resuming a continuation, and what is "checked" vs "unsafe"?

**Answer first:** Resume it exactly once. Resume twice and a checked continuation crashes the app; never resume and the caller waits forever. The checked version detects both mistakes at runtime, and the unsafe version skips the checks for speed.

**Remember:** *Exactly once: not zero, not twice.*

| Mistake | Checked | Unsafe |
| --- | --- | --- |
| Resumed twice | Crashes with a clear message | Undefined behaviour |
| Never resumed | Caller hangs; the console says it "leaked its continuation" | Caller hangs with no message |

**Key points**

- Use checked by default. Switch to unsafe only if you measured a real cost.
- Usual causes: an early `return` that forgets to resume, or an SDK that calls both the success and the failure callback.

<details>
<summary>Code: the bug interviewers like to show</summary>

```swift
// ❌ Both nil: never resumes. Both set: resumes twice.
client.load { data, error in
    if let error { continuation.resume(throwing: error) }
    guard let data else { return }
    continuation.resume(returning: data)
}

// ✅ Every path resumes once
client.load { data, error in
    if let data {
        continuation.resume(returning: data)
    } else {
        continuation.resume(throwing: error ?? LoadError.noData)
    }
}
```

</details>

### Q18. What are `AsyncSequence` and `AsyncStream`?

**Answer first:** An `AsyncSequence` is a sequence whose values arrive over time, and you read it with `for await`. `AsyncStream` is the easy way to build one from a callback that fires many times, such as a WebSocket, location updates or a timer.

**Remember:** *One value later: continuation. Many values over time: stream.*

**Key points**

- `yield` sends a value, `finish()` ends the stream, and `onTermination` cleans up.
- The loop ends when the stream finishes or the reading task is cancelled.
- A stream is for one reader. Two loops on the same stream split the values between them.
- By default it keeps every unread value. Use `.bufferingNewest(1)` when only the latest matters.
- Built-in ones: `NotificationCenter`'s `notifications(named:)` and `URL.lines`.

<details>
<summary>Code: price updates from a socket</summary>

```swift
func prices(for symbol: String) -> AsyncStream<Double> {
    AsyncStream { continuation in
        let id = socket.subscribe(to: symbol) { price in
            continuation.yield(price)           // called many times
        }
        continuation.onTermination = { _ in     // reader stopped or was cancelled
            socket.unsubscribe(id)
        }
    }
}

for await price in prices(for: "AAPL") {
    show(price)
}
```

</details>

<details>
<summary>Follow-up: "Does this replace Combine?"</summary>

For most streams with one reader, yes. Combine still has more operators and can share one source with many subscribers. The Swift Async Algorithms package adds `debounce`, `merge` and others.

</details>

## 5. Data races and actors

### Q19. What is a data race, and how is it different from a race condition?

**Answer first:** A data race is two threads touching the same memory at the same time, with at least one writing and nothing keeping them apart. A race condition is a wrong result because things happened in an unlucky order. Swift 6 catches data races when you compile; race conditions are still your job.

**Remember:** *Data race = same memory, same time. Race condition = wrong order.*

|  | Data race | Race condition |
| --- | --- | --- |
| Example | Two threads run `count += 1` together | Two withdrawals both pass the balance check |
| Result | Lost updates, corrupted memory, random crashes | Valid memory, wrong answer |
| Fix | Actor, `@MainActor`, lock, or an immutable value | Check and change in one step (Q23) |
| Who finds it | Swift 6 compiler, Thread Sanitizer | You, with tests and review |

<details>
<summary>Code: a data race</summary>

```swift
final class Counter { var value = 0 }

let counter = Counter()
DispatchQueue.concurrentPerform(iterations: 100_000) { _ in
    counter.value += 1      // read, add, write: two threads can overlap
}
print(counter.value)        // usually less than 100,000
```

This builds in Swift 5 mode. Swift 6 mode rejects it, because `counter` isn't `Sendable`.

</details>

### Q20. What is an actor?

**Answer first:** An actor is a reference type that protects its own mutable state by letting only one task run inside it at a time. Code outside uses `await` to get in. You get thread safety without writing locks.

**Remember:** *A class with a one-at-a-time door.*

**Key points**

- Use one for shared mutable state that isn't UI state: an image cache, a token store, a download manager.
- Inside the actor, methods read and change its properties directly, with no `await`.
- The compiler enforces it. Touching actor state from outside without `await` doesn't build.
- Actors solve data races, not every race condition (Q23).

<details>
<summary>Code: a counter that never loses an update</summary>

```swift
actor Counter {
    private(set) var value = 0
    func increment() { value += 1 }             // inside: direct access
}

let counter = Counter()
await withTaskGroup(of: Void.self) { group in
    for _ in 0..<1_000 {
        group.addTask { await counter.increment() }   // outside: await
    }
}
print(await counter.value)                      // always 1000
```

</details>

<details>
<summary>Follow-up: "Does an actor handle calls in the order they were made?"</summary>

Not guaranteed. Unlike a serial queue, an actor may run higher-priority work first. If order matters, make the calls from one task, one after another, or feed them through an `AsyncStream` with a single reader.

</details>

### Q21. What is the difference between an actor, a class and a struct?

**Answer first:** A struct is a value: each owner has its own copy. A class is a shared reference with no protection. An actor is a shared reference that protects its state. Start with a struct, use a class when you need shared identity, and an actor when several tasks change the same state.

**Remember:** *Struct: copy. Class: share. Actor: share safely.*

|  | Struct | Class | Actor |
| --- | --- | --- | --- |
| Kind | Value | Reference | Reference |
| Inheritance | No | Yes | No |
| Conforms to protocols | Yes | Yes | Yes |
| Shared mutable state | Copied, not shared | Unsafe unless isolated or locked | Safe |
| Access from outside | Direct | Direct | `await` |
| `Sendable` | If all its properties are | Only with extra work (Q30) | Always |

<details>
<summary>Follow-up: "Should every shared class become an actor?"</summary>

No. UI state belongs on `@MainActor`. Small state that must be read synchronously fits a `Mutex` (Q24). Every actor adds `await` at its call sites, so use one only where tasks really share mutable state.

</details>

### Q22. What is actor isolation, and when do you need `await`?

**Answer first:** Isolation means a piece of state belongs to one actor, and only code running on that actor may touch it directly. From outside, you cross the boundary with `await`. `nonisolated` marks members that don't touch the protected state, so they need no `await`.

**Remember:** *Inside: direct. Outside: `await`. `nonisolated`: no door.*

**Key points**

- Each actor instance is its own island. The main actor is another. Another instance of the same actor type counts as outside.
- An immutable `let` with a `Sendable` type needs no `await` inside the same module.
- You can't set an actor's property from outside, even with `await`. Call a method instead.
- `nonisolated` also lets an actor satisfy synchronous protocol requirements such as `description`.

<details>
<summary>Code: what needs await and what doesn't</summary>

```swift
actor Cart {
    let id = UUID()                                // immutable: no await needed
    private var items: [String] = []

    func add(_ item: String) { items.append(item) }
    func addAll(_ new: [String]) { new.forEach { add($0) } }   // same actor: direct call

    nonisolated var analyticsName: String { "cart-\(id)" }     // no protected state
}

func checkout(_ cart: Cart) async {
    print(cart.id, cart.analyticsName)             // no await
    await cart.add("Coffee")                       // crossing in: await
}
```

</details>

### Q23. What is actor reentrancy?

**Answer first:** When an actor method reaches an `await`, the actor is free to run other calls before the first one resumes. So its state can change across any `await`. Do the check and the change together, with no `await` between them.

**Remember:** *Every `await` opens the door. Re-check after it.*

**Two withdrawals from a balance of 100, with the check before the `await`:**

| Step | Withdraw 80 | Withdraw 50 | Balance |
| --- | --- | --- | --- |
| 1 | Checks 100 ≥ 80, awaits the fraud check |  | 100 |
| 2 |  | Checks 100 ≥ 50, awaits the fraud check | 100 |
| 3 | Resumes, subtracts 80 |  | 20 |
| 4 |  | Resumes, subtracts 50 | −30 |

**Key points**

- It isn't a data race, so the compiler can't warn you.
- **Fix 1:** await first, then check and change in one synchronous step.
- **Fix 2:** reserve before you await and undo it if the work fails.
- **Fix 3:** for duplicate downloads, store the running `Task` before you await it (Q40).

<details>
<summary>Code: the bug and the fix</summary>

```swift
actor BankAccount {
    private(set) var balance: Int
    init(balance: Int) { self.balance = balance }

    // ❌ The check is out of date by the time we subtract
    func withdrawBuggy(_ amount: Int) async throws {
        guard balance >= amount else { throw BankError.insufficientFunds }
        try await fraudCheck.verify(amount)      // other withdrawals run here
        balance -= amount
    }

    // ✅ Await first, then check and change with no await in between
    func withdraw(_ amount: Int) async throws {
        try await fraudCheck.verify(amount)
        guard balance >= amount else { throw BankError.insufficientFunds }
        balance -= amount
    }
}
```

</details>

<details>
<summary>Follow-up: "Why did Swift make actors reentrant?"</summary>

To avoid deadlock and wasted time. If actors stayed locked during an `await`, two actors waiting on each other would hang forever, and one slow network call would block every other caller.

</details>

### Q24. Actor vs lock vs serial queue: when do you use each?

**Answer first:** Use an actor when callers are already async, or when the protected work itself awaits. Use a lock such as `Mutex` for small state that must be read synchronously. Keep a serial queue where old code or an Apple API expects one.

**Remember:** *Async work → actor. Tiny sync state → `Mutex`. Legacy → queue.*

|  | Actor | `Mutex` | Serial `DispatchQueue` |
| --- | --- | --- | --- |
| Call from sync code | Only through a `Task` | Yes | Yes |
| A waiting caller | Suspends | Blocks briefly | Blocks with `sync` |
| `await` while protected | Yes, but state may change | No | No |
| Order | Not guaranteed | Not guaranteed | First in, first out |
| Checked by the compiler | Yes | Yes | No |
| Available from | iOS 13 | iOS 18 | Any |

Before iOS 18, use `OSAllocatedUnfairLock` (iOS 16) or `NSLock`.

<details>
<summary>Code: a counter you can call from anywhere, without await</summary>

```swift
import Synchronization

final class HitCounter: Sendable {
    private let hits = Mutex<[String: Int]>([:])

    func record(_ screen: String) {
        hits.withLock { $0[screen, default: 0] += 1 }
    }
    func count(for screen: String) -> Int {
        hits.withLock { $0[screen, default: 0] }
    }
}
```

</details>

## 6. The main actor

### Q25. What is `@MainActor`?

**Answer first:** `@MainActor` is a global actor that runs its code on the main thread. Mark UI code with it, and the compiler stops background code from touching it without an `await`.

**Remember:** *The main thread, as an actor the compiler can check.*

**Key points**

- You can put it on a type, a function, a property or a closure.
- `UIViewController`, `UIView` and SwiftUI's `View` already have it, so your screens get it for free.
- After an `await`, a `@MainActor` function resumes on the main actor.
- New Xcode app projects make it the default for your code (Q34).

<details>
<summary>Code: marking code and calling it from elsewhere</summary>

```swift
@MainActor
final class OrdersViewModel {                      // the whole type
    private(set) var orders: [Order] = []
}

@MainActor func showBanner(_ text: String) { }     // one function

func sync() async {                                // not on the main actor
    await showBanner("Synced")                     // hop there, run, come back
    await MainActor.run {                          // several statements in one hop
        showBanner("One")
        showBanner("Two")
    }
}
```

</details>

### Q26. What is the difference between `@MainActor` and `DispatchQueue.main.async`?

**Answer first:** Both run code on the main thread. `DispatchQueue.main.async` is a call you have to remember. `@MainActor` is part of the declaration, so the compiler enforces it. Also, main-actor code calling main-actor code runs right away, while `main.async` always waits for a later turn.

**Remember:** *Dispatch is a habit; `@MainActor` is a rule.*

|  | `DispatchQueue.main.async` | `@MainActor` |
| --- | --- | --- |
| If you forget it | UI glitch or crash at runtime | Doesn't compile |
| Called from the main thread | Runs later | Runs right away |
| Called from elsewhere | Runs later, you don't wait | `await` until it is done |
| Return value and errors | None | Come back through `try await` |

<details>
<summary>Follow-up: "An SDK calls you on the main thread, but the compiler doesn't know that. What do you do?"</summary>

Use `MainActor.assumeIsolated { }`. It runs the closure synchronously and treats it as main-actor code. If the call is not really on the main actor, it crashes, so use it only when the SDK documents main-thread callbacks. Otherwise use `Task { @MainActor in }`.

</details>

### Q27. Why can work inside `Task { }` still freeze the UI, and how do you move it off the main actor?

**Answer first:** Because `Task { }` inherits the main actor. `async` means the code can pause, not that it runs in the background, so a long loop inside that task still holds the main thread. Move the heavy work into a `@concurrent` function, or a detached task before Swift 6.2.

**Remember:** *`Task` changes when, not where.*

**Key points**

- Waiting isn't the problem. During `await api.load()` the main thread is free.
- CPU work is the problem: decoding a large JSON file, resizing images, sorting thousands of items.
- An ordinary `actor` also gets work off the main thread, one call at a time.
- Values you send there and back must be `Sendable`.
- Find it with the Time Profiler and Swift Concurrency instruments: look for long work on the main thread.

<details>
<summary>Code: the freeze and two fixes</summary>

```swift
nonisolated func buildReport(from data: Data) -> Report { /* CPU-heavy */ }

@MainActor
final class ExportViewModel {
    private var data = Data()
    private(set) var report: Report?

    // ❌ Still on the main actor: frozen UI
    func exportFrozen() {
        Task { report = buildReport(from: data) }
    }

    // ✅ Swift 6.2+
    func export() async {
        report = await buildReportInBackground(from: data)   // main thread is free
    }

    // ✅ Before Swift 6.2
    func exportDetached() async {
        report = await Task.detached { [data] in buildReport(from: data) }.value
    }
}

@concurrent
nonisolated func buildReportInBackground(from data: Data) async -> Report {
    buildReport(from: data)                                  // always on the shared pool
}
```

</details>

<details>
<summary>Follow-up: "Isn't marking the function nonisolated enough?"</summary>

It depends on the project. Without the Swift 6.2 setting, a `nonisolated` async function leaves the main actor. With Approachable Concurrency on, it stays on the caller's actor, so the UI freezes again. `@concurrent` works the same in both (Q34).

</details>

### Q28. Should a view model be `@MainActor`?

**Answer first:** Yes, in almost every app. A view model exists to feed the UI, so its state should change on the main actor. Slow work still happens elsewhere: the view model awaits a repository or a `@concurrent` function.

**Remember:** *State on main, work elsewhere.*

**Key points**

- Mark the whole type, not single methods.
- Expose `async` methods instead of starting a `Task` inside. The caller then controls cancellation, and tests can await the work (Q38).
- A `@MainActor` class is `Sendable`, so tasks can capture it safely.
- Repositories and API clients usually don't need it. Make them structs or actors behind a `Sendable` protocol.

<details>
<summary>Code: a view model that loads and handles cancellation</summary>

```swift
protocol OrdersLoading: Sendable {
    func orders() async throws -> [Order]
}

@MainActor @Observable
final class OrdersViewModel {
    private(set) var orders: [Order] = []
    private(set) var isLoading = false
    private(set) var errorMessage: String?
    private let loader: any OrdersLoading

    init(loader: any OrdersLoading) { self.loader = loader }

    func load() async {
        isLoading = true
        defer { isLoading = false }
        do {
            orders = try await loader.orders()     // suspends; the main thread stays free
            errorMessage = nil
        } catch is CancellationError {
            // the user left the screen: not an error
        } catch let error as URLError where error.code == .cancelled {
            // URLSession reports cancellation this way
        } catch {
            errorMessage = "Couldn't load your orders."
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you stop a double tap from sending two orders?"</summary>

Start the method with `guard !isSubmitting else { return }` and set `isSubmitting = true` before the first `await`. Both lines run on the main actor with no pause between them, so a second tap can't slip in. Also make the server call idempotent, because the network can retry too.

</details>

## 7. `Sendable` and Swift 6

### Q29. What is `Sendable`?

**Answer first:** `Sendable` marks types that are safe to pass between tasks and actors. Value types with `Sendable` contents qualify automatically, actors always do, and ordinary classes with `var`s don't. The compiler checks it when a value crosses an isolation boundary.

**Remember:** *`Sendable` = safe to share across the boundary.*

| Type | `Sendable`? |
| --- | --- |
| `Int`, `String`, `Date`, `URL` | Yes |
| Struct or enum with only `Sendable` contents | Yes, automatically. If it is `public`, you must declare it |
| Actor, or a `@MainActor` class | Yes |
| `final class` with only `Sendable` `let`s | Yes, if you declare it |
| Class with a plain `var` | No |
| Closure | Only if it is `@Sendable` (Q31) |

**Key points**

- It has no methods. It's a promise that the compiler checks and that costs nothing at runtime.
- DTOs and domain models should be `Sendable` structs. That removes most Swift 6 errors before they start.

<details>
<summary>Code: automatic, declared and rejected</summary>

```swift
struct Order { let id: String }                  // internal: Sendable automatically

public struct Receipt: Sendable {                // public: declare it
    public let total: Decimal
}

final class Settings: Sendable {
    var fontSize = 14
    // ❌ stored property 'fontSize' of 'Sendable'-conforming class 'Settings' is mutable
}
```

</details>

<details>
<summary>Follow-up: "Can you ever pass a non-Sendable value to another actor?"</summary>

Yes, if the compiler can prove you never use it again on your side. For example, you create an object, hand it to an actor and don't touch it afterwards. This is called region-based isolation, and it's a Tier 2 topic.

</details>

### Q30. How do you make a class `Sendable`?

**Answer first:** Make it immutable, isolate it to an actor such as `@MainActor`, or guard its mutable state with a lock. `@unchecked Sendable` is the last resort: it turns the check off, and you promise the class is safe.

**Remember:** *Freeze it, isolate it, or lock it.*

<details>
<summary>Code: the four options</summary>

```swift
final class APIConfig: Sendable {               // 1. freeze: only Sendable lets
    let baseURL: URL
    init(baseURL: URL) { self.baseURL = baseURL }
}

@MainActor
final class Session {                           // 2. isolate: Sendable automatically
    var userName: String?
}

final class TokenStore: Sendable {              // 3. lock, checked by the compiler
    private let token = Mutex<String?>(nil)
    func set(_ new: String?) { token.withLock { $0 = new } }
    var current: String? { token.withLock { $0 } }
}

final class LegacyCache: @unchecked Sendable {  // 4. your promise, not checked
    private let lock = NSLock()                 // guards storage
    private var storage: [String: Data] = [:]
    func data(for key: String) -> Data? { lock.withLock { storage[key] } }
    func set(_ data: Data, for key: String) { lock.withLock { storage[key] = data } }
}
```

</details>

<details>
<summary>Follow-up: "When is @unchecked Sendable acceptable?"</summary>

When the class already has real protection that the compiler can't see, such as an `NSLock` or a private serial queue. Write a comment that names the protection. Using it only to silence an error hides a real data race.

</details>

### Q31. What is a `@Sendable` closure?

**Answer first:** It's a closure that may run on another thread, so everything it captures must be `Sendable` and it can't capture a changing `var`. You meet it in `DispatchQueue.async`, network completion handlers and `AsyncStream`'s `onTermination`.

**Remember:** *It runs elsewhere, so it captures only safe values.*

<details>
<summary>Code: the error and the fix</summary>

```swift
func runInBackground(_ work: @escaping @Sendable () -> Void) {
    DispatchQueue.global().async(execute: work)
}

var total = 0

// ❌ mutation of captured var 'total' in concurrently-executing code
runInBackground { total += 1 }

// ✅ Capture a copy of the current value
runInBackground { [total] in print(total) }
```

</details>

<details>
<summary>Follow-up: "Is the closure you pass to Task @Sendable?"</summary>

In Swift 6 it's `sending`, which is a looser rule. The closure may capture a non-`Sendable` object, as long as the code outside doesn't use that object afterwards.

</details>

### Q32. What does the Swift 6 language mode change?

**Answer first:** Data-race problems become errors instead of warnings. Shared mutable globals, unsafe captures and passing non-`Sendable` values between actors no longer compile. You turn it on per target, and the Swift 6 compiler still builds Swift 5 mode code.

**Remember:** *Swift 6 mode turns data-race warnings into errors.*

**Key points**

- Compiler version and language mode are different things. Xcode 27 ships the Swift 6.4 compiler, but at WWDC 2026 its new-project template still chose Swift 5 mode. Check **Swift Language Version** in your target.
- In Swift 5 mode, set **Strict Concurrency Checking** to *Complete* to see the same problems as warnings first.
- It doesn't catch race conditions, deadlocks, false `@unchecked Sendable` promises, or races inside C and Objective-C code.
- It also adds runtime checks. If an old SDK runs your main-actor closure on a background thread, the app stops with a clear crash.

### Q33. How do you fix the most common Swift 6 errors?

**Answer first:** Ask one question: who should own this state? UI state goes on `@MainActor`, shared background state goes in an actor or behind a `Mutex`, and data that only travels becomes a `Sendable` struct. Most errors disappear once ownership is clear.

**Remember:** *Every error asks: who owns this?*

| Error (wording varies by version) | Usual fix |
| --- | --- |
| `var 'cachedUser' is not concurrency-safe because it is nonisolated global shared mutable state` | Make it a `let`, mark it `@MainActor`, or move it into an actor |
| `static property 'shared' is not concurrency-safe because non-'Sendable' type 'Manager' may have shared mutable state` | Make the singleton `@MainActor`, an actor, or a `Mutex`-backed `Sendable` class |
| `call to main actor-isolated instance method 'reload()' in a synchronous nonisolated context` | Mark the caller `@MainActor`, or make it `async` and `await` the call |
| `sending 'order' risks causing data races` | Make the type `Sendable`, or stop using the value after you pass it |
| `mutation of captured var 'total' in concurrently-executing code` | Return values from the tasks, or keep the total in an actor |
| `main actor-isolated instance method 'track()' cannot be used to satisfy nonisolated requirement` | Mark the protocol `@MainActor`, or make the method `nonisolated` |

<details>
<summary>Code: three ways to fix a singleton</summary>

```swift
// ❌ Non-Sendable type with shared mutable state
final class Settings {
    static let shared = Settings()
    var theme = "light"
}

// ✅ Used by the UI
@MainActor
final class Settings {
    static let shared = Settings()
    var theme = "light"
}

// ✅ Used from async code
actor Settings {
    static let shared = Settings()
    private(set) var theme = "light"
    func setTheme(_ new: String) { theme = new }
}

// ✅ Must be read synchronously from any thread
final class Settings: Sendable {
    static let shared = Settings()
    private let theme = Mutex("light")
    var currentTheme: String { theme.withLock { $0 } }
    func setTheme(_ new: String) { theme.withLock { $0 = new } }
}
```

</details>

### Q34. What is "approachable concurrency" in Swift 6.2?

**Answer first:** Swift 6.2 made simple, single-threaded code the easy path. New Xcode app projects put your code on the main actor by default, and plain `nonisolated` async functions stay on the caller's actor. When you want background work, you ask for it with `@concurrent`.

**Remember:** *Start on main; opt in to background.*

**Two separate build settings, both on in new app projects since Xcode 26:**

| Setting | What it changes |
| --- | --- |
| Default Actor Isolation = `MainActor` | Code with no annotation is treated as `@MainActor` |
| Approachable Concurrency = Yes | `nonisolated` async functions run on the caller's actor instead of the shared pool, plus a few smaller rules |

**Where does an async function run when the main actor calls it?**

| Declaration | Approachable Concurrency off | Approachable Concurrency on |
| --- | --- | --- |
| `nonisolated func parse() async` | Shared pool | Main actor |
| `@concurrent func parse() async` | Shared pool | Shared pool |
| `@MainActor func parse() async` | Main actor | Main actor |

**Key points**

- Existing projects keep the old behaviour until you change the settings.
- The trap: turning it on can move heavy `nonisolated` work onto the main actor and freeze the UI. Mark that work `@concurrent`.
- With the main-actor default, mark models that background code uses as `nonisolated`.
- Both settings are independent of Swift 6 language mode.
- In a Swift package, use `.defaultIsolation(MainActor.self)` in `swiftSettings`. Most non-UI libraries should stay `nonisolated`.

<details>
<summary>Code: an app target with the main-actor default</summary>

```swift
@Observable
final class FeedViewModel {                       // @MainActor by default
    private(set) var posts: [Post] = []

    func load(_ data: Data) async throws {
        posts = try await FeedParser().parse(data)
    }
}

nonisolated struct Post: Codable, Sendable {      // usable from any actor
    let id: Int
    let title: String
}

nonisolated struct FeedParser {
    @concurrent                                   // big JSON: leave the main actor
    func parse(_ data: Data) async throws -> [Post] {
        try JSONDecoder().decode([Post].self, from: data)
    }
}
```

</details>

## 8. Concurrency in app code

### Q35. What is the difference between `.task { }` and `onAppear { Task { } }`?

**Answer first:** `.task` ties the work to the view's lifetime: it starts as the view appears, and SwiftUI cancels it when the view goes away. A `Task` inside `onAppear` keeps running after the screen is gone, unless you store it and cancel it yourself.

**Remember:** *`.task` cleans up after itself.*

**Key points**

- `.task(id:)` cancels and restarts when the `id` changes, such as a search text or a selected item.
- Cancelling only helps if your async code reacts to it (Q13).
- `.task` runs again when the view comes back, for example after you pop a pushed screen. Skip the load if you already have data.
- `.refreshable` awaits your closure, so the spinner stays until the work ends.
- A button action is synchronous, so it still needs `Task { }`.

<details>
<summary>Code: the three SwiftUI hooks</summary>

```swift
struct MessagesView: View {
    @State private var model: MessagesModel       // @MainActor @Observable
    @State private var filter = MessageFilter.unread

    init(model: MessagesModel) { _model = State(initialValue: model) }

    var body: some View {
        List(model.messages) { MessageRow(message: $0) }
            .task(id: filter) {                  // on appear, and again when filter changes
                await model.load(filter)
            }
            .refreshable {                       // spinner stays until this returns
                await model.load(filter)
            }
            .toolbar {
                Button("Mark all read") {        // a button action is synchronous
                    Task { await model.markAllRead() }
                }
            }
    }
}
```

</details>

### Q36. How do you manage tasks in a UIKit view controller?

**Answer first:** UIKit has no `.task`, so you do it by hand. Store the `Task` in a property, start it when the screen appears, and cancel it when the screen goes away.

**Remember:** *Store it, cancel it.*

**Key points**

- `UIViewController` is `@MainActor`, so a `Task` created in it can update the UI directly.
- Cancel the old task before you start a new one.
- For cells, cancel in `prepareForReuse`, or a slow image can land in the wrong row.

<details>
<summary>Code: load on appear, cancel on disappear</summary>

```swift
final class OrdersViewController: UIViewController {
    private let viewModel: OrdersViewModel       // injected in init
    private var loadTask: Task<Void, Never>?

    override func viewIsAppearing(_ animated: Bool) {
        super.viewIsAppearing(animated)
        loadTask?.cancel()
        loadTask = Task { [weak self] in
            await self?.viewModel.load()
            self?.render()
        }
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        loadTask?.cancel()
        loadTask = nil
    }
}
```

</details>

### Q37. Does a `Task` keep `self` alive? Do you need `[weak self]`?

**Answer first:** Yes, a `Task` keeps everything it captures, including `self`, until it finishes. For one short request that's fine: `self` just lives a little longer. For a loop that may never end it's a leak, so capture `self` weakly and unwrap it inside the loop.

**Remember:** *Short task: strong is fine. Endless loop: weak, unwrapped inside.*

**Key points**

- `Task` closures let you use `self` without writing it, so the capture is easy to miss.
- A task that finishes releases what it captured, so a short task is a delay, not a permanent cycle.
- `deinit { task?.cancel() }` never runs if that same task holds `self` strongly.
- `guard let self` **before** the loop brings the leak back, because it holds `self` for the whole loop.

<details>
<summary>Code: listening to an endless stream without a leak</summary>

```swift
@MainActor
final class FeedViewModel {
    private var updatesTask: Task<Void, Never>?

    func observe(_ updates: AsyncStream<FeedUpdate>) {
        updatesTask = Task { [weak self] in
            for await update in updates {
                guard let self else { return }   // strong for this turn only
                self.apply(update)
            }
        }
    }

    private func apply(_ update: FeedUpdate) { /* change state */ }

    deinit { updatesTask?.cancel() }             // runs, because the task holds self weakly
}
```

</details>

### Q38. How do you test async code?

**Answer first:** Make the test function `async` and `await` the code directly, with no expectations or sleeps. Mark the test `@MainActor` when it touches a view model. This works only if the code exposes `async` methods instead of hiding a `Task` inside.

**Remember:** *If you can await it, you can test it.*

<details>
<summary>Code: testing a view model with a stub</summary>

```swift
struct StubOrders: OrdersLoading {
    let result: Result<[Order], any Error>
    func orders() async throws -> [Order] { try result.get() }
}

@MainActor
struct OrdersViewModelTests {
    @Test func loadShowsOrders() async {
        let viewModel = OrdersViewModel(loader: StubOrders(result: .success([.sample])))
        await viewModel.load()                   // waits for the real work
        #expect(viewModel.orders == [.sample])
        #expect(viewModel.isLoading == false)
    }

    @Test func failureShowsMessage() async {
        let viewModel = OrdersViewModel(
            loader: StubOrders(result: .failure(URLError(.timedOut)))
        )
        await viewModel.load()
        #expect(viewModel.errorMessage != nil)
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you test a callback, a debounce or an actor?"</summary>

- **Callback:** Swift Testing's `confirmation`, or `XCTestExpectation` in XCTest.
- **Debounce or timeout:** inject a `Clock` and move a test clock forward, so nothing really waits.
- **Actor:** call it from a task group 1,000 times and check the total. Run the suite with Thread Sanitizer to cover the code that isn't in Swift 6 mode.

</details>

### Q39. How would you migrate an app from GCD and completion handlers to Swift Concurrency?

**Answer first:** In small steps, from the bottom up. First give the networking and storage layers `async` versions. Then move view models to `@MainActor` with `async` methods. Then turn on complete checking and fix warnings module by module. Switch to Swift 6 mode last.

**Remember:** *Bottom layers first, Swift 6 mode last.*

1. Wrap completion-handler APIs with continuations (Q16). Keep the old versions while callers move.
2. Make view models `@MainActor` and expose `async` methods (Q28).
3. Make DTOs and models `Sendable` structs (Q29).
4. Replace queues and locks that guard state with actors or `Mutex` (Q24).
5. Set Strict Concurrency Checking to *Complete*, one module at a time, starting with modules that depend on nothing.
6. Turn on Swift 6 mode per module, once its warnings are gone.

| GCD | Swift Concurrency |
| --- | --- |
| `DispatchQueue.main.async` | `@MainActor` |
| `DispatchQueue.global().async` for CPU work | `@concurrent` function |
| Serial queue that guards state | Actor |
| `DispatchGroup` | `async let` or a task group |
| `asyncAfter` | `Task.sleep(for:)` |
| Semaphore that limits work | Task group with a limit (Q41) |

<details>
<summary>Follow-up: "What if a third-party SDK isn't ready for Swift 6?"</summary>

Import it with `@preconcurrency import`, which softens errors about its types. Then hide it behind your own small protocol with `async` methods, so the unsafe part stays in one file.

</details>

## 9. Live coding and "What's the output?"

Write Q40–Q42 from memory in 15 minutes each, then open the code to compare.

### Q40. Write an image loader that caches images and never downloads the same URL twice.

**Answer first:** I'd use an actor with one dictionary. Each URL is either ready, with its image, or in progress, with the running `Task`. A second caller for the same URL awaits that same task. The key step is to store the task before the first `await`, because the actor lets other calls in at every `await`.

**Remember:** *Store the task before you await it.*

**Say these while you code**

- On failure, remove the entry so the next caller can retry.
- Inject the fetch function, so a test can count downloads.
- For production, add a size limit (`NSCache` or LRU) and downsample large images.

<details>
<summary>Code: the full actor</summary>

```swift
actor ImageLoader {
    private enum Entry {
        case ready(UIImage)
        case inProgress(Task<UIImage, any Error>)
    }

    private var entries: [URL: Entry] = [:]
    private let fetch: @Sendable (URL) async throws -> Data

    init(fetch: @escaping @Sendable (URL) async throws -> Data) {
        self.fetch = fetch
    }

    func image(for url: URL) async throws -> UIImage {
        switch entries[url] {
        case .ready(let image):
            return image
        case .inProgress(let task):
            return try await task.value              // join the running download
        case nil:
            break
        }

        let task = Task { [fetch] in
            let data = try await fetch(url)
            guard let image = UIImage(data: data) else { throw ImageError.badData }
            return image
        }
        entries[url] = .inProgress(task)             // BEFORE the first await

        do {
            let image = try await task.value
            entries[url] = .ready(image)
            return image
        } catch {
            entries[url] = nil                       // let the next caller retry
            throw error
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "One cell scrolls away and cancels. What happens to the download?"</summary>

It keeps going, because the stored `Task` is unstructured and other cells may be waiting for it. That's a good default for images. To stop it, count the waiting callers and cancel the task when the last one leaves.

</details>

### Q41. Download 50 files with at most 4 at a time, and keep the results in order.

**Answer first:** I'd use a throwing task group as a sliding window. Start 4 children, and each time one finishes, start the next. Each child returns its index, so I can put the results back in the original order.

**Remember:** *Fill the window; one out, one in.*

<details>
<summary>Code: a reusable helper</summary>

```swift
func mapConcurrently<Input: Sendable, Output: Sendable>(
    _ inputs: [Input],
    limit: Int,
    _ transform: @escaping @Sendable (Input) async throws -> Output
) async throws -> [Output] {
    precondition(limit > 0)
    return try await withThrowingTaskGroup(of: (Int, Output).self) { group in
        var results = [Output?](repeating: nil, count: inputs.count)
        var next = 0

        func addNext() {
            guard next < inputs.count else { return }
            let index = next
            let input = inputs[index]
            next += 1
            group.addTask { (index, try await transform(input)) }
        }

        for _ in 0..<limit { addNext() }             // fill the window
        while let (index, output) = try await group.next() {
            results[index] = output                  // the index restores the order
            addNext()                                // one finished, start one more
        }
        return results.compactMap { $0 }
    }
}

let files = try await mapConcurrently(urls, limit: 4) { try await download($0) }
```

</details>

<details>
<summary>Follow-up: "Why limit it at all?"</summary>

Without a limit, all 50 downloads compete for bandwidth and memory, and each one gets slower. The server may also reject the burst. A limit of 4 to 6 is a sensible start; then measure.

</details>

### Q42. Implement a debounced search.

**Answer first:** Keep the current search `Task`. On each keystroke, cancel it and start a new one that sleeps 300 ms before it calls the API. If the user types again, the sleep throws and the old search never runs.

**Remember:** *Cancel, sleep, search.*

**Say these while you code**

- Use `try` with `Task.sleep`, not `try?`, or a cancelled search carries on (Q13).
- Check for cancellation again after the network call, so an old response can't replace a newer one.
- In SwiftUI, `.task(id: query)` with a sleep at the top does the same job.

<details>
<summary>Code: a search view model</summary>

```swift
@MainActor @Observable
final class SearchViewModel {
    private(set) var results: [Movie] = []
    private(set) var errorMessage: String?
    private let service: any MovieSearching
    private var searchTask: Task<Void, Never>?

    init(service: any MovieSearching) { self.service = service }

    func queryChanged(to query: String) {
        searchTask?.cancel()                                   // drop the last keystroke
        searchTask = Task {
            do {
                try await Task.sleep(for: .milliseconds(300))  // throws if cancelled
                let movies = try await service.search(query)
                try Task.checkCancellation()                   // ignore an old response
                results = movies
                errorMessage = nil
            } catch {
                guard !Task.isCancelled else { return }        // replaced, not failed
                errorMessage = "Search failed. Try again."
            }
        }
    }
}
```

</details>

### Q43. What's the output? Six classic snippets

**Answer first:** Work through each snippet out loud. Ask three questions: which actor is this on, where are the `await`s, and who checks for cancellation?

**Remember:** *Which actor? Where does it pause? Who checks for cancel?*

**Snippet 1: when does a task's body run?**

```swift
@MainActor
func handleTap() {
    Task { print("inside the task") }
    print("after creating it")
}
```

<details>
<summary>Answer 1</summary>

`after creating it`, then `inside the task`. The task waits for its turn on the main actor, which comes only after `handleTap()` returns. With `Task.immediate` (Swift 6.2, iOS 26) the order flips.

</details>

**Snippet 2: two slow increments on one actor**

```swift
actor Counter {
    var value = 0
    func incrementSlowly() async {
        let current = value
        try? await Task.sleep(for: .milliseconds(100))
        value = current + 1
    }
}

let counter = Counter()
async let first: Void = counter.incrementSlowly()
async let second: Void = counter.incrementSlowly()
_ = await (first, second)
print(await counter.value)
```

<details>
<summary>Answer 2</summary>

`1`. Both calls read `0` before either one wakes up. It isn't a data race; it's reentrancy (Q23). Fix it with `value += 1` after the sleep.

</details>

**Snippet 3: `async let` order**

```swift
func work(_ name: String, seconds: Double) async -> String {
    try? await Task.sleep(for: .seconds(seconds))
    print("finished \(name)")
    return name
}

async let a = work("A", seconds: 2)
async let b = work("B", seconds: 1)
print("started")
print(await [a, b])
```

<details>
<summary>Answer 3</summary>

`started`, `finished B`, `finished A`, then `["A", "B"]` after about 2 seconds. Both run at once, but the array keeps the order you wrote.

</details>

**Snippet 4: a cancelled sleep with `try?`**

```swift
let task = Task {
    try? await Task.sleep(for: .seconds(5))
    print("still running, cancelled: \(Task.isCancelled)")
}
task.cancel()
```

<details>
<summary>Answer 4</summary>

`still running, cancelled: true`, right away. The sleep threw, `try?` hid the error, and the task carried on.

</details>

**Snippet 5: a loop that never checks**

```swift
let task = Task {
    for i in 1...3 {
        print(i)
        heavySynchronousWork()
    }
}
task.cancel()
```

<details>
<summary>Answer 5</summary>

`1`, `2`, `3`. `cancel()` only sets a flag, and this loop never looks at it. Add `try Task.checkCancellation()` inside the loop.

</details>

**Snippet 6: task group order**

```swift
let values = await withTaskGroup(of: Int.self) { group in
    for n in [3, 1, 2] {
        group.addTask {
            try? await Task.sleep(for: .seconds(n))
            return n
        }
    }
    var collected: [Int] = []
    for await value in group { collected.append(value) }
    return collected
}
print(values)
```

<details>
<summary>Answer 6</summary>

`[1, 2, 3]`. A group gives you results in the order they finish, not the order you added them.

</details>

## 10. Cheat sheet and mock interview

Read the cheat sheet the night before. Then run the mock interview: answer each question out loud in under 2 minutes, then open it to check the points you should have hit.

**Cheat sheet: async/await and tasks**

- `async` = can pause. `await` = might pause here. Neither one means "background".
- Blocking holds the thread; suspending gives it back. Never block with a semaphore in async code.
- Think actors, not threads. After an `await`, non-main code may resume on another thread.
- Few known calls → `async let`. A list → task group. From sync code → `Task`.
- Structured children finish before the scope ends and are cancelled with their parent.
- `Task` inherits actor, priority and task-locals. `Task.detached` inherits nothing. Neither inherits cancellation.

**Cheat sheet: cancellation, errors and bridging**

- `cancel()` sets a flag. Check it with `Task.checkCancellation()` or `Task.isCancelled`.
- `Task.sleep` throws `CancellationError`; `URLSession` throws `URLError(.cancelled)`. Show no alert for either.
- An error inside `Task { }` disappears unless you catch it there or await `value`.
- Continuation: resume exactly once. Twice crashes; never hangs the caller.
- One callback → continuation. Many callbacks → `AsyncStream` with `onTermination`.

**Cheat sheet: actors and the main actor**

- Data race = same memory, same time. Race condition = wrong order. Actors fix only the first.
- Actor: one task at a time inside; `await` from outside; `nonisolated` for members that touch no protected state.
- Reentrancy: state can change across every `await`. Check and change together.
- Async callers → actor. Small synchronous state → `Mutex` (iOS 18).
- `@MainActor` = main thread, checked by the compiler. View models are `@MainActor`.
- `Task { }` on the main actor stays there. Heavy CPU work needs `@concurrent` or `Task.detached`.

**Cheat sheet: `Sendable`, Swift 6 and app code**

- `Sendable` structs, actors and `@MainActor` classes cross boundaries safely. Classes: freeze, isolate or lock.
- Swift 6 mode turns data-race warnings into errors. For every error, ask who owns the state.
- Swift 6.2: new app projects default to the main actor, and `nonisolated` async functions stay with the caller. `@concurrent` leaves.
- `.task` cancels with the view. In UIKit, store the `Task` and cancel it yourself.
- Endless loop in a `Task`: `[weak self]`, with `guard let self` inside the loop.
- Expose `async` methods so tests can await them.

**Mock interview**

<details>
<summary>1. "What problem does async/await solve, and how is it different from GCD?"</summary>

Hit these: no nested callbacks; the compiler makes every path return or throw; waiting frees the thread; built-in cancellation; actors instead of remembering queues; GCD still in old code. (Q1, Q3, Q5)

</details>

<details>
<summary>2. "A screen makes three independent requests. How do you load it fast?"</summary>

Hit these: `async let` for a fixed number; total time is about the slowest call; an error shows only when awaited; a task group if the count is dynamic or you must fail fast; catch inside a child for optional sections. (Q9, Q10, Q11, Q15)

</details>

<details>
<summary>3. "Explain structured concurrency."</summary>

Hit these: children live in a scope; the parent waits for them; cancellation flows down; errors flow up when awaited; `Task { }` is unstructured, so you own its lifetime. (Q8, Q14)

</details>

<details>
<summary>4. "The user leaves the screen during a request. What should happen?"</summary>

Hit these: `.task` cancels for you, UIKit needs a stored handle; cancellation is only a flag; `URLSession` throws `URLError(.cancelled)`; no error alert; a loop has to check for itself. (Q13, Q35, Q36)

</details>

<details>
<summary>5. "Wrap this delegate or callback API in async/await."</summary>

Hit these: checked continuation; resume exactly once on every path; store it for a delegate and set it to `nil`; `AsyncStream` if it fires many times; `onTermination` to clean up. (Q16, Q17, Q18)

</details>

<details>
<summary>6. "What is an actor, and when would you not use one?"</summary>

Hit these: a reference type with one task inside at a time; `await` from outside; not for UI state (`@MainActor`); not for tiny synchronous state (`Mutex`); reentrancy is the catch. (Q20, Q21, Q24)

</details>

<details>
<summary>7. "This bank account actor went negative. How?"</summary>

Hit these: balance checked, then `await`, then changed; another withdrawal ran in between; no data race, so no compiler warning; await first, then check and change together. (Q19, Q23)

</details>

<details>
<summary>8. "I put the image processing in a Task and the UI still freezes. Why?"</summary>

Hit these: `Task` inherits the main actor; async isn't background; move the CPU work to a `@concurrent` function or `Task.detached`; `nonisolated` alone depends on a Swift 6.2 setting. (Q12, Q27, Q34)

</details>

<details>
<summary>9. "What is Sendable, and how do you make a class conform?"</summary>

Hit these: safe to cross isolation boundaries; structs automatic, actors always; for a class: immutable, `@MainActor`, or `Mutex`; `@unchecked` only with real protection and a comment. (Q29, Q30)

</details>

<details>
<summary>10. "What changed in Swift 6 and 6.2?"</summary>

Hit these: Swift 6 mode makes data races compile errors, per target; 6.2 adds main actor by default for new app projects, caller's actor for `nonisolated` async functions, and `@concurrent` to opt out. (Q32, Q34)

</details>

<details>
<summary>11. "Write an image cache that never downloads the same URL twice."</summary>

Hit these: an actor; an entry is ready or in progress; store the `Task` before the first `await`; later callers join it; remove on failure; inject the fetcher and count downloads in a test. (Q40)

</details>

<details>
<summary>12. "How would you move our app to Swift Concurrency?"</summary>

Hit these: bottom layers first; continuations around old APIs; view models on `@MainActor`; `Sendable` models; complete checking module by module; Swift 6 mode last; wrap SDKs that aren't ready. (Q39)

</details>

## Sources

**Your notes (starting point)**

- [Swift Concurrency Interview Questions & Answers](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/7.SwiftConcurrency.md)
- [Async/Await Interview Questions & Answers](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/6.Async_Await.md)

**Which questions come up most (cross-check of 2026 lists)**

- [Second Talent: Top 30 Swift Interview Questions](https://www.secondtalent.com/interview-guide/swift-developers/): continuations, `async let` vs group vs `Task`, cancellation, reentrancy, `Sendable`, `@MainActor`, Swift 6 and 6.2
- [GoLinuxCloud: iOS Developer Interview Questions](https://www.golinuxcloud.com/ios-developer-interview-questions/): GCD vs async/await, `@MainActor`, actors, `Sendable`, task groups, checked continuations
- [WeCreateProblems: Swift Interview Questions](https://www.wecreateproblems.com/interview-questions/swift-interview-questions): `@MainActor` vs `DispatchQueue.main`, reentrancy, `Task` and `TaskGroup`, `Sendable`
- [Hyring: Top 60 Swift Interview Questions](https://hyring.com/jobseeker-toolkit/interview-questions/technical/swift): actors, `Sendable`, migrating callbacks, a thread-safe cache
- [DEV Community: Top 30 iOS Interview Questions, 2026](https://dev.to/__be2942592/top-30-ios-interview-questions-and-answers-2026-edition-4695): async/await and actors

**Official Swift and Apple references**

- [The Swift Programming Language: Concurrency](https://github.com/swiftlang/swift-book/blob/main/TSPL.docc/LanguageGuide/Concurrency.md)
- [SE-0296 async/await](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0296-async-await.md) · [SE-0300 continuations](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0300-continuation.md) · [SE-0304 structured concurrency](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0304-structured-concurrency.md) · [SE-0306 actors](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0306-actors.md)
- [SE-0461 caller's actor by default and `@concurrent`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) · [SE-0466 default actor isolation](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md)
- [SE-0493 `await` in `defer`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0493-defer-async.md) · [SE-0504 cancellation shields](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0504-task-cancellation-shields.md) · [SE-0520 warning for ignored throwing tasks](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0520-discardableresult-task-initializers.md)
- [Apple: SwiftUI `task(id:)` modifier](<https://developer.apple.com/documentation/swiftui/view/task(id:name:priority:file:line:_:)>)

**Swift 6.2 and 6.4 in practice**

- [Use Your Loaf: Approachable Concurrency in Swift Packages](https://useyourloaf.com/blog/approachable-concurrency-in-swift-packages/) · [Donny Wals: Exploring concurrency changes in Swift 6.2](https://www.donnywals.com/exploring-concurrency-changes-in-swift-6-2)
- [SwiftLee: What's New in Concurrency in Swift 6.4](https://www.avanderlee.com/concurrency/swift-6-4-whats-new-in-concurrency/) · [Matt Massicotte: Unanswered Swift Group Questions, WWDC26](https://www.massicotte.org/blog/wwdc26-unanswered-qa/)
