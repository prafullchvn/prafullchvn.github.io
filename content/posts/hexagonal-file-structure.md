---
title: 'File structure in Hexagonal Architecture'
date: 2026-12-02T10:50:21+05:30
categories:
  - Programming
draft: false
tags:
  - hexagona
  - ddd
  - domian
---



## Picking up where we left off

In the first part of this series, we covered the theory: what Domain-Driven Design gives you — entities, aggregates, bounded contexts, a shared language between business and engineering — and how Hexagonal Architecture turns that into an enforceable structure, with the domain at the center, ports as the contracts it declares, and adapters plugging in from the outside.

This part is about putting that theory to work. We'll use one running example throughout — a **Pricing** service responsible for calculating a deal's final price, applying discounts, and handling tax — and walk through how it actually gets built: the folder structure, where each piece of logic lives, how the boundary between layers gets enforced rather than just documented, the kinds of problems this architecture is genuinely good at solving, when it's overkill, and a hands-on exercise to try it yourself.

If a term like "port," "domain service," or "bounded context" doesn't ring a bell, the first article covers all of it — worth a quick read before continuing here.

## How It Is Implemented

The DDD and Hexagonal articles gave you the vocabulary and the boundary rule. This section is about turning that into an actual folder structure, actual files, and an actual wiring step — using `Pricing` as the running example, the same one we used for ports in the earlier article.

### Organizing by layer, not by technology

The first decision is how files are grouped. The common mistake is grouping by technical kind (`controllers/`, `services/`, `repositories/`) across the whole codebase — that groups things by *how they're built*, not by *what boundary they belong to*, and it's how inner-layer-imports-outer-layer violations sneak in unnoticed.

Group by layer first, feature second:

```
pricing/
├── domain/              # Entities, value objects, domain services, domain ports
├── application/         # Use cases, application ports
└── infrastructure/      # Adapters — inbound and outbound, by direction
    ├── inbound/
    └── outbound/
```

Within each layer, further split by feature if the codebase is large enough to need it (`domain/calculation/`, `domain/discount/`). The layer boundary is the one that matters architecturally; the feature split is just organization.

### Domain layer

This is where `Price` (a value object — `amount` + `currency`) and the discount calculation rules live. If applying a discount involves logic that doesn't belong to one entity alone, it sits in a domain service — e.g. `DiscountCalculator`, which takes a base price and a discount policy and returns a discounted one. None of this code imports anything from `infrastructure/` — it's pure computation, testable with plain unit tests and no mocks.

This is also where the domain port lives, if the business rule needs outside data to resolve. Recall from the earlier article: `PricingEngine` — Pricing needs a base price to do its job, so it declares the contract, in its own language, with no idea who implements it.

```
domain/
├── Price.kt                  # Value object
├── DiscountCalculator.kt      # Domain service
└── PricingEngine.kt          # Domain port (interface only)
```

### Application layer

`CalculateFinalPriceUseCase` lives here. Its job is orchestration, not computation: fetch the base price (via the `PricingEngine` port), run it through the domain's discount and tax logic, and return the result — maybe also publishing a `PriceCalculated` event along the way. If that event-publishing needs its own port, that's an application port (`EventPublisher`), since it's about completing the use case, not evaluating a business rule.

```
application/
├── CalculateFinalPriceUseCase.kt
└── EventPublisher.kt         # Application port (interface only)
```

Notice what's *not* here: no HTTP, no database client, no knowledge of which service actually supplies the base price.

### Infrastructure — adapters

This is where the ports get implementations, organized by direction, not by which layer declared the port they implement (as covered in the Adapters section of the Hexagonal article):

```
infrastructure/
├── inbound/
│   └── PricingController.kt          # calls CalculateFinalPriceUseCase
└── outbound/
    ├── DealsServiceHttpClient.kt     # implements PricingEngine
    ├── InMemoryPricingEngine.kt      # test double for PricingEngine
    └── KafkaEventPublisher.kt        # implements EventPublisher
```

`DealsServiceHttpClient.kt` and `InMemoryPricingEngine.kt` sit side by side — same port, two adapters, and `CalculateFinalPriceUseCase` never knows which one it's wired to.

### The composition root

The composition root is the one place allowed to know about every layer at once — it exists purely to connect adapters to the ports they implement, and hand the wired-up use case to whatever triggers it:

```kotlin
// CompositionRoot.kt
val pricingEngine: PricingEngine = DealsServiceHttpClient(dealsServiceUrl)
val useCase = CalculateFinalPriceUseCase(pricingEngine)
val controller = PricingController(useCase)

app.registerRoute("/price", controller)
```

`CalculateFinalPriceUseCase` never sees `DealsServiceHttpClient` by name anywhere else in the codebase — it just receives something satisfying `PricingEngine`. Swap that one line in a test (`InMemoryPricingEngine(...)` instead), and nothing else changes.

### Enforcing it with architecture tests

Folder structure alone doesn't stop a violation — nothing prevents someone from importing `DealsServiceHttpClient.kt` directly inside `DiscountCalculator.kt` except discipline, and discipline doesn't scale. A rule that lives only in a document is, to an agent or a new teammate, a suggestion.

Architecture tests make the boundary a build failure instead of a hope. A rule like *"nothing in `pricing.domain` may depend on `pricing.infrastructure`"* can be codified with tools like **ArchUnit** or **Konsist** on the JVM/Kotlin side. Run in CI, this catches the two anti-patterns from the Hexagonal article automatically:

1. An inbound adapter importing an outbound adapter directly, skipping the core.
2. An inner layer (domain) importing an outer one (infrastructure).

Boundaries tell you *where* something is allowed to sit; conventions help with *how* it's written inside that boundary. Architecture tests are what make the "where" non-negotiable.

## Use Cases

The question "does my domain benefit from this?" isn't really about industry or tech stack — it comes down to a handful of structural properties. When a domain has most of these, hexagonal architecture earns its keep. When it has none of them, it's overhead for no reason.

### What makes a domain a good fit

**1. The business logic is genuinely non-trivial and likely to change.**
If the core computation is a one-line formula that nobody will ever argue about, there's little to protect. But domains where a business expert and an engineer would genuinely debate an edge case — tax rules that vary by region, eligibility rules with exceptions, risk scores combining multiple weighted signals — have real logic worth isolating, testing, and evolving independently of everything around it.

**2. It depends on something external that's volatile or likely to be swapped.**
A domain that talks to exactly one stable thing it will never replace doesn't benefit much from a port/adapter seam. One that depends on a service, a vendor, or a data source that's realistically going to change — a pricing engine switching data providers, a fraud system swapping risk-signal vendors, a notification service changing delivery channels — benefits enormously, because the domain logic stays untouched when the dependency changes.

**3. Multiple callers need to drive the same logic differently.**
When the same business logic needs to be triggered from a web request, an admin tool, a batch job, and an event consumer, hexagonal architecture gives each of those its own inbound adapter hitting one shared core — instead of the logic being copy-pasted (and slowly drifting) across each entry point.

**4. Correctness carries real consequences.**
Domains where a bug has a direct financial, legal, or safety cost are exactly where exhaustive, fast, deterministic unit tests matter most — and that's only possible when the domain has zero dependency on a database or network call during testing.

**5. The domain will outlive any one implementation detail around it.**
Logic that's expected to live for years, touched by many engineers, while the infrastructure around it gets replatformed every couple of years, benefits from ports that let the core survive those replatforms untouched.

### What it brings in

Across all of these, the payoff looks the same:

- **Isolated correctness** — core logic tested with pure, fast unit tests, with no network or database involved and no flaky integration test standing between a real bug and someone noticing it.
- **Swappability without fear** — a vendor, data source, or underlying service can be replaced with a new adapter, with zero changes to the logic that depends on it.
- **Parallel development** — one team builds the domain logic against an agreed port while another builds the adapter that implements it, without blocking each other on a shared understanding alone.
- **A stable seam for multiple consumers** — every caller (web, admin, batch, events) drives the same core through its own inbound adapter, instead of the same logic being re-implemented and drifting apart across entry points.
- **Protection against infrastructure churn** — the business rules that took months to get right survive a replatform, a vendor migration, or a new data source, because none of that was ever visible to the domain in the first place.

## When to Use It

The real question isn't a checklist — it's a short conversation with yourself about what you're building.

Start with the logic: would a business person have opinions about it, argue an edge case, ask for an exception next quarter? If it's genuinely just "subtract this from that," no architecture fixes that, and you should keep it simple. If you can already picture that Slack argument, there's a domain here worth protecting.

Then look at what it depends on. A dependency you fully control and will never replace doesn't need a seam. One that lives on someone else's roadmap — a vendor, another team's service, something already swapped once — is worth separating from now, before a migration forces the issue.

Think about who calls it. One caller today is fine as-is. If you can already see a second one coming, that's the moment to build the core once and let both be adapters — otherwise the second caller just copies the first, and they quietly drift apart.

Picture the cost of a mistake. A wrong price, a bad approval, a skipped safety check — if that's expensive or legally awkward, you want logic you can test exhaustively and fast, with nothing external in the way.

And notice where this sits in the codebase's story. Pulling something out of a tangle because it's become painful to touch is exactly the moment to do this deliberately, since you're already deciding what's core anyway.

If most of these point the same way, that's not a maybe — it's earned its place. If only one or two do, it's fine to wait until the pressure actually shows up.


## When Not to Use It

The same conversation, run in reverse, usually gives you the answer faster than any new reasoning would.

If the logic is simple enough that no one would argue about it, if the dependency it talks to will never realistically change, if there's only ever going to be one caller, if a mistake here is cheap to notice and fix, and if nothing is forcing an extraction — there's nothing to protect yet. The boundary would just be ceremony around code that isn't under any real pressure.

This is also the honest case for most CRUD apps, small internal tools, prototypes, and short-lived scripts: the overhead — more files, more indirection, a steeper read for anyone new — costs more than it returns. Add the structure when the pressure shows up, not before.

## Takeaway

Hexagonal architecture and DDD aren't a style to apply everywhere by default — they're a response to specific pressure: logic worth protecting, a dependency likely to move, more than one caller, a mistake that would actually cost something. When that pressure is real, the payoff is concrete, not theoretical — a domain you can test in milliseconds with no database in sight, a dependency you can swap by writing one new adapter, and a boundary that survives replatforms because it was never aware of the thing being replaced.

None of that comes from a folder structure alone. The composition root is what wires it together, and architecture tests are what keep the boundary honest once more than one person is touching the code — a rule that only lives in a doc is a suggestion, not a guarantee.

## Exercise

Domain for this one: a **Library Lending** system. No pricing, no money — just books, members, and loans. Should take about an hour; pseudocode or any language is fine, the goal is applying the structure, not shipping production code.

**The domain, in one paragraph:** A `Member` can borrow a `Book` by creating a `Loan`, due back in 14 days. A member can't borrow if they already have 3 active loans, or if they have any overdue loan. Book availability (is a copy currently in stock, how many copies exist) is tracked by a separate Catalog system elsewhere in the company — your service doesn't own that data, only asks for it.

**1. Model the domain (10 min)**
Define `Book` (value object — ISBN + title), `Member`, and `Loan` as the aggregate (member + book + due date). Decide: does `Loan` enforce the due-date math itself, or does something else? Write just the shapes, no logic yet.

**2. Write the eligibility rule as a domain service (10 min)**
`LoanEligibilityChecker` — given a member's current loans, decide if they're allowed to borrow another book. Encode both rules: max 3 active loans, zero overdue loans. Pure function, no I/O.

**3. Declare a domain port (10 min)**
The Catalog system (checking if a copy is available) is external — Pricing's `PricingEngine` is the model to follow here. Name the port, decide what it returns, and make sure the domain layer has no idea whether it's HTTP, gRPC, or a database behind it.

**4. Write the use case (15 min)**
`CheckoutBookUseCase` — orchestrates: ask the Catalog port if a copy's available, run `LoanEligibilityChecker`, create the `Loan` if both pass, return a result (or a clear rejection reason if either check fails).

**5. Write two adapters for the same port (10 min)**
One that would call a real Catalog service (stub the actual network call, just show the shape), and one in-memory fake preloaded with a few books, for tests. Prove to yourself the use case doesn't change between them.

**6. Wire it in a composition root (5 min)**
One file, connecting one adapter to the port and handing the use case to a trivial inbound trigger (a CLI command or a single function call is enough — no need for a real HTTP server).

**Stretch goal, if you have extra time:** write one architecture-style rule, even as a comment or a manual check, that would fail if someone imported your Catalog adapter directly inside `LoanEligibilityChecker`. You don't need a real tool wired up — just articulate the rule precisely enough that it *could* be automated.

By the end you should have the same shape as the Pricing example — domain, application, a port, two adapters, and a composition root — just proven out on a domain you built yourself in under an hour.