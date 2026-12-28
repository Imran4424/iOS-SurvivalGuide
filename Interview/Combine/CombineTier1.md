# Combine — Tier 1 (Base): Most Commonly Asked Interview Questions

Dec 25, 2026 · @Imran Hossain

## How to study this doc

Tier 1 is the base of the pyramid: the 44 Combine questions most likely to come up in an iOS interview. Learn these before Tier 2 (retry with backoff, limiting parallel work, multicast, custom operators, test schedulers, bridging to async/await) and Tier 3 (custom publishers, thread safety, real-time streams, migrating a large codebase).

**Every question is a study card**

1. **Answer first:** the 20–30 second answer. Say it before anything else.
2. **Remember:** a one-line hook that brings the idea back.
3. **Key points:** what proves you have really used it.
4. **Folded parts:** tap to open code or a follow-up question. Answer the follow-up out loud first, then open it to check.

**A 5-day study plan**

| Day | Questions | Must-know first |
| --- | --- | --- |
| 1 | Q1–Q13: fundamentals, built-in publishers, subscribers, memory | Q2, Q5, Q10, Q11 |
| 2 | Q14–Q22: subjects, `@Published`, everyday operators | Q15, Q16, Q18, Q20 |
| 3 | Q23–Q32: combining, timing, errors, threads | Q23, Q24, Q27, Q30, Q31 |
| 4 | Q33–Q43: networking, UIKit, SwiftUI, testing, async/await | Q33, Q35, Q37, Q41, Q43 |
| 5 | Q44 output drills, cheat sheet and mock interview (Section 15) | Write Q27 from memory |

**Answer any Combine question in 4 steps**

1. **Define** it in one sentence.
2. **Show** a three-line pipeline, or draw the values on a timeline.
3. **Gotcha:** name what goes wrong: the token, the error or the thread.
4. **Today:** say when you would use async/await or `@Observable` instead.

<details>
<summary>Example: "What is a PassthroughSubject?" in 4 steps</summary>

"It's a publisher I can push values into by calling send. I use it for events, like a Save button tap that feeds a pipeline. It doesn't store anything, so a subscriber that arrives late misses earlier values, and for state I'd use CurrentValueSubject. In new code with a single listener, an AsyncStream can do the same job."

</details>

**Code baseline:** Swift 6, iOS 17+, Combine (iOS 13+). Snippets are whiteboard sketches. `api`, `User`, `Movie` and `cancellables` stand for your own types and properties.

## 1. Combine fundamentals

### Q1. What is Combine, and why would you use it?

**Answer first:** Combine is Apple's framework for handling values that arrive over time, such as text changes, network responses and notifications. You describe a pipeline once: a publisher sends values, operators change them, and a subscriber uses the result.

**Remember:** *Publisher → operators → subscriber.*

**Key points**

- It ships with the system from iOS 13, so there is no package to add.
- **Why teams use it:** taps, text, timers, notifications and requests all become one type you can filter, join, delay and cancel the same way.
- **What it costs:** a learning curve, long generic types, hard-to-read stack traces and easy memory leaks.
- **Status in late 2026:** not deprecated, but it gets few new features. Async/await is the usual default for new one-shot work (Q43).

<details>
<summary>Code: a first pipeline</summary>

```swift
import Combine

var cancellables = Set<AnyCancellable>()

[1, 2, 3, 4, 5].publisher            // publisher
    .filter { $0.isMultiple(of: 2) } // operator: 2, 4
    .map { $0 * 10 }                 // operator: 20, 40
    .sink { print($0) }              // subscriber: prints 20, then 40
    .store(in: &cancellables)        // keeps the subscription alive
```

</details>

<details>
<summary>Follow-up: "What is reactive programming?"</summary>

Treating events as streams you react to, instead of asking for the current value over and over. You say "when the text changes, wait, search, show results", and the pipeline runs each time something new arrives. Combine and RxSwift are both reactive frameworks.

</details>

### Q2. What are publishers, operators and subscribers?

**Answer first:** A publisher describes how values are produced. An operator takes a publisher and returns a new one with changed values. A subscriber asks for values and receives them. Most publishers do nothing until a subscriber attaches.

**Remember:** *Source, filter, tap. No water until the tap opens.*

| Piece | Its job | Examples |
| --- | --- | --- |
| Publisher | Sends values, then may finish or fail | `Just`, `$name`, `dataTaskPublisher` |
| Operator | Changes, filters or joins values | `map`, `filter`, `debounce`, `zip` |
| Subscriber | Asks for values and uses them | `sink`, `assign` |
| Subscription | Links the two; carries requests and cancels | Created for you |
| Subject | A publisher you push values into | `PassthroughSubject`, `CurrentValueSubject` |

<details>
<summary>Follow-up: "Is an operator also a publisher?"</summary>

Yes. Each operator returns a new publisher that wraps the one above it, for example `Publishers.Map`. That's why you can chain them, and why the full type of a long chain is so hard to read (Q18).

</details>

### Q3. What are a publisher's Output and Failure types?

**Answer first:** `Output` is the type of value a publisher sends. `Failure` is the type of error it can end with. If `Failure` is `Never`, the publisher can't fail. The subscriber's types must match both, and the compiler checks it.

**Remember:** *What it sends, and how it can fail.*

| Publisher | Output | Failure |
| --- | --- | --- |
| `Just(5)` | `Int` | `Never` |
| `$name` from `@Published var name = ""` | `String` | `Never` |
| `NotificationCenter` publisher | `Notification` | `Never` |
| `dataTaskPublisher(for:)` | `(data: Data, response: URLResponse)` | `URLError` |
| The same, after `tryMap` or `decode` | Your type | `Error` |

<details>
<summary>Follow-up: "Why doesn't sink(receiveValue:) compile on my request?"</summary>

The one-closure `sink` only exists when `Failure` is `Never`, and a request can fail with `URLError`. Either add the completion closure, or handle the error first with `replaceError` or `catch`.

```swift
// ❌ Doesn't compile: Failure is URLError
URLSession.shared.dataTaskPublisher(for: url)
    .sink { print($0.data.count) }

// ✅ Handle both endings
URLSession.shared.dataTaskPublisher(for: url)
    .sink(
        receiveCompletion: { print($0) },
        receiveValue: { print($0.data.count) }
    )
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "Two publishers have different Failure types. How do you join them?"</summary>

Make the types equal first. Use `setFailureType(to:)` on the one that can't fail, `mapError` to convert one error type into another, or `replaceError` to remove the failure completely.

</details>

### Q4. What happens when you subscribe to a publisher?

**Answer first:** The subscriber attaches and the publisher hands it a subscription. The subscriber asks for a number of values, and the publisher sends up to that many. The stream ends with one completion, finished or failure, or when the subscriber cancels.

**Remember:** *Subscribe → subscription → request → values → one completion.*

```mermaid
sequenceDiagram
    participant S as Subscriber (sink)
    participant P as Publisher
    S->>P: 1. subscribe
    P-->>S: 2. subscription
    S->>P: 3. request(.unlimited)
    P-->>S: 4. value, value, value
    P-->>S: 5. one completion (finished or failure)
    Note over S,P: The subscriber can call cancel() at any time. No completion is sent then.
```

**Key points**

- After a completion, nothing else is ever delivered.
- A failure is a completion too, so one error ends the stream (Q28).
- `sink` and `assign` make the request for you, and they ask for unlimited values.

<details>
<summary>Follow-up: "Do you get a completion when you cancel?"</summary>

No. Cancelling stops the stream silently, so `receiveCompletion` is not called. If you need to react, for example to hide a spinner, use `handleEvents(receiveCancel:)`.

</details>

### Q5. What is the difference between cold and hot publishers?

**Answer first:** A cold publisher starts its work when someone subscribes, and does it again for each subscriber. A hot publisher sends values whether or not anyone is listening, so late subscribers miss the earlier ones.

**Remember:** *Cold is a video on demand; hot is live TV.*

|  | Cold | Hot |
| --- | --- | --- |
| Work starts | When you subscribe | On its own |
| Each subscriber gets | Its own run | The same live values |
| Examples | `Just`, arrays, `dataTaskPublisher`, `Deferred` | Subjects, `@Published`, `NotificationCenter` |

**Key points**

- `CurrentValueSubject` and `@Published` are hot, but they give each new subscriber the current value first.
- `Future` fits neither: it runs once, as soon as you create it (Q8).
- The classic bug: two subscribers on one cold request send **two network calls**. `share()` fixes it (Q35).

### Q6. What is backpressure in Combine?

**Answer first:** Backpressure is how a subscriber controls how many values it gets. It asks for a number, called demand, and the publisher never sends more than that. `sink` and `assign` ask for unlimited, so you rarely see it in app code.

**Remember:** *The subscriber sets the pace.*

**Key points**

- Demand is `.none`, `.max(n)` or `.unlimited`. It only adds up; you can't take it back.
- You meet it in `flatMap(maxPublishers: .max(3))`, which allows three inner publishers at a time, and in custom subscribers.
- A `PassthroughSubject` can't wait. If a subscriber has no demand left, the value is dropped for that subscriber.

<details>
<summary>Code: a subscriber that asks for three values</summary>

```swift
final class ThreeValuesSubscriber: Subscriber {
    typealias Input = Int
    typealias Failure = Never

    func receive(subscription: Subscription) {
        subscription.request(.max(3))        // ask for 3 values
    }

    func receive(_ input: Int) -> Subscribers.Demand {
        print(input)
        return .none                         // don't ask for more
    }

    func receive(completion: Subscribers.Completion<Never>) {
        print("done")
    }
}

(1...10).publisher.subscribe(ThreeValuesSubscriber())
// 1, 2, 3 — "done" never prints, because 7 values are still waiting
```

</details>

## 2. Built-in publishers

### Q7. Which publishers come built in?

**Answer first:** Combine has small ones for fixed results: `Just`, `Empty`, `Fail` and arrays. It has `Future` for one async result. Foundation adds publishers for network requests, notifications, timers and KVO.

**Remember:** *One value, no value, an error, or a system event.*

| Publisher | What it sends | Typical use |
| --- | --- | --- |
| `Just(value)` | One value, then finishes | A fallback inside `catch`, stubs in tests |
| `Empty()` | Nothing, then finishes | Ignore an error quietly |
| `Fail(error:)` | An error straight away | Failure stubs in tests |
| `[1, 2, 3].publisher` | Each element, then finishes | Process a list |
| `Future` | One async result | Wrap a completion handler (Q8) |
| `URLSession.dataTaskPublisher(for:)` | Data and response, or `URLError` | Requests (Q33) |
| `NotificationCenter.publisher(for:)` | Every matching notification | App lifecycle, keyboard |
| `Timer.publish(every:on:in:)` | The date on every tick | Countdowns, polling |
| `object.publisher(for: \.keyPath)` | KVO changes on an `NSObject` | `AVPlayer`, `WKWebView` progress |

<details>
<summary>Code: the Foundation publishers</summary>

```swift
NotificationCenter.default
    .publisher(for: UIApplication.didBecomeActiveNotification)
    .sink { _ in print("active again") }
    .store(in: &cancellables)

Timer.publish(every: 1, on: .main, in: .common)
    .autoconnect()                       // start on the first subscriber
    .sink { date in print(date) }
    .store(in: &cancellables)

player.publisher(for: \.timeControlStatus)   // KVO on AVPlayer
    .sink { status in print(status.rawValue) }
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "Why does Timer need autoconnect()?"</summary>

`Timer.publish` is a connectable publisher: it waits for `connect()` before it ticks, so you can attach several subscribers first. `autoconnect()` calls `connect()` for you when the first subscriber arrives. Forget it and the timer never fires.

</details>

### Q8. What is a Future, and why wrap it in Deferred?

**Answer first:** A `Future` produces one async result, so it's handy for wrapping a completion handler. The catch is that it runs **as soon as you create it**, only once, and gives every subscriber that saved result. `Deferred` delays the work until someone subscribes and repeats it for each subscriber.

**Remember:** *Future runs now; Deferred waits.*

**Key points**

- `retry` does nothing useful on a bare `Future`: it gets the same saved failure again.
- With `Deferred`, each subscription (and each retry) creates a fresh `Future`.
- [Apple's Future page](https://developer.apple.com/documentation/combine/future) points out that async/await can replace it: wrap the old API in `withCheckedThrowingContinuation`.

<details>
<summary>Code: wrap a completion-handler API</summary>

```swift
func user(id: Int) -> AnyPublisher<User, Error> {
    Deferred {
        Future<User, Error> { promise in
            legacyAPI.fetchUser(id: id) { result in   // Result<User, Error>
                promise(result)
            }
        }
    }
    .eraseToAnyPublisher()
}
```

</details>

## 3. Subscribers, cancellation and memory

### Q9. What is the difference between sink and assign?

**Answer first:** `sink` runs your closure for every value, and another one for the completion. `assign` writes every value straight into a property. Use `sink` when you need logic, and `assign` when you only set a value.

**Remember:** *sink runs code; assign sets a property.*

|  | `sink` | `assign(to:on:)` |
| --- | --- | --- |
| You give it | One or two closures | A key path and an object |
| Failing publishers | Yes, with `receiveCompletion` | No, `Failure` must be `Never` |
| Memory risk | Strong `self` in the closure | Holds the object strongly (Q12) |

<details>
<summary>Code: both on a request</summary>

```swift
api.user(id: 42)                          // AnyPublisher<User, Error>
    .receive(on: DispatchQueue.main)
    .sink(
        receiveCompletion: { [weak self] completion in
            if case .failure = completion { self?.showError() }
        },
        receiveValue: { [weak self] user in
            self?.show(user)
        }
    )
    .store(in: &cancellables)

viewModel.$canSubmit                      // Failure is Never
    .assign(to: \.isEnabled, on: loginButton)
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "Why won't assign(to: .text, on: label) compile?"</summary>

`UILabel.text` is `String?`, and the publisher's output must match the property type exactly. Convert it first: `.map { Optional($0) }`, then `.assign(to: \.text, on: label)`.

</details>

### Q10. What is AnyCancellable, and why must you store it?

**Answer first:** `AnyCancellable` is the token `sink` and `assign(to:on:)` give back. It keeps the subscription alive and cancels it when the token is deallocated. If you don't store it, the subscription ends at once and async values never arrive.

**Remember:** *No token, no values.*

**Key points**

- The usual home is `private var cancellables = Set<AnyCancellable>()`, filled with `.store(in: &cancellables)`.
- The owner's lifetime becomes the subscription's lifetime: when the view model goes away, its subscriptions stop.
- `Just(5).sink { print($0) }` prints even without storing, because it sends its value immediately. That's why this bug hides in small tests.
- `Cancellable` is the protocol. `AnyCancellable` is the class that adds cancel-on-deinit.

<details>
<summary>Code: the bug and the fix</summary>

```swift
// ❌ The token is thrown away, so the request is cancelled before it answers
func load() {
    _ = api.feed()
        .sink(receiveCompletion: { _ in }, receiveValue: { print($0.count) })
}

// ✅ The view model owns the token
@MainActor
final class FeedViewModel: ObservableObject {
    @Published private(set) var posts: [Post] = []
    private let api: FeedAPI
    private var cancellables = Set<AnyCancellable>()

    init(api: FeedAPI) { self.api = api }

    func load() {
        api.feed()
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { _ in },
                receiveValue: { [weak self] posts in self?.posts = posts }
            )
            .store(in: &cancellables)
    }
}
```

</details>

<details>
<summary>Follow-up: "What happens to the set if load() runs 100 times?"</summary>

It grows. A finished subscription's token stays in the set until you clear it or the owner is deallocated. It also means 100 requests can overlap. For work that should replace itself, keep one `AnyCancellable?` property and assign to it (Q13).

</details>

### Q11. How do retain cycles happen in Combine, and how do you avoid them?

**Answer first:** `self` stores the token, the token keeps the closure, and the closure holds `self`. Nobody is ever released. Break the loop with `[weak self]` in `sink`, or use `assign(to: &$property)`, which has no cycle.

**Remember:** *self → cancellables → closure → self.*

**Key points**

- `assign(to: \.x, on: self)` stored in `self.cancellables` makes the same cycle, and there's no closure to warn you.
- Streams that never finish (`@Published`, notifications, timers) make the leak permanent.
- **Find it:** put a `print` in `deinit`, close the screen, and open Xcode's Memory Graph if nothing prints.
- A leaked view model keeps reacting, so you also see duplicate requests after reopening the screen.

<details>
<summary>Code: the cycle and two fixes</summary>

```swift
// ❌ self owns the token, the closure owns self
$query
    .sink { self.search($0) }
    .store(in: &cancellables)

// ✅ Fix 1: weak self
$query
    .sink { [weak self] in self?.search($0) }
    .store(in: &cancellables)

// ✅ Fix 2: no closure over self, no token
$name
    .map { "Hello, \($0)" }
    .assign(to: &$greeting)
```

</details>

<details>
<summary>Follow-up: "Does every sink need [weak self]?"</summary>

No. You need it when the closure uses `self` **and** `self` keeps the token, directly or through another object. A closure that only touches a label or a local value can't make this cycle.

</details>

<details>
<summary>Follow-up: "weak or unowned?"</summary>

`weak` by default. `unowned` crashes if a value arrives after the object is gone, and it saves you nothing you would notice.

</details>

### Q12. What is the difference between assign(to:on:) and assign(to:)?

**Answer first:** `assign(to:on:)` writes to any property on an object, returns a token, and holds that object strongly. `assign(to: &$property)` writes to a `@Published` property, returns nothing, and manages its own lifetime. For a view model's own properties, use the second one.

**Remember:** *Writing to self? Use the ampersand.*

|  | `assign(to:on:)` | `assign(to: &$property)` |
| --- | --- | --- |
| Target | Any writable property on a class | Only a `@Published` property |
| Returns | `AnyCancellable` you must store | Nothing |
| Holds the object | Strongly, until the publisher completes | No cycle |
| Available | iOS 13 | iOS 14 |

**Key points**

- [Apple's page](<https://developer.apple.com/documentation/combine/publisher/assign(to:on:)>) spells out the strong reference, and that it is dropped when the publisher completes. So `Just` doesn't leak, but a subject that never completes does (Q44, drill 8).
- `assign(to:on:)` is safe when the target doesn't own the token, like a label inside a view controller.

### Q13. How do you cancel a subscription?

**Answer first:** Call `cancel()` on the token, set it to `nil`, or let its owner be deallocated. The cancel travels up the pipeline, so a running `dataTaskPublisher` request is cancelled too.

**Remember:** *Drop the token, stop the work.*

| You want to | Do this |
| --- | --- |
| Stop one subscription | `token?.cancel()` or `token = nil` |
| Stop all of them | `cancellables.removeAll()` |
| Replace the previous one | Assign to a single `AnyCancellable?` property |
| Stop when the screen goes away | Nothing extra, if the view model owns the tokens |
| Stop old bindings in a reused cell | `cancellables.removeAll()` in `prepareForReuse()` |

<details>
<summary>Code: replace a request, and clean up a cell</summary>

```swift
private var loadToken: AnyCancellable?

func reload(category: Category) {
    loadToken = api.products(in: category)     // the old request is cancelled here
        .receive(on: DispatchQueue.main)
        .sink(
            receiveCompletion: { _ in },
            receiveValue: { [weak self] in self?.products = $0 }
        )
}

final class ProductCell: UICollectionViewCell {
    private let favoriteButton = UIButton()
    private var cancellables = Set<AnyCancellable>()

    func bind(to viewModel: ProductCellViewModel) {
        viewModel.$isFavorite
            .sink { [weak self] in self?.favoriteButton.isSelected = $0 }
            .store(in: &cancellables)
    }

    override func prepareForReuse() {
        super.prepareForReuse()
        cancellables.removeAll()               // stop listening to the old item
    }
}
```

</details>

## 4. Subjects and @Published

### Q14. What is a Subject?

**Answer first:** A subject is a publisher you can push values into by calling `send(_:)`. It's the bridge from ordinary code, such as a button action or a delegate callback, into a Combine pipeline.

**Remember:** *A publisher with a send button.*

**Key points**

- There are two: `PassthroughSubject` for events and `CurrentValueSubject` for state (Q15).
- Subjects are hot, and all subscribers share the same values.
- Keep the subject private and expose an `AnyPublisher`, so only the owner can send (Q18).

<details>
<summary>Follow-up: "What happens after send(completion:)?"</summary>

The subject is finished for good. Later `send` calls are ignored, and a new subscriber gets only the completion. So never complete a subject that represents ongoing events, like button taps.

</details>

### Q15. PassthroughSubject vs CurrentValueSubject: what is the difference?

**Answer first:** `PassthroughSubject` stores nothing: subscribers get only what is sent after they join. `CurrentValueSubject` keeps the latest value and gives it to each new subscriber straight away. Use the first for events and the second for state.

**Remember:** *A doorbell vs a light switch: one rings and is gone, the other is always on or off.*

|  | `PassthroughSubject` | `CurrentValueSubject` |
| --- | --- | --- |
| Starting value | None | Required |
| Read it any time | No | Yes, with `.value` |
| New subscriber gets | Future values only | The current value, then future ones |
| Use for | Taps, "did finish", errors to show once | Login state, settings, download progress |

<details>
<summary>Code: what each subscriber sees</summary>

```swift
let taps = PassthroughSubject<String, Never>()
let score = CurrentValueSubject<Int, Never>(0)

taps.send("early")                 // nobody is listening: lost
score.send(10)                     // stored

taps.sink { print("tap:", $0) }.store(in: &cancellables)
score.sink { print("score:", $0) }.store(in: &cancellables)
// score: 10

taps.send("first")                 // tap: first
score.value = 20                   // score: 20 (same as send(20))
```

</details>

### Q16. How does @Published work?

**Answer first:** `@Published` is a property wrapper that adds a publisher to a class property. You read the value with `name` and the publisher with `$name`. A new subscriber gets the current value first, then every change.

**Remember:** *$name publishes the new value just before name changes.*

**Key points**

- It only works in classes, and it can't fail.
- It sends in `willSet`, so inside `sink` the property still holds the **old** value ([Apple docs](https://developer.apple.com/documentation/combine/published)). Use the value you're given.
- In an `ObservableObject`, every `@Published` change also tells SwiftUI to refresh (Q37).

<details>
<summary>Code: the willSet surprise</summary>

```swift
final class Counter: ObservableObject {
    @Published var count = 0
}

let counter = Counter()
counter.$count
    .sink { print("sent \($0), property is \(counter.count)") }
    .store(in: &cancellables)

counter.count = 1
// sent 0, property is 0
// sent 1, property is 0   ← not updated yet
```

</details>

<details>
<summary>Follow-up: "My table reloads but shows the old data. Why?"</summary>

The `sink` calls `reloadData()`, and the data source reads `viewModel.items`, which hasn't changed yet. Store the value that `sink` gives you, or build a diffable snapshot from it. Adding `receive(on: DispatchQueue.main)` also hides the problem, because delivery moves to a later turn of the main queue.

</details>

### Q17. When would you use CurrentValueSubject instead of @Published?

**Answer first:** Use `@Published` for view model state that a view observes. Use `CurrentValueSubject` when you need something `@Published` can't do: work outside a class property, send an error, or finish the stream.

**Remember:** *@Published for screens, CurrentValueSubject for services.*

|  | `@Published` | `CurrentValueSubject` |
| --- | --- | --- |
| Lives in | A class property | Anywhere |
| Can fail or finish | No | Yes |
| When subscribers run | Before the property changes | After `.value` changes |
| Refreshes SwiftUI | Yes, in an `ObservableObject` | Not by itself |

<details>
<summary>Follow-up: "How do you put a @Published property in a protocol?"</summary>

A protocol can't require the wrapper, so require the value and a publisher separately.

```swift
@MainActor
protocol ProfileViewModeling: AnyObject {
    var name: String { get }
    var namePublisher: AnyPublisher<String, Never> { get }
}

@MainActor
final class ProfileViewModel: ObservableObject, ProfileViewModeling {
    @Published private(set) var name = ""
    var namePublisher: AnyPublisher<String, Never> { $name.eraseToAnyPublisher() }
}
```

</details>

### Q18. What is AnyPublisher, and when do you use eraseToAnyPublisher()?

**Answer first:** `AnyPublisher` hides a publisher's real type and shows only its `Output` and `Failure`. I call `eraseToAnyPublisher()` when a function or property returns a publisher, so callers don't depend on the operators inside, and can't call `send` on my subject.

**Remember:** *Show what it sends, hide how it's built.*

**Key points**

- Without it, a short chain has a type like `Publishers.ReceiveOn<Publishers.Map<…>, DispatchQueue>`, and it changes whenever you add an operator.
- Erase at the boundary, once. Erasing between operators only adds noise.
- It also lets the branches of an `if` or `guard` return the same type (Q27).

<details>
<summary>Code: private subject, public publisher</summary>

```swift
final class CartService {
    private let itemsSubject = CurrentValueSubject<[Item], Never>([])

    var items: AnyPublisher<[Item], Never> {      // callers can listen, not send
        itemsSubject.eraseToAnyPublisher()
    }

    func add(_ item: Item) {
        itemsSubject.value.append(item)
    }
}
```

</details>

<details>
<summary>Follow-up: "Can you use some Publisher instead?"</summary>

Yes, since Swift 5.7: `func items() -> some Publisher<[Item], Never>`. It hides the type without the small cost of erasing. `AnyPublisher` is still needed for protocol requirements, stored properties and functions that return different types from different branches.

</details>

## 5. Transforming and filtering operators

### Q19. What is an operator, and what kinds are there?

**Answer first:** An operator is a method on a publisher that returns a new publisher. I group them by job: transform values, filter them, join streams, control time, handle errors and choose threads.

**Remember:** *Change it, drop it, join it, time it, save it, move it.*

| Job | Operators to know | Question |
| --- | --- | --- |
| Transform | `map`, `tryMap`, `compactMap`, `flatMap`, `decode`, `scan` | Q20, Q22 |
| Filter | `filter`, `removeDuplicates`, `first`, `dropFirst` | Q21 |
| Join | `combineLatest`, `zip`, `merge`, `switchToLatest` | Q23, Q24 |
| Time | `debounce`, `throttle`, `delay`, `timeout` | Q26 |
| Errors | `catch`, `replaceError`, `retry`, `mapError` | Q29 |
| Threads and sharing | `receive(on:)`, `subscribe(on:)`, `share` | Q31, Q35 |
| Debugging | `print`, `handleEvents`, `breakpoint` | Q40 |

<details>
<summary>Follow-up: "Write a pipeline that drops even numbers and squares the rest."</summary>

```swift
(1...5).publisher
    .filter { !$0.isMultiple(of: 2) }   // 1, 3, 5
    .map { $0 * $0 }                    // 1, 9, 25
    .sink { print($0) }
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "How do you write your own operator?"</summary>

Extend `Publisher` and combine operators that already exist. You almost never need a custom publisher type.

```swift
extension Publisher {
    func log(_ name: String) -> some Publisher<Output, Failure> {
        handleEvents(
            receiveOutput: { Swift.print("\(name):", $0) },
            receiveCompletion: { Swift.print("\(name) ended:", $0) }
        )
    }
}

api.feed().log("feed")
```

It says `Swift.print` because `print` on its own would mean Combine's `print()` operator here.

</details>

### Q20. What is the difference between map, tryMap, compactMap and flatMap?

**Answer first:** They differ in what your closure returns. `map` returns a value, `tryMap` returns a value or throws, `compactMap` returns an optional and drops `nil`, and `flatMap` returns a new publisher whose values join the stream.

**Remember:** *Value, value or throw, value or nil, publisher.*

| Operator | Your closure returns | Use it for |
| --- | --- | --- |
| `map` | A value | Pick a field, format text |
| `tryMap` | A value, or throws | Check a status code; `Failure` becomes `Error` |
| `compactMap` | An optional; `nil` is dropped | Parse text, unwrap |
| `flatMap` | A publisher | Start another request |

<details>
<summary>Code: compactMap, map and flatMap</summary>

```swift
["1", "2", "x", "4"].publisher
    .compactMap { Int($0) }             // 1, 2, 4
    .map { $0 * 10 }                    // 10, 20, 40
    .sink { print($0) }
    .store(in: &cancellables)

[7, 8, 9].publisher
    .flatMap { id in api.user(id: id) } // three requests, answers in any order
    .sink(
        receiveCompletion: { _ in },
        receiveValue: { user in print(user.name) }
    )
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "What if you use map where you need flatMap?"</summary>

You get a publisher of publishers: the values are the requests themselves, not their results, and nobody subscribes to them. `flatMap` subscribes to each one and passes its results on. `map` followed by `switchToLatest()` is the other valid choice (Q24).

</details>

### Q21. What do filter and removeDuplicates do?

**Answer first:** `filter` lets through only the values that pass a test. `removeDuplicates` drops a value when it equals the one just before it. Together they stop work that isn't needed, such as searching for the same text twice.

**Remember:** *removeDuplicates only looks one step back.*

**Key points**

- `1, 1, 2, 2, 1` becomes `1, 2, 1`. The last `1` stays, because its neighbour is `2`.
- `removeDuplicates()` needs `Equatable`. For other types, pass your own comparison closure.
- `dropFirst()` skips the first value, for example the current value `@Published` sends when you subscribe.
- `first(where:)` takes the first match, then finishes and cancels upstream.

<details>
<summary>Follow-up: "How would you remove every duplicate, not just neighbours?"</summary>

Remember what you've seen. Keep a `Set` of past values with `scan`, and pass on a value only when it's new. On an endless stream that set keeps growing, so put a limit on it.

</details>

### Q22. What is the difference between scan, reduce and collect?

**Answer first:** `scan` sends a running result after every value. `reduce` sends one final result when the stream finishes. `collect` gathers values into an array, either all of them at the end or in groups.

**Remember:** *scan as you go, reduce at the end.*

| Operator | Result for 1, 2, 3 | Sends |
| --- | --- | --- |
| `scan(0, +)` | 1, 3, 6 | After every value |
| `reduce(0, +)` | 6 | Once, when upstream finishes |
| `collect()` | \[1, 2, 3\] | Once, when upstream finishes |
| `collect(2)` | \[1, 2\], then \[3\] | When each group is full, and the rest at the end |

**Key points**

- `reduce` and `collect()` send **nothing** on a stream that never finishes, like a subject or `@Published`.
- `scan` is good for counters and for building state from a stream of actions.

## 6. Combining operators

### Q23. What is the difference between combineLatest, zip and merge?

**Answer first:** `combineLatest` sends the newest value of every publisher each time any of them changes. `zip` waits for one new value from each and sends them as a pair. `merge` passes values from several publishers of the same type through as one stream.

**Remember:** *Latest of each, pairs in order, one mixed stream.*

```text
Stream A       ──A1──────A2──────────────A3──────────────▶
Stream B       ──────────────────B1──────────────B2──────▶

combineLatest  ──────────────────A2,B1───A3,B1───A3,B2───▶
zip            ──────────────────A1,B1───────────A2,B2───▶
merge          ──A1──────A2──────B1──────A3──────B2──────▶
```

In `zip`, A3 is still waiting for a third B. In `combineLatest`, A1 is never seen, because B had nothing yet.

| Operator | Sends when | You get | Use it for |
| --- | --- | --- | --- |
| `combineLatest` | Any input changes, once all have sent something | A tuple of the latest values | Form validation, filters |
| `zip` | Every input has a new, unpaired value | A tuple of matching values | Two requests you need together |
| `merge` | Any input sends | One value, same type for all | Pull-to-refresh plus "app became active" |

**Key points**

- `combineLatest` stays silent until **every** input has sent once. A `PassthroughSubject` that never fires keeps the whole pipeline quiet.
- An error in any input ends the combined stream.
- For a list of publishers whose length you don't know, use `Publishers.MergeMany(list)`.

<details>
<summary>Code: one line for each</summary>

```swift
$email.combineLatest($password)                 // (String, String)
    .map { email, password in !email.isEmpty && password.count >= 8 }

api.profile().zip(api.settings())               // (Profile, Settings), once

pullToRefresh.merge(with: appBecameActive)      // both Publisher<Void, Never>
```

</details>

### Q24. What is the difference between flatMap and switchToLatest?

**Answer first:** Both handle a stream where each value starts a new publisher, like one request per search text. `flatMap` keeps all of them running and mixes their results. `switchToLatest` cancels the previous one when a new one arrives, so only the newest result gets through.

**Remember:** *flatMap keeps them all; switchToLatest keeps the last.*

```text
                types "du"      types "dune"
                │               │
flatMap         ├─ search "du" (slow) ──────────────▶ answers last
                                ├─ search "dune" ─▶ answers first
                The screen ends on "du": the old answer replaced the new one.

switchToLatest  ├─ search "du" ─✕ cancelled as soon as "dune" arrives
                                ├─ search "dune" ─▶ the only answer
                The screen ends on "dune".
```

**Key points**

- Use `map` + `switchToLatest` when only the newest answer matters: search, a changed filter, a selected tab.
- Use `flatMap` when every result matters: uploading photos, loading details for each ID.
- With `flatMap` in a search field, a slow old response can arrive last and overwrite the new one.

<details>
<summary>Follow-up: "How do you run the inner publishers one at a time?"</summary>

Use `flatMap(maxPublishers: .max(1))`. With an array as the source, the next item waits its turn. With a `PassthroughSubject`, values sent while one is running are dropped, because there is no demand for them (Q6). For a Save button that can be exactly what you want.

</details>

### Q25. How would you build form validation with Combine?

**Answer first:** Join the field publishers with `combineLatest`, turn them into a rule with `map`, and assign the result to a `@Published` flag that the button reads. Every keystroke re-checks the form with no extra code.

**Remember:** *Fields in, one Bool out.*

<details>
<summary>Code: a sign-up view model</summary>

```swift
@MainActor
final class SignUpViewModel: ObservableObject {
    @Published var email = ""
    @Published var password = ""
    @Published var confirmation = ""
    @Published private(set) var passwordError: String?
    @Published private(set) var canSubmit = false

    init() {
        $password.combineLatest($confirmation)
            .map { password, confirmation -> String? in
                if password.count < 8 { return "Use at least 8 characters." }
                if password != confirmation { return "The passwords don't match." }
                return nil
            }
            .assign(to: &$passwordError)

        $email.combineLatest($passwordError)
            .map { email, error in email.contains("@") && error == nil }
            .removeDuplicates()
            .assign(to: &$canSubmit)
    }
}
```

</details>

<details>
<summary>Follow-up: "The error shows before the user has typed anything. How do you fix it?"</summary>

Keep the rule and the message separate. The button always follows the rule. The label shows the message only after the field has been edited or has lost focus, tracked by a flag such as `hasEditedPassword`.

</details>

<details>
<summary>Follow-up: "How do you check that a username is free on the server?"</summary>

Add a second pipeline on `$username`: `debounce`, `removeDuplicates`, `map` to the request, `switchToLatest`. Then join its result with the local rules using `combineLatest`. It has the same shape as search (Q27).

</details>

## 7. Timing operators and search

### Q26. What is the difference between debounce and throttle?

**Answer first:** `debounce` waits until values stop coming for a set time, then sends the last one. `throttle` sends at most one value per interval while they keep coming. Search uses debounce; scrolling uses throttle.

**Remember:** *Debounce waits for quiet; throttle keeps a steady pace.*

```text
time (ms)   0        300      600      900      1200     1500
User types  a──b──c─────d─────────────────e──f──────────────▶
debounce    ─────────────────────d────────────────────f─────▶
throttle    a────────c────────d───────────e────────f────────▶
```

*Interval 300 ms, throttle with `latest: true`. Debounce sends two values, throttle sends five.*

|  | `debounce` | `throttle` |
| --- | --- | --- |
| Non-stop input | Sends nothing until it pauses | Keeps sending, once per interval |
| Which value | The last one before the pause | The newest or the first in the interval (`latest:`) |
| Use for | Search text, autosave | Scroll position, location, repeated taps |

<details>
<summary>Follow-up: "Which one stops double taps on a Pay button?"</summary>

`throttle` with `latest: false`: the first tap goes through at once and the extra taps are ignored. It isn't enough for payments, though. Also disable the button while the request runs, and send an idempotency key so the server charges only once.

</details>

### Q27. How would you build search-as-you-type?

**Answer first:** Debounce the text, drop repeated values, map each query to a request, and use `switchToLatest` so an old request is cancelled when the text changes. Handle errors inside each request, so one failure doesn't end search.

**Remember:** *debounce → removeDuplicates → map → switchToLatest.*

<details>
<summary>Code: the full view model</summary>

```swift
protocol MovieAPI {
    func search(_ query: String) -> AnyPublisher<[Movie], Error>
}

enum SearchState: Equatable {
    case idle, loading, loaded([Movie]), failed(String)
}

@MainActor
final class MovieSearchViewModel: ObservableObject {
    @Published var query = ""
    @Published private(set) var state: SearchState = .idle

    init(api: MovieAPI) {
        $query
            .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
            .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main) // 1
            .removeDuplicates()                                              // 2
            .map { query -> AnyPublisher<SearchState, Never> in              // 3
                guard !query.isEmpty else {
                    return Just(SearchState.idle).eraseToAnyPublisher()
                }
                return api.search(query)
                    .receive(on: DispatchQueue.main)                         // 4
                    .map { SearchState.loaded($0) }
                    .catch { _ in Just(SearchState.failed("Search failed. Try again.")) } // 5
                    .prepend(.loading)
                    .eraseToAnyPublisher()
            }
            .switchToLatest()                                                // 6
            .assign(to: &$state)                                             // 7
    }
}
```

</details>

**Explain every line**

1. `debounce` waits for a 300 ms pause, so "dune" is one request, not four.
2. `removeDuplicates` skips the request when the text ends up the same.
3. `map` turns a query into a publisher. An empty query returns `idle`, which also cancels a running search and clears the list.
4. `receive(on:)` moves the answer to the main queue before any view model closure runs (Q31).
5. `catch` sits inside, so only this request fails (Q30).
6. `switchToLatest` cancels the previous request.
7. `assign(to: &$state)` needs no token and makes no retain cycle.

<details>
<summary>Follow-up: "How would you do this without Combine?"</summary>

In SwiftUI, `.task(id:)` cancels the old task each time the query changes, so a short sleep acts as the debounce:

```swift
.task(id: model.query) {
    try? await Task.sleep(for: .milliseconds(300))
    guard !Task.isCancelled else { return }
    await model.search()
}
```

</details>

## 8. Error handling

### Q28. How do errors work in a Combine pipeline?

**Answer first:** An error travels down the pipeline as a completion and **ends the subscription**. No more values arrive, even if the source could send more. An operator such as `catch` or `replaceError` can stop the error on its way and send something else.

**Remember:** *One error ends the stream.*

**Key points**

- An error skips `map`, `filter` and the rest, and goes straight to the next error operator or to `receiveCompletion`.
- Any `try` operator (`tryMap`, `tryFilter`) changes `Failure` to `Error`. Use `mapError` to get your own type back.
- Publishers that feed the UI should have `Failure == Never`. Turn errors into state, such as `.failed(message)`, before they reach the view.

<details>
<summary>Code: read the completion</summary>

```swift
api.feed()
    .receive(on: DispatchQueue.main)
    .sink(
        receiveCompletion: { [weak self] completion in
            switch completion {
            case .finished: break
            case .failure(let error): self?.message = error.localizedDescription
            }
        },
        receiveValue: { [weak self] posts in self?.posts = posts }
    )
    .store(in: &cancellables)
```

</details>

### Q29. What do catch, replaceError, retry and mapError do?

**Answer first:** `retry` subscribes again after a failure. `catch` switches to a fallback publisher. `replaceError` sends one default value and finishes. `mapError` only changes the error's type. A common order is retry first, then fall back.

**Remember:** *Try again, switch, default, translate.*

| Operator | What it does | Failure afterwards |
| --- | --- | --- |
| `retry(2)` | Subscribes again up to 2 times (3 attempts in all) | Unchanged |
| `catch` | Replaces the failed stream with another publisher | The fallback's type |
| `replaceError(with:)` | Sends one value, then finishes | `Never` |
| `mapError` | Converts the error to your type | Your type |
| `setFailureType(to:)` | Gives a `Never` publisher a failure type | Your type |

<details>
<summary>Code: retry, then fall back to the cache</summary>

```swift
api.feed()
    .retry(2)                                // up to 3 attempts
    .receive(on: DispatchQueue.main)
    .catch { [cachedPosts] _ in Just(cachedPosts) }
    .sink { [weak self] posts in self?.posts = posts }   // Failure is Never now
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "When is retry a bad idea?"</summary>

- **Requests that change data.** Repeating a payment can charge twice. [Apple's guide](https://developer.apple.com/documentation/foundation/processing-url-session-data-task-results-with-combine) says to retry only a few times and only idempotent requests.
- **Errors that won't change.** A 404 or a decoding error fails the same way again.
- **A bare Future.** It replays the saved failure (Q8).

`retry` also doesn't wait between attempts. Retrying with a growing delay is a Tier 2 topic.

</details>

### Q30. How do you keep a stream alive after an error?

**Answer first:** Handle the error on the **inner** publisher. Put `catch` or `replaceError` inside the closure of `flatMap` or `map` + `switchToLatest`, not after it. The one request fails, and the outer stream of taps or text carries on.

**Remember:** *Catch inside, not outside.*

```swift
// ❌ The first failure ends everything: later taps do nothing
refreshTaps
    .flatMap { _ in api.feed().receive(on: DispatchQueue.main) }
    .map { FeedState.loaded($0) }
    .catch { _ in Just(FeedState.failed) }
    .assign(to: &$state)

// ✅ Each request handles its own error: refreshTaps keeps working
refreshTaps
    .map { _ in
        api.feed()
            .receive(on: DispatchQueue.main)
            .map { FeedState.loaded($0) }
            .catch { _ in Just(FeedState.failed) }
            .prepend(.loading)
    }
    .switchToLatest()
    .assign(to: &$state)
```

**Why the first version breaks:** `catch` replaces the whole stream above it, taps included, with `Just`. `Just` sends one value and finishes, so the pipeline is over. Interviewers like this question because the screen looks fine until the first failure.

## 9. Schedulers and threading

### Q31. What is the difference between receive(on:) and subscribe(on:)?

**Answer first:** `receive(on:)` decides where everything **below** it runs, usually the main queue before a UI update. `subscribe(on:)` decides where the work **above** it starts: subscribing, requesting values and cancelling. In app code you need `receive(on:)` far more often.

**Remember:** *receive = downstream, subscribe = upstream.*

|  | `receive(on:)` | `subscribe(on:)` |
| --- | --- | --- |
| Affects | Values and completion below it | Subscribe, request and cancel above it |
| Position in the chain | Matters: only what comes after it moves | Matters much less |
| Typical use | Back to main before the UI | Start slow synchronous work off main |

**Key points**

- Both take a **scheduler**, which says when and where work runs. `DispatchQueue`, `OperationQueue` and `RunLoop` are all schedulers.
- `dataTaskPublisher` delivers on a background queue whatever you pass to `subscribe(on:)`. You still need `receive(on: DispatchQueue.main)`.
- Decode first, then move to main, so the parsing stays off the main thread.

<details>
<summary>Code: slow work in the background, result on main</summary>

```swift
nonisolated struct ReportLoader {          // its closures don't belong to the main actor
    func report() -> AnyPublisher<Report, Never> {
        Deferred { Just(readLargeFile()) }                            // slow and synchronous
            .subscribe(on: DispatchQueue.global(qos: .userInitiated)) // starts off main
            .map { parse($0) }                                        // still in the background
            .eraseToAnyPublisher()
    }
}

// In a @MainActor view model
loader.report()
    .receive(on: DispatchQueue.main)
    .sink { [weak self] report in self?.report = report }
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "My pipeline compiles in Swift 6 but crashes at runtime. Why?"</summary>

A closure written inside a `@MainActor` class is treated as main-actor code. Combine's API doesn't tell the compiler which queue will call it. In Swift 6 mode a runtime check runs when the closure is called, and the app stops if it isn't on the main actor ([Matt Massicotte explains it](https://www.massicotte.org/combine-annotations/)).

Put `receive(on: DispatchQueue.main)` **before** the first closure you write in that class, not only before `sink`. That's why Q27 does it straight after the request.

</details>

### Q32. DispatchQueue.main or RunLoop.main?

**Answer first:** Both deliver on the main thread. `RunLoop.main` waits while the user is scrolling, so updates appear only when the scroll ends. `DispatchQueue.main` keeps delivering. Use `DispatchQueue.main` for UI updates.

**Remember:** *RunLoop waits for the finger to lift.*

**Key points**

- As a scheduler, `RunLoop.main` runs work only in the run loop's **default** mode. Scrolling switches the loop to **tracking** mode ([Swift Forums](https://forums.swift.org/t/runloop-main-or-dispatchqueue-main-when-using-combine-scheduler/26635/27)).
- It's the same reason a `Timer` in default mode stops while you scroll. Use `.common` for timers.

<details>
<summary>Follow-up: "I'm already on main. Does receive(on: DispatchQueue.main) deliver immediately?"</summary>

No. It always schedules the value for a later turn of the main queue. That can cause a short flicker of the placeholder, and a test that checks the result on the next line will fail. If the source already sends on main, leave `receive(on:)` out.

</details>

## 10. Networking and sharing

### Q33. How do you make a network request with Combine?

**Answer first:** Start with `URLSession.dataTaskPublisher`, check the status code in `tryMap`, turn the JSON into a model with `decode`, and map errors to your own type. The caller moves to the main queue and stores the token.

**Remember:** *Request → check → decode → main → store.*

**Key points**

- A 404 or 500 is **not** a failure for `dataTaskPublisher`. It fails only when there's no response at all, so check the status yourself.
- The request starts when you subscribe, and it's cancelled with the token.
- The client doesn't call `receive(on:)`. The caller knows which queue it needs.

<details>
<summary>Code: a small generic client</summary>

```swift
enum APIError: Error {
    case badStatus(Int), network(URLError), decoding, unknown
}

nonisolated struct APIClient {
    var session = URLSession.shared

    func get<T: Decodable>(_ url: URL, as type: T.Type = T.self) -> AnyPublisher<T, APIError> {
        session.dataTaskPublisher(for: url)
            .tryMap { output -> Data in
                guard let http = output.response as? HTTPURLResponse else {
                    throw APIError.unknown
                }
                guard (200..<300).contains(http.statusCode) else {
                    throw APIError.badStatus(http.statusCode)
                }
                return output.data
            }
            .decode(type: T.self, decoder: JSONDecoder())
            .mapError { error -> APIError in
                switch error {
                case let error as APIError: return error
                case let error as URLError: return .network(error)
                case is DecodingError: return .decoding
                default: return .unknown
                }
            }
            .eraseToAnyPublisher()
    }
}
```

</details>

<details>
<summary>Follow-up: "And with async/await?"</summary>

The same steps, in plain top-to-bottom code. For a single request this is the better choice today.

```swift
func get<T: Decodable>(_ url: URL, as type: T.Type = T.self) async throws -> T {
    let (data, response) = try await URLSession.shared.data(from: url)
    guard let http = response as? HTTPURLResponse else { throw APIError.unknown }
    guard (200..<300).contains(http.statusCode) else {
        throw APIError.badStatus(http.statusCode)
    }
    return try JSONDecoder().decode(T.self, from: data)
}
```

</details>

### Q34. How do you run dependent requests, and parallel ones?

**Answer first:** When the second request needs the first one's result, chain them with `flatMap`. When they don't depend on each other, use `zip`: both run at the same time, and you get one value when both are done.

**Remember:** *Needs the answer? flatMap. Needs both? zip.*

<details>
<summary>Code: one after the other, and side by side</summary>

```swift
// In a repository: the second request needs the first one's result
func orders(userID: Int) -> AnyPublisher<[Order], APIError> {
    api.user(id: userID)
        .flatMap { user in api.orders(accountID: user.accountID) }
        .eraseToAnyPublisher()
}

// In a view model: both at the same time, update once
api.profile()
    .zip(api.settings())
    .receive(on: DispatchQueue.main)
    .sink(
        receiveCompletion: { [weak self] completion in
            if case .failure = completion { self?.state = .failed }
        },
        receiveValue: { [weak self] profile, settings in
            self?.state = .loaded(profile, settings)
        }
    )
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "If one request fails, can you still show the other?"</summary>

Yes. `zip` fails when either side fails, so remove the failure from the optional part first:

```swift
let settings = api.settings()
    .map { Optional($0) }
    .replaceError(with: nil)          // nil means "show the defaults"
```

</details>

<details>
<summary>Follow-up: "What if you have a list of 20 IDs?"</summary>

Use `Publishers.MergeMany(ids.map { api.user(id: $0) }).collect()`. All requests run together, and you get one array in the order they **finished**, not the order you asked. Sort it afterwards if order matters.

</details>

### Q35. What does share() do?

**Answer first:** `share()` lets several subscribers use one run of a publisher. Without it, each subscriber to a network publisher sends its own request.

**Remember:** *One request, many listeners.*

**Key points**

- It starts on the **first** subscriber. Later subscribers miss what was already sent, and get only the completion if the stream has finished.
- It doesn't keep the last value. To give late subscribers the latest result, store it in a `CurrentValueSubject` or a `@Published` property.
- [Apple describes it](<https://developer.apple.com/documentation/combine/publisher/share()>) as `multicast` with a `PassthroughSubject`, plus an automatic `autoconnect()`.

<details>
<summary>Code: one request for two labels</summary>

```swift
let profile = api.profile()
    .receive(on: DispatchQueue.main)
    .share()

profile
    .sink(receiveCompletion: { _ in },
          receiveValue: { [weak self] in self?.nameLabel.text = $0.name })
    .store(in: &cancellables)

profile
    .sink(receiveCompletion: { _ in },
          receiveValue: { [weak self] in self?.cityLabel.text = $0.city })
    .store(in: &cancellables)
```

</details>

<details>
<summary>Follow-up: "The second subscriber gets nothing. Why?"</summary>

The first subscriber started the stream, and it finished before the second one joined. This always happens when the source is synchronous, like `[1, 2, 3].publisher.share()`. Use `multicast` and call `connect()` once every subscriber is attached.

</details>

## 11. Combine with UIKit and SwiftUI

### Q36. How do you connect a view model to a UIKit screen with Combine?

**Answer first:** The view model exposes `@Published` state. In `viewDidLoad` the view controller subscribes to each `$property`, updates its views with `[weak self]`, and stores the tokens. User input goes the other way, from control actions into the view model.

**Remember:** *State flows down, input flows up.*

**Key points**

- Subscribe once, in `viewDidLoad`. Doing it in `viewWillAppear` adds another set of subscriptions each time the screen appears.
- `$property` sends the current value on subscribe, so the first render needs no extra code.
- Update the UI from the value you receive, not by reading the property back (Q16).

<details>
<summary>Code: a login screen</summary>

```swift
@MainActor
final class LoginViewModel: ObservableObject {
    @Published var email = ""
    @Published private(set) var canSubmit = false

    init() {
        $email
            .map { $0.contains("@") }
            .removeDuplicates()
            .assign(to: &$canSubmit)
    }
}

final class LoginViewController: UIViewController {
    private let viewModel = LoginViewModel()
    private let emailField = UITextField()
    private let loginButton = UIButton(configuration: .filled())
    private var cancellables = Set<AnyCancellable>()

    override func viewDidLoad() {
        super.viewDidLoad()

        // Input: view → view model
        emailField.addAction(UIAction { [weak self] _ in
            guard let self else { return }
            viewModel.email = emailField.text ?? ""
        }, for: .editingChanged)

        // State: view model → view
        viewModel.$canSubmit
            .sink { [weak self] in self?.loginButton.isEnabled = $0 }
            .store(in: &cancellables)
    }
}
```

</details>

<details>
<summary>Follow-up: "UIKit has no publisher for button taps. What do you do?"</summary>

Feed a `PassthroughSubject` from the button's action, then build the pipeline on the subject:

```swift
let saveTaps = PassthroughSubject<Void, Never>()
saveButton.addAction(UIAction { _ in saveTaps.send() }, for: .touchUpInside)
```

For text fields, `NotificationCenter` also has `UITextField.textDidChangeNotification`. Some teams use the CombineCocoa library.

</details>

### Q37. How does SwiftUI use Combine?

**Answer first:** An `ObservableObject` has a publisher called `objectWillChange`. Every `@Published` change fires it, and SwiftUI refreshes each view that holds the object with `@StateObject` or `@ObservedObject`. A view can also listen to any publisher with `.onReceive`.

**Remember:** *@Published changes → objectWillChange fires → the view refreshes.*

**Key points**

- `@StateObject` creates and owns the object. `@ObservedObject` is for an object passed in from outside. Mix them up and the state resets when the parent refreshes.
- Change `@Published` values on the main thread. SwiftUI logs a runtime warning if you publish from a background thread.
- Don't create a publisher inside `body`. Each refresh makes a new one, so a timer or request starts again.

<details>
<summary>Follow-up: "onReceive vs onChange?"</summary>

|  | `onReceive` | `onChange` |
| --- | --- | --- |
| Watches | A publisher | A value |
| Runs | Every time the publisher sends, even the same value | Only when the value is different after an update |
| Use for | Timers, notifications, view model events | Reacting to `@State` or a model property |

</details>

<details>
<summary>Follow-up: "When do you call objectWillChange.send() yourself?"</summary>

When the object's data changes but isn't `@Published`: for example a computed property that reads a legacy manager. Call it just before the change, so SwiftUI knows to refresh.

</details>

### Q38. With @Observable, do you still need Combine in SwiftUI?

**Answer first:** Not for screen state. `@Observable` (iOS 17) doesn't use Combine at all: SwiftUI tracks which properties each view reads and refreshes only those views. Combine is still useful behind it, for streams you need to debounce, join or filter.

**Remember:** *Observation for state, Combine for streams.*

|  | `ObservableObject` | `@Observable` |
| --- | --- | --- |
| Mark properties | `@Published` | Nothing |
| The view owns it with | `@StateObject` | `@State` |
| Passed in | `@ObservedObject` | Plain property, or `@Bindable` for `$` bindings |
| A change refreshes | Every view that holds the object | Only views that read that property |
| Has a publisher | Yes, `$name` | No |

<details>
<summary>Follow-up: "How do you debounce a property on an @Observable model?"</summary>

There's no `$query` any more, so choose one:
- `.task(id: model.query)` with a short sleep (Q27). This is the simplest in SwiftUI.
- `didSet` on the property that sends into a private subject, if you want to keep the pipeline.
- `Observations`, an async sequence of changes to `@Observable` models, on [iOS 26 and later](https://developer.apple.com/documentation/observation/observations).

</details>

## 12. Testing and debugging

### Q39. How do you test code that uses Combine?

**Answer first:** Subscribe in the test, collect the values in an array, trigger the change, and compare. If the pipeline waits for time or changes queue, wait with an expectation, or inject the scheduler so the test controls time.

**Remember:** *Subscribe, trigger, compare.*

**Key points**

- If nothing in the pipeline waits or switches queue, values arrive at once and you can assert on the next line.
- Stub the API with `Just` for success and `Fail` for errors. No network is needed.
- Store the token in the test, or nothing arrives (Q10).
- Swift Testing's `confirmation` doesn't wait for late events by itself, so many teams keep `XCTestExpectation` for async pipelines.

<details>
<summary>Code: a synchronous test and an async one</summary>

```swift
// Synchronous: the sign-up form from Q25
@MainActor @Test func formBecomesValid() {
    let viewModel = SignUpViewModel()
    var values: [Bool] = []
    let token = viewModel.$canSubmit.sink { values.append($0) }

    viewModel.email = "ana@example.com"
    viewModel.password = "password1"
    viewModel.confirmation = "password1"

    #expect(values == [false, true])
    token.cancel()
}

// Async: the search from Q27, with its real 300 ms debounce
struct StubMovieAPI: MovieAPI {
    var movies: [Movie] = []
    func search(_ query: String) -> AnyPublisher<[Movie], Error> {
        Just(movies).setFailureType(to: Error.self).eraseToAnyPublisher()
    }
}

@MainActor
final class MovieSearchTests: XCTestCase {
    func testShowsResults() {
        let viewModel = MovieSearchViewModel(api: StubMovieAPI(movies: [.dune]))
        let loaded = expectation(description: "results loaded")
        let token = viewModel.$state
            .first { $0 == .loaded([.dune]) }
            .sink { _ in loaded.fulfill() }

        viewModel.query = "dune"
        wait(for: [loaded], timeout: 2)
        token.cancel()
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you test debounce without waiting?"</summary>

Pass the scheduler into the view model instead of writing `DispatchQueue.main` inside it. In production pass the real queue; in tests pass a test scheduler and move its clock with `advance(by:)`. Combine doesn't include one, so most teams use Point-Free's `combine-schedulers` package. Tier 2 covers it in code.

</details>

### Q40. A pipeline does nothing. How do you debug it?

**Answer first:** I add `.print()` to see where the events stop: subscription, request, value, completion or cancel. Then I check the usual causes: the token wasn't stored, an earlier error ended the stream, or one input has never sent a value.

**Remember:** *Print first, then check token, error, input.*

**Checklist**

1. Is the `AnyCancellable` stored, and is its owner still alive? (Q10)
2. Did an earlier error or completion end the stream? (Q28, Q30)
3. Did you subscribe to a `PassthroughSubject` after it sent? (Q15)
4. Is `combineLatest` or `zip` waiting for an input that has never sent? (Q23)
5. Is `reduce` or `collect()` waiting for a finish that never comes? (Q22)
6. Is a connectable publisher, like `Timer`, missing `autoconnect()`? (Q7)

<details>
<summary>Code: print and handleEvents</summary>

```swift
api.search("dune")
    .print("search")            // every event, with this prefix
    .handleEvents(
        receiveOutput: { print("got \($0.count) movies") },
        receiveCancel: { print("cancelled") }
    )
    .sink(receiveCompletion: { _ in }, receiveValue: { _ in })
    .store(in: &cancellables)

// search: receive subscription: (…)
// search: request unlimited
// search: receive value: ([…])
// search: receive finished
```

`breakpointOnError()` pauses the debugger at the moment an error passes through.

</details>

## 13. Combine vs the alternatives

### Q41. What is the difference between Combine and async/await?

**Answer first:** Async/await fits work that gives **one** answer, like a request. Combine fits **many** values over time that you want to debounce, join or filter. Async/await is easier to read, and Swift 6 checks it for data races, so it's my default for one-shot work.

**Remember:** *One answer: await. Many values: a stream.*

|  | Combine | Swift Concurrency |
| --- | --- | --- |
| Best for | Streams, UI bindings, timing | Requests, step-by-step work |
| Style | A chain of operators | Ordinary code with `await` |
| Cancel | Drop the `AnyCancellable` | Cancel the `Task` |
| Errors | Typed `Failure`; one error ends the stream | `throws` and `do`/`catch` |
| Threads | You choose with `receive(on:)` | Actors, checked by the compiler |
| Availability | iOS 13 | iOS 13 with Xcode 13.2 or later |

<details>
<summary>Follow-up: "Does AsyncSequence replace Combine?"</summary>

Partly. `for await` handles a stream of values, and Apple's open-source Swift Async Algorithms package adds `debounce`, `merge`, `combineLatest` and `zip`. The gap is sharing: an `AsyncStream` is meant for one consumer, while a subject sends to many subscribers.

</details>

<details>
<summary>Follow-up: "How do you use both in one project?"</summary>

Convert at the edges, not in the middle of a pipeline.

```swift
// Publisher → async: every publisher has .values (iOS 15)
for await isOnline in monitor.isOnlinePublisher.values {
    banner.isHidden = isOnline
}

// Completion handler → async: skip Future completely
func user(id: Int) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        legacyAPI.fetchUser(id: id) { continuation.resume(with: $0) }
    }
}
```

One trap: `.values` asks for one value at a time. If a `PassthroughSubject` sends while your loop is busy, that value is dropped (Q6). Add `.buffer(size:prefetch:whenFull:)` before `.values` when you can't lose any.

</details>

### Q42. Combine vs delegates, closures, NotificationCenter and RxSwift?

**Answer first:** Delegates, closures and notifications each deliver events in their own way. Combine gives them all one type, so you can join, filter and cancel them the same way. For one simple callback, a closure or delegate is still the better tool.

**Remember:** *One callback: closure. Several events to join: Combine.*

| Tool | Shape | Choose it when |
| --- | --- | --- |
| Closure | One caller, one answer | A button action, a single result |
| Delegate | One to one, several methods | A long relationship, like a table view |
| `NotificationCenter` | One to many, untyped data | System events, distant parts of the app |
| Combine | One to many, typed, with operators | You need to join, delay or filter events |

<details>
<summary>Follow-up: "How does Combine compare with RxSwift?"</summary>

The ideas are the same and the names differ:

| RxSwift | Combine |
| --- | --- |
| `Observable` | `Publisher` |
| `Observer` | `Subscriber` |
| `DisposeBag` | `Set<AnyCancellable>` |
| `PublishSubject` | `PassthroughSubject` |
| `BehaviorSubject` | `CurrentValueSubject` |
| `observe(on:)` | `receive(on:)` |
| `flatMapLatest` | `map` + `switchToLatest` |

Three real differences: Combine's errors are typed, Combine has backpressure, and Combine is built into Apple's systems. RxSwift is a third-party package with ready-made UIKit bindings (RxCocoa).

</details>

### Q43. Would you use Combine in a new app today?

**Answer first:** Not as the default. I'd use async/await for requests and `@Observable` for screen state, and keep Combine for event-heavy features or where the codebase already uses it. It isn't deprecated, so I wouldn't rewrite code that works.

**Remember:** *Not deprecated, not the default.*

**Key points**

- Apple's own [Combine guide](https://developer.apple.com/documentation/combine/using-combine-for-your-app-s-asynchronous-code) says async/await removes the need for completion handlers and Combine futures.
- In February 2026, developers found that the instructions for Xcode 26.3's coding agent tell it to prefer async/await over Combine ([Michael Tsai](https://mjtsai.com/blog/2026/02/04/xcode-26-3/)). That shows direction. It isn't a deprecation.
- Many existing apps still depend on `@Published`, subjects and Combine-based services, so you'll be asked to read, fix and extend them.

<details>
<summary>Follow-up: "How would you move a Combine app to async/await?"</summary>

Slowly, and from the edges:
1. Start with one-shot requests: `AnyPublisher<T, Error>` becomes `async throws -> T`.
2. Bridge the rest with `.values`, so old and new code work side by side.
3. Move screens from `ObservableObject` to `@Observable` when you touch them.
4. Leave debounce and join pipelines until last, and write tests for them before you change anything.

</details>

## 14. Predict the output

### Q44. What does this code print?

**Answer first:** Read it in order and ask four questions. Is anyone subscribed yet? Is the source hot or cold? Has something ended the stream? Is the token stored? Say your reasoning out loud, because the interviewer is scoring that too.

**Remember:** *Who is listening, since when, and is it over?*

In every drill, `cancellables` is a `Set<AnyCancellable>` that stays alive. Decide on your answer before you open the fold.

**Drill 1: the missing token**

```swift
func run() {
    _ = Just(5).sink { print("just", $0) }
    _ = URLSession.shared.dataTaskPublisher(for: url)
        .sink(receiveCompletion: { print("done", $0) },
              receiveValue: { print("bytes", $0.data.count) })
}
run()
```

<details>
<summary>Answer</summary>

`just 5`, and nothing else. `Just` sends its value during `sink`, before the token goes away. The request needs time, and it's cancelled as soon as its token is dropped. Cancelling doesn't call `receiveCompletion`. (Q10, Q13)

</details>

**Drill 2: the late subscriber**

```swift
let event = PassthroughSubject<Int, Never>()
let state = CurrentValueSubject<Int, Never>(1)

event.send(2)
state.send(2)

event.sink { print("event", $0) }.store(in: &cancellables)
state.sink { print("state", $0) }.store(in: &cancellables)

event.send(3)
state.send(3)
```

<details>
<summary>Answer</summary>

`state 2`, `event 3`, `state 3`. The passthrough subject lost its first value because nobody was listening. The current value subject gives a new subscriber its latest value, which is 2 and not the starting 1. (Q15)

</details>

**Drill 3: combineLatest, then zip**

```swift
let a = PassthroughSubject<Int, Never>()
let b = PassthroughSubject<String, Never>()

a.combineLatest(b).sink { print($0) }.store(in: &cancellables)

a.send(1)
a.send(2)
b.send("x")
a.send(3)
b.send("y")
// Now replace combineLatest with zip. What changes?
```

<details>
<summary>Answer</summary>

`combineLatest`: `(2, "x")`, `(3, "x")`, `(3, "y")`. It waits until both have a value, so 1 is never seen.

`zip`: `(1, "x")`, `(2, "y")`. It pairs first with first and second with second. The 3 is still waiting for a partner. (Q23)

</details>

**Drill 4: Future, then Deferred**

```swift
let work = Future<Int, Never> { promise in
    print("working")
    promise(.success(42))
}
print("before subscribe")
work.sink { print("A", $0) }.store(in: &cancellables)
work.sink { print("B", $0) }.store(in: &cancellables)
// Now wrap the Future in Deferred { }. What changes?
```

<details>
<summary>Answer</summary>

`Future`: `working`, `before subscribe`, `A 42`, `B 42`. The closure runs at creation, once, and the result is saved.

`Deferred`: `before subscribe`, `working`, `A 42`, `working`, `B 42`. The work waits for a subscriber and runs again for each one. (Q8)

</details>

**Drill 5: an error in the middle**

```swift
struct BadValue: Error {}

[1, 2, 3].publisher
    .tryMap { value -> Int in
        if value == 2 { throw BadValue() }
        return value * 10
    }
    .sink(receiveCompletion: { print($0) }, receiveValue: { print($0) })
    .store(in: &cancellables)
```

<details>
<summary>Answer</summary>

`10`, then a failure completion with `BadValue()`. The 3 is never processed, because the error ended the stream. (Q28)

</details>

**Drill 6: life after catch**

```swift
let numbers = PassthroughSubject<Int, Error>()

numbers
    .catch { _ in Just(-1) }
    .sink(receiveCompletion: { print($0) }, receiveValue: { print($0) })
    .store(in: &cancellables)

numbers.send(1)
numbers.send(completion: .failure(URLError(.timedOut)))
numbers.send(2)
```

<details>
<summary>Answer</summary>

`1`, `-1`, `finished`. `catch` swaps the failed subject for `Just(-1)`, which sends its value and finishes. The 2 has nowhere to go. (Q29, Q30)

</details>

**Drill 7: scan and reduce on a subject**

```swift
let points = PassthroughSubject<Int, Never>()
points.scan(0, +).sink { print("scan", $0) }.store(in: &cancellables)
points.reduce(0, +).sink { print("reduce", $0) }.store(in: &cancellables)

points.send(1)
points.send(2)
```

<details>
<summary>Answer</summary>

`scan 1`, `scan 3`. `reduce` prints nothing, because the subject never finishes. Add `points.send(completion: .finished)` and it prints `reduce 3`. (Q22)

</details>

**Drill 8: who gets released?**

```swift
final class TitleModel {
    var title = ""
    private let name: String
    private var cancellables = Set<AnyCancellable>()

    init(_ name: String, source: some Publisher<String, Never>) {
        self.name = name
        source.assign(to: \.title, on: self).store(in: &cancellables)
    }
    deinit { print("deinit", name) }
}

let subject = PassthroughSubject<String, Never>()
var first: TitleModel? = TitleModel("first", source: subject)
var second: TitleModel? = TitleModel("second", source: Just("Hi"))
first = nil
second = nil
```

<details>
<summary>Answer</summary>

Only `deinit second`. `assign(to:on:)` holds its object strongly until the publisher completes. The subject never completes, so `first` leaks. `Just` completes at once, so `second` is released normally. (Q12)

</details>

## 15. Cheat sheet and mock interview

Read the cheat sheet the night before. Then run the mock interview: answer each question out loud in under 2 minutes, then open it to check the points you should have hit.

**Cheat sheet: fundamentals**

- Publisher → operators → subscriber. Nothing runs until someone subscribes, except `Future`.
- `Output` is what it sends; `Failure` is how it can fail; `Never` means it can't.
- Many values, then **one** completion. After that, silence. Cancelling gives no completion.
- Cold: each subscriber gets its own run (requests, `Just`). Hot: everyone shares live values (subjects, notifications).
- Backpressure: the subscriber asks for a number of values. `sink` and `assign` ask for unlimited.

**Cheat sheet: memory and state**

- Store the `AnyCancellable`. No token, no values.
- `[weak self]` in `sink` when `self` keeps the token. Never `assign(to:on: self)`; use `assign(to: &$property)`.
- Reused cell: `cancellables.removeAll()` in `prepareForReuse()`.
- `PassthroughSubject` for events, `CurrentValueSubject` for state.
- `@Published` sends in `willSet`: use the value you receive, not the property.
- Subject private, `AnyPublisher` public.

**Cheat sheet: operators**

- `map` value, `tryMap` value or throw, `compactMap` drops `nil`, `flatMap` returns a publisher.
- `combineLatest`: latest of each, after all have sent. `zip`: pairs in order. `merge`: one mixed stream.
- `flatMap` keeps all; `switchToLatest` cancels the old one.
- `debounce` waits for a pause. `throttle` sends at most once per interval.
- `scan` as you go; `reduce` and `collect()` only when the stream finishes.
- Search: `debounce` → `removeDuplicates` → `map` → `switchToLatest`.

**Cheat sheet: errors, threads and today**

- One error ends the stream. Put `catch` **inside** `flatMap` or `map` to keep the outer stream alive.
- `retry(2)` means 3 attempts, with no delay. Only for idempotent requests.
- `receive(on:)` moves everything below it. `subscribe(on:)` moves the start of the work above it.
- `DispatchQueue.main` for UI. `RunLoop.main` waits while the user scrolls.
- In Swift 6, put `receive(on: DispatchQueue.main)` before the first closure in a `@MainActor` class.
- `share()`: one request for many subscribers, but late ones miss values.
- One answer: async/await. Screen state: `@Observable`. Streams to join or time: Combine.

**Mock interview**

<details>
<summary>1. "What is Combine, and what are its main parts?"</summary>

Hit these: values over time; publisher, operators, subscriber; `Output` and `Failure`; nothing runs until you subscribe; one real use from your app. (Q1–Q3)

</details>

<details>
<summary>2. "PassthroughSubject or CurrentValueSubject?"</summary>

Hit these: no stored value vs latest value; what a late subscriber gets; events vs state; keep it private and expose `AnyPublisher`. (Q15, Q18)

</details>

<details>
<summary>3. "My sink never fires. What do you check?"</summary>

Hit these: token stored; earlier error or completion; subscribed too late; `combineLatest` still waiting; `.print()` to see where it stops. (Q40)

</details>

<details>
<summary>4. "How can Combine leak memory?"</summary>

Hit these: self → cancellables → closure → self; `[weak self]`; `assign(to:on: self)` makes the same cycle; `assign(to: &$property)`; check `deinit` and the Memory Graph. (Q11, Q12)

</details>

<details>
<summary>5. "Build search-as-you-type."</summary>

Hit these: `debounce` 300 ms, `removeDuplicates`, `map` to a request, `switchToLatest`; `catch` inside; empty query returns idle; main queue before UI. (Q27)

</details>

<details>
<summary>6. "flatMap or switchToLatest?"</summary>

Hit these: `flatMap` keeps every inner publisher; `switchToLatest` cancels the old one; the stale search result; `flatMap` for uploads. (Q24)

</details>

<details>
<summary>7. "Load profile and settings together, and update the screen once."</summary>

Hit these: `zip`; `receive(on: DispatchQueue.main)`; handle failure in the completion; make the optional part never fail with `replaceError`. (Q34)

</details>

<details>
<summary>8. "Pull-to-refresh works until one request fails, then never again. Why?"</summary>

Hit these: an error ends the stream; `catch` placed after `flatMap` replaced the taps too; move it inside; turn errors into state. (Q28, Q30)

</details>

<details>
<summary>9. "receive(on:) vs subscribe(on:)?"</summary>

Hit these: downstream vs upstream; `dataTaskPublisher` answers on a background queue; decode before moving to main; `DispatchQueue.main` over `RunLoop.main`. (Q31, Q32)

</details>

<details>
<summary>10. "Two views subscribe to one request and you see two network calls. Fix it."</summary>

Hit these: cold publisher, one run per subscriber; `share()`; late subscribers miss values; store the result in a `CurrentValueSubject` if they need it later. (Q5, Q35)

</details>

<details>
<summary>11. "Combine or async/await for our next app?"</summary>

Hit these: one answer vs many values; `@Observable` for state; not deprecated but not Apple's default direction; keep working code; bridge with `.values`. (Q41, Q43)

</details>

## Sources

**What gets asked**

- [Combine Interview Questions & Answers](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/5.Combine.md): the base question bank.
- [Swift & SwiftUI Interview Prep, Senior iOS Developers](https://mohd14shoeb.blogspot.com/2025/10/swift-swiftui-interview-prep-senior-ios.html): a 2025 list of questions a candidate was asked, including subjects, `AnyPublisher`, `switchToLatest`, `onReceive` vs `onChange` and the two-requests coding task.
- [10 Swift Combine Interview Questions](https://climbtheladder.com/swift-combine-interview-questions/): practical tasks on debounce, retry, merge and custom operators.
- [Conquering Combine Swift Interviews](https://medium.com/@arunk.pattanayak/conquering-combine-swift-interviews-a-developers-guide-c9cd73ecd881): topic list used as a cross-check.

**Apple documentation**

- [Using Combine for Your App's Asynchronous Code](https://developer.apple.com/documentation/combine/using-combine-for-your-app-s-asynchronous-code)
- [Processing URL session data task results with Combine](https://developer.apple.com/documentation/foundation/processing-url-session-data-task-results-with-combine)
- [Published](https://developer.apple.com/documentation/combine/published), [Future](https://developer.apple.com/documentation/combine/future), [assign(to:on:)](<https://developer.apple.com/documentation/combine/publisher/assign(to:on:)>), [subscribe(on:)](<https://developer.apple.com/documentation/combine/publisher/subscribe(on:options:)>), [share()](<https://developer.apple.com/documentation/combine/publisher/share()>), [throttle](<https://developer.apple.com/documentation/combine/publisher/throttle(for:scheduler:latest:)>), [Observations](https://developer.apple.com/documentation/observation/observations)

**Behaviour and current status**

- [The Problem With Combine Annotations](https://www.massicotte.org/combine-annotations/), Matt Massicotte: why Combine closures can crash in Swift 6.
- [RunLoop.main or DispatchQueue.main](https://forums.swift.org/t/runloop-main-or-dispatchqueue-main-when-using-combine-scheduler/26635/27), Swift Forums.
- [Xcode 26.3](https://mjtsai.com/blog/2026/02/04/xcode-26-3/), Michael Tsai, and [An Xcode Agent Prompt](https://livsycode.com/swift/an-xcode-agent-prompt-what-it-signals-for-combine-and-rxswift/), Livsy Code: Combine's status in 2026.
- [OpenCombine](https://github.com/OpenCombine/OpenCombine): open-source implementation, used to check `assign`, `Future`, `share` and `throttle` behaviour.
