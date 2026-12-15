# iOS App Architecture — Tier 1 (Base): Most Commonly Asked Interview Questions

Dec 6, 2026 · @Imran Hossain

## How to study this doc

Tier 1 is the base of the pyramid: the 41 architecture questions asked in almost every iOS interview. Learn these before Tier 2 (Clean in depth, TCA, SwiftUI navigation, modularization) and Tier 3 (scale, migrations, Swift 6.2).

**Every question is a study card**

1. **Answer first:** the 20–30 second answer. Say it before anything else.
2. **Remember:** a one-line hook that brings the idea back.
3. **Key points:** what proves you have really used it.
4. **Folded parts:** tap to open code or a follow-up question. Answer the follow-up out loud first, then open it to check.

**A 5-day study plan**

| Day | Questions | Must-know first |
| --- | --- | --- |
| 1 | Q1–Q12: fundamentals, SOLID, protocol-oriented programming | Q1, Q4, Q6, Q11 |
| 2 | Q13–Q21: MVC and MVVM | Q14, Q16, Q18, Q19 |
| 3 | Q22–Q31: MVP, VIPER, Clean, DI, singletons, communication | Q25, Q26, Q29, Q31 |
| 4 | Q32–Q41: navigation, data layer, state, testing, choosing | Q32, Q35, Q38, Q41 |
| 5 | Cheat sheet and mock interview (Section 13) | Say Q41 out loud twice |

**Answer any architecture question in 4 steps**

1. **Define** it in one sentence.
2. **Show** a small example: code, or a screen you built.
3. **Trade-offs:** what it costs and when you wouldn't use it.
4. **Context:** how team size, product stage or UIKit vs SwiftUI changes the choice.

<details>
<summary>Example: "What is MVVM?" in 4 steps</summary>

"MVVM moves presentation logic into a view model that exposes state and never references the view. On a login screen the view model owns email, password, isLoginEnabled and login(). It makes that logic unit-testable, but UIKit needs a binding mechanism and view models can grow massive. On a small SwiftUI team I'd use @Observable view models only on screens with real logic."

</details>

**Code baseline:** Swift 6, iOS 17+ (SwiftUI with Observation), Swift Testing (`@Test`, `#expect`). Snippets are whiteboard sketches, not full apps.

## 1. Architecture fundamentals

### Q1. What is software architecture in an iOS app, and why does it matter?

**Answer first:** Architecture is how the app's code is split into parts, what each part owns, and how the parts depend on each other. It matters because it decides how cheap everyday changes are: a new feature, a bug fix, a test, a new teammate.

**Remember:** *Good architecture makes the most common change cheap.*

**Key points**

- It covers the decisions that are expensive to change later: UI pattern, navigation, dependency management, data flow, module boundaries, persistence, networking.
- Say it in one plain sentence first. For example: "We use MVVM: views show the screen, view models hold each screen's logic, and repositories fetch and save the data."
- Litmus test: adding a field to a screen should touch 2–4 files; swapping the analytics vendor should touch 1.

**Want more detail? Add one piece at a time**

| Add this | What it tells the interviewer |
| --- | --- |
| SwiftUI with `@Observable` view models | Which UI framework and pattern you use (Q19) |
| A router per tab | Who decides which screen comes next (Q34) |
| View models depend on repository protocols | Screens don't know where data comes from, so they're easy to test (Q11) |
| Repositories wrap an API client and SwiftData | Data comes from the server and a local database (Q35) |
| Everything is wired in an `AppContainer` at launch | Every object gets what it needs in one place (Q28) |

<details>
<summary>Follow-up: "Is there a best architecture?"</summary>

No. MVC optimises for simplicity, MVVM for testable presentation logic, VIPER and Clean for strict separation on big teams, TCA for predictable state. The right choice depends on team size, app complexity, UI framework and lifespan. Consistency across the codebase matters more than which pattern you picked.

</details>

### Q2. What are the goals of a good iOS architecture?

**Answer first:** Separation of concerns, testability and changeability, so the team ships features quickly without breaking existing ones.

**Remember:** *Separate it, test it, change it safely.*

**Key points**

- **Separation of concerns:** UI, presentation logic, business rules and data access live in different places.
- **Testability:** logic runs in tests without UI, network, disk or the clock.
- **Changeability:** a change in one feature doesn't ripple into others.
- **Consistency:** every feature looks the same, so new engineers find things fast.
- **Team scale:** people work in parallel without constant merge conflicts.
- **No needless cost:** abstraction never makes simple things hard or slow.

<details>
<summary>Follow-up: "Does a 2-person startup need all that?"</summary>

No. Architecture must fit team size and product stage. A 2-person MVP optimises for speed of learning; a 50-engineer banking app optimises for safety, ownership and auditability. Saying this out loud signals seniority.

</details>

### Q3. What are coupling and cohesion?

**Answer first:** Coupling is how much one component depends on another's internals. Cohesion is how closely related the jobs inside one component are. Aim for **low coupling, high cohesion**.

**Remember:** *Loose between parts, tight inside each part.*

**Key points**

- High coupling: change one class and five others break.
- Low cohesion: one class does networking, parsing, caching and formatting.
- Quick measure: count a type's imports and `init` parameters, and ask "if I change X, what else must change?"
- **Separation of concerns** is the goal; low coupling and high cohesion are how you measure it.

<details>
<summary>Code: from a five-job view controller to a focused view model</summary>

```swift
// ❌ Low cohesion + tight coupling: one class does five unrelated jobs
final class ProfileViewController: UIViewController {
    let session = URLSession.shared                  // networking
    let dateFormatter = DateFormatter()              // formatting
    func cacheAvatar(_ data: Data) { /* disk IO */ } // caching
    func parse(_ data: Data) -> User? { nil }        // parsing
}

// ✅ High cohesion, low coupling: one job each, depends on an abstraction
protocol ProfileLoading: Sendable {
    func profile() async throws -> User
}

@MainActor @Observable
final class ProfileViewModel {
    private let loader: ProfileLoading   // swapped for a stub in tests
    private(set) var name = ""
    private(set) var errorMessage: String?

    init(loader: ProfileLoading) { self.loader = loader }

    func load() async {
        do {
            name = try await loader.profile().name
            errorMessage = nil
        } catch {
            errorMessage = "Couldn't load your profile."   // surface failures, don't hide them
        }
    }
}
```

</details>

### Q4. What layers does a typical iOS app have?

**Answer first:** Three: **Presentation** (views, view models, coordinators), **Domain** (entities, business rules, repository protocols) and **Data** (API client, persistence, repository implementations). Dependencies point inward, toward the Domain.

**Remember:** *Everything points at the Domain; the Domain points at nothing.*

```mermaid
flowchart LR
    P["<b>Presentation</b><br/>Views, view controllers<br/>View models, presenters<br/>Coordinators, routers<br/>UIKit / SwiftUI"]
    D["<b>Domain</b><br/>Entities: Product, Order<br/>Use cases, business rules<br/>Repository protocols<br/>Pure Swift, no frameworks"]
    A["<b>Data</b><br/>Repositories (concrete)<br/>API client, DTOs, mappers<br/>SwiftData / Core Data<br/>Keychain, caches, SDKs"]
    P -- uses --> D
    A -- implements --> D
```

*Dependencies point inward, toward the Domain layer. The Domain knows nothing about UIKit, SwiftUI, URLSession or SwiftData.*

Presentation calls the Domain's protocols and Data implements them, so the core never imports a framework.

**Key points**

- One request, end to end: `ProductListView` → `ProductListViewModel.load()` → `ProductRepository` (protocol, Domain) → `DefaultProductRepository` (Data) → `APIClient` → `[ProductDTO]` mapped to `[Product]` → `state = .loaded(products)`.
- Small apps often merge Domain into Data; large apps split each layer into Swift packages.

### Q5. Architecture vs architectural pattern vs design pattern vs framework?

**Answer first:** Architecture is the structure of the whole app. An architectural pattern organises one screen or feature. A design pattern solves a small, local problem. A framework is a library you build on.

**Remember:** *Whole app → one screen → one small problem → a library.*

| Term | Scope | Examples |
| --- | --- | --- |
| Architecture | Whole app | Layered/Clean, MVVM + Coordinators, modular features |
| Architectural (UI) pattern | One screen or feature | MVC, MVVM, MVP, VIPER, TCA |
| Design pattern | Local problem | Delegate, Observer, Singleton, Factory, Strategy |
| Framework | Library you build on | UIKit, SwiftUI, SwiftData, Combine |

<details>
<summary>Follow-up: "Name design patterns you use in iOS."</summary>

Delegate (`UITableViewDelegate`), Observer (`NotificationCenter`, KVO, Combine, Observation), Singleton (`UIApplication.shared`), Target-Action (`UIControl`), Factory (building view controllers with their dependencies), Strategy (swappable payment or sorting logic), Facade (one simple API over a complex SDK).

</details>

## 2. SOLID and protocol-oriented programming

### Q6. What is SOLID?

**Answer first:** Five design principles that keep code easy to change and test. In iOS you'll use two the most: **Single Responsibility** (small, focused types) and **Dependency Inversion** (depend on protocols, not concrete classes).

**Remember:** *One job · extend, don't edit · keep the promise · small protocols · depend on abstractions.*

| Principle | In one line | iOS example |
| --- | --- | --- |
| **S**ingle Responsibility | One reason to change - A software component should one and only one responsibility | Date formatting lives in a formatter, not the view controller |
| **O**pen/Closed | Software component should be closed for modification, but open for extension | Add a new `PaymentProcessor` type without touching checkout |
| **L**iskov Substitution | Every conformer keeps the protocol's promise | A read-only store must not conform to a writable protocol |
| **I**nterface Segregation | Small protocols beat one fat one | `Authenticating` separate from `ProfileProviding` |
| **D**ependency Inversion | Depend on abstractions | View model takes `OrdersLoading`, not `URLSession` |

### Q7. Single Responsibility Principle (SRP)

**Answer first:** A type should have one reason to change. A view controller that fetches, parses, caches and formats data has at least four.

**Remember:** *One type, one reason to change.*

**Key points**

- "One reason" means one stakeholder or concern (design, backend contract, business rule), not one method.
- Over-splitting into 30 tiny files is its own problem.

<details>
<summary>Code: splitting a do-everything view controller</summary>

```swift
// ❌ Networking, parsing, caching, formatting and UI in one type
final class ProfileViewController: UIViewController {
    func loadProfile() {
        URLSession.shared.dataTask(with: profileURL) { data, _, _ in
            // parse JSON, cache to UserDefaults, format dates, update labels...
        }.resume()
    }
}

// ✅ One job per type
protocol ProfileRepository: Sendable {             // data access
    func profile() async throws -> Profile
}

struct ProfileFormatter {                           // formatting
    func joinedText(for date: Date) -> String {
        "Joined " + date.formatted(.dateTime.month(.wide).year())
    }
}

@MainActor @Observable
final class ProfileViewModel { /* screen state + user intents */ }

final class ProfileViewController: UIViewController { /* render + forward input */ }
```

</details>

### Q8. Open/Closed Principle (OCP)

**Answer first:** Add behaviour by adding new code, not by editing working code. In Swift that usually means a protocol plus a new conforming type.

**Remember:** *Add a type; don't edit a switch.*

**Key points**

- Use a protocol when the set of cases is **open**: plugins, third parties, frequent additions.
- Use an enum + `switch` when the set is **closed and stable**: the compiler then forces you to handle a new case everywhere.

<details>
<summary>Code: payment methods as a switch vs as types</summary>

```swift
struct Receipt: Sendable { let id: String }

// ❌ Every new payment method edits this switch (and its tests)
enum PaymentMethod { case card, applePay, paypal }

func pay(_ amount: Decimal, with method: PaymentMethod) async throws -> Receipt {
    switch method {
    case .card:     return try await CardSDK.charge(amount)
    case .applePay: return try await ApplePayFlow.charge(amount)
    case .paypal:   return try await PayPalSDK.charge(amount)
    }
}

// ✅ Add a method by adding a type
protocol PaymentProcessor: Sendable {
    var id: String { get }
    func pay(_ amount: Decimal) async throws -> Receipt
}

struct CardProcessor: PaymentProcessor {
    let id = "card"
    func pay(_ amount: Decimal) async throws -> Receipt {
        try await CardSDK.charge(amount)
    }
}

struct CheckoutService {
    let processors: [any PaymentProcessor]   // new processor = zero edits here
}
```

</details>

### Q9. Liskov Substitution Principle (LSP)

**Answer first:** Any type that conforms to a protocol (or subclasses a class) must work wherever that protocol is expected, with no surprises like crashes or ignored calls.

**Remember:** *If it conforms, it keeps the promise.*

**Key points**

- Classic violation: a read-only store that conforms to a writable protocol and calls `fatalError` on write.
- Fix: describe capabilities honestly with smaller protocols (`ReadableStore`, `WritableStore`).
- Other iOS violations: overriding `viewDidLoad` without calling `super`; a mock that ignores the protocol's documented contract.

<details>
<summary>Code: a store that breaks its protocol, and the fix</summary>

```swift
protocol KeyValueStore {
    func value(for key: String) -> String?
    func set(_ value: String, for key: String)
}

// ❌ Violates LSP: code that accepts KeyValueStore crashes with this one
struct BundledDefaultsStore: KeyValueStore {
    func value(for key: String) -> String? { nil }
    func set(_ value: String, for key: String) { fatalError("Read-only") }
}

// ✅ Model capabilities honestly
protocol ReadableStore { func value(for key: String) -> String? }
protocol WritableStore: ReadableStore { func set(_ value: String, for key: String) }

struct BundledDefaults: ReadableStore { /* read only */ }
struct UserDefaultsStore: WritableStore { /* read + write */ }
```

</details>

### Q10. Interface Segregation Principle (ISP)

**Answer first:** Clients shouldn't depend on methods they don't use. Split fat protocols into small ones; one class can still conform to several.

**Remember:** *Small protocols, small mocks.*

**Key points**

- A fat `UserService` with six methods means every mock implements six methods.
- Split it into `Authenticating`, `ProfileProviding` and so on; the login screen's stub then has two.

<details>
<summary>Code: a fat protocol split into small ones</summary>

```swift
// ❌ Fat protocol: every conformer and every mock implements six methods
protocol UserService {
    func login(email: String, password: String) async throws -> User
    func logout() async
    func fetchProfile() async throws -> Profile
    func updateAvatar(_ image: Data) async throws
    func deleteAccount() async throws
    func fetchFriends() async throws -> [User]
}

// ✅ Small protocols
protocol Authenticating: Sendable {
    func login(email: String, password: String) async throws -> User
    func logout() async
}
protocol ProfileProviding: Sendable {
    func fetchProfile() async throws -> Profile
}

final class LiveUserService: Authenticating, ProfileProviding { /* ... */ }
// The login screen's test stub now implements 2 methods, not 6.
```

</details>

### Q11. Dependency Inversion Principle (DIP)

**Answer first:** High-level code (view models, business rules) depends on abstractions, not on low-level details like `URLSession` or Core Data. The detail implements the abstraction.

**Remember:** *The consumer owns the protocol.*

**Key points**

- The protocol lives with the **consumer** (domain or feature), not with the networking module. That is the "inversion".
- Result: view models test with stubs, and the data source can be swapped.

<details>
<summary>Code: a view model that owns its dependency vs one that receives it</summary>

```swift
// ❌ High-level policy depends on a concrete detail
@MainActor
final class OrdersViewModel {
    private let api = URLSessionOrdersAPI()   // hidden, concrete, untestable
}

// ✅ Both depend on an abstraction owned by the high-level layer
protocol OrdersLoading: Sendable {
    func loadOrders() async throws -> [Order]
}

@MainActor
final class OrdersViewModel {
    private let loader: OrdersLoading
    init(loader: OrdersLoading) { self.loader = loader }
}

struct RemoteOrdersLoader: OrdersLoading {    // detail implements the abstraction
    let client: APIClient
    func loadOrders() async throws -> [Order] { /* client.send(...) */ }
}
```

</details>

<details>
<summary>Follow-up: "DIP vs dependency injection?"</summary>

DIP is the design rule: depend on abstractions. Dependency injection is the technique that hands in the concrete object from outside (Section 6). You usually use both together.

</details>

### Q12. What is protocol-oriented programming, and how does it relate to architecture?

**Answer first:** Protocol-oriented programming (POP) builds behaviour from small protocols with default implementations in protocol extensions, instead of class inheritance. Structs, enums and classes can all adopt them, and a type can adopt many. In architecture, protocols are the seams you inject through and replace with test doubles.

**Remember:** *Compose small protocols instead of inheriting from a base class.*

**Key points**

- Protocols are how Dependency Inversion is expressed in Swift (Q11).
- Several small protocols replace fragile base classes; any type can adopt many.
- Value types plus protocols avoid shared mutable state.

<details>
<summary>Code: a base class vs a protocol with a default implementation</summary>

```swift
// Inheritance: every screen must subclass, and there is only one parent
// class BaseViewController: UIViewController { func showError(...) }

// POP: a small capability with a default implementation, adopted only where needed
@MainActor
protocol ErrorPresenting: UIViewController {}

extension ErrorPresenting {
    func presentError(_ message: String) {
        let alert = UIAlertController(title: "Error", message: message, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }
}

final class CheckoutViewController: UIViewController, ErrorPresenting {}
```

</details>

<details>
<summary>Follow-up: "What is the protocol extension dispatch gotcha?"</summary>

A method that exists only in a protocol extension (not declared as a requirement) is statically dispatched. Called through the protocol type, the extension's version runs, even if the conforming type has its own.

```swift
protocol Greeter { func hello() -> String }    // requirement: dynamic dispatch

extension Greeter {
    func hello() -> String { "Hello" }
    func bye() -> String { "Bye" }             // not a requirement: static dispatch
}

struct Formal: Greeter {
    func hello() -> String { "Good day" }
    func bye() -> String { "Farewell" }
}

let greeter: any Greeter = Formal()
greeter.hello()   // "Good day"
greeter.bye()     // "Bye": the extension's version
```

</details>

<details>
<summary>Follow-up: "some vs any?"</summary>

`some Greeter` is one concrete type the compiler knows (static dispatch, no boxing). `any Greeter` is an existential box that can hold different conforming types at runtime, at a small performance cost. Prefer `some` unless you need to mix types, for example in an array of processors.

</details>

## 3. MVC and the Massive View Controller

### Q13. What is MVC in iOS?

**Answer first:** Model-View-Controller splits code into the **Model** (data and business logic), the **View** (what the user sees, `UIView`) and the **Controller** (`UIViewController`, which sits between them). It is Apple's default pattern for UIKit.

**Remember:** *The controller sits in the middle; in UIKit it also owns the view, so it keeps growing.*

**How the pieces talk**

| From → To | Mechanism |
| --- | --- |
| View → Controller | Target-action (`UIButton`), delegates and data sources (`UITableViewDelegate`) |
| Controller → Model | Direct method calls |
| Model → Controller | Closures, `NotificationCenter`, KVO, Combine |
| Controller → View | Sets properties directly (`label.text = ...`) |

**Key points**

- Model and View never talk to each other directly.
- **The catch:** the view controller also owns its view's lifecycle (`loadView`, `viewDidLoad`, `viewWillAppear`, rotation). So View and Controller merge into one class, which causes the Massive View Controller problem.

### Q14. What is the Massive View Controller problem?

**Answer first:** MVC has no designated place for presentation logic, networking or navigation, so it all lands in the view controller. The result is a 1,000+ line class that nobody can unit-test without UIKit.

**Remember:** *No home for the logic, so everything moves into the view controller.*

```swift
final class OrdersViewController: UIViewController,
                                  UITableViewDataSource, UITableViewDelegate {
    // networking, JSON parsing, caching, date formatting, validation,
    // navigation, table data source + delegate, keyboard handling,
    // pull-to-refresh, analytics, error alerts...
}
```

**Symptoms to name**

- Many protocol conformances on one class.
- `URLSession` or Core Data calls inside a view controller.
- `prepare(for:sender:)` passing data between screens.
- Tests that need a real view hierarchy.

### Q15. How do you fix a Massive View Controller?

**Answer first:** Move everything that isn't "manage this view's lifecycle" out of the controller. If the presentation logic still needs tests, introduce a view model.

**Remember:** *The controller keeps the lifecycle; everything else moves out.*

**Six techniques**

1. **Custom root view:** layout code moves into a `UIView` subclass set in `loadView()`.
2. **Separate data source:** a diffable data source class owns the table or collection view.
3. **Injected services:** networking and persistence behind protocols, passed in through `init`.
4. **Child view controllers:** split a complex screen into regions (header, list, footer).
5. **Formatters:** price, date and text transforms in small testable structs.
6. **Coordinator:** navigation leaves the controller (Q32).

<details>
<summary>Code: a slim view controller using techniques 1, 2, 3 and 6</summary>

```swift
final class OrdersViewController: UIViewController {
    private let service: OrdersService                // injected (3)
    var onSelectOrder: ((Order.ID) -> Void)?          // navigation delegated (6)
    private lazy var rootView = OrdersRootView()      // custom view (1)
    private lazy var dataSource = OrdersDataSource(tableView: rootView.tableView)  // (2)

    init(service: OrdersService) {
        self.service = service
        super.init(nibName: nil, bundle: nil)
    }
    required init?(coder: NSCoder) { fatalError() }

    override func loadView() { view = rootView }

    override func viewDidLoad() {
        super.viewDidLoad()
        Task {
            do {
                let orders = try await service.orders()
                dataSource.apply(orders)
                rootView.showEmptyState(orders.isEmpty)
            } catch {
                rootView.showError("Couldn't load orders.")   // a failure is not "no orders"
            }
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "When is plain MVC still fine?"</summary>

Small apps, prototypes, internal tools, settings-style screens with little logic, and teams new to iOS. A strong answer: "I'd start with MVC plus injected services, and add a view model to a screen once its presentation logic needs unit tests. Because the services are already injected, that step is small."

</details>

<details>
<summary>Follow-up: "Does MVC apply to SwiftUI?"</summary>

Not directly. SwiftUI has no controller: views are value types that describe the UI as a function of state. The controller's jobs are split between state (`@State` or an `@Observable` model), actions (closures calling model methods) and lifecycle modifiers (`.task`, `.onAppear`).

</details>

## 4. MVVM

### Q16. What is MVVM, and what does it improve over MVC?

**Answer first:** Model-View-ViewModel adds a **view model** between the view and the model. It holds presentation logic and exposes display-ready state; the view renders that state and forwards user actions. The view model never references the view, so its logic can be unit-tested without UIKit or SwiftUI.

**Remember:** *The view model never knows the view.*

```mermaid
flowchart LR
    V["<b>View</b><br/>Renders state<br/>Forwards user intents<br/>UIKit or SwiftUI"]
    VM["<b>ViewModel</b><br/>Screen state + intents<br/>Formatting, validation<br/>No UIKit/SwiftUI import"]
    M["<b>Model layer</b><br/>Repositories, services<br/>Business rules<br/>Network, persistence"]
    V -- intents --> VM
    VM -- state --> V
    VM -- calls --> M
    M -- models --> VM
```

*The view model never references the view. Intents flow in, state flows out; navigation leaves as an event for a coordinator or router (Q20).*

**Key points**

- **Model:** domain data and business rules, reached through services or repositories.
- **View:** a view controller or SwiftUI view. Renders state, forwards intents.
- **ViewModel:** turns models into display state, handles intents (`refresh()`, `submit()`), runs async work.

| MVC problem | How MVVM fixes it |
| --- | --- |
| Presentation logic stuck in the view controller | Moves to a plain Swift class |
| Logic testable only with UIKit loaded | View model tests need no UI |
| View controller grows without limit | View controller only binds and renders |
| Hard to share logic across iOS, macOS, widgets | View model has no UI imports |

### Q17. What belongs in the View, the ViewModel and the Model?

**Answer first:** UI types and rendering go in the View. Screen state, user intents and display formatting go in the ViewModel. Business rules and data access go in the Model layer.

**Remember:** *Needs UIKit/SwiftUI → View. Another screen needs it → service. Otherwise → ViewModel.*

| View | ViewModel | Model / Services |
| --- | --- | --- |
| Layout, styling, animation | Screen state (loading, content, error) | Entities and business rules |
| Forwarding user actions | Intents: `refresh()`, `submit()` | Networking, persistence |
| Rendering state | Display formatting (dates, prices) | Rules shared across screens |
| UI-bound APIs (keyboard, haptics) | Screen-level input validation | Caching, sync |
|  | Emitting navigation events |  |

### Q18. How does data binding work in MVVM with UIKit?

**Answer first:** UIKit has no built-in binding before iOS 26, so you pick one mechanism: closures, a delegate, Combine `@Published`, or Observation. I prefer one `State` struct and one `render(_:)` method, so the UI always matches the state.

**Remember:** *One State struct, one render(\_:) method.*

| Binding approach | Pros | Cons |
| --- | --- | --- |
| Closures (`onStateChange`) | Simple, no dependencies | Manual wiring, one listener |
| Delegate protocol | Explicit, familiar | Boilerplate |
| Combine (`@Published`) | Rich operators (debounce, combineLatest) | Learning curve, `Sendable` friction in Swift 6 |
| Observation (`@Observable`) | Automatic in SwiftUI; automatic in UIKit on iOS 26 (opt-in on iOS 18) | Needs a recent OS in UIKit |

<details>
<summary>Code: a login view model with closure binding</summary>

```swift
@MainActor
final class LoginViewModel {
    struct State: Equatable {
        var email = ""
        var password = ""
        var isLoading = false
        var errorMessage: String?
        var isLoginEnabled: Bool { email.contains("@") && password.count >= 8 && !isLoading }
    }

    private(set) var state = State() {
        didSet { if state != oldValue { onStateChange?(state) } }
    }
    var onStateChange: ((State) -> Void)?   // binding
    var onLoginSuccess: ((User) -> Void)?   // navigation event for a coordinator

    private let auth: Authenticating
    init(auth: Authenticating) { self.auth = auth }

    func emailChanged(_ email: String) { state.email = email }
    func passwordChanged(_ password: String) { state.password = password }

    func loginTapped() async {
        guard state.isLoginEnabled else { return }
        state.isLoading = true
        state.errorMessage = nil
        defer { state.isLoading = false }
        do {
            let user = try await auth.login(email: state.email, password: state.password)
            onLoginSuccess?(user)
        } catch {
            state.errorMessage = "Login failed. Check your email and password."
        }
    }
}

// In the view controller
override func viewDidLoad() {
    super.viewDidLoad()
    viewModel.onStateChange = { [weak self] in self?.render($0) }   // weak: avoid a retain cycle
    render(viewModel.state)
}

private func render(_ state: LoginViewModel.State) {
    loginButton.isEnabled = state.isLoginEnabled
    errorLabel.text = state.errorMessage
    errorLabel.isHidden = state.errorMessage == nil
}
```

</details>

<details>
<summary>Code: the payoff, a unit test with no UI</summary>

```swift
struct StubAuth: Authenticating {
    var user = User(id: "1", name: "Ana")
    func login(email: String, password: String) async throws -> User { user }
    func logout() async {}
}

@MainActor @Test func loginEnablesOnlyForValidInput() {
    let vm = LoginViewModel(auth: StubAuth())
    #expect(vm.state.isLoginEnabled == false)
    vm.emailChanged("ana@example.com")
    vm.passwordChanged("12345678")
    #expect(vm.state.isLoginEnabled)
}
```

</details>

### Q19. How do you implement MVVM in SwiftUI?

**Answer first:** Mark the view model `@Observable` (iOS 17+), own it with `@State` in the view, expose state as an enum, and start async work in `.task`. SwiftUI re-renders only when a property the view's body read changes.

**Remember:** *@Observable + @State + .task.*

**Key points**

- `.task` is cancelled when the view disappears, including when you push another screen. Treat cancellation as "not a failure".
- `.task` runs again on every appear, so load only when needed.
- `@State` keeps only the first value, but the `init` expression runs on every parent re-render. Keep view model `init`s cheap.

<details>
<summary>Code: a product list view model and view</summary>

```swift
@MainActor @Observable
final class ProductListViewModel {
    enum State: Equatable { case loading, loaded([Product]), empty, failed(String) }

    private(set) var state: State = .loading
    private let repository: ProductRepository

    init(repository: ProductRepository) { self.repository = repository }

    func load() async {
        state = .loading
        do {
            let products = try await repository.products()
            state = products.isEmpty ? .empty : .loaded(products)
        } catch is CancellationError {
            // the view went away: not a failure
        } catch let error as URLError where error.code == .cancelled {
            // URLSession reports cancellation this way
        } catch {
            state = .failed("Couldn't load products.")
        }
    }
}

struct ProductListView: View {
    @State private var viewModel: ProductListViewModel
    private let onSelect: (Product.ID) -> Void        // navigation intent for a router

    init(repository: ProductRepository, onSelect: @escaping (Product.ID) -> Void = { _ in }) {
        _viewModel = State(initialValue: ProductListViewModel(repository: repository))
        self.onSelect = onSelect
    }

    var body: some View {
        Group {
            switch viewModel.state {
            case .loading: ProgressView()
            case .empty: ContentUnavailableView("No Products", systemImage: "bag")
            case .loaded(let products):
                List(products) { product in
                    Button(product.name) { onSelect(product.id) }
                }
            case .failed(let message):
                ContentUnavailableView {
                    Label(message, systemImage: "exclamationmark.triangle")
                } actions: {
                    Button("Retry") { Task { await viewModel.load() } }
                }
            }
        }
        .task {
            // .task runs on every appear (also after popping back), so load only when needed
            if case .loading = viewModel.state { await viewModel.load() }
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "@Observable vs ObservableObject?"</summary>

|  | `ObservableObject` (iOS 13+) | `@Observable` (iOS 17+) |
| --- | --- | --- |
| Mark properties | `@Published` on each | Nothing; all stored properties tracked |
| Owning in a view | `@StateObject` | `@State` |
| Passing down | `@ObservedObject` / `@EnvironmentObject` | Plain property / `@Environment` |
| Two-way bindings (`$vm.email`) | From `@StateObject` / `@ObservedObject` | From the `@State` owner; a passed-in model needs `@Bindable` |
| Re-renders when | Any `@Published` property changes | Only properties the view's body read change |

</details>

<details>
<summary>Follow-up: "How do you bind a TextField to an @Observable view model you were passed?"</summary>

Mark the property `@Bindable`. A plain property of an `@Observable` type gives no `$` bindings.

```swift
@MainActor @Observable
final class SignUpViewModel { var email = "" }

struct SignUpForm: View {
    @Bindable var viewModel: SignUpViewModel   // passed in by the parent

    var body: some View {
        TextField("Email", text: $viewModel.email)
    }
}
// From @Environment: inside body write `@Bindable var vm = viewModel`, then use $vm.email
```

</details>

### Q20. Should a view model import UIKit, and who handles navigation in MVVM?

**Answer first:** Ideally the view model imports only Foundation and domain types, and it does not navigate. It exposes *meaning* (a status enum, not a `UIColor`) and emits navigation *intents*; a coordinator or router decides how to show the next screen.

**Remember:** *Expose meaning, emit intents.*

```swift
// ❌ View model decides visuals
var statusColor: UIColor { order.isLate ? .systemRed : .systemGreen }

// ✅ View model exposes meaning; the view maps it to a colour
enum OrderStatusStyle { case onTime, late }
var statusStyle: OrderStatusStyle { order.isLate ? .late : .onTime }

// ✅ Navigation as an emitted value
enum Route: Equatable { case cart, review(productID: String) }
var onRoute: ((Route) -> Void)?   // a coordinator listens
```

**Why it matters:** the view model stays testable (`#expect(routes == [.cart])`) and reusable on macOS or in a widget.

### Q21. What are the pros and cons of MVVM, and how do you avoid a massive view model?

**Answer first:** MVVM makes presentation logic testable and fits SwiftUI naturally. The costs are binding code in UIKit and the risk of a view model that grows too big.

**Remember:** *Testable and SwiftUI-friendly; watch the size.*

| Pros | Cons |
| --- | --- |
| Presentation logic testable without UI | Binding boilerplate in UIKit (before iOS 26) |
| Clear view/logic separation | Can grow into a massive view model |
| Natural fit for SwiftUI + Observation | No built-in navigation story |
| Familiar to most iOS engineers | Teams implement it inconsistently without guidelines |

**Avoiding a massive view model**

- Split a complex screen into child view models (header, reviews, recommendations).
- Push business rules into services or use cases, and formatting into formatters.
- Warning signs: more than about 400 lines, more than 5–6 dependencies, state properties that are never read together.

## 5. MVP, VIPER, Clean Architecture and how they compare

### Q22. What is MVP, and how is it different from MVVM?

**Answer first:** In Model-View-Presenter the view is passive and implements a protocol. The **presenter** holds the presentation logic and tells the view exactly what to display by calling that protocol. In MVVM the view model just exposes state and the view observes it.

**Remember:** *MVP pushes commands to the view; MVVM lets the view pull state.*

|  | MVP | MVVM |
| --- | --- | --- |
| Logic holder talks to view | Calls methods on a view protocol | Exposes state; view observes |
| Reference to view | Yes, `weak` | None |
| Binding needed | No | Yes (closures, Combine, Observation) |
| Testing | Spy view records calls | Assert on state |
| SwiftUI fit | Poor (views are values) | Natural |

<details>
<summary>Code: a presenter driving a passive view</summary>

```swift
protocol ProductLoading: Sendable {
    func product(id: String) async throws -> Product
}

@MainActor
protocol ProductDetailView: AnyObject {
    func display(title: String, price: String)
    func setLoading(_ isLoading: Bool)
    func displayError(_ message: String)
}

@MainActor
final class ProductDetailPresenter {
    weak var view: ProductDetailView?          // weak: the view owns the presenter
    private let loader: ProductLoading
    private let productID: String

    init(productID: String, loader: ProductLoading) {
        self.productID = productID
        self.loader = loader
    }

    func viewDidLoad() async {
        view?.setLoading(true)
        defer { view?.setLoading(false) }
        do {
            let product = try await loader.product(id: productID)
            view?.display(title: product.name, price: product.price.formatted(.currency(code: "USD")))
        } catch {
            view?.displayError("Couldn't load the product.")
        }
    }
}
```

</details>

<details>
<summary>Follow-up: "Why is the view reference weak?"</summary>

The view controller owns the presenter strongly. A strong reference back would create a retain cycle and leak the whole screen.

</details>

### Q23. What is VIPER, and when would you use it?

**Answer first:** VIPER splits each screen into five roles: **View**, **Interactor** (business logic), **Presenter** (presentation logic), **Entity** (models) and **Router** (navigation and module assembly). It gives strict separation and very testable parts, at the cost of a lot of boilerplate.

**Remember:** *View shows, Interactor works, Presenter formats, Entity holds data, Router navigates.*

| Part | Responsibility | Knows about |
| --- | --- | --- |
| View | Displays what the presenter tells it; forwards user actions | Presenter (via protocol) |
| Interactor | Business logic, calls services/repositories, returns results through an output protocol | Entities, services, Presenter (weak, as its output) |
| Presenter | Formats data for the view, decides what happens on user actions | View (weak), Interactor, Router (all via protocols) |
| Entity | Plain data models | Nothing |
| Router | Builds the module, navigates to other modules | Its view controller (weak), other modules' builders |

**Key points**

- **Flow:** user taps → View → Presenter → Interactor fetches data → Interactor hands the result back through its output protocol → Presenter formats it → View displays it. Navigation: Presenter → Router.
- **Use it when:** a large UIKit app, many engineers per feature, and a need for strict, enforceable boundaries.
- **Avoid it when:** a small app or team, or a SwiftUI-first codebase. Five files per screen in a two-screen app is the classic over-engineering example.

<details>
<summary>Follow-up: "Which references are weak in VIPER?"</summary>

UIKit keeps the view controller alive, so ownership flows down from it and every back-reference is weak:
- View → Presenter: strong
- Presenter → Interactor and Presenter → Router: strong
- Presenter → View: **weak**
- Interactor → Presenter (output): **weak**
- Router → View controller: **weak** (needed only to push or present)

Make any of the weak ones strong and the whole module leaks after the screen closes.

</details>

### Q24. What is Clean Architecture?

**Answer first:** Clean Architecture (Robert C. Martin) organises code in rings with one rule: **source-code dependencies point only inward**, toward business logic. The core knows nothing about UIKit, SwiftUI, networking or databases, so those can change without touching business rules.

**Remember:** *Dependencies point inward; the core imports no framework.*

| Clean layer (outer → inner) | iOS equivalent |
| --- | --- |
| Frameworks & drivers | UIKit/SwiftUI, URLSession, SwiftData/Core Data, SDKs |
| Interface adapters | View models or presenters, repository implementations, DTO mappers |
| Use cases | `PlaceOrderUseCase`, `FetchFeedUseCase` |
| Entities | `Order`, `User`, `Product` (pure Swift) |

<details>
<summary>Code: a use case, its repository protocol and the implementation</summary>

```swift
// Domain (inner): pure Swift
struct Order: Sendable { let id: String; let total: Decimal }
enum OrderError: Error { case emptyOrder }
protocol OrderRepository: Sendable { func place(_ order: Order) async throws }

struct PlaceOrderUseCase {
    let repository: OrderRepository
    func execute(_ order: Order) async throws {
        guard order.total > 0 else { throw OrderError.emptyOrder }   // business rule
        try await repository.place(order)
    }
}

// Data (outer): implements the domain's protocol
struct RemoteOrderRepository: OrderRepository {
    let client: APIClient
    func place(_ order: Order) async throws { /* POST /orders */ }
}

// Presentation: an MVVM view model calls the use case
```

</details>

<details>
<summary>Follow-up: "VIPER vs Clean?"</summary>

Clean Architecture is an app-wide layering rule. VIPER is a screen-level pattern inspired by it: the Interactor plays the use case role. You can use Clean layers with MVVM in presentation, which is the most common combination today.

</details>

<details>
<summary>Follow-up: "What are the downsides of Clean?"</summary>

More types and more indirection. A use case that only forwards to a repository adds nothing. Apply it where the business rules are real.

</details>

### Q25. Compare MVC, MVP, MVVM and VIPER.

**Answer first:** They trade simplicity for separation. MVC is simplest but leads to massive view controllers; MVP and MVVM move presentation logic into testable classes; VIPER adds strict roles for big teams. I pick based on team size, app complexity and UIKit vs SwiftUI.

**Remember:** *More separation means more boilerplate; pick for the team and the UI framework.*

|  | MVC | MVP | MVVM | VIPER |
| --- | --- | --- | --- | --- |
| Presentation logic lives in | View controller | Presenter | View model | Presenter + Interactor |
| Unit-testability | Low | High | High | Very high |
| Boilerplate | Lowest | Medium | Medium | Highest |
| Learning curve | Lowest | Low | Low–medium | High |
| Navigation | View controller | View controller or coordinator | Coordinator / router | Router (built in) |
| SwiftUI fit | Poor | Poor | Natural | Awkward |
| Best for | Small apps, prototypes | UIKit apps wanting tests without binding | Most apps, UIKit or SwiftUI | Large UIKit apps, many teams |

<details>
<summary>Follow-up: "What about TCA?"</summary>

The Composable Architecture is a unidirectional (Redux-style) framework: state, actions, a reducer, and effects. It gives predictable state and exhaustive tests, at the cost of a learning curve and a third-party dependency. It is a Tier 2 topic.

</details>

## 6. Dependency injection

### Q26. What is dependency injection, and why does it matter?

**Answer first:** Dependency injection means an object *receives* what it needs (services, repositories, clocks) from outside instead of creating it. You can then swap real implementations for stubs in tests and previews, and every dependency is visible in the initializer.

**Remember:** *Receive your dependencies; don't create them.*

```swift
// ❌ Creates its own dependency: hidden, concrete, untestable
final class FeedViewModel {
    private let api = FeedAPI()
}

// ✅ Receives it: visible, swappable
final class FeedViewModel {
    private let loader: FeedLoading
    init(loader: FeedLoading) { self.loader = loader }
}

// Test
let vm = FeedViewModel(loader: StubFeedLoader(items: [.fixture()]))
```

**Key points**

- **Testability:** stubs instead of the network.
- **Flexibility:** swap a vendor or point at a mock server.
- **Explicit dependencies:** the `init` documents them.
- **Parallel work:** teams code against protocols.

### Q27. What are the types of dependency injection?

**Answer first:** Three classic types: **initializer** (constructor) injection, **property** injection and **method** injection. I default to initializer injection; SwiftUI adds environment injection.

**Remember:** *Initializer by default; property only when you can't call init.*

| Type | How | Use when | Risk |
| --- | --- | --- | --- |
| Initializer | Passed to `init` | Default; dependency needed for the object's whole life | Long `init` signatures |
| Property | Set after creation (`vc.service = ...`) | Objects you can't `init` yourself: legacy storyboards before iOS 13, some framework-created objects | Object can exist without the dependency (implicitly unwrapped optional) |
| Method | Passed to the one method that needs it | Dependency used by one call only, or varies per call | Callers must supply it every time |
| SwiftUI environment | `.environment(...)` + `@Environment` | Values that many nested views need | Missing value falls back to a default, or crashes for `@Environment(Type.self)` |

<details>
<summary>Code: each type of injection</summary>

```swift
// Initializer injection (preferred)
final class CheckoutViewModel {
    private let payments: PaymentProcessing
    init(payments: PaymentProcessing) { self.payments = payments }
}

// Property injection (legacy storyboards before iOS 13)
final class LegacyProfileViewController: UIViewController {
    var profileService: ProfileProviding!
}

// Method injection
func export(_ report: Report, using writer: FileWriting) throws { /* ... */ }

// SwiftUI environment injection
extension EnvironmentValues {
    @Entry var analytics: any AnalyticsTracking = NoOpAnalytics()
}
// Root: ContentView().environment(\.analytics, FirebaseAnalytics())
// Any child: @Environment(\.analytics) private var analytics
```

</details>

<details>
<summary>Follow-up: "Are default parameter values valid DI?"</summary>

Yes, pragmatically: `init(loader: FeedLoading = RemoteFeedLoader())` keeps call sites short while tests still pass a stub. The cost is that the feature module now imports the concrete type.

</details>

<details>
<summary>Follow-up: "How do you inject into a storyboard view controller?"</summary>

Since iOS 13, pass a creator closure so the dependency still arrives through `init`:

```swift
final class ProfileViewController: UIViewController {
    private let service: ProfileProviding

    init?(coder: NSCoder, service: ProfileProviding) {
        self.service = service
        super.init(coder: coder)
    }
    required init?(coder: NSCoder) { fatalError("Use init(coder:service:)") }
}

let vc = storyboard.instantiateViewController(identifier: "Profile") { coder in
    ProfileViewController(coder: coder, service: profileService)
}
```

</details>

### Q28. What is a composition root, a DI container, and a service locator?

**Answer first:** The **composition root** is the one place, near app launch, where you create concrete objects and wire them together. A **DI container** is a helper (hand-written, or a library like Swinject or Factory) that does that wiring. A **service locator** is a global registry that objects *ask* for dependencies; it's usually called an anti-pattern because it hides them.

**Remember:** *Wire concrete types in one place; business code never asks a global.*

```swift
// Composition root: the only place that knows concrete types
@MainActor
final class AppContainer {
    let apiClient = APIClient(baseURL: URL(string: "https://api.example.com")!)   // session defaults to .shared
    lazy var productRepository: ProductRepository =
        DefaultProductRepository(client: apiClient, cache: ProductCache())

    func makeProductListViewModel() -> ProductListViewModel {
        ProductListViewModel(repository: productRepository)
    }
}
```

|  | Dependency injection | Service locator |
| --- | --- | --- |
| How an object gets a dependency | Handed in through `init` | Asks a global: `Locator.resolve(Analytics.self)` |
| Dependencies visible in the API | Yes | No, hidden in the implementation |
| Missing dependency found | At compile time with hand-written wiring; at runtime if a container library (Swinject) resolves it | At runtime (crash) |
| Tests | Pass a stub | Must register and reset global state |

<details>
<summary>Follow-up: "Do you need a DI library?"</summary>

Not for most apps. A hand-written container plus initializer injection is compile-time safe and easy to read. Libraries help when the object graph is large and modular.

</details>

## 7. Singletons

### Q29. What is a singleton, and what is wrong with it?

**Answer first:** A singleton guarantees one instance of a type and a global way to reach it (`Type.shared`). The problem isn't the single instance; it's the **global access**. Code that calls `Analytics.shared` directly hides a dependency, shares mutable state across the app, and can't be swapped in tests.

**Remember:** *The problem isn't "one instance"; it's "reachable from anywhere".*

```swift
@MainActor                            // Swift 6: a static let must hold a Sendable type
final class Analytics {
    static let shared = Analytics()   // lazy, created once, thread-safe
    private init() {}                 // nobody else can create one
    func track(_ event: String) { /* ... */ }
}
```

**Problems to name**

- **Hidden dependencies:** the `init` doesn't show that a type uses it.
- **Global mutable state:** any code can change it; bugs depend on test order.
- **Hard to test:** you can't replace it with a stub, and state leaks between tests.
- **Tight coupling:** every call site names the concrete class.
- **Concurrency:** in Swift 6 language mode a `static let` must hold a `Sendable` type. A plain class is rejected even with no mutable state, so make it `@MainActor`, an `actor`, or a class that is genuinely thread-safe.

### Q30. When is a singleton acceptable, and how do you keep it testable?

**Answer first:** It's acceptable for things that are truly single for the process (a logger, an analytics facade, the app's `URLSession`), as long as only the composition root touches `.shared` and everything else receives a protocol.

**Remember:** *Only the composition root says `.shared`.*

<details>
<summary>Code: a thread-safe singleton behind a protocol</summary>

```swift
import Synchronization

protocol AnalyticsTracking: Sendable { func track(_ event: String) }

final class Analytics: AnalyticsTracking {      // Sendable: its only state is a Mutex
    static let shared = Analytics()
    private let pending = Mutex<[String]>([])   // iOS 18+; older: OSAllocatedUnfairLock or an actor
    private init() {}

    func track(_ event: String) {
        pending.withLock { $0.append(event) }   // safe from any thread
    }
}

// Composition root is the ONLY place that names .shared
let viewModel = CheckoutViewModel(analytics: Analytics.shared)

// Tests
let testViewModel = CheckoutViewModel(analytics: SpyAnalytics())
```

</details>

<details>
<summary>Follow-up: "Singleton vs shared instance?"</summary>

A strict singleton has a `private init`, so only one can ever exist. Apple's `URLSession.shared`, `FileManager.default` and `UserDefaults.standard` are *shared instances*: a convenient default, but you can still create your own. That's the better model for most app code.

</details>

<details>
<summary>Follow-up: "Singleton vs static methods?"</summary>

A singleton is an instance, so it can conform to protocols, be passed around and be injected. Static methods are namespaced functions and can't be swapped for a stub.

</details>

## 8. Communication patterns: delegate, closure, notification, KVO, Combine

### Q31. Delegate vs closure vs NotificationCenter vs KVO vs Combine: when do you use each?

**Answer first:** It depends on the relationship. **Delegate** for one-to-one with several related callbacks. **Closure** for a single callback. **NotificationCenter** for one-to-many broadcasts between objects that don't know each other. **KVO, Combine or Observation** to react to a value changing over time.

**Remember:** *Many callbacks → delegate. One callback → closure. Broadcast → notification. Watch a value → KVO, Combine, Observation.*

| Mechanism | Relationship | Typical use | Watch out for |
| --- | --- | --- | --- |
| Delegate | One-to-one | `UITableViewDelegate`, a child screen reporting to its parent | Must be `weak`; boilerplate |
| Closure | One-to-one, often one event | Completion handlers, `onSelect`, coordinator callbacks | Retain cycles: capture `[weak self]` |
| NotificationCenter | One-to-many broadcast | Keyboard shown, app went to background, user logged out | Hard to trace; untyped `userInfo` |
| KVO | One-to-many on a property | `AVPlayer.status`, `WKWebView.estimatedProgress` | `NSObject` + `@objc dynamic` only |
| Combine / Observation | Streams or state | View model state, debounced search, SwiftUI updates | Combine: operator complexity; Observation: iOS 17+ |

<details>
<summary>Code: delegate, closure, async notifications and KVO</summary>

```swift
// Delegate: protocol constrained to classes so it can be weak
protocol AddItemViewControllerDelegate: AnyObject {
    func addItemViewController(_ vc: AddItemViewController, didAdd item: Item)
    func addItemViewControllerDidCancel(_ vc: AddItemViewController)
}

final class AddItemViewController: UIViewController {
    weak var delegate: AddItemViewControllerDelegate?   // weak: avoid a retain cycle
    var onAdd: ((Item) -> Void)?                         // closure alternative
}

// Closure: capture self weakly
addItemVC.onAdd = { [weak self] item in self?.items.append(item) }

// NotificationCenter, async style (iOS 15+): tie the loop to a lifetime.
// In SwiftUI, .task cancels it automatically when the view disappears.
.task {
    for await _ in NotificationCenter.default.notifications(named: UIApplication.didEnterBackgroundNotification) {
        await viewModel.saveDraft()
    }
}
// In UIKit, keep the Task in a property and cancel it (for example in viewDidDisappear).

// KVO with a key path
let observation = player.observe(\.status, options: [.new]) { player, _ in
    print(player.status)
}   // keep `observation` alive; observing stops when it's released
```

</details>

<details>
<summary>Follow-up: "Delegate or closure?"</summary>

Use a delegate when there are several related callbacks (did-add, did-cancel, did-fail) or the relationship is long-lived and reusable. Use a closure for one event or a one-off callback; it keeps setup and handling side by side.

</details>

<details>
<summary>Follow-up: "Why are delegates weak?"</summary>

The owner (the parent view controller) usually holds the delegating object strongly. If the child also held its delegate strongly, the two would retain each other and never be freed. The protocol must be `AnyObject`-constrained to allow `weak`.

</details>

<details>
<summary>Follow-up: "Why not use notifications for everything?"</summary>

They hide the flow of control: you can't see from the call site who listens, payloads in `userInfo` aren't type-checked, and any object can post. Keep them for truly app-wide events.

</details>

## 9. Navigation: coordinators and routers

### Q32. What is the Coordinator pattern, and why use it?

**Answer first:** A coordinator is an object that owns navigation for one flow (onboarding, checkout). View controllers don't push or present each other; they report events ("user tapped product 42"), and the coordinator decides which screen comes next and builds it with its dependencies.

**Remember:** *Screens report events; the coordinator decides what comes next.*

**Key points**

- View controllers become reusable: they don't know what comes after them.
- Flow logic lives in one place ("after login, show onboarding on first launch").
- Dependencies are injected where screens are built.
- Deep links and A/B-tested flows become easier to add.

<details>
<summary>Code: a shop coordinator that starts a child checkout flow</summary>

```swift
@MainActor
protocol Coordinator: AnyObject {
    var childCoordinators: [Coordinator] { get set }
    func start()
}

@MainActor
final class ShopCoordinator: Coordinator {
    var childCoordinators: [Coordinator] = []
    private let navigationController: UINavigationController
    private let container: AppContainer

    init(navigationController: UINavigationController, container: AppContainer) {
        self.navigationController = navigationController
        self.container = container
    }

    func start() {
        let list = ProductListViewController(viewModel: container.makeProductListViewModel())
        list.onSelectProduct = { [weak self] id in self?.showDetail(productID: id) }   // screen reports, coordinator decides
        navigationController.pushViewController(list, animated: false)
    }

    private func showDetail(productID: String) {
        let vm = container.makeProductDetailViewModel(productID: productID)   // another AppContainer factory
        vm.onRoute = { [weak self] route in
            if case .cart = route { self?.startCheckout() }                   // Route enum from Q20
        }
        navigationController.pushViewController(ProductDetailViewController(viewModel: vm), animated: true)
    }

    private func startCheckout() {
        let checkout = CheckoutCoordinator(navigationController: navigationController, container: container)
        checkout.onFinish = { [weak self, weak checkout] in
            self?.childCoordinators.removeAll { $0 === checkout }   // release the child
        }
        childCoordinators.append(checkout)                          // keep it alive
        checkout.start()
    }
}
```

</details>

### Q33. How do coordinators communicate, and what goes wrong?

**Answer first:** A parent coordinator starts child coordinators and keeps them in `childCoordinators`. A child reports back through a closure or delegate (`onFinish`, `didCompleteCheckout(order:)`), and the parent removes it.

**Remember:** *Keep the child while it runs; remove it when it finishes.*

**Common bugs interviewers probe**

- **Leaked child:** the parent never removes the child after the flow ends, so the child and its screens stay in memory.
- **Swipe-back missed:** the user pops with the back gesture and the coordinator never hears about it. Fix: watch `UINavigationControllerDelegate.navigationController(_:didShow:animated:)` and finish the child when its first view controller is gone.
- **Retain cycles:** closures from view models to coordinators must capture `[weak self]`.
- **God coordinator:** one app coordinator handling every screen. Split by flow.

### Q34. How do you handle navigation in SwiftUI?

**Answer first:** Model navigation as data. A `NavigationStack` is bound to a path of `Hashable` routes, usually owned by an `@Observable` router. Pushing a screen means appending a route; popping to root means clearing the array.

**Remember:** *Append a route to push; clear the path to pop to root.*

**Key points**

- Deep links become "set the path": `router.path = [.productDetail(id: "42")]`.
- Navigation is testable without UI, and screens stay unaware of each other.
- `NavigationStack` needs iOS 16+.

<details>
<summary>Code: a router driving a NavigationStack</summary>

```swift
enum Route: Hashable {
    case productDetail(id: String)
    case cart
}

@MainActor @Observable
final class Router {
    var path: [Route] = []
    func show(_ route: Route) { path.append(route) }
    func popToRoot() { path.removeAll() }
}

struct ShopRootView: View {
    let repository: ProductRepository
    @State private var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            ProductListView(repository: repository,
                            onSelect: { router.show(.productDetail(id: $0)) })   // view from Q19
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .productDetail(let id): ProductDetailView(productID: id)
                    case .cart: CartView()
                    }
                }
        }
        .environment(router)
    }
}
```

</details>

## 10. Data layer: repository and networking

### Q35. What is the Repository pattern?

**Answer first:** A repository hides *where data comes from* (API, database, cache) behind a protocol that speaks in domain models. View models ask `productRepository.products()`; they don't know about URLs, JSON or SwiftData.

**Remember:** *View models ask for what; the repository decides where from.*

**Key points**

- Swap data sources (cache policy, offline, a new backend) without touching view models.
- Test view models with a stub repository.
- One place for caching rules. Below, a 5-minute time-to-live; many apps use stale-while-revalidate instead (return cached data at once, refresh in the background).

<details>
<summary>Code: a repository with a cache that expires</summary>

```swift
// Domain-facing protocol
protocol ProductRepository: Sendable {
    func products() async throws -> [Product]
}

// Data-layer implementation: remote + cache with an expiry, DTOs mapped to domain models
struct DefaultProductRepository: ProductRepository {
    let client: APIClient
    let cache: ProductCache                      // an actor storing products + savedAt
    var maxAge: TimeInterval = 300               // 5 minutes
    var now: @Sendable () -> Date = { .now }     // injected clock, so tests control time

    func products() async throws -> [Product] {
        if let entry = await cache.entry(), now().timeIntervalSince(entry.savedAt) < maxAge {
            return entry.products                // still fresh
        }
        let dtos = try await client.send(.products())   // [ProductDTO]
        let products = dtos.map(Product.init(dto:))     // map at the boundary
        await cache.save(products, at: now())
        return products
    }
}
```

</details>

<details>
<summary>Follow-up: "Repository vs service?"</summary>

A repository is about *data access* for one kind of entity (products, orders). A service usually coordinates *behaviour* (checkout, authentication) and may use several repositories.

</details>

### Q36. How would you structure a networking layer?

**Answer first:** Four parts: typed **endpoints** that describe a request and its response type, one generic **API client** that sends any endpoint, **interceptors** for cross-cutting concerns like auth headers, and **repositories** that map DTOs to domain models. Nothing above the repository knows about HTTP.

**Remember:** *Endpoint describes, client sends, interceptor decorates, repository maps.*

**Points that score well**

- `Endpoint<Response>` makes decoding type-safe: the compiler knows `.products()` returns `[ProductDTO]`.
- Status codes map to typed errors in one place.
- Auth tokens are added by an interceptor, not by every call site.
- Tests inject a `URLSession` with a stub `URLProtocol`, or stub the repository protocol one layer up.

<details>
<summary>Code: endpoint, auth interceptor and API client</summary>

```swift
struct Endpoint<Response: Decodable & Sendable>: Sendable {
    enum Method: String, Sendable { case get = "GET", post = "POST" }
    var path: String
    var method: Method = .get
    var queryItems: [URLQueryItem] = []
    var body: Data? = nil
}

extension Endpoint where Response == [ProductDTO] {
    static func products(category: String? = nil) -> Self {
        Endpoint(path: "products",
                 queryItems: category.map { [URLQueryItem(name: "category", value: $0)] } ?? [])
    }
}

protocol RequestInterceptor: Sendable {
    func intercept(_ request: URLRequest) async throws -> URLRequest
}

struct AuthInterceptor: RequestInterceptor {
    let tokens: TokenProviding                   // returns a valid (refreshed if needed) token
    func intercept(_ request: URLRequest) async throws -> URLRequest {
        var request = request
        let token = try await tokens.validToken()
        request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        return request
    }
}

enum APIError: Error { case invalidURL, invalidResponse, httpStatus(Int), decoding(Error) }

struct APIClient: Sendable {
    let baseURL: URL
    let session: URLSession
    let interceptors: [any RequestInterceptor]

    init(baseURL: URL, session: URLSession = .shared, interceptors: [any RequestInterceptor] = []) {
        self.baseURL = baseURL
        self.session = session
        self.interceptors = interceptors
    }

    func send<Response>(_ endpoint: Endpoint<Response>) async throws -> Response {
        var components = URLComponents(url: baseURL.appending(path: endpoint.path),
                                       resolvingAgainstBaseURL: false)
        if !endpoint.queryItems.isEmpty { components?.queryItems = endpoint.queryItems }
        guard let url = components?.url else { throw APIError.invalidURL }

        var request = URLRequest(url: url)
        request.httpMethod = endpoint.method.rawValue
        request.httpBody = endpoint.body
        if endpoint.body != nil {
            request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        }
        for interceptor in interceptors { request = try await interceptor.intercept(request) }

        let (data, response) = try await session.data(for: request)
        guard let http = response as? HTTPURLResponse else { throw APIError.invalidResponse }
        guard (200..<300).contains(http.statusCode) else { throw APIError.httpStatus(http.statusCode) }

        do { return try JSONDecoder().decode(Response.self, from: data) }
        catch { throw APIError.decoding(error) }
    }
}
```

</details>

### Q37. Why separate DTOs from domain models?

**Answer first:** A DTO (data transfer object) mirrors the backend's JSON; a domain model is what your app means. Keeping them apart means a backend rename or format change is absorbed in one mapper instead of breaking every screen.

**Remember:** *DTO = the server's shape; model = the app's meaning.*

<details>
<summary>Code: a DTO, a domain model and the mapper</summary>

```swift
struct ProductDTO: Decodable {          // shape of the JSON
    let id: String
    let title: String
    let priceCents: Int
    enum CodingKeys: String, CodingKey { case id, title, priceCents = "price_cents" }
}

struct Product: Sendable, Identifiable, Equatable {   // shape the app wants
    let id: String
    let name: String
    let price: Decimal                   // never Double for money
}

extension Product {
    init(dto: ProductDTO) {
        self.init(id: dto.id, name: dto.title, price: Decimal(dto.priceCents) / 100)
    }
}
```

</details>

<details>
<summary>Follow-up: "Isn't that duplication?"</summary>

For a tiny app with a stable API, one `Codable` model is fine. Split them once the API shape and the app's needs start to diverge, or when several apps share one backend.

</details>

## 11. State modeling and testability

### Q38. How do you model a screen's state?

**Answer first:** With an enum with associated values, so impossible states can't exist. Separate booleans like `isLoading`, `error` and `items` allow nonsense combinations: loading *and* failed *and* showing data.

**Remember:** *Make impossible states impossible.*

```swift
// ❌ 3 flags = 8 combinations, most of them invalid
var isLoading = false
var errorMessage: String?
var products: [Product] = []

// ✅ Exactly the states the screen can be in
enum ViewState: Equatable {
    case idle
    case loading
    case loaded([Product])
    case empty
    case failed(String)
}
private(set) var state: ViewState = .idle
```

**Why interviewers like this answer**

- The view becomes a `switch` the compiler checks for completeness.
- Every state is easy to assert in tests.
- Adding a state (like `.refreshing([Product])`) forces you to handle it everywhere.

<details>
<summary>Follow-up: "Is an enum always better?"</summary>

Not for independent facts. A form's `email` and `password` text, or `isFavorite`, are independent and belong in a struct. Use an enum for mutually exclusive phases, a struct for data that coexists, and often a struct containing a phase enum.

</details>

### Q39. What makes code testable?

**Answer first:** Code is testable when its inputs and outputs are explicit: dependencies injected behind protocols, side effects (network, disk, time, randomness) pushed to the edges, logic outside views, and no hidden global state.

**Remember:** *Explicit inputs, explicit outputs, side effects at the edges.*

**Checklist**

- **Injected dependencies:** no `URLSession.shared` or `Singleton.shared` inside business logic.
- **Injected time and randomness:** pass a `now: () -> Date` or a `Clock`, not `Date()` inline.
- **Logic outside the UI:** view models, presenters and use cases have no UIKit/SwiftUI imports.
- **Value types for state:** easy to build, compare and assert.
- **Small units:** one responsibility each, so each test has one reason to fail.

**Test doubles to name**

| Double | What it does | Example |
| --- | --- | --- |
| Dummy | Fills a parameter the test never uses | A placeholder `User` passed to an `init` the test doesn't exercise |
| Stub | Returns canned answers | `StubProductRepository(result: .success([...]))`; also a do-nothing `NoOpAnalytics` |
| Spy | Records how it was called | `SpyAnalytics` with `tracked: [String]` |
| Mock | Spy that also verifies expectations | "expect `track("purchase")` called once" |
| Fake | Working lightweight implementation | In-memory repository instead of SwiftData |

<details>
<summary>Code: a stub repository and two view model tests</summary>

```swift
struct StubProductRepository: ProductRepository {
    var result: Result<[Product], Error>
    func products() async throws -> [Product] { try result.get() }
}

@MainActor @Test func showsEmptyStateWhenNoProducts() async {
    let vm = ProductListViewModel(repository: StubProductRepository(result: .success([])))
    await vm.load()
    #expect(vm.state == .empty)
}

@MainActor @Test func showsErrorWhenLoadFails() async {
    let vm = ProductListViewModel(repository: StubProductRepository(result: .failure(URLError(.notConnectedToInternet))))
    await vm.load()
    #expect(vm.state == .failed("Couldn't load products."))
}
```

</details>

<details>
<summary>Follow-up: "What would you unit-test vs UI-test?"</summary>

Unit-test view models, use cases, mappers and formatters: fast, and many of them. Use a few UI tests for critical journeys like login and checkout: slow and brittle. Snapshot tests sit in between, for layout regressions.

</details>

## 12. Choosing and describing an architecture

### Q40. How would you choose an architecture for a new iOS app?

**Answer first:** I start from the team and the product, not the pattern: team size and experience, UIKit or SwiftUI, how complex the business logic is, how long the app will live, and how much we need to test. Then I pick the simplest structure that keeps the most common changes cheap, and I write the decision down.

**Remember:** *Team and product first, pattern second, decision written down.*

| Situation | Reasonable default | Why |
| --- | --- | --- |
| Prototype or MVP, 1–2 devs | MVC (UIKit) or plain SwiftUI views with small models, injected services | Speed of learning matters most |
| Typical SwiftUI app, small team | MVVM with `@Observable` view models, repositories, a router, a simple container | Testable logic, low ceremony |
| Typical UIKit app | MVVM + Coordinators, repositories, initializer injection | Fixes Massive View Controller, clean navigation |
| Large app, several teams | Clean layers + MVVM or TCA, feature modules (Swift packages), routers per module | Ownership, parallel work, build times |
| Heavy shared state, high correctness needs | TCA or another unidirectional architecture | Predictable state, exhaustive tests |

**What makes the answer senior**

- Name the trade-off you accept: "VIPER would give stricter boundaries, but for 4 engineers the boilerplate costs more than it saves."
- Say how you'd keep it consistent: a template feature, code review, a short architecture doc.
- Say how it can evolve: "view models depend on repository protocols, so we can modularize later without rewriting screens."

### Q41. Describe the architecture of your current (or last) app.

**Answer first:** Give a 30-second overview in layer order, then one real example flow, then how it's tested, then one thing you'd change. Interviewers ask this in nearly every loop, so rehearse it out loud.

**Remember:** *Overview → example flow → testing → what I'd change.*

**A template to adapt**

1. **Overview:** "It's a SwiftUI app (some legacy UIKit) using MVVM. View models are `@Observable` and depend on repository protocols. Repositories wrap a typed API client and SwiftData. Navigation goes through a router per tab, and dependencies are wired in an `AppContainer` at launch."
2. **Example flow:** "When the product list appears, `.task` calls `viewModel.load()`, which calls `ProductRepository`. That checks the cache, then the API, maps DTOs to domain models, and the view switches on the state enum."
3. **Testing:** "View models and mappers have unit tests with stub repositories; checkout has UI tests."
4. **What you'd change:** "Our checkout view model grew to 700 lines; I'd split it into child view models and move pricing rules into a use case."

**Why step 4 matters:** it shows you judge architecture critically instead of defending whatever exists.

## 13. Cheat sheet and mock interview

Read the cheat sheet the night before. Then run the mock interview: answer each question out loud in under 2 minutes, then open it to check the points you should have hit.

**Cheat sheet: fundamentals and SOLID**

- Architecture = how code is split, who owns what, how parts depend on each other. Good architecture makes common changes cheap.
- Low coupling, high cohesion. Layers: Presentation → Domain ← Data; dependencies point inward.
- SRP: one reason to change. OCP: add types, don't edit switches (unless the set is closed). LSP: no `fatalError` conformers. ISP: small protocols. DIP: the consumer owns the protocol.
- POP: small protocols + extensions instead of inheritance. Extension-only methods are statically dispatched. Prefer `some` over `any` unless you mix types.

**Cheat sheet: UI patterns**

- MVC: controller in the middle; in UIKit V and C merge → Massive View Controller.
- Fix MVC: custom view, separate data source, injected services, child VCs, formatters, coordinator.
- MVVM: view model exposes state and never references the view. UIKit needs binding; SwiftUI uses `@Observable` + `@State`, and `@Bindable` for `$` bindings on a passed-in model. Cancellation is not a failure.
- MVP: passive view protocol; presenter holds a `weak` view and pushes commands.
- VIPER: View, Interactor, Presenter, Entity, Router. Back-references are weak. Strict and heavy; for big UIKit teams.
- Clean: dependency rule; entities and use cases at the core; pairs with MVVM.

**Cheat sheet: dependencies and communication**

- DI: receive dependencies, don't create them. Initializer injection by default (storyboards too, via the iOS 13 creator closure); environment in SwiftUI.
- Composition root wires concrete types once. Service locators (and runtime DI containers) fail at runtime.
- Singleton: the problem is global access. OK at the composition root, behind a protocol. Swift 6: a `static let` needs a `Sendable` type.
- Delegate (1:1, several callbacks, `weak`), closure (one callback, `[weak self]`), NotificationCenter (broadcast; tie async loops to a lifetime), KVO/Combine/Observation (value changes).

**Cheat sheet: navigation, data, state, testing**

- Coordinator: owns a flow, builds screens, keeps `childCoordinators`, removes them on finish (watch swipe-back).
- SwiftUI: `NavigationStack(path:)` + `Hashable` route enum + `@Observable` router.
- Repository: domain-facing protocol over API, cache and database; returns domain models; owns cache expiry.
- Networking: typed `Endpoint<Response>`, one generic client, interceptors, DTO → domain mapping.
- State: an enum for exclusive phases, not a pile of booleans.
- Testable code: injected dependencies and time, logic outside views; know dummy, stub, spy, mock, fake.
- Choosing: team and product first; simplest structure that keeps common changes cheap; write the decision down.

**Mock interview**

<details>
<summary>1. "Walk me through MVVM and why you'd pick it over MVC."</summary>

Hit these: the view model never references the view; presentation logic is testable without UI; UIKit needs one binding mechanism (State + render); SwiftUI uses `@Observable` + `@State`; navigation leaves as events. (Q14, Q16, Q18, Q19)

</details>

<details>
<summary>2. "This view controller is 1,500 lines. What do you do?"</summary>

Hit these: custom root view, separate data source, injected services, child view controllers, formatters, a coordinator; then a view model where logic needs tests. Do it incrementally, screen by screen. (Q14, Q15)

</details>

<details>
<summary>3. "How do you make a view model testable?"</summary>

Hit these: depend on a protocol injected through `init`; pass a stub repository in tests; assert on a state enum; inject the clock. (Q26, Q38, Q39)

</details>

<details>
<summary>4. "Delegate or closure for a child screen that reports back?"</summary>

Hit these: delegate for several related callbacks or a long-lived relationship (`weak`, `AnyObject` protocol); closure for a single event (`[weak self]`). (Q31)

</details>

<details>
<summary>5. "What's wrong with singletons, and when would you still use one?"</summary>

Hit these: global access hides dependencies, shares mutable state and blocks stubs; fine for a logger or analytics facade if only the composition root uses `.shared` and others get a protocol; Swift 6 needs it `Sendable`. (Q29, Q30)

</details>

<details>
<summary>6. "How do you handle navigation in UIKit? And in SwiftUI?"</summary>

Hit these: coordinators per flow, child coordinators kept and removed on finish, swipe-back handled; in SwiftUI a `NavigationStack` path of `Hashable` routes owned by a router. (Q32–Q34)

</details>

<details>
<summary>7. "Design the networking layer for this app."</summary>

Hit these: typed `Endpoint<Response>`, one generic client, interceptors for auth, typed errors, DTOs mapped to domain models in the repository, `URLProtocol` stubs in tests. (Q36, Q37)

</details>

<details>
<summary>8. "How do you model a loading screen's state?"</summary>

Hit these: an enum (`loading`, `loaded`, `empty`, `failed`), not separate booleans; the view switches over it; tests assert on it. (Q38)

</details>

<details>
<summary>9. "Explain Dependency Inversion with an example."</summary>

Hit these: the view model depends on `OrdersLoading`, a protocol owned by the feature; `RemoteOrdersLoader` implements it; tests pass a stub. (Q11)

</details>

<details>
<summary>10. "Which architecture would you choose for our app, and why?"</summary>

Hit these: team size, UIKit or SwiftUI, complexity, lifespan; the simplest structure that keeps common changes cheap; name the trade-off you accept; write the decision down. (Q40)

</details>

<details>
<summary>11. "Describe the architecture of your current app."</summary>

Hit these: a 30-second overview in layer order, one example flow, how it's tested, one thing you'd change. (Q41)

</details>

## Sources

- [iOS App Architecture Interview Guide (Expanded)](https://github.com/Imran4424/iOS-SurvivalGuide/blob/master/Interview/8.iOSAppArchitecture.md) — the base question bank; Tier 1 picks the questions that recur most across interview reports.
- [iOS Technical Interview Q&A Guide](https://icodewithhiren.blogspot.com/2026/01/ios-technical-interview-q-guide.html) — cross-check of which architecture questions are asked most (Clean, MVC, MVVM, VIPER, coordinators, DI).
