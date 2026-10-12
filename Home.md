An independently modernized build of Microsoft's [dotnet/eShop](https://github.com/dotnet/eShop) reference app — a .NET Aspire microservices e-commerce platform — added **one file at a time**, each evaluated and upgraded against actual current-latest versions, not copied over wholesale.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, `docs/architecturedesign.md`, the commit that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/eshop-full#readme) and [`todo.md`](https://github.com/Terrence721/eshop-full/blob/main/todo.md) in the main repo.

**Status: 15 of 21 planned projects done.** Every foundation project, every domain API (`Identity.API`, `Catalog.API`, `Basket.API`, `Ordering.Domain`/`.Infrastructure`/`.API`, `Webhooks.API`), `WebhookClient` (backend + its React frontend), and `Identity.WebApp` are all added and reviewed — 401 tests total across the repo (231 .NET + 170 frontend, see [Testing](./⭐-Testing)). Dedicated `.UnitTests` backend coverage is complete for the foundation layer, `Identity.API`, and `Catalog.API`; `Basket.API`, the three `Ordering.*` projects, `Webhooks.API`, and `WebhookClient`'s backend don't have their own `.UnitTests` project yet — a real, acknowledged gap being closed project by project, not silently left unmentioned. `WebApp`, `WebBFF`, `ClientApp`, `OrderProcessor`, `PaymentProcessor`, and `eShop.AppHost` (deliberately last — it references everything else) are the 6 still to come. See [Architecture Overview](./⭐-Architecture-Overview) for the full target shape this repo is being built toward.

## Foundation

- [Architecture Overview](./⭐-Architecture-Overview) — why this is microservices and not a monolith, the full 21-project target layout, what's real today
- [SDK and Build Config](./⭐-SDK-and-Build-Config) — `global.json`, `Directory.Build.props`, the preview-to-stable moves
- [Package Versions](./⭐-Package-Versions) — ~50 central package pins, individually researched, not copied
- [CI and Tooling](./⭐-CI-and-Tooling) — what got excluded as Microsoft-internal, and the CI policy behind why every workflow is green today
- [Testing](./⭐-Testing) — MSTest on .NET's newer Microsoft.Testing.Platform runner, testing per-project as it's added rather than as one batch at the end

## Projects

- [Shared](./⭐-Shared) — the two linked-source files, and why their "obvious" quirks are load-bearing
- [EventBus](./⭐-EventBus) — done: all 8 source files added and reviewed
- [EventBusRabbitMQ](./⭐-EventBusRabbitMQ) — done: two real bugs found and fixed, split into a Decorator chain
- [eShop.ServiceDefaults](./⭐-eShop.ServiceDefaults) — done: all 7 source files reviewed, several real fixes (a disabled JWT audience check, a hidden order-dependency, dead code)
- [IntegrationEventLogEF](./⭐-IntegrationEventLogEF) — done: all 7 source files reviewed, a silent event-type-collision bug found and fixed
- [Identity.API](./⭐-Identity.API) — done: full source tree (`Models`/`Configuration`/`Data`/`Quickstart`/`Services`/`Program.cs`, 129 files) and `tests/Identity.API.UnitTests` (101 tests) both complete, Quickstart UI converted straight to a JSON API rather than added as Razor first
- [Identity.WebApp](./⭐-Identity.WebApp) — done: a pure Yarn/Vite/React workspace (no `.csproj`), replacing Duende's Quickstart Razor UI. All six areas complete, router wired, verified end-to-end. A real dev-proxy `Host`-header bug found and fixed along the way. 118 tests (Vitest + React Testing Library), wired into CI
- [Catalog.API](./⭐-Catalog.API) — done: real v1/v2 API surface, AI embedding-based semantic search, pagination/filtering. 45 tests, including a real upstream validation bug found and documented (`UpdateItemV1`'s id check is dead code)
- [Basket.API](./⭐-Basket.API) — done: Redis-backed ephemeral cart, pure gRPC plus a genuinely new gRPC-Web endpoint. Two named Kestrel endpoints (HTTP/2 native, HTTP/1.1 Web) since Kestrel can't multiplex both on one port without TLS — proved both failure modes directly before picking that fix
- [Ordering.Domain](./⭐-Ordering.Domain) — done: the domain model — two aggregates (`Order`, `Buyer`), 7 domain events, a shared `SeedWork` kit
- [Ordering.Infrastructure](./⭐-Ordering.Infrastructure) — done: EF Core persistence for the order aggregate, a real Repository layer unlike `Catalog.API`'s deliberate no-repository call
- [Ordering.API](./⭐-Ordering.API) — done: MediatR CQRS with a 3-stage pipeline behavior chain (`Logging` → `Validator` → `Transaction`), the same Decorator shape `EventBusRabbitMQ`'s split already established
- [Webhooks.API](./⭐-Webhooks.API) — done: outbound webhook notifications, confirmed textbook Observer pattern over HTTP. A real no-op upstream event handler and dead exception class found and kept, documented not silently fixed
- [WebhookClient](./⭐-WebhookClient) — done: the backend half — BFF-style (httpOnly session cookie), Server-Sent Events pushing live received-webhook updates
- [WebhookClient.WebApp](./⭐-WebhookClient.WebApp) — done: the React/Vite frontend half (upstream: Blazor Web App). 52 tests, full coverage from the first commit

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/5)
- [GitHub Milestones](https://github.com/Terrence721/eshop-full/milestones) — Foundation, Domain APIs, Background Workers, Web Frontends, Orchestration & Tests
- [Portfolio hub](https://terrence721.github.io/) — this project's card
- [Case study](https://terrence721.github.io/eshop-full/portfolio.html) — the numbered ledger of real bugs found and fixed, published but not linked from the portfolio hub's card by choice
