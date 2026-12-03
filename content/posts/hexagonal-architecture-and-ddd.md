---
title: 'Hexagonal Architecture'
date: 2026-12-02T10:50:21+05:30
categories:
  - Programming
draft: false
tags:
  - hexagona
  - ddd
  - domian
---

## DDD (Domain-Driven Design)

DDD is a way of structuring software so that it aligns closely with the terminology of the business domain it serves, rather than with technical or database concerns. It gives people with different roles — technical and non-technical alike — a shared way to reason about the system they're building together. By modeling the software around the domain itself, DDD reduces the friction that usually comes from translating between "how the business talks about the problem" and "how the code represents it."

Let's ground its core concepts in one running example: **placing an order** in an e-commerce system. We'll carry this same `Order` example through the rest of the article.

DDD's core vocabulary — [Entities](#entities), [Value Objects](#value-objects), [Aggregates](#aggregates), [Aggregate Root](#aggregate-root), [Domain Events](#domain-events), [Repositories](#repositories), [Domain Services](#domain-services), [Application Layer (Use Cases)](#application-layer-use-cases), [Bounded Context](#bounded-context) and [Ubiquitous Language](#ubiquitous-language) — is defined in the [Glossary](#glossary) at the end, each term illustrated with the `Order` example.

### Which things belong where?

**Rule of thumb**

> If it encodes a business rule or invariant, it belongs in the **domain** (`Order`, `LineItem`, the rule that quantity can't be negative). If it coordinates a use case, it belongs in the **application layer** (`PlaceOrderUseCase`, the `OrderRepository` interface it depends on). If it talks to the outside world, it belongs in **infrastructure** (the Postgres implementation of `OrderRepository`, the email service that reacts to `OrderPlaced`).

This three-way split is exactly what maps onto the hexagon — Domain at the center, Application wrapping it, Infrastructure and Adapters on the outside. That's where the next section picks up, using this same `Order` example.


## Hexagonal Architecture Overview

Hexagonal architecture (also called **Ports and Adapters**, coined by Alistair Cockburn) is the mechanism that turns the domain/application/infrastructure split from the DDD section into an enforceable boundary, not just a mental model. The core idea: your business logic shouldn't know, or care, how it's being driven or what it's talking to on the outside.

Picture it as concentric rings — the onion:

![alt text](/images/hexagonal-arch.png)

Continuing the `Order` example: **Domain** is the `Order` entity and its invariants. **Application** is `PlaceOrderUseCase`. **Ports** and **Adapters** are what this section is really about — how the outside world reaches in, and how the core reaches out, without either side knowing the other's details.

### The one rule that explains almost everything

> **Dependencies point inward, always.** Outer rings may depend on inner rings. Inner rings never depend on outer rings.

`Order` and `PlaceOrderUseCase` don't import anything from a database driver, a web framework, or an HTTP library. If you deleted every adapter in the system — the REST controller, the Postgres repository, the email sender — the domain and application code would still compile. That's the test of whether the boundary is real.

### Ports

A **port** is an interface the core defines — a contract for something it needs, or something it offers. Ports also split along *another* axis: **who declares them**.

- **Driving (inbound) port** — how the outside world *calls into* the core. Example: `PlaceOrderUseCase` itself can be thought of as a port that a REST controller or CLI command invokes.
- **Driven (outbound) port** — what the core *needs from* the outside world, expressed as an interface it owns. Example: `OrderRepository`.

But *where* a driven port is declared depends on **why it exists**:

> If an entity or domain service needs it to make a business decision, it's a **domain port**. If a use case needs it to get its job done, it's an **application port**.

Domain ports are rare, and intentionally so — they exist only when a business rule can't be evaluated with data the aggregate already has. Take a `PricingService`: recalculating a price — applying tax, applying a discount — is exactly the business logic the domain exists for. But to do that, it needs a base price from somewhere outside its own boundary. Pricing doesn't know, or care, which service that comes from — it just declares a port, `PricingEngine`, in its own language, and a domain service consumes it to produce the final price. Whatever implements that port — a call to a Deals service, a cache, a stub in tests — is free to change without Pricing noticing.

Application ports are the norm — almost everything else. `OrderRepository`, `EventPublisher`, `EmailSender` all exist to orchestrate the use case (save the aggregate, notify someone, publish an event), not to compute a business outcome. `PlaceOrderUseCase` declares and consumes these directly.

*(Aside: Repository is the one genuinely contested case — Evans' original DDD text treats it as a domain concept, since it's "a collection of aggregates" expressed in the domain's language. In practice, most hexagonal codebases place it at the application layer instead, since persisting is orchestration, not a business rule — the `Order` entity never needs another order to enforce its own invariants. This article follows that convention: repositories are application ports.)*

### Adapters

An **adapter** is the concrete thing that plugs into a port. Unlike ports, adapters don't have a domain-vs-application ambiguity — **an adapter never belongs to the domain or application layer.** The moment something talks to a database, an HTTP client, or a message broker, it's infrastructure, full stop. The real question for an adapter isn't "which layer," it's "which direction, and which boundary does it cross."

- **Inbound (driving) adapters** sit on the side that *calls into* the core — a REST controller, a CLI command, a queue consumer. Each one calls a driving port (e.g., a REST controller calling `PlaceOrderUseCase`).
- **Outbound (driven) adapters** sit on the side the core *calls out to* — each one *implements* a driven port the core declared. `PostgresOrderRepository` implements the application port `OrderRepository`. 

That second example makes an important point: **where an outbound adapter physically lives depends on which boundary it crosses, not on which layer declared the port it implements.** `PricingEngine` is a domain port, but its adapter doesn't live anywhere near the domain folder — it lives wherever adapters-that-talk-to-the-Deals-service live. A domain port and an application port can both be implemented by adapters sitting in the very same outbound-adapters folder, grouped by what they talk to, not by who asked for them.

This also means **one port can have many adapters**, and that's the entire payoff of the pattern. `PricingEngine` might be implemented by `DealsServiceHttpClient` in production and by `InMemoryPricingEngineStub` in tests — Pricing's domain logic never knows, or needs to know, which one it's wired to at any given moment.

### Why "hexagon"?

The hexagon shape itself isn't meaningful — it's just a convenient way to draw "many sides, many adapters" without implying a front/back like a layered diagram does. REST, CLI, a message queue, a database, an email service, a payment gateway — they're all just adapters sitting around the same core, none more "primary" than another.

### How this differs from traditional layered architecture

Layered architecture (Presentation → Business → Data Access) looks similar but has one key difference: in a typical layered setup, the business layer often depends directly on the data access layer. In hexagonal architecture, the application layer depends only on a *port it owns* — the data access adapter depends on the application layer, not the other way around. This is the **Dependency Inversion Principle** applied at an architectural scale, and it's what makes the core testable and swappable in a way layered architecture usually isn't.

This overview sets up the next blog — how these ports and adapters actually get organized into files, folders, and a wired-together application, continuing with the `Order` example.

## Glossary

The DDD building blocks referenced throughout this article, each illustrated with the same `Order` example.

### Entities

*Have identity, not just data.*
An `Order` is an entity. Two orders with identical items and prices are still different orders — each has its own `orderId`, and that identity is what you track as the order moves from `Placed` → `Shipped` → `Delivered`.

### Value Objects

*Defined by their data, not identity.*
`Money(amount: 499, currency: "INR")` is a value object. Two `Money` instances with the same amount and currency are interchangeable — there's no "which one" question, unlike with the `Order`. `Address` is another — two identical addresses are just... the same address.

### Aggregates

*A consistency boundary around related objects.*
An `Order` isn't just the order row — it's the order *plus* its `LineItems`. You can't have a `LineItem` with a negative quantity, or an `Order` whose total doesn't match the sum of its items. The `Order` and its `LineItems` together form one aggregate, because that invariant has to hold across both.

### Aggregate Root

*The single door into the aggregate.*
`Order` itself is the root. Code never reaches into `order.lineItems` and mutates a line item directly — it calls `order.addItem(product, quantity)`, and the `Order` is responsible for keeping its own invariants intact (e.g., rejecting a zero-quantity item).

### Domain Events

*A record of something that happened.*
When the order is successfully placed, the domain raises `OrderPlaced(orderId, placedAt)`. Nothing forces whoever reacts to this (sending a confirmation email, notifying the warehouse) to be coupled to the checkout code that triggered it.

### Repositories

*An interface for retrieving/storing aggregates, hiding how.*
`OrderRepository` with methods like `save(order)` and `findById(orderId)` — the checkout use case just asks for an order and gets one back. It has no idea whether that order came from Postgres, a cache, or an in-memory list in a test.

### Domain Services

*Logic that doesn't belong to one entity.*
Calculating shipping cost might depend on both the `Order` and a `ShippingPolicy` that isn't naturally "owned" by either — that calculation lives in a domain service like `ShippingCostCalculator`, rather than being forced awkwardly into the `Order` entity.

### Application Layer (Use Cases)

*Orchestrates a use case, no business rules of its own.*
`PlaceOrderUseCase` is the thing a controller actually calls. It fetches the cart, builds the `Order` aggregate, calls `order.place()`, saves it via `OrderRepository`, and publishes `OrderPlaced`. Notice it doesn't decide *whether* the order is valid — the `Order` entity does that. It just coordinates the steps.

### Bounded Context

*The same word can mean different things in different contexts.*
"Customer" in the **Checkout** context just needs a shipping address and payment method. "Customer" in the **Support** context needs a ticket history and account tier. Same word, two different models — and that's fine, because each lives in its own bounded context.

### Ubiquitous Language

*One vocabulary, used everywhere.*
If the business says "Place an Order" (not "create a transaction record"), the use case is called `PlaceOrderUseCase`, not `CreateTransactionHandler`. The word used in a planning meeting should be the word you find in the code.
