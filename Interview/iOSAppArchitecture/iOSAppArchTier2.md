# iOS App Architecture — Tier 2 (Middle): Less Common Interview Questions

Dec 25, 2026 · @Imran Hossain

## How to study this doc

Tier 2 is the middle of the pyramid: 45 architecture questions asked less often than Tier 1, mostly in mid-level and senior rounds and often as follow-ups to a Tier 1 answer. Know Tier 1 first. Tier 3 covers architecture for many teams, ADRs, migrations, super apps and Swift 6.2 isolation defaults.

**Every question is a study card**

1. **Answer first:** the 20–30 second answer. Say it before anything else.
2. **Remember:** a one-line hook that brings the idea back.
3. **Key points:** what proves you have really built it.
4. **Folded parts:** tap to open code or a follow-up question. Answer the follow-up out loud first, then open it to check.

**A 5-day study plan**

| Day | Questions | Must-know first |
| --- | --- | --- |
| 1 | Q1–Q10: Clean in depth, VIPER and VIP, unidirectional data flow and TCA | Q2, Q6, Q8, Q10 |
| 2 | Q11–Q20: SwiftUI “MV”, navigation in depth, modularization | Q13, Q15, Q16, Q18 |
| 3 | Q21–Q28: caching, offline, pagination, interceptors, token refresh | Q21, Q23, Q27 |
| 4 | Q29–Q37: state, errors, logging, flags, concurrency, testing | Q31, Q32, Q35, Q36 |
| 5 | Q38–Q45: design patterns, spot the problem, mock interview (Section 14) | Q39, Q41, Q45 |

**Answer any “how would you build X” question in 4 steps**

1. **Problem:** name what it solves, and the Tier 1 idea it builds on.
2. **Design:** sketch the types and who owns what.
3. **Walk a flow:** one request or tap through it, the happy path first, then a failure.
4. **Trade-offs:** what it costs, and when you would skip it.

<details>
<summary>Example: "How do you refresh an expired token?" in 4 steps</summary>

“Problem: many requests can hit a 401 at once, and each one must not start its own refresh; it builds on the interceptor from Tier 1. Design: an actor owns the token and at most one refresh task; an interceptor asks it for a valid token. Flow: a request gets 401, asks the actor to refresh, the actor starts one refresh and every other caller awaits the same task, then each request retries once. Trade-off: more code than a simple retry, so I’d skip it only for an app whose tokens never expire mid-session.”

</details>

**Code baseline:** Swift 6, iOS 17+ (SwiftUI with Observation), Swift Testing (`@Test`, `#expect`). TCA examples use the current 1.x API (`@Reducer`, `@ObservableState`); version 2.0 is being prepared, so check the latest release before an interview. Snippets are whiteboard sketches, not full apps.

## 1. Clean Architecture in depth

### Q1. What does a use case do, and when would you skip it?

**Answer first:** A use case is one application-specific operation with real business rules, like “place an order”: it validates input, coordinates several repositories and decides the order of steps. If it only forwards one call to one repository, it’s ceremony, and the view model can call the repository directly.

**Remember:** *A use case earns its file by holding a rule.*

**Key points**

- **Worth it:** it enforces a rule (reject an empty cart before charging), coordinates several sources (authorize payment, submit order, then clear the cart), or is shared by several screens.
- **Not worth it:** `GetProductsUseCase.execute()` that only returns `repo.products()`.
- The domain owns the protocols (“ports”) a use case needs; the data layer implements them.
- Every port can be faked, so the use case is tested with no network and no UI.

<details>
<summary>Code: a real use case with three ports</summary>

```swift
// Domain layer: pure Swift
struct Order: Sendable, Equatable, Identifiable {
    let id: UUID
    let items: [LineItem]
    var total: Decimal { items.reduce(0) { $0 + $1.unitPrice * Decimal($1.quantity) } }
}
enum OrderError: Error, Equatable { case emptyCart, paymentDeclined }

// Ports owned by the domain
protocol OrderRepository: Sendable {
    func submit(_ order: Order, paymentToken: PaymentToken) async throws -> OrderConfirmation
}
protocol PaymentGateway: Sendable {
    func authorize(amount: Decimal) async throws -> PaymentToken
}
protocol CartClearing: Sendable { func clear() async }

struct PlaceOrderUseCase: Sendable {
    let orders: OrderRepository
    let payments: PaymentGateway
    let cart: CartClearing

    func execute(_ order: Order) async throws -> OrderConfirmation {
        guard !order.items.isEmpty else { throw OrderError.emptyCart }   // rule
        let token = try await payments.authorize(amount: order.total)
        let confirmation = try await orders.submit(order, paymentToken: token)
        await cart.clear()                                                // only after success
        return confirmation
    }
}
```

</details>

<details>
<summary>Code: a pass-through use case vs one that earns its place</summary>

```swift
// ❌ Pure ceremony
struct GetProductsUseCase {
    let repo: ProductRepository
    func execute() async throws -> [Product] { try await repo.products() }
}

// ✅ Combines two sources and enforces a rule
struct GetEligibleCouponsUseCase {
    let coupons: CouponRepository
    let profile: ProfileRepository
    let now: @Sendable () -> Date

    func execute(cartTotal: Decimal) async throws -> [Coupon] {
        async let all = coupons.active()
        async let user = profile.current()
        let (list, me) = try await (all, user)
        return list.filter { $0.minimumSpend <= cartTotal && $0.expiry > now() && $0.tiers.contains(me.tier) }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you test a use case?"</summary>

Give it fakes for each port and assert on behaviour, including what must *not* happen:

```swift
@Test func emptyCartIsRejectedBeforePayment() async {
    let payments = SpyPaymentGateway()
    let useCase = PlaceOrderUseCase(orders: InMemoryOrderRepository(), payments: payments, cart: NoOpCart())
    await #expect(throws: OrderError.emptyCart) {
        try await useCase.execute(Order(id: UUID(), items: []))
    }
    #expect(await payments.authorizeCallCount == 0)   // never charged
}
```

</details>

### Q2. How do Clean Architecture and MVVM fit together?

**Answer first:** They work at different levels. MVVM organises the presentation layer; Clean Architecture organises the whole app. Together the chain is View → ViewModel → UseCase → Repository protocol ← Repository implementation → API or database.

**Remember:** *MVVM is the top floor of the Clean building.*

```
Features/Checkout/
├── Presentation/   CheckoutView, CheckoutViewModel, CheckoutRouter
├── Domain/         PlaceOrderUseCase, Order, OrderRepository (protocol)
└── Data/           RemoteOrderRepository, OrderDTOs, mappers
```

**Key points**

- DTOs and their mappers live in **Data**; the domain never sees a DTO.
- The view model calls the use case and turns domain errors into user messages.
- Mapping tests are where you pin down API quirks (cents to `Decimal`, an empty string that should be a `nil` URL).

<details>
<summary>Code: a checkout view model calling the use case</summary>

```swift
@MainActor @Observable
final class CheckoutViewModel {
    enum State: Equatable { case idle, placing, confirmed(String), failed(String) }
    private(set) var state: State = .idle
    private let placeOrder: PlaceOrderUseCase

    init(placeOrder: PlaceOrderUseCase) { self.placeOrder = placeOrder }

    func placeOrderTapped(_ order: Order) async {
        state = .placing
        do {
            state = .confirmed(try await placeOrder.execute(order).orderNumber)
        } catch OrderError.emptyCart {
            state = .failed("Your cart is empty.")
        } catch OrderError.paymentDeclined {
            state = .failed("Payment declined. Try another card.")
        } catch {
            state = .failed("Something went wrong. Please try again.")
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "Isn't mapping every DTO just boilerplate?"</summary>

For a small app, decoding straight into domain models with `CodingKeys` is fine. Split DTOs from models once the API shape and the app’s needs start to diverge; the mapper then absorbs every backend change in one place.

</details>

### Q3. What are the risks of applying Clean Architecture strictly?

**Answer first:** Boilerplate (a protocol, implementation, use case, DTO and mapper for every trivial screen), slower iteration and harder navigation, and abstractions guessed before you know what will change. Keep the dependency rule, put boundaries at real seams, and add layers only where they pay for themselves.

**Remember:** *Keep the rule, skip the ceremony.*

| Keep always | Add when it pays | Usually skip early |
| --- | --- | --- |
| Domain imports no UI or networking framework | Use cases for real rules or logic shared by screens | Pass-through use cases |
| Repository protocols at real seams: network, database, SDKs | Separate DTOs when the API and the app diverge | A protocol for every type |
| Dependencies point inward | Feature modules once build times or team size hurt | Mappers between identical shapes |

<details>
<summary>Follow-up: "What is hexagonal architecture (ports and adapters)?"</summary>

The same idea seen from the edges. The core defines **ports** (protocols); **adapters** plug technology into them: a REST adapter and a cache adapter behind one `WeatherProvider` port. Many inputs drive the same core: the app’s view model, a widget, an App Intent, and tests.

</details>

## 2. VIPER and Clean Swift (VIP) in practice

### Q4. Walk me through a VIPER module in code.

**Answer first:** Each screen gets an Entity, an Interactor with the business rules, a Presenter that formats data and reacts to user actions, a passive View behind a protocol, and a Router that builds the module and navigates. The Router’s `makeModule` wires everything, and every back-reference is weak.

**Remember:** *The Router builds it; the View owns it; back-references are weak.*

**Key points**

- **Assembly:** `ArticleListRouter.makeModule(repository:)` creates interactor, presenter, view and router, then sets the weak links.
- **Ownership:** View → Presenter (strong), Presenter → Interactor and Router (strong), Presenter → View (weak), Router → view controller (weak).
- **Testing the presenter:** a stub interactor plus a spy router; tap row 0, then assert the router was asked to show that article.
- Teams usually generate the five files from an Xcode template.

<details>
<summary>Code: a complete VIPER article list module</summary>

```swift
// Entity
struct Article: Sendable, Equatable { let id: Int; let title: String }
protocol ArticleRepository: Sendable { func articles() async throws -> [Article] }

// Interactor: business logic
protocol ArticleListInteracting: Sendable {
    func fetchArticles() async throws -> [Article]
}
struct ArticleListInteractor: ArticleListInteracting {
    let repository: ArticleRepository
    func fetchArticles() async throws -> [Article] {
        try await repository.articles().filter { !$0.title.isEmpty }   // a business rule
    }
}

// View contract
@MainActor
protocol ArticleListViewProtocol: AnyObject {
    func show(titles: [String])
    func showError(_ message: String)
}

// Router: assembly + navigation
@MainActor
protocol ArticleListRouting { func showDetail(for article: Article) }

@MainActor
final class ArticleListRouter: ArticleListRouting {
    weak var viewController: UIViewController?

    static func makeModule(repository: ArticleRepository) -> UIViewController {
        let router = ArticleListRouter()
        let presenter = ArticleListPresenter(
            interactor: ArticleListInteractor(repository: repository), router: router)
        let view = ArticleListViewController(presenter: presenter)   // view → presenter (strong)
        presenter.view = view                                         // presenter → view (weak)
        router.viewController = view                                  // router → view (weak)
        return view
    }

    func showDetail(for article: Article) {
        viewController?.navigationController?.pushViewController(
            ArticleDetailRouter.makeModule(article: article), animated: true)
    }
}

// Presenter: presentation logic
@MainActor
final class ArticleListPresenter {
    weak var view: ArticleListViewProtocol?
    private let interactor: ArticleListInteracting
    private let router: ArticleListRouting
    private var articles: [Article] = []

    init(interactor: ArticleListInteracting, router: ArticleListRouting) {
        self.interactor = interactor
        self.router = router
    }

    func viewDidLoad() async {
        do {
            articles = try await interactor.fetchArticles()
            view?.show(titles: articles.map(\.title))
        } catch {
            view?.showError("Couldn't load articles.")
        }
    }

    func didSelectRow(at index: Int) {
        guard articles.indices.contains(index) else { return }
        router.showDetail(for: articles[index])
    }
}

// View
final class ArticleListViewController: UITableViewController, ArticleListViewProtocol {
    private let presenter: ArticleListPresenter
    private var titles: [String] = []

    init(presenter: ArticleListPresenter) {
        self.presenter = presenter
        super.init(style: .plain)
    }
    required init?(coder: NSCoder) { fatalError() }

    override func viewDidLoad() {
        super.viewDidLoad()
        Task { await presenter.viewDidLoad() }
    }
    func show(titles: [String]) { self.titles = titles; tableView.reloadData() }
    func showError(_ message: String) { /* show an alert */ }
    override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        presenter.didSelectRow(at: indexPath.row)
    }
}
```

</details>

<details>
<summary>Follow-up: "Can VIPER be used with SwiftUI?"</summary>

Yes, but it fights the framework. The presenter becomes an `@Observable` object the view reads, and the router can’t push imperatively because SwiftUI navigation is driven by state, so it collapses into a `path` property. The result is essentially MVVM with a use case. Most SwiftUI teams use `@Observable` view models, MV or TCA instead.

```swift
@MainActor @Observable
final class ArticleListPresenterUI {
    private(set) var titles: [String] = []
    private(set) var errorMessage: String?
    var path: [Article] = []                     // the "router" becomes navigation state
    private let interactor: ArticleListInteracting

    init(interactor: ArticleListInteracting) { self.interactor = interactor }

    func onAppear() async {
        do { titles = try await interactor.fetchArticles().map(\.title) }
        catch { errorMessage = "Couldn't load articles." }
    }
}
```

</details>

### Q5. What is Clean Swift (VIP), and how is it different from VIPER?

**Answer first:** VIP is a one-way cycle: View → Interactor → Presenter → View. Each use case has its own `Request`, `Response` and `ViewModel` types, a Router handles navigation and a Worker holds reusable business logic. VIPER puts the presenter in the middle of a two-way conversation; VIP never sends data backwards.

**Remember:** *VIP is a circle: request in, response out, view model back to the view.*

|  | VIPER | VIP (Clean Swift) |
| --- | --- | --- |
| Flow | Presenter in the middle, two-way | One-way cycle |
| Data passed | Ad hoc parameters | `Request` / `Response` / `ViewModel` per use case |
| Who calls the interactor | Presenter | View controller |
| Extra roles | Router | Router, Worker, optional DataStore |

<details>
<summary>Code: one VIP scene for listing orders</summary>

```swift
enum ListOrders {                                 // one namespace per use case
    struct Request {}
    struct Response { let result: Result<[Order], Error> }
    struct ViewModel {
        struct Row { let title: String; let subtitle: String }
        let rows: [Row]
        let errorMessage: String?
    }
}

@MainActor protocol ListOrdersBusinessLogic { func fetchOrders(_ request: ListOrders.Request) async }
@MainActor protocol ListOrdersPresentationLogic { func present(_ response: ListOrders.Response) }
@MainActor protocol ListOrdersDisplayLogic: AnyObject { func display(_ viewModel: ListOrders.ViewModel) }

@MainActor
final class ListOrdersInteractor: ListOrdersBusinessLogic {
    var presenter: ListOrdersPresentationLogic?
    private let worker: OrdersWorker
    init(worker: OrdersWorker) { self.worker = worker }

    func fetchOrders(_ request: ListOrders.Request) async {
        do { presenter?.present(.init(result: .success(try await worker.fetchOrders()))) }
        catch { presenter?.present(.init(result: .failure(error))) }   // one direction only
    }
}

@MainActor
final class ListOrdersPresenter: ListOrdersPresentationLogic {
    weak var viewController: ListOrdersDisplayLogic?

    func present(_ response: ListOrders.Response) {
        switch response.result {
        case .success(let orders):
            let rows = orders.map {
                ListOrders.ViewModel.Row(title: $0.title,
                                         subtitle: $0.date.formatted(date: .abbreviated, time: .omitted))
            }
            viewController?.display(.init(rows: rows, errorMessage: nil))
        case .failure:
            viewController?.display(.init(rows: [], errorMessage: "Couldn't load orders."))
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "When would you choose VIP over VIPER?"</summary>

When the team wants every screen to follow the same strict, one-directional template, and values explicit request and response types for testing each step. The cost is even more types per screen than VIPER, so it fits large UIKit teams, rarely new SwiftUI work.

</details>

## 3. Unidirectional data flow, Redux and TCA

### Q6. What is unidirectional data flow?

**Answer first:** State flows one way. The view renders **state** and turns user events into **actions**; a **reducer** computes the new state from (state, action); **effects** do side work like network calls and feed their results back in as actions. Nothing else may change state.

**Remember:** *Actions in, state out; only the reducer changes state.*

```mermaid
flowchart LR
    V["<b>View</b><br/>Renders state<br/>Sends actions<br/>Never mutates state"]
    R["<b>Reducer</b><br/>(state, action) → new state<br/>Pure: no network, no clock<br/>Returns effects to run"]
    E["<b>Effects</b><br/>Network, timers, disk<br/>Injected dependencies<br/>Results come back as actions"]
    V -- action --> R
    R -- state --> V
    R -- effect --> E
    E -- action --> R
```

*State changes only in the reducer, in one direction. Every change is an action you can log, replay and assert in a test.*

**Key points**

- **One source of truth:** the store’s state is the only copy.
- **Traceable:** every change is a logged action, so “why is the cart empty?” means reading the action log.
- **Testable:** a reducer is a pure function, tested with plain values.
- Redux, TCA and Elm all follow this loop; MVVM lets methods mutate state directly.

### Q7. How are side effects handled in a Redux-style architecture?

**Answer first:** The reducer stays pure: no network, no `Date.now`, no randomness. It returns *descriptions* of effects, and the store runs them and sends each result back as a new action. Effect dependencies are injected so tests control time and responses, and effects carry IDs so an old one can be cancelled.

**Remember:** *The reducer decides; the store does.*

**Key points**

- Capture values, not state, inside an effect (`let number = state.count`).
- Failure is an action too (`.factFailed`), or the UI stays stuck loading.
- Cancel by ID: a new search query cancels the previous search effect.

<details>
<summary>Code: a minimal Redux-style store in plain Swift</summary>

```swift
struct Effect<Action: Sendable>: Sendable {
    let run: @Sendable () async -> Action?
}

@MainActor @Observable
final class Store<State, Action: Sendable> {
    private(set) var state: State
    private let reduce: (inout State, Action) -> [Effect<Action>]

    init(initialState: State, reduce: @escaping (inout State, Action) -> [Effect<Action>]) {
        self.state = initialState
        self.reduce = reduce
    }

    func send(_ action: Action) {
        let effects = reduce(&state, action)          // pure, synchronous state change
        for effect in effects {
            Task { if let next = await effect.run() { send(next) } }
        }
    }
}

struct CounterState: Equatable { var count = 0; var fact: String?; var isLoading = false }
enum CounterAction: Sendable, Equatable { case increment, factRequested, factLoaded(String), factFailed }
protocol NumberFactAPI: Sendable { func fact(for n: Int) async throws -> String }

func counterReducer(api: NumberFactAPI) -> (inout CounterState, CounterAction) -> [Effect<CounterAction>] {
    { state, action in
        switch action {
        case .increment:
            state.count += 1
            return []
        case .factRequested:
            state.isLoading = true
            let number = state.count                  // capture a value, not state
            return [Effect {
                do { return .factLoaded(try await api.fact(for: number)) }
                catch { return .factFailed }
            }]
        case .factLoaded(let fact):
            state.isLoading = false
            state.fact = fact
            return []
        case .factFailed:
            state.isLoading = false
            return []
        }
    }
}

// Testing the reducer is a plain function call
@Test func incrementIsPure() {
    var state = CounterState()
    let effects = counterReducer(api: StubFactAPI())(&state, .increment)
    #expect(state.count == 1)
    #expect(effects.isEmpty)
}
```

</details>

<details>
<summary>Follow-up: "How do you cancel an in-flight effect?"</summary>

Keep running effects by ID and cancel the old task before starting a new one with the same ID. In TCA it’s one modifier: `.cancellable(id: CancelID.search, cancelInFlight: true)`.

```swift
@MainActor
final class EffectRunner<Action: Sendable> {
    private var tasks: [String: Task<Void, Never>] = [:]

    func run(id: String,
             _ work: @escaping @Sendable () async -> Action?,
             send: @escaping @MainActor (Action) -> Void) {
        tasks[id]?.cancel()                        // cancel the in-flight effect with this ID
        tasks[id] = Task {
            guard let action = await work(), !Task.isCancelled else { return }
            send(action)
        }
    }
}
```

</details>

### Q8. What is TCA, and what does a feature look like?

**Answer first:** The Composable Architecture is Point-Free’s library for unidirectional data flow. A feature is a `@Reducer` with an `@ObservableState` `State`, an `Action` enum and a `body` that mutates state and returns effects. A `Store` runs it, and views read state and send actions. It adds dependency injection, navigation tools, composition and exhaustive testing.

**Remember:** *State, Action, Reducer, Effect, Store.*

**Key points**

- `.run { send in ... }` starts an async effect; its `catch:` sends a failure action.
- **Composition** is the main reason teams pick TCA: a parent embeds a child with `Scope`.
- Uses the current 1.x API; version 2.0 is being prepared, so check the latest release.

<details>
<summary>Code: a counter feature with an async fact</summary>

```swift
import ComposableArchitecture
import SwiftUI

@Reducer
struct CounterFeature {
    @ObservableState
    struct State: Equatable {
        var count = 0
        var fact: String?
        var isLoading = false
        var errorMessage: String?
    }

    enum Action {
        case incrementTapped
        case factButtonTapped
        case factResponse(String)
        case factFailed
    }

    @Dependency(\.numberFact) var numberFact

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .incrementTapped:
                state.count += 1
                state.fact = nil
                return .none

            case .factButtonTapped:
                state.isLoading = true
                state.errorMessage = nil
                return .run { [count = state.count] send in
                    await send(.factResponse(try await numberFact.fetch(count)))
                } catch: { _, send in
                    await send(.factFailed)            // otherwise the UI stays loading
                }

            case let .factResponse(fact):
                state.isLoading = false
                state.fact = fact
                return .none

            case .factFailed:
                state.isLoading = false
                state.errorMessage = "Couldn't load a fact."
                return .none
            }
        }
    }
}

struct CounterView: View {
    let store: StoreOf<CounterFeature>

    var body: some View {
        VStack(spacing: 12) {
            Text("\(store.count)").font(.largeTitle)
            Button("Increment") { store.send(.incrementTapped) }
            Button("Get fact") { store.send(.factButtonTapped) }
            if store.isLoading { ProgressView() }
            if let fact = store.fact { Text(fact) }
            if let error = store.errorMessage { Text(error).foregroundStyle(.red) }
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do features compose in TCA?"</summary>

A parent holds the child’s state and wraps the child’s actions, then embeds its reducer with `Scope`. The parent’s own `Reduce` can react to child actions.

```swift
@Reducer
struct AppFeature {
    @ObservableState struct State: Equatable { var counter = CounterFeature.State() }
    enum Action { case counter(CounterFeature.Action) }

    var body: some ReducerOf<Self> {
        Scope(state: \.counter, action: \.counter) { CounterFeature() }
        Reduce { state, action in .none }        // the parent can observe child actions here
    }
}
// View: CounterView(store: store.scope(state: \.counter, action: \.counter))
```

</details>

### Q9. How do you test a TCA feature, and how are dependencies controlled?

**Answer first:** With a `TestStore`. You send an action and describe exactly how state should change; for effects you `receive` the action they send back. The test fails if any state change or action isn’t asserted. Dependencies are overridden per test with `withDependencies`, and an unimplemented test default fails loudly if a test touches one it didn’t set.

**Remember:** *Send, assert the change, receive the effect’s action; nothing may go unasserted.*

**Key points**

- A dependency is a small struct of closures registered as a `DependencyKey` with `liveValue` and `testValue`.
- **Exhaustive** by default; non-exhaustive mode exists for large integration tests.
- Test failures too: a throwing dependency should lead to `.factFailed`.

<details>
<summary>Code: a dependency client and two TestStore tests</summary>

```swift
struct NumberFactClient: Sendable {
    var fetch: @Sendable (Int) async throws -> String
}

extension NumberFactClient: DependencyKey {
    static let liveValue = NumberFactClient { number in
        let (data, _) = try await URLSession.shared.data(from: URL(string: "https://example.com/facts/\(number)")!)
        return String(decoding: data, as: UTF8.self)
    }
    static let testValue = NumberFactClient(fetch: unimplemented("NumberFactClient.fetch"))
}

extension DependencyValues {
    var numberFact: NumberFactClient {
        get { self[NumberFactClient.self] }
        set { self[NumberFactClient.self] = newValue }
    }
}

@MainActor @Test func factFlow() async {
    let store = TestStore(initialState: CounterFeature.State()) {
        CounterFeature()
    } withDependencies: {
        $0.numberFact.fetch = { "\($0) is a good number." }
    }

    await store.send(.incrementTapped) { $0.count = 1 }
    await store.send(.factButtonTapped) { $0.isLoading = true }
    await store.receive(\.factResponse) {
        $0.isLoading = false
        $0.fact = "1 is a good number."
    }
}

@MainActor @Test func factFailure() async {
    struct Boom: Error {}
    let store = TestStore(initialState: CounterFeature.State()) {
        CounterFeature()
    } withDependencies: {
        $0.numberFact.fetch = { _ in throw Boom() }
    }

    await store.send(.factButtonTapped) { $0.isLoading = true }
    await store.receive(\.factFailed) {
        $0.isLoading = false
        $0.errorMessage = "Couldn't load a fact."
    }
}
```

</details>

### Q10. MVVM vs TCA: when would you pick each?

**Answer first:** MVVM with `@Observable` is a strong default: low learning curve and only Apple frameworks. TCA pays off with complex shared state, deeply composed features, and a team that values exhaustive tests and will invest in learning the library.

**Remember:** *MVVM by default; TCA when state is complex and the team commits.*

|  | MVVM (`@Observable`) | TCA |
| --- | --- | --- |
| State | View model properties | One `State` struct |
| Mutations | Methods change state directly | Only the reducer, via actions |
| Side effects | `async` methods | Effects run by the store |
| Testing | Call methods, assert state | `TestStore`, exhaustive |
| Composition | Manual child view models | `Scope`, child features |
| Learning curve | Low | High |
| Dependency | Apple frameworks only | Third-party library, major-version migrations |

<details>
<summary>Follow-up: "When would you avoid a unidirectional architecture?"</summary>

Small apps or teams new to it, where the ceremony outweighs the benefit. Very hot paths, like every keystroke or scroll offset going through a store: keep that state local in `@State`. And codebases committed to another pattern, where adopting it in a few places creates two mental models.

</details>

## 4. SwiftUI-native “MV” architecture

### Q11. What is the “MV” pattern in SwiftUI?

**Answer first:** Views bind directly to observable models, such as a `CartStore` or `SessionStore` shared through the environment, with no view model per screen. Views keep only local UI state in `@State`. The idea: a SwiftUI view already derives its UI from state, so an extra layer can duplicate that state.

**Remember:** *Shared models in the environment; only local UI state in the view.*

**Key points**

- App-level stores hold shared state and domain logic, and are created once at the app’s root.
- Views read them with `@Environment(CartStore.self)`.
- Local, throwaway state (is a button busy, is an alert showing) stays in `@State`.

<details>
<summary>Code: a cart store shared by several views</summary>

```swift
protocol CartAPI: Sendable { func add(productID: String) async throws -> [CartItem] }

@MainActor @Observable
final class CartStore {                          // app-level model: state + domain logic
    private(set) var items: [CartItem] = []
    private let api: CartAPI

    init(api: CartAPI) { self.api = api }

    var total: Decimal { items.reduce(0) { $0 + $1.price * Decimal($1.quantity) } }

    func add(_ product: Product) async throws {
        items = try await api.add(productID: product.id)
    }
}

struct CartBadge: View {
    @Environment(CartStore.self) private var cart
    var body: some View { Text("\(cart.items.count)") }
}

struct ProductRow: View {
    @Environment(CartStore.self) private var cart
    @State private var isAdding = false            // local UI state only
    @State private var addFailed = false
    let product: Product

    var body: some View {
        Button(isAdding ? "Adding…" : "Add to cart") {
            Task {
                isAdding = true
                defer { isAdding = false }
                do { try await cart.add(product) }
                catch { addFailed = true }
            }
        }
        .disabled(isAdding)
        .alert("Couldn't add to cart", isPresented: $addFailed) { Button("OK") {} }
    }
}

// Composition root
@main
struct ShopApp: App {
    @State private var cart = CartStore(api: LiveCartAPI())
    var body: some Scene {
        WindowGroup { RootView().environment(cart) }
    }
}
```

</details>

### Q12. Where does business logic go without view models, and how do you test it?

**Answer first:** In observable stores and the services they use, shared across screens and tested directly. Simple screen logic stays in the view; rules move into pure functions you unit-test. When one screen’s logic grows (a multi-step form, several stores to coordinate), give that screen its own model.

**Remember:** *Stores and pure functions get the tests; views stay thin.*

**Key points**

- Pure functions for rules: `ShippingRules.isFreeShipping(total:isMember:)`.
- Previews for each visual state, snapshot tests for layout, UI tests for critical flows.
- A view does no async orchestration beyond calling one model method.
- A “screen model” for a complex form is a view model by another name, and that’s fine.

<details>
<summary>Code: a rule as a pure function, tested with arguments</summary>

```swift
enum ShippingRules {
    static func isFreeShipping(total: Decimal, isMember: Bool) -> Bool {
        isMember || total >= 50
    }
}

@Test(arguments: [(Decimal(49), false, false), (Decimal(50), false, true), (Decimal(10), true, true)])
func freeShipping(total: Decimal, member: Bool, expected: Bool) {
    #expect(ShippingRules.isFreeShipping(total: total, isMember: member) == expected)
}

// Previews cover every visual state
#Preview("Empty cart") { CartView().environment(CartStore(api: StubCartAPI(items: []))) }
#Preview("Full cart") { CartView().environment(CartStore(api: StubCartAPI(items: .samples))) }
```

</details>

<details>
<summary>Code: a multi-step form that outgrew @State</summary>

```swift
@MainActor @Observable
final class CheckoutFormModel {
    enum Step { case address, payment, review }
    var step: Step = .address
    var address = Address()
    var card = CardInput()

    var canContinue: Bool {
        switch step {
        case .address: address.isComplete
        case .payment: card.isValid
        case .review: true
        }
    }
    func next() { step = step == .address ? .payment : .review }
}
```

</details>

### Q13. MV vs MVVM: how do you decide?

**Answer first:** Most teams use a hybrid: shared stores for app-wide state, and a view model only where a screen has real logic. MV gives less code and no duplicated state; MVVM gives screen logic a clear home and explicit dependencies. Saying “hybrid” out loud signals pragmatism.

**Remember:** *Stores for shared state, view models for complex screens.*

| MV (models in the environment) | MVVM (a view model per screen) |
| --- | --- |
| Less code, no duplicated state | Clear home for screen logic |
| Shared stores keep screens consistent | Screen logic tested in isolation |
| Screen logic can leak into views | Risk of copying state from shared stores |
| Environment dependencies are implicit (crash if missing) | Dependencies explicit through `init` |

<details>
<summary>Follow-up: "What's the state duplication pitfall in MVVM?"</summary>

A view model that copies items from a shared store creates two sources of truth that drift apart. Derive from the store instead:

```swift
// ❌ Copies cart items: two sources of truth
@MainActor @Observable final class CartScreenViewModel { var items: [CartItem] = [] }

// ✅ Derives from the shared store, so it's never stale
@MainActor @Observable
final class CartScreenViewModel {
    let cart: CartStore
    init(cart: CartStore) { self.cart = cart }
    var subtotalText: String { cart.total.formatted(.currency(code: "USD")) }
}
```

</details>

## 5. Navigation in depth

### Q14. How does a coordinator return a result from a child flow?

**Answer first:** The child flow exposes a completion closure or, more neatly, an `async` function that returns the result: `let address = await AddressPickerFlow(presenter: vc).run()`. Inside, a checked continuation is resumed once, either with the chosen value or with `nil` when the user cancels or swipes the sheet away.

**Remember:** *A flow is a function: start it, await its result.*

**Key points**

- A checked continuation must resume **exactly once**: twice traps, never leaks the waiting task.
- Handle every exit: the done button, the cancel button, and swipe-to-dismiss (`presentationControllerDidDismiss`).
- The `await` keeps the flow object alive while it runs.

<details>
<summary>Code: an address picker flow that returns a value</summary>

```swift
@MainActor
final class AddressPickerFlow: NSObject, UIAdaptivePresentationControllerDelegate {
    private let presenter: UIViewController
    private var continuation: CheckedContinuation<Address?, Never>?

    init(presenter: UIViewController) { self.presenter = presenter }

    /// Returns the chosen address, or nil if cancelled or swiped away.
    func run() async -> Address? {
        await withCheckedContinuation { continuation in
            self.continuation = continuation

            let picker = AddressPickerViewController()
            picker.onComplete = { [weak self] address in
                self?.presenter.dismiss(animated: true)
                self?.finish(with: address)
            }

            let navigation = UINavigationController(rootViewController: picker)
            navigation.presentationController?.delegate = self   // swipe-to-dismiss
            presenter.present(navigation, animated: true)
        }
    }

    func presentationControllerDidDismiss(_ presentationController: UIPresentationController) {
        finish(with: nil)
    }

    private func finish(with address: Address?) {
        continuation?.resume(returning: address)   // resume exactly once
        continuation = nil
    }
}

// In the checkout coordinator
if let address = await AddressPickerFlow(presenter: checkoutViewController).run() {
    checkoutViewModel.setShippingAddress(address)
}
```

</details>

<details>
<summary>Follow-up: "What if the waiting task is cancelled?"</summary>

Wrap `run()` in `withTaskCancellationHandler`. On cancel, dismiss the picker and call `finish(with: nil)`, so the continuation still resumes exactly once.

</details>

### Q15. How do you handle deep links?

**Answer first:** Parse every incoming URL at the edge (`onOpenURL`, the scene delegate, a push tap, a widget) into one typed `DeepLink` enum, then hand it to a central router that dismisses modals, selects the tab and sets the navigation path. The parser is a pure function you unit-test.

**Remember:** *Parse at the edge, route in the centre.*

**Key points**

- One parser for custom schemes (`myshop://product/42`) and universal links (`https://shop.example.com/product/42`).
- One `DeepLink` type for cold start, warm start, push, widgets and Spotlight.
- If the destination needs login, store the link and replay it after login (Q16).
- The router test checks the end state: right tab, right path, no modal left open.

<details>
<summary>Code: a deep link parser with tests</summary>

```swift
enum DeepLink: Equatable {
    case product(id: String)
    case cart
    case order(id: String)
    case settings(section: String?)

    /// Handles myshop://product/42 and https://shop.example.com/product/42
    init?(url: URL) {
        guard let components = URLComponents(url: url, resolvingAgainstBaseURL: false) else { return nil }
        var parts = components.path.split(separator: "/").map(String.init)

        switch components.scheme {
        case "myshop":                                     // the host is the first segment
            guard let host = components.host else { return nil }
            parts.insert(host, at: 0)
        case "https" where components.host == "shop.example.com":
            break                                          // universal link
        default:
            return nil
        }

        switch (parts.first, parts.dropFirst().first) {
        case ("product"?, let id?): self = .product(id: id)
        case ("cart"?, _):          self = .cart
        case ("order"?, let id?):   self = .order(id: id)
        case ("settings"?, let s):  self = .settings(section: s)
        default:                    return nil
        }
    }
}

@Test(arguments: [
    ("myshop://product/42", DeepLink.product(id: "42")),
    ("https://shop.example.com/product/42", .product(id: "42")),
    ("myshop://settings", .settings(section: nil)),
])
func parsesLinks(url: String, expected: DeepLink) {
    #expect(DeepLink(url: URL(string: url)!) == expected)
}
```

</details>

<details>
<summary>Code: a router that opens a link, and its test</summary>

```swift
enum HomeRoute: Hashable, Codable { case product(id: String), cart }

@MainActor @Observable
final class AppRouter {
    enum Tab: Hashable { case home, search, profile }
    enum Sheet: Identifiable, Hashable {
        case login, share(URL)
        var id: Self { self }
    }

    var selectedTab: Tab = .home
    var homePath: [HomeRoute] = []
    var sheet: Sheet?

    func open(_ link: DeepLink) {
        sheet = nil                                        // dismiss modals first
        switch link {
        case .product(let id): selectedTab = .home; homePath = [.product(id: id)]
        case .cart:            selectedTab = .home; homePath = [.cart]
        case .order, .settings: selectedTab = .profile     // the profile router handles the rest
        }
    }
}

@MainActor @Test func productLinkSelectsHomeAndPushesDetail() {
    let router = AppRouter()
    router.selectedTab = .profile
    router.sheet = .login

    router.open(.product(id: "42"))

    #expect(router.selectedTab == .home)
    #expect(router.homePath == [.product(id: "42")])
    #expect(router.sheet == nil)
}
```

</details>

<details>
<summary>Follow-up: "Why model navigation as data at all?"</summary>

It becomes testable without UI, restorable (a `Codable` path can be saved), loggable, and drivable by deep links. UIKit coordinators can do the same by rebuilding their stack from a `[Route]` array.

</details>

### Q16. How do you gate navigation behind login?

**Answer first:** Features never present login themselves. They call one `requireLogin()` that returns at once if the user is signed in, or shows the login sheet and suspends until login finishes. The root view chooses the logged-in or logged-out flow from session state, and a deep link that needs login is stored and replayed after success.

**Remember:** *Ask the gate; never present login yourself.*

**Key points**

- `guard await authGate.requireLogin() else { return }` reads like a precondition.
- Several callers may wait at once; resume all of them when login ends.
- Logout throws away the logged-in object graph, so no user data lingers.

<details>
<summary>Code: an auth gate that suspends until login finishes</summary>

```swift
@MainActor
protocol AuthGate {
    /// Returns true if the user is, or becomes, logged in.
    func requireLogin() async -> Bool
}

@MainActor
final class LiveAuthGate: AuthGate {
    private let session: AppSession
    private let router: AppRouter
    private var waiters: [CheckedContinuation<Bool, Never>] = []

    init(session: AppSession, router: AppRouter) {
        self.session = session
        self.router = router
    }

    func requireLogin() async -> Bool {
        if session.current != nil { return true }
        return await withCheckedContinuation { continuation in
            waiters.append(continuation)
            router.sheet = .login
        }
    }

    func loginFinished(success: Bool) {
        waiters.forEach { $0.resume(returning: success) }   // each resumed exactly once
        waiters.removeAll()
    }
}

// Feature code
func favoriteTapped() async {
    guard await authGate.requireLogin() else { return }
    do { try await favorites.add(productID) }
    catch { errorMessage = "Couldn't save this favorite." }
}
```

</details>

<details>
<summary>Follow-up: "Navigation as one-time events or as state?"</summary>

In SwiftUI use state: `destination: Destination?` drives `.sheet(item:)` and is cleared on dismiss, so it survives re-renders and is testable. In UIKit an event closure (`onRoute`) fires once for a coordinator. The pitfalls: stored state can re-trigger in UIKit, and a fire-and-forget event in SwiftUI is lost if no view is listening yet. Pick one per UI framework and write it down.

</details>

## 6. Modularization

### Q17. Why modularize an iOS app, and what does it cost?

**Answer first:** Faster incremental builds, boundaries the compiler enforces, clear team ownership, code shared between the app, widgets and extensions, and fast feedback from small feature demo apps. The costs are setup, managing the dependency graph, and launch time if you ship many dynamic frameworks.

**Remember:** *Modules turn your architecture diagram into compiler errors.*

**Key points**

- **Build times:** only changed modules recompile, and modules build in parallel.
- **Boundaries:** `public`, `package` and `internal` enforce the architecture at compile time.
- **Ownership:** one team per module, fewer merge conflicts.
- **Reuse:** a widget extension depends on `Models` and `Networking`, not the whole app.
- **Fast feedback:** small targets build and preview in seconds.

<details>
<summary>Follow-up: "What is a feature demo app?"</summary>

A tiny app target per feature that launches only that feature with mock dependencies. It builds in seconds, lets designers and QA work on one feature alone, and proves independence: if the demo needs half the codebase, the feature is too coupled.

```swift
// CatalogDemoApp target: depends on CatalogFeature only
@main
struct CatalogDemoApp: App {
    var body: some Scene {
        WindowGroup {
            NavigationStack {
                CatalogRootView(
                    repository: StubProductRepository(products: Product.samples),
                    cartBuilder: MockCartBuilder()          // no CartFeature needed
                )
            }
        }
    }
}
```

</details>

### Q18. How do you split an app into modules?

**Answer first:** Combine two cuts. Horizontal modules by layer (`Networking`, `Persistence`, `DesignSystem`, `Analytics`, `Models`) form the foundation; vertical modules by feature (`CatalogFeature`, `CartFeature`) sit on top and depend only downward. A thin app target wires everything together.

**Remember:** *Foundation at the bottom, features in the middle, a thin app on top.*

```mermaid
flowchart TD
    App["<b>App target</b><br/>Composition root, navigation wiring"]
    Catalog["<b>CatalogFeature</b><br/>Product list and detail"]
    Cart["<b>CartFeature</b><br/>Cart screens and logic"]
    Profile["<b>ProfileFeature</b><br/>Account and settings"]
    CartInterface["<b>CartInterface</b><br/>Protocols and shared types only"]
    Foundation["<b>Foundation</b><br/>DesignSystem · Networking · Persistence · Analytics · Models"]
    App --> Catalog
    App --> Cart
    App --> Profile
    Catalog -- uses --> CartInterface
    Cart -- implements --> CartInterface
    Catalog --> Foundation
    Cart --> Foundation
    Profile --> Foundation
    CartInterface --> Foundation
```

*Features depend down, never sideways: they never import each other, and share only interface modules and the foundation. The app target is the only module that knows every concrete type.*

**Key points**

- **Granularity:** a module is something one team can own and that changes for one reason. Two modules that always change together should merge.
- Watch for a `Common` or `Utilities` module that becomes a dumping ground.
- Features talk to each other only through interface modules (Q19).

<details>
<summary>Follow-up: "How do you stop cycles and rule-breaking imports?"</summary>

SwiftPM rejects direct cycles. For the rest, add lint rules and a CI check, describe the graph in code with Tuist or XcodeGen, and use `CODEOWNERS` for foundation modules. Break a cycle by extracting protocols into an interface module, or by inverting the dependency with a closure.

```yaml
# .swiftlint.yml: forbid UI frameworks in domain code
custom_rules:
  no_ui_in_domain:
    included: "Sources/Domain/.*\\.swift"
    regex: "^import (UIKit|SwiftUI)"
    message: "Domain must not depend on UI frameworks"
    severity: error
```

```bash
# CI: fail if any feature imports another feature
if grep -rE "^import [A-Za-z]+Feature$" Sources/*Feature/ ; then
  echo "Feature-to-feature import found"; exit 1
fi
```

</details>

<details>
<summary>Follow-up: "How would you modularize an existing monolith?"</summary>

1. Map the dependency graph and find leaf code (models, utilities, design system).
2. Extract foundation modules first, fixing access control along the way.
3. Extract one pilot feature with its interface, and measure the build-time change.
4. New features start as modules; old code moves when it’s touched.
5. Add guardrails: dependency rules in CI, a module template, short docs.
6. Expect singletons and global state to block extraction; replace them with injected dependencies as you go.

</details>

### Q19. How do features navigate to each other without importing each other?

**Answer first:** Through an interface module: a small module with only the protocols and shared types for a feature. `CatalogFeature` depends on `CartInterface`, never on `CartFeature`, and the app target injects the concrete implementation. Two lighter options are closure hooks and route enums in a shared navigation module that the app maps to screens.

**Remember:** *Depend on the interface; the app plugs in the implementation.*

| Option | How | Best for |
| --- | --- | --- |
| Interface module | `CartInterface` with `CartFeatureBuilding`; the app injects `LiveCartFeature` | Rich APIs between features |
| Closure hooks | The feature exposes `onCheckoutRequested`; the app decides what happens | One or two exits from a feature |
| Route enums | A shared `AppRoute` enum; the app maps each route to a screen | SwiftUI navigation driven by data |

**Key points**

- No feature-to-feature coupling and no cycles.
- Changing `CartFeature`’s internals doesn’t rebuild `CatalogFeature`.
- Demo apps plug in mocks of the interface.

<details>
<summary>Code: an interface module, its implementation and the wiring</summary>

```swift
// CartInterface: protocols only
public protocol CartFeatureBuilding: Sendable {
    @MainActor func makeCartScreen() -> UIViewController
}

// CatalogFeature depends on CartInterface, never on CartFeature
public final class ProductDetailViewController: UIViewController {
    private let cartBuilder: CartFeatureBuilding
    public init(cartBuilder: CartFeatureBuilding) {
        self.cartBuilder = cartBuilder
        super.init(nibName: nil, bundle: nil)
    }
    required init?(coder: NSCoder) { fatalError() }

    private func showCart() {
        navigationController?.pushViewController(cartBuilder.makeCartScreen(), animated: true)
    }
}

// CartFeature: the implementation
public struct LiveCartFeature: CartFeatureBuilding {
    let client: APIClient
    public init(client: APIClient) { self.client = client }
    @MainActor public func makeCartScreen() -> UIViewController { CartViewController(client: client) }
}

// App target: the only place that knows both
let cart = LiveCartFeature(client: apiClient)
let detail = ProductDetailViewController(cartBuilder: cart)
```

</details>

### Q20. How do Package.swift and access levels enforce module boundaries?

**Answer first:** `Package.swift` is an enforced architecture diagram: SwiftPM won’t let a target import a module it didn’t declare as a dependency. Access levels finish the job: `internal` by default, `public` for the module’s API, `package` for sharing between targets of the same package, and `open` only when outside subclassing is intended.

**Remember:** *Start internal; promote on purpose.*

| Level | Visible to | Use for |
| --- | --- | --- |
| `private` / `fileprivate` | The type or file | Implementation details |
| `internal` (default) | The same module | Everything that isn’t API |
| `package` (Swift 5.9+) | Other targets in the same package | Helpers shared by your own modules, hidden from clients |
| `public` | Any importer | The module’s API: a commitment, keep it small |
| `open` | Any importer, and subclassable | Only for classes meant to be subclassed outside |

<details>
<summary>Code: a Package.swift where features can't import each other</summary>

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "ShopModules",
    platforms: [.iOS(.v17)],
    products: [
        .library(name: "CatalogFeature", targets: ["CatalogFeature"]),
        .library(name: "CartFeature", targets: ["CartFeature"]),
    ],
    targets: [
        // Foundation
        .target(name: "Models"),
        .target(name: "Networking", dependencies: ["Models"]),
        .target(name: "DesignSystem"),

        // Interfaces: protocols only
        .target(name: "CartInterface", dependencies: ["Models"]),

        // Features: foundation + interfaces, never each other
        .target(name: "CatalogFeature", dependencies: ["Models", "Networking", "DesignSystem", "CartInterface"]),
        .target(name: "CartFeature", dependencies: ["Models", "Networking", "DesignSystem", "CartInterface"]),

        .testTarget(name: "CatalogFeatureTests", dependencies: ["CatalogFeature"]),
        .testTarget(name: "CartFeatureTests", dependencies: ["CartFeature"]),
    ]
)
// Tools version 6.0 also turns on Swift 6 language mode for every target.
```

</details>

<details>
<summary>Follow-up: "Static or dynamic linking for your modules?"</summary>

Static libraries are linked into the binary, so launch is faster, but code can be duplicated across the app and its extensions. Dynamic frameworks are shared but each one adds launch cost. SwiftPM libraries are usually linked statically by default. Xcode’s mergeable libraries give dynamic frameworks in debug builds (fast iteration) and merge them into the app binary for release (fast launch).

</details>

## 7. Data layer in depth

### Q21. What caching policies can a repository offer?

**Answer first:** Four basic policies: cache-first (show cached data, fetch only if empty), network-first (fetch, fall back to cache on failure), cache-only and network-only. The most user-friendly is stale-while-revalidate: show the cached data immediately, then replace it with fresh data when the network answers, usually exposed as an `AsyncThrowingStream`.

**Remember:** *Show what you have now; replace it with fresh data when it arrives.*

| Policy | Returns | Good for |
| --- | --- | --- |
| Cache-first | Cache, else network | Data that rarely changes (categories, config) |
| Network-first | Network, else cache | Data that must be fresh but should work offline |
| Stale-while-revalidate | Cache now, then network | Feeds and lists: instant screen, fresh soon after |
| Cache-only / network-only | One source | Offline mode / pull-to-refresh |

<details>
<summary>Code: a repository with policies and a stale-while-revalidate stream</summary>

```swift
enum CachePolicy { case cacheFirst, networkFirst, cacheOnly, networkOnly }

protocol ProductAPI: Sendable { func fetchProducts() async throws -> [ProductDTO] }
protocol ProductStore: Sendable {
    func products() async throws -> [Product]
    func replaceAll(with products: [Product]) async throws
}

actor CachedProductRepository {
    private let api: ProductAPI
    private let store: ProductStore

    init(api: ProductAPI, store: ProductStore) { self.api = api; self.store = store }

    func products(policy: CachePolicy = .cacheFirst) async throws -> [Product] {
        switch policy {
        case .cacheOnly: return try await store.products()
        case .networkOnly: return try await refresh()
        case .cacheFirst:
            let cached = try await store.products()
            return cached.isEmpty ? try await refresh() : cached
        case .networkFirst:
            do { return try await refresh() }
            catch { return try await store.products() }
        }
    }

    /// Stale-while-revalidate: emit the cache at once, then fresh data.
    nonisolated func productsStream() -> AsyncThrowingStream<[Product], Error> {
        AsyncThrowingStream { continuation in
            let task = Task {
                do {
                    let cached = try await self.store.products()
                    if !cached.isEmpty { continuation.yield(cached) }
                    continuation.yield(try await self.refresh())
                    continuation.finish()
                } catch { continuation.finish(throwing: error) }
            }
            continuation.onTermination = { _ in task.cancel() }
        }
    }

    private func refresh() async throws -> [Product] {
        let fresh = try await api.fetchProducts().map(Product.init(dto:))
        try await store.replaceAll(with: fresh)
        return fresh
    }
}

// Consumer: cached data appears instantly, then updates
// for try await products in repository.productsStream() { state = .loaded(products) }
```

</details>

### Q22. What is a single source of truth, and why does it matter?

**Answer first:** Each piece of data has exactly one authoritative place, and every screen reads from it. If two screens each keep their own copy, editing a product’s name on the detail screen leaves the old name on the list. A common choice is to make the local database or a shared store the source of truth: network responses are written into it, and the UI observes it.

**Remember:** *One owner per piece of data; everyone else just reads it.*

<details>
<summary>Code: two copies vs one shared catalog</summary>

```swift
// ❌ Each screen holds its own copy: edit the name in Detail, List still shows the old one
@MainActor @Observable final class ListViewModel { var products: [Product] = [] }
@MainActor @Observable final class DetailViewModel { var product: Product? }

// ✅ One store; screens observe it
@MainActor @Observable
final class ProductCatalog {
    private(set) var byID: [Product.ID: Product] = [:]
    func upsert(_ products: [Product]) { for p in products { byID[p.id] = p } }
    var all: [Product] { byID.values.sorted { $0.name < $1.name } }
}
// ListView reads catalog.all; DetailView reads catalog.byID[id]. One edit updates both.
```

</details>

### Q23. How do you architect an offline-first app?

**Answer first:** The local database is the source of truth: the UI reads from it and writes to it immediately. Every local change is also put in an outbox. A sync engine pushes the outbox to the server in order, with each change’s ID as an idempotency key, then pulls server changes since a cursor and merges them with a conflict policy.

**Remember:** *Write locally first, queue it, sync it later.*

**Key points**

- **Optimistic UI:** the change shows at once; failures are retried, then surfaced.
- **Conflict policy:** server wins, last write wins, or merge field by field. Pick one and say why.
- **Triggers:** network comes back (`NWPathMonitor`), app foregrounds, background refresh.
- **Visible states:** syncing, offline, failed to sync.
- **Actor reentrancy:** set `isSyncing` before the first `await`, or two syncs can run at once.

<details>
<summary>Code: an outbox and a sync engine actor</summary>

```swift
struct PendingMutation: Codable, Sendable, Identifiable {
    let id: UUID                        // also the idempotency key
    let kind: Kind
    let payload: Data
    var attempts = 0
    enum Kind: String, Codable, Sendable { case createNote, updateNote, deleteNote }
}

protocol OutboxStore: Sendable {
    func pending() async throws -> [PendingMutation]
    func remove(_ id: UUID) async throws
    func update(_ mutation: PendingMutation) async throws
}

protocol SyncAPI: Sendable {
    func push(_ mutation: PendingMutation) async throws          // the server dedupes by id
    func pull(since cursor: String?) async throws -> (changes: [NoteChange], cursor: String)
}

actor SyncEngine {
    private let api: SyncAPI
    private let outbox: OutboxStore
    private let db: NotesDatabase
    private var cursor: String?
    private var isSyncing = false

    init(api: SyncAPI, outbox: OutboxStore, db: NotesDatabase) {
        self.api = api; self.outbox = outbox; self.db = db
    }

    func sync() async throws {
        guard !isSyncing else { return }      // set before the first await
        isSyncing = true
        defer { isSyncing = false }

        // 1. Push local changes, in order
        for var mutation in try await outbox.pending() {
            do {
                try await api.push(mutation)
                try await outbox.remove(mutation.id)
            } catch {
                mutation.attempts += 1
                try await outbox.update(mutation)
                break                           // keep the order; retry later with backoff
            }
        }

        // 2. Pull server changes
        let result = try await api.pull(since: cursor)
        await db.apply(result.changes, conflictPolicy: .serverWinsUnlessLocalPending)
        cursor = result.cursor
    }
}
```

</details>

### Q24. Where do SwiftData or Core Data belong in the architecture?

**Answer first:** Two honest options. Abstract them behind repository protocols and map `@Model` objects to plain domain structs, which keeps the rest of the app testable and framework-free. Or, in a SwiftUI app, use `@Query` directly in views for read-heavy lists and keep writes in services or a `@ModelActor`. Pick one per project and say why.

**Remember:** *Abstract for testability, or use `@Query` for live updates; choose on purpose.*

**Key points**

- Never pass `@Model` objects across actors; pass IDs (`PersistentIdentifier`) or value structs.
- A `@ModelActor` gives a background context with a safe concurrency boundary.
- Store money as integer minor units (cents), not `Double`.

<details>
<summary>Code: a SwiftData store behind a repository protocol</summary>

```swift
import SwiftData

@Model final class ProductRecord {
    @Attribute(.unique) var id: String
    var name: String
    var priceMinor: Int
    init(id: String, name: String, priceMinor: Int) {
        self.id = id; self.name = name; self.priceMinor = priceMinor
    }
}

@ModelActor
actor SwiftDataProductStore: ProductStore {          // background context
    func products() async throws -> [Product] {
        try modelContext.fetch(FetchDescriptor<ProductRecord>(sortBy: [SortDescriptor(\.name)]))
            .map { Product(id: $0.id, name: $0.name, price: Decimal($0.priceMinor) / 100) }
    }

    func replaceAll(with products: [Product]) async throws {
        try modelContext.delete(model: ProductRecord.self)
        for p in products {
            let minor = NSDecimalNumber(decimal: p.price * 100).intValue
            modelContext.insert(ProductRecord(id: p.id, name: p.name, priceMinor: minor))
        }
        try modelContext.save()
    }
}
```

</details>

### Q25. How do you implement pagination in the data layer?

**Answer first:** The repository returns a `Page` with items and a next cursor. The view model keeps the items, the cursor and a phase enum (idle, loading first, loading more, failed, exhausted), loads the next page when the last row appears, and removes duplicates. Prefer cursor-based pagination: offsets skip or repeat rows when the list changes underneath.

**Remember:** *Cursor, phase, dedupe.*

**Key points**

- The phase blocks two “load more” calls at once.
- Separate first load (and pull-to-refresh, which replaces) from load more (which appends).
- A failed page shows an inline retry; it doesn’t wipe the list.

<details>
<summary>Code: a cursor-paginated feed view model</summary>

```swift
struct Page<Item: Sendable>: Sendable {
    let items: [Item]
    let nextCursor: String?
    var hasMore: Bool { nextCursor != nil }
}

protocol FeedRepository: Sendable { func feed(cursor: String?) async throws -> Page<Post> }

@MainActor @Observable
final class FeedViewModel {
    enum Phase: Equatable { case idle, loadingFirst, loadingMore, failed(String), exhausted }

    private(set) var posts: [Post] = []
    private(set) var phase: Phase = .idle
    private var nextCursor: String?
    private let repository: FeedRepository

    init(repository: FeedRepository) { self.repository = repository }

    func loadFirstPage() async {                    // first load and pull-to-refresh
        phase = .loadingFirst
        nextCursor = nil
        await load(replacing: true)
    }

    func onAppear(of post: Post) async {
        guard post.id == posts.last?.id, phase == .idle else { return }   // one load at a time
        phase = .loadingMore
        await load(replacing: false)
    }

    private func load(replacing: Bool) async {
        do {
            let page = try await repository.feed(cursor: nextCursor)
            if replacing {
                posts = page.items
            } else {
                let existing = Set(posts.map(\.id))
                posts += page.items.filter { !existing.contains($0.id) }     // dedupe
            }
            nextCursor = page.nextCursor
            phase = page.hasMore ? .idle : .exhausted
        } catch {
            phase = .failed("Couldn't load more posts.")
        }
    }
}
```

</details>

## 8. Networking in depth

### Q26. How do request interceptors work, and what do you put in them?

**Answer first:** An interceptor is a small type that takes a `URLRequest` and returns a modified one. The API client runs a list of them in order before every request. Each cross-cutting concern gets its own: default headers, auth, a request ID for tracing. Response interceptors work the same way on the response for logging and metrics.

**Remember:** *One concern per interceptor; the order matters.*

**Key points**

- A new concern is a new type, with no edits elsewhere (Open/Closed).
- **Order:** put auth last so another interceptor can't overwrite the `Authorization` header.
- Interceptors never show UI; they throw, and the app layer decides what the user sees.

<details>
<summary>Code: three interceptors and the client that runs them</summary>

```swift
protocol RequestInterceptor: Sendable {
    func intercept(_ request: URLRequest) async throws -> URLRequest
}

struct DefaultHeadersInterceptor: RequestInterceptor {
    let appVersion: String
    func intercept(_ request: URLRequest) async throws -> URLRequest {
        var request = request
        request.setValue("application/json", forHTTPHeaderField: "Accept")
        request.setValue("iOS/\(appVersion)", forHTTPHeaderField: "X-Client-Version")
        return request
    }
}

struct TracingInterceptor: RequestInterceptor {
    func intercept(_ request: URLRequest) async throws -> URLRequest {
        var request = request
        request.setValue(UUID().uuidString, forHTTPHeaderField: "X-Request-ID")
        return request
    }
}

struct AuthInterceptor: RequestInterceptor {
    let tokens: TokenStore
    func intercept(_ request: URLRequest) async throws -> URLRequest {
        var request = request
        let token = try await tokens.validToken()
        request.setValue("Bearer \(token.accessToken)", forHTTPHeaderField: "Authorization")
        return request
    }
}

let client = APIClient(baseURL: apiURL, interceptors: [
    DefaultHeadersInterceptor(appVersion: "5.2.0"),
    TracingInterceptor(),
    AuthInterceptor(tokens: tokenStore),        // last, so nothing overwrites it
])
```

</details>

### Q27. How do you refresh an expired token without firing several refreshes?

**Answer first:** In the networking layer, never in view models. An actor owns the token and at most one in-flight refresh task. When five requests get a 401 at once, the first starts the refresh and the other four await the same task. Each request then retries once. If the refresh itself fails, the token is deleted and the app layer logs the user out.

**Remember:** *One refresh in flight; everyone else waits on it; retry once.*

**Key points**

- Store the refresh `Task` **before** the first `await`; actor reentrancy otherwise lets a second refresh start.
- Refresh a little early (a 30-second safety margin) to avoid most 401s.
- Retry the original request **once**; never loop.
- Tokens live in the Keychain, never in `UserDefaults`.

<details>
<summary>Code: a token store actor with single-flight refresh</summary>

```swift
struct Token: Codable, Sendable {
    let accessToken: String
    let refreshToken: String
    let expiresAt: Date
    var isValid: Bool { expiresAt > .now.addingTimeInterval(30) }     // 30 s safety margin
}

enum AuthError: Error { case notLoggedIn, refreshFailed }

actor TokenStore {
    private let keychain: KeychainStoring
    private let refresher: @Sendable (String) async throws -> Token
    private var refreshTask: Task<Token, Error>?

    init(keychain: KeychainStoring, refresher: @escaping @Sendable (String) async throws -> Token) {
        self.keychain = keychain
        self.refresher = refresher
    }

    func validToken() async throws -> Token {
        if let task = refreshTask { return try await task.value }     // join the refresh in flight
        guard let token = keychain.loadToken() else { throw AuthError.notLoggedIn }
        if token.isValid { return token }
        return try await refresh(using: token.refreshToken)
    }

    func forceRefresh() async throws -> Token {                        // after a 401
        if let task = refreshTask { return try await task.value }
        guard let token = keychain.loadToken() else { throw AuthError.notLoggedIn }
        return try await refresh(using: token.refreshToken)
    }

    private func refresh(using refreshToken: String) async throws -> Token {
        let task = Task { try await refresher(refreshToken) }
        refreshTask = task                      // set BEFORE awaiting: reentrancy-safe
        defer { refreshTask = nil }
        do {
            let new = try await task.value
            keychain.save(new)
            return new
        } catch {
            keychain.deleteToken()
            throw AuthError.refreshFailed       // the app layer logs out and shows login
        }
    }
}
```

</details>

<details>
<summary>Code: retrying once after a 401</summary>

```swift
extension APIClient {
    func sendAuthorized<Response>(_ endpoint: Endpoint<Response>, tokens: TokenStore) async throws -> Response {
        do {
            return try await send(endpoint)
        } catch APIError.httpStatus(401) {
            _ = try await tokens.forceRefresh()   // shared with any other request that got a 401
            return try await send(endpoint)       // retry exactly once
        }
    }
}
```

</details>

### Q28. How do you test the networking layer?

**Answer first:** Give the real `APIClient` a `URLSession` whose configuration uses a stub `URLProtocol`. The stub returns canned responses, so tests check the request that was built (path, headers, body), the decoding, and how status codes map to errors, with no real network. One layer up, view models are tested with a stub repository instead.

**Remember:** *Real client, fake transport.*

**Key points**

- Capture the request in the stub and assert in the test body: an `#expect` inside the handler runs on a URL-loading thread, outside the test's task.
- `request.httpBody` is `nil` inside a `URLProtocol`; read `httpBodyStream` to check a POST body.
- The stub uses static state, so run that suite serially.

<details>
<summary>Code: a stub URLProtocol and two client tests</summary>

```swift
final class StubURLProtocol: URLProtocol {
    nonisolated(unsafe) static var handler: ((URLRequest) throws -> (HTTPURLResponse, Data))?
    nonisolated(unsafe) static var lastRequest: URLRequest?

    override class func canInit(with request: URLRequest) -> Bool { true }
    override class func canonicalRequest(for request: URLRequest) -> URLRequest { request }

    override func startLoading() {
        Self.lastRequest = request                 // capture; assert in the test body
        guard let handler = Self.handler else { return }
        do {
            let (response, data) = try handler(request)
            client?.urlProtocol(self, didReceive: response, cacheStoragePolicy: .notAllowed)
            client?.urlProtocol(self, didLoad: data)
            client?.urlProtocolDidFinishLoading(self)
        } catch {
            client?.urlProtocol(self, didFailWithError: error)
        }
    }
    override func stopLoading() {}
}

@Suite(.serialized)
struct APIClientTests {
    private func makeClient() -> APIClient {
        let config = URLSessionConfiguration.ephemeral
        config.protocolClasses = [StubURLProtocol.self]
        return APIClient(baseURL: URL(string: "https://api.test")!, session: URLSession(configuration: config))
    }

    @Test func decodesProducts() async throws {
        StubURLProtocol.handler = { request in
            let response = HTTPURLResponse(url: request.url!, statusCode: 200, httpVersion: nil, headerFields: nil)!
            return (response, Data(#"[{"id":"1","title":"Lamp","price_cents":1999}]"#.utf8))
        }

        let products = try await makeClient().send(.products())

        #expect(StubURLProtocol.lastRequest?.url?.path == "/products")
        #expect(products.first?.title == "Lamp")
    }

    @Test func mapsServerErrorToAPIError() async {
        StubURLProtocol.handler = { request in
            (HTTPURLResponse(url: request.url!, statusCode: 503, httpVersion: nil, headerFields: nil)!, Data())
        }
        let error = await #expect(throws: APIError.self) {
            try await makeClient().send(.products())
        }
        guard case .httpStatus(503)? = error else {
            Issue.record("Expected a 503, got \(String(describing: error))")
            return
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you stay resilient when the API changes?"</summary>

Decode tolerantly: optionals for fields the server may omit, an `.unknown` case for new enum values, and lossy arrays that skip one bad element instead of failing the whole list (log what was skipped). Send an app-version header, version the API paths, keep a minimum-supported-version screen for breaking changes, and catch mismatches early with contract tests or OpenAPI code generation.

```swift
enum OrderStatus: String, Decodable, Sendable {
    case pending, shipped, delivered, unknown
    init(from decoder: Decoder) throws {
        let raw = try decoder.singleValueContainer().decode(String.self)
        self = OrderStatus(rawValue: raw) ?? .unknown     // a new server value doesn't break decoding
    }
}
```

</details>

## 9. State management

### Q29. Local, shared and global state: where should each live?

**Answer first:** Keep state as local as possible and lift it only when a second consumer needs it. Local UI state lives in `@State` or the view controller; screen state in the view model or feature reducer; state shared by a few screens in an injected store; session-wide state in one session object owned by the app layer.

**Remember:** *As local as possible; lift it only when someone else needs it.*

| Kind | Examples | Where it lives |
| --- | --- | --- |
| Local UI | Text field contents, expanded, focus | `@State` or the view controller |
| Screen | Loading phase, list content, validation | View model or feature reducer |
| Shared feature | Cart contents, filters used by several screens | An injected observable store or actor |
| Session / global | Logged-in user, tokens, feature flags | The session object and app services |

<details>
<summary>Code: local and shared state side by side</summary>

```swift
struct FilterSheet: View {
    @State private var isPriceExpanded = false             // local: nobody else cares
    @Environment(SearchFilters.self) private var filters   // shared: the results screen reads it too
    var body: some View { /* ... */ EmptyView() }
}
```

</details>

<details>
<summary>Follow-up: "Do you store derived values or compute them?"</summary>

Compute by default: stored copies drift. Store a derived value only when it’s expensive to compute and you own its invalidation.

```swift
struct CartState {
    var items: [CartItem]
    var discount: Decimal
    var subtotal: Decimal { items.reduce(0) { $0 + $1.price * Decimal($1.quantity) } }   // derived
    var total: Decimal { max(0, subtotal - discount) }                                 // derived
}

// Stored only because filtering is expensive, and recompute() owns invalidation
@MainActor @Observable
final class SearchModel {
    var query = "" { didSet { recompute() } }
    var all: [Product] = [] { didSet { recompute() } }
    private(set) var filtered: [Product] = []
    private func recompute() {
        filtered = query.isEmpty ? all : all.filter { $0.name.localizedStandardContains(query) }
    }
}
```

</details>

### Q30. Where should session (logged-in user) state live?

**Answer first:** In one observable session object owned by the app layer, not in scattered `UserDefaults` reads and singletons. The root view shows the logged-in or logged-out flow based on it, and everything tied to the user (cart, profile, caches) hangs off that object. Logout throws the object away, so nothing user-specific lingers.

**Remember:** *One session object; logout throws it away.*

**Key points**

- Session-scoped dependencies are created at login and injected below the root.
- The root swaps flows automatically when the session changes.
- Tokens are in the Keychain; the session object only knows whether you’re logged in and who you are.

<details>
<summary>Code: a root view that switches on the session</summary>

```swift
@MainActor @Observable
final class AppSession {
    struct Current { let user: User; let cart: CartStore }   // everything tied to this user
    private(set) var current: Current?

    func didLogIn(_ user: User, api: CartAPI) { current = Current(user: user, cart: CartStore(api: api)) }
    func logOut() { current = nil }                            // drops the whole user graph
}

struct RootView: View {
    @Environment(AppSession.self) private var session

    var body: some View {
        if let current = session.current {
            MainTabView().environment(current.cart)           // session-scoped dependency
        } else {
            LoginFlowView()
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you restore state after the app is killed?"</summary>

Represent navigation as `Codable` data, store identifiers rather than whole models, and refetch on restore. In SwiftUI, save the path with `@SceneStorage`; in UIKit, return an `NSUserActivity` from `stateRestorationActivity(for:)` and rebuild coordinators from it at launch.

```swift
struct HomeTabRestorable: View {
    @SceneStorage("home.path") private var pathData: Data?
    @State private var path: [HomeRoute] = []           // HomeRoute is Codable

    var body: some View {
        NavigationStack(path: $path) { HomeView() }
            .onAppear {
                if let pathData, let saved = try? JSONDecoder().decode([HomeRoute].self, from: pathData) {
                    path = saved
                }
            }
            .onChange(of: path) { _, new in pathData = try? JSONEncoder().encode(new) }
    }
}
```

</details>

### Q31. How do you handle one-time events like alerts, toasts and haptics?

**Answer first:** Two ways. In SwiftUI, model them as state: `var alert: AlertState?` is set by the view model, shown by the view and cleared on dismiss, so it survives re-renders and is easy to test. In UIKit, a closure, `AsyncStream` or Combine subject can fire the event once. Pick one per UI framework and write it down.

**Remember:** *In SwiftUI, an event is state that gets cleared.*

**Key points**

- **Pitfall of events:** lost if nothing is listening yet.
- **Pitfall of state:** fires again if never cleared.
- A haptic can be state too: `.sensoryFeedback(.error, trigger: viewModel.alert)`.

<details>
<summary>Code: an alert modelled as optional state</summary>

```swift
@MainActor @Observable
final class SettingsViewModel {
    struct AlertState: Identifiable, Equatable {
        let id = UUID()
        let title: String
        let message: String
    }
    var alert: AlertState?
    var isShowingAlert: Bool {
        get { alert != nil }
        set { if !newValue { alert = nil } }           // dismiss clears the state
    }

    func deleteAccountFailed() {
        alert = AlertState(title: "Couldn't delete account", message: "Please try again later.")
    }
}

struct SettingsView: View {
    @Bindable var viewModel: SettingsViewModel

    var body: some View {
        Form { /* ... */ }
            .alert(viewModel.alert?.title ?? "", isPresented: $viewModel.isShowingAlert,
                   presenting: viewModel.alert) { _ in
                Button("OK") {}
            } message: { alert in
                Text(alert.message)
            }
            .sensoryFeedback(.error, trigger: viewModel.alert)
    }
}
```

</details>

## 10. Cross-cutting concerns

### Q32. How do you handle errors across layers?

**Answer first:** Translate errors at each boundary. The data layer turns transport, HTTP and decoding errors into domain errors; the domain adds business errors like `paymentDeclined`; the presentation layer turns domain errors into a user message and a retry option. Technical detail goes to the logs, never to the screen.

**Remember:** *Translate at every border: technical → domain → user.*

| Layer | Its errors | Its job |
| --- | --- | --- |
| Data | `URLError`, HTTP status, decoding | Map them to domain errors; log the detail |
| Domain | `paymentDeclined`, `outOfStock`, `offline` | Express business failures |
| Presentation | User message + retry flag | Show something the user can act on |

**Key points**

- If the server sends a structured error body, decode it (a code, a product ID) rather than guessing from the status code.
- Swift 6 **typed throws** (`throws(CheckoutError)`) suit internal boundaries with a closed set of errors; keep plain `throws` on public module APIs so new cases don’t break callers.
- Never swallow with `try?` in logic that the user is waiting on.

<details>
<summary>Code: mapping errors from data to domain to user message</summary>

```swift
// Domain
enum CheckoutError: Error, Equatable {
    case offline
    case paymentDeclined
    case itemUnavailable
    case unknown
}

// Data layer mapping
extension CheckoutError {
    init(_ error: Error) {
        switch error {
        case let urlError as URLError
            where [.notConnectedToInternet, .networkConnectionLost, .timedOut].contains(urlError.code):
            self = .offline
        case APIError.httpStatus(402):
            self = .paymentDeclined
        case APIError.httpStatus(409):
            self = .itemUnavailable
        default:
            self = .unknown
        }
    }
}

// Presentation mapping
extension CheckoutError {
    var userMessage: String {
        switch self {
        case .offline: "You're offline. Check your connection and try again."
        case .paymentDeclined: "Your payment was declined. Try another card."
        case .itemUnavailable: "An item in your cart is no longer available."
        case .unknown: "Something went wrong. Please try again."
        }
    }
    var isRetryable: Bool { self == .offline || self == .unknown }
}
```

</details>

### Q33. How do you architect logging and analytics?

**Answer first:** Behind app-owned protocols. Events are typed (`.productViewed(id:)`), so names can’t be misspelled across features. Vendor SDKs sit behind adapters, a composite sends each event to several trackers, and a no-op tracker is used in tests and previews. Swapping vendors touches only an adapter.

**Remember:** *Typed events, one protocol, vendors behind adapters.*

**Key points**

- Logging with `os.Logger`: dynamic strings are redacted as `<private>` in release logs unless you mark them `privacy: .public`. Mark only what is safe.
- Log an error’s **type**, not its description, which may contain user data.
- A logging decorator around a repository keeps logging out of business code (Q39).

<details>
<summary>Code: typed events, a composite and two adapters</summary>

```swift
struct AnalyticsEvent: Sendable, Equatable { let name: String; let parameters: [String: String] }
protocol AnalyticsTracking: Sendable { func track(_ event: AnalyticsEvent) }

extension AnalyticsEvent {
    static func productViewed(id: String) -> Self { .init(name: "product_viewed", parameters: ["id": id]) }
    static func checkoutCompleted(total: Decimal) -> Self {
        .init(name: "checkout_completed",
              parameters: ["total": total.formatted(.number.precision(.fractionLength(2)))])
    }
}

struct CompositeAnalytics: AnalyticsTracking {
    let trackers: [any AnalyticsTracking]
    func track(_ event: AnalyticsEvent) { trackers.forEach { $0.track(event) } }
}

struct VendorAnalyticsAdapter: AnalyticsTracking {           // the only file that imports the SDK
    func track(_ event: AnalyticsEvent) { VendorSDK.logEvent(event.name, parameters: event.parameters) }
}

struct OSLogAnalytics: AnalyticsTracking {                    // debug builds: events in Console.app
    let logger = Logger(subsystem: "com.example.shop", category: "analytics")
    func track(_ event: AnalyticsEvent) { logger.debug("\(event.name, privacy: .public)") }
}
```

</details>

### Q34. How do you architect feature flags and remote config?

**Answer first:** A typed `FeatureFlag` enum behind a provider protocol that layers three sources: local overrides (debug menu, UI tests), cached remote config, and safe shipped defaults. Evaluate flags at the boundary, in the composition root or router, not deep inside features, so each feature stays unaware of the flag.

**Remember:** *Typed flags, safe defaults, decided at the boundary.*

**Key points**

- Flags double as **kill switches** for risky features.
- Give every flag an owner and an expiry date, and delete stale ones (flag debt).
- Cache remote config and ship defaults, so the app works offline or if the config service is down.

<details>
<summary>Code: layered flags, a decision at the boundary, and a test</summary>

```swift
enum FeatureFlag: String, CaseIterable, Sendable {
    case newCheckout = "new_checkout"
    case searchV2 = "search_v2"
}

protocol FeatureFlagProviding: Sendable { func isEnabled(_ flag: FeatureFlag) -> Bool }

struct LayeredFeatureFlags: FeatureFlagProviding {
    let localOverrides: [FeatureFlag: Bool]   // debug menu, UI tests
    let remote: [String: Bool]                // fetched remote config, cached on disk
    let defaults: [FeatureFlag: Bool]         // shipped safe defaults

    func isEnabled(_ flag: FeatureFlag) -> Bool {
        localOverrides[flag] ?? remote[flag.rawValue] ?? defaults[flag] ?? false
    }
}

// Decided at the boundary, not inside the feature
@MainActor
func makeCheckoutScreen(flags: FeatureFlagProviding, container: AppContainer) -> UIViewController {
    flags.isEnabled(.newCheckout)
        ? NewCheckoutViewController(viewModel: container.makeNewCheckoutViewModel())
        : LegacyCheckoutViewController(viewModel: container.makeLegacyCheckoutViewModel())
}

@Test func localOverrideBeatsRemote() {
    let flags = LayeredFeatureFlags(localOverrides: [.newCheckout: false],
                                    remote: ["new_checkout": true], defaults: [:])
    #expect(flags.isEnabled(.newCheckout) == false)
}
```

</details>

### Q35. How does Swift concurrency shape your architecture?

**Answer first:** Give each layer an isolation domain. UI and view models run on `@MainActor`; shared mutable services (caches, token stores, sync engines) are actors; the data passed between them is `Sendable` value types; heavy CPU work runs off the main actor. Swift 6 turns these decisions into compile-time checks instead of runtime races.

**Remember:** *Main actor for UI, actors for shared state, Sendable values in between.*

**Key points**

- Prefer a few actors with coarse APIs: each hop across an actor boundary is a suspension point.
- **Reentrancy:** an actor’s state can change across an `await`; set flags or store tasks before awaiting (Q23, Q27).
- Structured concurrency (`async let`, task groups, `.task`) cancels child work automatically; unstructured `Task {}` needs an owner that cancels it (Q45).
- Swift 6.2 changes some isolation defaults (`@concurrent`, default main-actor isolation); that’s covered in Tier 3.

<details>
<summary>Code: an isolation domain per layer</summary>

```swift
@MainActor @Observable
final class OrdersViewModel { /* UI state: main actor */ }

actor ImageCache {                                   // shared mutable service
    private var memory: [URL: Data] = [:]
    func data(for url: URL) -> Data? { memory[url] }
    func store(_ data: Data, for url: URL) { memory[url] = data }
}

struct Order: Sendable, Equatable { let id: String; let total: Decimal }   // crosses boundaries

struct ReportBuilder {
    @concurrent                                      // Swift 6.2: always runs off the caller's actor
    func buildPDF(for orders: [Order]) async -> Data { /* heavy CPU work */ Data() }
}
```

</details>

## 11. Testing in depth

### Q36. What does a healthy test pyramid look like, and what do you test in each layer?

**Answer first:** Many fast unit tests at the base (view models, use cases, reducers, mappers, formatters), fewer integration tests (API client with a stub `URLProtocol`, repositories with an in-memory store), some snapshot tests for key screens, and a handful of UI tests for the flows that make or lose money, like login and checkout.

**Remember:** *Many fast unit tests, a few slow UI tests.*

| Level | What it covers | Rough count in a mature app |
| --- | --- | --- |
| Unit | View models, use cases, reducers, mappers, formatters | Hundreds to thousands, seconds to run |
| Integration | API client + stub `URLProtocol`, repository + in-memory database | Tens |
| Snapshot | Key screens and components in key states, light and dark | Tens |
| UI (XCUITest) | Critical journeys with a stubbed backend | Under 20 |

| Layer | Approach | Example assertion |
| --- | --- | --- |
| Domain | Unit tests with fakes | The use case throws `.emptyCart` before charging |
| Data | Mapper tests; `URLProtocol` integration | A 503 maps to `APIError.httpStatus(503)` |
| Presentation | Stub repositories | `state == .empty`; `routes == [.cart]` |
| Navigation | Router tests | `router.homePath == [.product(id: "42")]` |

<details>
<summary>Code: two presentation tests with a stub repository</summary>

```swift
@MainActor @Test func loadShowsEmptyState() async {
    let vm = ProductListViewModel(repository: StubProductRepository(result: .success([])))
    await vm.load()
    #expect(vm.state == .empty)
}

@MainActor @Test func loadShowsFailure() async {
    let vm = ProductListViewModel(repository: StubProductRepository(result: .failure(URLError(.timedOut))))
    await vm.load()
    guard case .failed = vm.state else {
        Issue.record("Expected a failure, got \(vm.state)")
        return
    }
}
```

</details>

<details>
<summary>Follow-up: "How do you keep test data readable?"</summary>

Use test data builders: static `fixture` functions with sensible defaults, so each test states only what matters. Adding a property to `Product` then changes one fixture, not every test. Build money from strings or integer cents, never `Double`.

```swift
extension LineItem {
    static func fixture(productID: String = "1", quantity: Int = 1, unitPrice: String = "10.00") -> LineItem {
        LineItem(productID: productID, quantity: quantity, unitPrice: Decimal(string: unitPrice)!)
    }
}
extension Order {
    static func fixture(items: [LineItem] = [.fixture()]) -> Order { Order(id: UUID(), items: items) }
}

@Test func totalMultipliesQuantity() {
    let order = Order.fixture(items: [.fixture(quantity: 3, unitPrice: "19.99")])
    #expect(order.total == Decimal(string: "59.97"))   // exact; a Double would drift
}
```

</details>

### Q37. Protocol-based or closure-based dependencies: which and when?

**Answer first:** Both are dependency injection. A protocol suits stateful objects and several full implementations, and documents capabilities. A “struct of closures” is lighter: no new type per test double, variants like `.live`, `.failing` and `.sunny` as static values, and one endpoint can be overridden inline in a test. TCA’s dependencies use the closure style.

**Remember:** *Protocols for rich objects; structs of closures for thin clients.*

| Protocols | Structs of closures |
| --- | --- |
| Familiar; good for stateful objects | Lightweight; no new type per double |
| A new type for every mock | Override one endpoint inline |
| Natural for several full implementations | Easy variants (`.live`, `.failing`) |
| Self-documenting, supports extensions | Less discoverable |

**Key points**

- Start tests from a failing or unimplemented client, not `.live`, so a test can’t hit the network by accident.
- Don’t mix both styles randomly in one codebase; pick a default.

<details>
<summary>Code: the same dependency in both styles</summary>

```swift
// Protocol-based
protocol WeatherService: Sendable { func forecast(for city: String) async throws -> Forecast }

// Closure-based
struct WeatherClient: Sendable {
    var forecast: @Sendable (_ city: String) async throws -> Forecast
}

extension WeatherClient {
    static let live = WeatherClient { city in try await LiveWeatherAPI().fetchForecast(city: city) }
    static let sunny = WeatherClient { _ in .sample }
    static let failing = WeatherClient { _ in throw URLError(.notConnectedToInternet) }
}

// Override one endpoint inline in a test
var client = WeatherClient.sunny
client.forecast = { _ in Forecast(temperature: 30, condition: .sunny) }
```

</details>

## 12. Design patterns beyond the basics

### Q38. Factory and Builder: when do you use each in iOS?

**Answer first:** A factory centralises *which* object to create: one place decides between `CardProcessor`, `ApplePayProcessor` and `PayPalProcessor`, or builds a screen with its dependencies. An abstract factory creates a family of objects that must match, like one brand’s buttons and headers. A builder assembles one object step by step, like a `URLRequest` with method, headers and body.

**Remember:** *Factory picks what to make; builder assembles it step by step.*

**Key points**

- In Swift, default parameters and value-type copies often replace a builder; use one for genuinely step-by-step construction (requests, `AttributedString`, test fixtures).
- An abstract factory guarantees a screen never mixes one brand’s button with another brand’s header.
- A builder’s `build()` should `throw` on invalid input, not force-unwrap.

<details>
<summary>Code: a factory and an abstract factory</summary>

```swift
// Factory: one place decides which type to create
enum PaymentProcessorFactory {
    static func make(for method: PaymentMethod, client: APIClient) -> any PaymentProcessor {
        switch method {
        case .card: CardProcessor()
        case .applePay: ApplePayProcessor()
        case .paypal: PayPalProcessor(client: client)
        }
    }
}

// Abstract factory: a family of objects that must match (white-label app)
@MainActor
protocol BrandComponentFactory {
    func makePrimaryButton(title: String) -> UIButton
    func makeHeaderView(title: String) -> UIView
}

@MainActor
struct AcmeComponents: BrandComponentFactory {
    func makePrimaryButton(title: String) -> UIButton {
        var config = UIButton.Configuration.filled()
        config.title = title
        config.baseBackgroundColor = .systemRed
        config.cornerStyle = .capsule
        return UIButton(configuration: config)
    }
    func makeHeaderView(title: String) -> UIView {
        let label = UILabel()
        label.text = title
        label.font = .preferredFont(forTextStyle: .largeTitle)
        return label
    }
}
```

</details>

<details>
<summary>Code: a request builder</summary>

```swift
struct RequestBuilder {
    enum BuildError: Error { case invalidURL }
    private var components: URLComponents?
    private var method = "GET"
    private var headers: [String: String] = [:]
    private var body: Data?

    init(baseURL: URL, path: String) {
        components = URLComponents(url: baseURL.appending(path: path), resolvingAgainstBaseURL: false)
    }

    func method(_ method: String) -> Self { var copy = self; copy.method = method; return copy }
    func header(_ name: String, _ value: String) -> Self { var copy = self; copy.headers[name] = value; return copy }
    func jsonBody<T: Encodable>(_ value: T) throws -> Self {
        var copy = self
        copy.body = try JSONEncoder().encode(value)
        copy.headers["Content-Type"] = "application/json"
        return copy
    }

    func build() throws -> URLRequest {
        guard let url = components?.url else { throw BuildError.invalidURL }
        var request = URLRequest(url: url)
        request.httpMethod = method
        request.httpBody = body
        headers.forEach { request.setValue($1, forHTTPHeaderField: $0) }
        return request
    }
}

let request = try RequestBuilder(baseURL: apiURL, path: "orders")
    .method("POST")
    .header("Idempotency-Key", UUID().uuidString)
    .jsonBody(orderRequest)
    .build()
```

</details>

### Q39. Adapter, Facade and Decorator: what’s the difference?

**Answer first:** All three wrap something, for different reasons. An **adapter** converts a vendor’s interface into the one your app defines, like `CrashlyticsAdapter: CrashReporting`. A **facade** puts one small, simple API over a complicated subsystem, like a `VideoPlayerFacade` over AVFoundation. A **decorator** wraps an object with another that has the *same* interface and adds behaviour, like logging, caching or retry around a repository.

**Remember:** *Adapter translates, facade simplifies, decorator adds behaviour behind the same interface.*

| Pattern | Interface after wrapping | Typical iOS use |
| --- | --- | --- |
| Adapter | Your app’s protocol, not the vendor’s | Crash reporting, analytics, payments SDKs |
| Facade | A new, smaller API | AVFoundation, Core Bluetooth, the camera |
| Decorator | Exactly the same protocol | Logging, caching, retry, metrics around a loader |

**Key points**

- Decorators stack in the composition root: `Logging(Caching(Remote()))`. Adding retry is a new type, not an edit.
- A facade over `AVPlayer` must remove its periodic time observer, or the observer and its closure live as long as the player.

<details>
<summary>Code: an adapter over a crash reporting SDK</summary>

```swift
protocol CrashReporting: Sendable {
    func record(_ error: Error, context: [String: String])
    func setUserID(_ id: String?)
}

struct CrashlyticsAdapter: CrashReporting {          // the only file that imports the SDK
    func record(_ error: Error, context: [String: String]) {
        Crashlytics.crashlytics().record(error: error, userInfo: context)
    }
    func setUserID(_ id: String?) { Crashlytics.crashlytics().setUserID(id ?? "") }
}
```

</details>

<details>
<summary>Code: logging, caching and retry decorators stacked</summary>

```swift
import os

protocol ProductLoading: Sendable { func products() async throws -> [Product] }

struct LoggingProductLoader: ProductLoading {
    let wrapped: ProductLoading
    let logger: Logger
    func products() async throws -> [Product] {
        do {
            let result = try await wrapped.products()
            logger.info("Loaded \(result.count) products")
            return result
        } catch {
            logger.error("Load failed: \(String(describing: type(of: error)), privacy: .public)")
            throw error
        }
    }
}

actor CachingProductLoader: ProductLoading {
    private let wrapped: ProductLoading
    private let maxAge: Duration
    private var cache: (products: [Product], storedAt: ContinuousClock.Instant)?

    init(wrapped: ProductLoading, maxAge: Duration) { self.wrapped = wrapped; self.maxAge = maxAge }

    func products() async throws -> [Product] {
        if let cache, ContinuousClock.now - cache.storedAt < maxAge { return cache.products }
        let fresh = try await wrapped.products()
        cache = (fresh, .now)
        return fresh
    }
}

struct RetryingProductLoader: ProductLoading {
    let wrapped: ProductLoading
    let maxAttempts: Int
    func products() async throws -> [Product] {
        var attempt = 0
        while true {
            do { return try await wrapped.products() }
            catch where attempt + 1 < maxAttempts && !(error is CancellationError) {
                attempt += 1
                try await Task.sleep(for: .milliseconds(200 * (1 << attempt)))   // exponential backoff
            }
        }
    }
}

// Composition root
let loader: ProductLoading = LoggingProductLoader(
    wrapped: CachingProductLoader(
        wrapped: RetryingProductLoader(wrapped: RemoteProductLoader(client: apiClient), maxAttempts: 3),
        maxAge: .seconds(300)),
    logger: Logger(subsystem: "com.example.shop", category: "products"))
```

</details>

### Q40. How do you implement the State pattern in Swift?

**Answer first:** As an enum state machine with a pure transition function: `func handling(_ event: Event) -> PlayerState`. Every valid transition is a `switch` case, invalid ones return the current state, and each transition is unit-tested. It’s clearer and safer in Swift than the classic one-class-per-state pattern.

**Remember:** *State is an enum; transitions are a pure function.*

<details>
<summary>Code: a media player state machine and a test</summary>

```swift
enum PlayerState: Equatable {
    case idle
    case loading(URL)
    case playing(position: TimeInterval)
    case paused(position: TimeInterval)
    case failed(String)

    enum Event { case load(URL), loaded, play, pause, fail(String) }

    func handling(_ event: Event) -> PlayerState {
        switch (self, event) {
        case (_, .load(let url)): .loading(url)
        case (.loading, .loaded): .paused(position: 0)
        case (.paused(let p), .play): .playing(position: p)
        case (.playing(let p), .pause): .paused(position: p)
        case (_, .fail(let message)): .failed(message)
        default: self                                  // invalid transitions are ignored
        }
    }
}

@Test func cannotPlayWhileLoading() {
    let url = URL(string: "https://example.com/video.mp4")!
    #expect(PlayerState.loading(url).handling(.play) == .loading(url))
}
```

</details>

<details>
<summary>Follow-up: "How would you build undo and redo?"</summary>

With the Command pattern: each edit is a value with `apply` and `revert`. An editor keeps an undo stack and a redo stack, and a new edit clears the redo stack. `UndoManager` builds on the same idea.

```swift
protocol EditCommand {
    func apply(to document: inout Document)
    func revert(on document: inout Document)
}

struct Editor {
    private(set) var document = Document()
    private var undoStack: [EditCommand] = []
    private var redoStack: [EditCommand] = []

    mutating func perform(_ command: EditCommand) {
        command.apply(to: &document)
        undoStack.append(command)
        redoStack.removeAll()                    // a new edit invalidates redo history
    }
    mutating func undo() {
        guard let last = undoStack.popLast() else { return }
        last.revert(on: &document)
        redoStack.append(last)
    }
    mutating func redo() {
        guard let next = redoStack.popLast() else { return }
        next.apply(to: &document)
        undoStack.append(next)
    }
}
```

</details>

## 13. Spot the problem: code review questions

### Q41. “What’s wrong with this view model?” It updates labels and pushes screens.

**Answer first:** Answer in three beats: problem, consequence, fix. The problem: the view model holds a view controller and a navigation controller and changes them directly. The consequence: it’s tied to one screen, can’t be tested without UIKit, can’t be reused from SwiftUI or a deep link, and here it also swallows errors. The fix: expose state and emit navigation intents; the view renders and a coordinator navigates.

**Remember:** *Problem, consequence, fix: most severe issue first.*

```swift
// ❌ Under review
@MainActor
final class ProfileViewModel {
    weak var viewController: ProfileViewController?
    weak var navigationController: UINavigationController?

    func load() async {
        let profile = try? await api.fetchProfile()
        viewController?.nameLabel.text = profile?.name
        viewController?.avatarView.backgroundColor = profile?.isPremium == true ? .systemYellow : .systemGray
    }
    func editTapped() {
        navigationController?.pushViewController(EditProfileViewController(), animated: true)
    }
}
```

<details>
<summary>Code: the fix</summary>

```swift
@MainActor @Observable
final class ProfileViewModel {
    enum BadgeStyle { case premium, standard }               // meaning, not a colour
    enum State: Equatable { case loading, loaded(name: String, badge: BadgeStyle), failed }
    enum Route: Equatable { case editProfile }

    private(set) var state: State = .loading
    var onRoute: ((Route) -> Void)?                          // a coordinator decides how to show it
    private let api: ProfileAPI

    init(api: ProfileAPI) { self.api = api }

    func load() async {
        do {
            let profile = try await api.fetchProfile()
            state = .loaded(name: profile.name, badge: profile.isPremium ? .premium : .standard)
        } catch {
            state = .failed
        }
    }
    func editTapped() { onRoute?(.editProfile) }
}
```

</details>

### Q42. “What’s wrong here?” Singletons and a service locator inside logic.

**Answer first:** The problem: dependencies are hidden inside the method (`APIClient.shared`, `AnalyticsManager.shared`, or `DIContainer.shared.resolve(...)`), and the token is read from `UserDefaults`. The consequences: tests can’t replace them and interfere through global state, a missing registration crashes at runtime, the token is stored insecurely, and `try?` makes a failure look like “no orders”. The fix: inject protocols through `init`, move auth into the networking layer with the token in the Keychain, and model failure as state.

**Remember:** *If it isn’t in the init, it’s a hidden dependency.*

```swift
// ❌ Under review
@MainActor
final class OrdersViewModel {
    var orders: [Order] = []

    func refresh() async {
        let token = UserDefaults.standard.string(forKey: "token")
        let orders = try? await APIClient.shared.fetchOrders(token: token)
        AnalyticsManager.shared.track("orders_refreshed")
        self.orders = orders ?? []
    }
}
```

<details>
<summary>Code: the fix</summary>

```swift
@MainActor @Observable
final class OrdersViewModel {
    enum State: Equatable { case idle, loading, loaded([Order]), failed(String) }

    private(set) var state: State = .idle
    private let orders: OrdersLoading              // auth is handled inside the networking layer
    private let analytics: AnalyticsTracking

    init(orders: OrdersLoading, analytics: AnalyticsTracking) {
        self.orders = orders
        self.analytics = analytics
    }

    func refresh() async {
        state = .loading
        do { state = .loaded(try await orders.loadOrders()) }
        catch { state = .failed("Couldn't refresh orders.") }
        analytics.track(AnalyticsEvent(name: "orders_refreshed", parameters: [:]))
    }
}
```

</details>

### Q43. “How would you refactor this DataManager?”

**Answer first:** The problem: one singleton handles login, products, the current user and cart, disk caching, price formatting and analytics. The consequences: low cohesion, global mutable state (data races in Swift 6, and one user’s session leaking into the next), nothing testable, and every feature depends on it. The fix: split it by responsibility and by lifetime, and inject each piece.

**Remember:** *Split by responsibility, then by lifetime.*

```swift
// ❌ Under review
final class DataManager {
    static let shared = DataManager()
    var currentUser: User?
    var cart: [CartItem] = []
    func login(email: String, password: String) async throws { }
    func fetchProducts() async throws -> [Product] { [] }
    func saveImageToDisk(_ image: UIImage) { }
    func formatPrice(_ value: Decimal) -> String { "" }
    func trackEvent(_ name: String) { }
}
```

| Responsibility | Replacement | Lifetime |
| --- | --- | --- |
| Login | `AuthService` | App |
| Products | `ProductRepository` | App |
| Current user, cart | The session object with a `CartStore` (Q30) | Session: dropped at logout |
| Image disk cache | `ImageStore` actor | App |
| Price formatting | `PriceFormatter` struct | None: a value |
| Analytics | `AnalyticsTracking` | App |

<details>
<summary>Follow-up: "How would you do this refactor safely in a big app?"</summary>

One responsibility at a time. Extract a protocol for it, have `DataManager` forward to the new type so old callers keep working, move callers over gradually with injection, then delete the forwarding method. Ship each step separately.

</details>

### Q44. “What’s wrong with this row view?” It renders a DTO.

**Answer first:** The problem: a view renders the API’s DTO directly, and the domain model imports SwiftUI. The consequences: any API change breaks the UI, fallback logic is repeated in every view, money is a `Double` formatted with a hard-coded `$`, and the domain can’t be used in a widget, on macOS or in a UIKit screen. The fix: map DTOs to domain models in the data layer, keep the domain free of UI types, and format with the locale.

**Remember:** *DTOs stop at the data layer; colours stop at the view.*

```swift
// ❌ Under review
struct ProductRow: View {
    let product: ProductDTO
    var body: some View {
        Text(product.title ?? "")
        Text("$\(Double(product.priceCents ?? 0) / 100)")
    }
}

// Domain/Order.swift
import SwiftUI
struct Order { let id: String; let statusColor: Color; let thumbnail: Image }
```

<details>
<summary>Code: the fix</summary>

```swift
struct ProductRow: View {
    let product: Product                                  // domain model
    var body: some View {
        Text(product.name)
        Text(product.price, format: .currency(code: "USD"))   // Decimal, locale-aware
    }
}

// Domain: no UI framework
struct Order: Sendable { let id: String; let status: OrderStatus; let thumbnailURL: URL? }

// Presentation maps meaning to visuals
extension OrderStatus {
    var color: Color { self == .delivered ? .green : .secondary }
}
```

</details>

### Q45. “What’s wrong with this Task?” It outlives its screen.

**Answer first:** The problem: an unstructured `Task` started in `init` loops over an endless stream and captures `self` strongly, and nothing owns or cancels it. The consequence: after the screen closes, the view model never deinitializes and keeps receiving messages; it also starts work before anyone asked for it and is hard to test. The fix: expose an `async` method and call it from the view’s `.task`, which cancels it automatically when the view disappears.

**Remember:** *Every task needs an owner that cancels it.*

```swift
// ❌ Under review
@MainActor @Observable
final class ChatViewModel {
    private(set) var messages: [Message] = []
    private let service: ChatService

    init(service: ChatService) {
        self.service = service
        Task {                                         // nobody owns or cancels this
            for await message in service.messages() {
                self.messages.append(message)          // strong self: never deinitializes
            }
        }
    }
}
```

<details>
<summary>Code: the fix</summary>

```swift
@MainActor @Observable
final class ChatViewModel {
    private(set) var messages: [Message] = []
    private let service: ChatService

    init(service: ChatService) { self.service = service }   // no work in init

    func observeMessages() async {                         // the caller owns its lifetime
        for await message in service.messages() {
            messages.append(message)
        }
    }
}

// View: cancelled automatically when the view disappears
// .task { await viewModel.observeMessages() }
```

</details>

<details>
<summary>Follow-up: "And in UIKit, where there's no .task?"</summary>

Store the task in a property, start it in `viewWillAppear` (or when the screen starts), and cancel it in `viewDidDisappear`. Inside the task, capture `self` weakly if the loop can outlive the screen.

</details>

## 14. Cheat sheet and mock interview

Read the cheat sheet the night before. Then run the mock interview: answer each question out loud in under 2 minutes, then open it to check the points you should have hit.

**Cheat sheet: Clean, VIPER and VIP, unidirectional flow**

- A use case earns its file by holding a rule; skip pass-throughs. The domain owns the ports; the data layer implements them.
- Clean + MVVM: View → ViewModel → UseCase → Repository protocol ← implementation. DTOs stay in Data.
- Strict Clean costs ceremony: keep the dependency rule, put boundaries at real seams, add layers when they pay.
- VIPER: the Router’s `makeModule` wires the module; the View owns the Presenter; back-references are weak. VIP is a one-way cycle with `Request` / `Response` / `ViewModel`.
- Unidirectional flow: actions in, state out; only the reducer changes state; effects send results back as actions; cancel effects by ID.
- TCA: `@Reducer`, `@ObservableState`, `.run` with `catch:`, `Scope`, exhaustive `TestStore`, `withDependencies`. MVVM by default; TCA when state is complex and the team commits.

**Cheat sheet: SwiftUI MV, navigation, modules**

- MV: shared stores in the environment, `@State` for local UI; hybrid with view models for complex screens; derive, don’t copy.
- A child flow returns a value through an `async` function; its continuation resumes exactly once (done, cancel, swipe).
- Deep links: parse at the edge into one enum; a central router dismisses modals, picks the tab, sets the path; store and replay if login is needed.
- Auth gate: `requireLogin()` suspends until login finishes and resumes every waiter.
- Modules: foundation at the bottom, features in the middle, a thin app on top; features never import each other; interface modules; `Package.swift` enforces it; start `internal`.

**Cheat sheet: data, networking, state**

- Caching: cache-first, network-first, or stale-while-revalidate as an `AsyncThrowingStream`.
- One owner per piece of data; everyone else reads it.
- Offline-first: local database is the truth, an outbox with idempotency keys, ordered push, pull by cursor, a conflict policy; guard against actor reentrancy.
- SwiftData: abstract it or use `@Query` on purpose; never pass `@Model` objects across actors.
- Pagination: cursor, phase enum, dedupe.
- Interceptors: one concern each, auth last. Token refresh: an actor with one in-flight task, retry once, log out if refresh fails.
- Network tests: real client, stub `URLProtocol`, assert on the captured request.
- State: as local as possible; one session object dropped at logout; in SwiftUI a one-time event is state that gets cleared.

**Cheat sheet: cross-cutting, testing, patterns, code review**

- Errors are translated at every border: technical → domain → user message; typed throws for closed internal sets.
- Analytics: typed events behind a protocol, vendors behind adapters; `os.Logger` redacts dynamic strings unless marked public.
- Feature flags: typed, layered (override → remote → default), decided at the boundary, with an owner and an expiry.
- Concurrency: main actor for UI, actors for shared state, `Sendable` values between them; every task needs an owner that cancels it.
- Testing: many unit tests, a few UI tests; protocols for rich objects, structs of closures for thin clients.
- Patterns: factory picks, builder assembles; adapter translates, facade simplifies, decorator adds behaviour; state as an enum with a pure transition; command for undo.
- Code review: problem → consequence → fix, most severe issue first.

**Mock interview**

<details>
<summary>1. "When do you add a use case, and when don't you?"</summary>

Hit these: a use case holds a real rule, coordinates several sources or is shared by screens; a pass-through is ceremony; the domain owns the ports; keep the dependency rule even when you skip layers. (Q1, Q3)

</details>

<details>
<summary>2. "Walk me through a VIPER module and its memory ownership."</summary>

Hit these: five roles; the Router’s `makeModule` wires them; View → Presenter strong, Presenter → Interactor and Router strong, Presenter → View, Interactor → Presenter and Router → view controller weak; test the presenter with a stub interactor and a spy router. (Q4)

</details>

<details>
<summary>3. "Explain unidirectional data flow and how side effects work."</summary>

Hit these: view sends actions, reducer changes state, effects run outside the reducer and send results back as actions; failures are actions too; effects can be cancelled by ID; every change is traceable and testable. (Q6, Q7)

</details>

<details>
<summary>4. "Would you use MVVM or TCA for our app?"</summary>

Hit these: MVVM is the default with only Apple frameworks; TCA pays off with complex shared state, deep composition and a team ready to learn it; name the costs (learning curve, third-party dependency, major-version migrations). (Q10)

</details>

<details>
<summary>5. "How does a child flow return a value to its coordinator?"</summary>

Hit these: an `async` function that returns the value or `nil`; a checked continuation resumed exactly once; handle done, cancel and swipe-to-dismiss; handle task cancellation. (Q14)

</details>

<details>
<summary>6. "A push opens a product that needs login. Walk me through it."</summary>

Hit these: parse the URL into a `DeepLink`; the router dismisses modals and picks the tab; the auth gate shows login and suspends; after success the stored link is replayed and the path is set. (Q15, Q16)

</details>

<details>
<summary>7. "How would you modularize this app?"</summary>

Hit these: why (build times, enforced boundaries, ownership, reuse); foundation, features and a thin app; interface modules so features never import each other; `Package.swift` and access levels enforce it; migrate one pilot feature first and measure. (Q17–Q20)

</details>

<details>
<summary>8. "Design the data layer for an offline-first notes app."</summary>

Hit these: the local database is the source of truth; writes go local first and into an outbox; ordered push with idempotency keys; pull since a cursor; a conflict policy; sync triggers; visible sync states. (Q22, Q23)

</details>

<details>
<summary>9. "Five requests get a 401 at the same time. What happens?"</summary>

Hit these: an actor owns the token and one refresh task; the first 401 starts it, the rest await it; store the task before awaiting; each request retries once; a failed refresh deletes the token and logs the user out. (Q27)

</details>

<details>
<summary>10. "How does an error travel from the network to the user?"</summary>

Hit these: `URLError` and HTTP status are mapped to domain errors in the data layer; the presentation layer maps them to a message and a retry flag; technical detail is logged with privacy in mind; nothing is swallowed with `try?`. (Q32)

</details>

<details>
<summary>11. "Review this view model."</summary>

Hit these: problem, consequence, fix; UIKit references and navigation in the view model; hidden singletons; swallowed errors; a `Task` with no owner. (Q41, Q42, Q45)

</details>

## Sources

- [iOS App Architecture Interview Guide (Expanded)](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/8.iOSAppArchitecture.md): the question bank; Tier 2 takes the questions asked after the Tier 1 basics, with code fixed and updated.
- [iOS App Architecture — Tier 1 (Base)](https://claude.ai/artifact/KeYKebNocWsNnQrcj9KAfb): the base tier this doc builds on.
- [Composable Architecture 1.25 release notes](https://newreleases.io/project/github/pointfreeco/swift-composable-architecture/release/1.25.0): deprecations that prepare for TCA 2.0; the TCA examples here use the 1.x API.
