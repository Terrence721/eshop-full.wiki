An independently modernized build of Microsoft's [dotnet/eShop](https://github.com/dotnet/eShop) reference app — a .NET Aspire microservices e-commerce platform — added **one file at a time**, each evaluated and upgraded against actual current-latest versions, not copied over wholesale.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, `docs/architecturedesign.md`, the commit that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/eshop-full#readme) and [`todo.md`](https://github.com/Terrence721/eshop-full/blob/main/todo.md) in the main repo.

**Status: early, but moving.** `src/Shared/`, `EventBus`, `EventBusRabbitMQ`, `eShop.ServiceDefaults`, `IntegrationEventLogEF`, and `Identity.API` are added and reviewed — all five also have complete test coverage now, 186 .NET tests total, see [Testing](./⭐-Testing). `Identity.WebApp` (React, replacing Duende's Quickstart Razor UI) is now **fully done** — all six areas (`Home`, `Account`, `Consent`, `Diagnostics`, `Grants`, `Device`) complete, router wired, verified end-to-end against a real running `Identity.API` and Vite dev server, including a full device-flow round trip against a temporary scratch client. A real bug found along the way, in the dev tooling itself: Vite's dev-server proxy wasn't preserving the original `Host` header on requests to `Identity.API`, which broke every Duende-triggered top-level browser redirect (login's cookie-auth challenge, consent's authorization flow, logout's `/connect/endsession`) — fixed with a `proxyReq` hook in `vite.config.ts` forcing the `Host` header back to the original. It also has its own automated test suite now — Vitest 4.1.11 (deliberately not `5.0.0`, quarantined by Yarn as a just-published release) + React Testing Library + jsdom, 118 tests covering all `api/*.ts` clients, the shared `ScopeSelection`/`ScopeConsentForm` components, key `lib` utilities, and the `Home`/`Login` pages (more page coverage still in progress), wired into CI — 304 tests total across the repo. 6 of 21 planned projects are now fully done, with `Catalog.API` now in progress as the 7th. See [Architecture Overview](./⭐-Architecture-Overview) for the full target shape this repo is being built toward.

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
- Identity.WebApp — done: a pure Yarn/Vite/React workspace (no `.csproj`), replacing Duende's Quickstart Razor UI. All six areas (`Home`, `Account`, `Consent`, `Diagnostics`, `Grants`, `Device`) complete, router wired, verified end-to-end against a real running `Identity.API` and Vite dev server. A real dev-proxy `Host`-header bug found and fixed along the way — it broke every Duende-triggered browser redirect. Now has its own test suite too: Vitest + React Testing Library, 118 tests, wired into CI
- Catalog.API — in progress: the entire domain-logic layer is now on disk — `Model/`, `Infrastructure/` (including a DB seeder, `CatalogContextSeed.cs`), `IntegrationEvents/` (all 7 event DTOs, both real event handlers, `ICatalogIntegrationEventService`/`CatalogIntegrationEventService`), `Services/` (`ICatalogAI`/`CatalogAI` for AI-backed semantic search embeddings), and the real API surface `Apis/CatalogApi.cs` (422 lines, v1 and v2 endpoints side by side). Still just a placeholder: `Program.cs` has no real startup wiring yet — no DB context registration, no RabbitMQ subscriptions, no endpoint mapping calling the new API surface — and the real `AddApplicationServices` wiring (`Extensions.cs`/`HostEnvironmentExtensions.cs`) doesn't exist yet, so it doesn't compile into a runnable service

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/5)
- [GitHub Milestones](https://github.com/Terrence721/eshop-full/milestones) — Foundation, Domain APIs, Background Workers, Web Frontends, Orchestration & Tests
- [Portfolio hub](https://terrence721.github.io/) — this project's card
- [Case study](https://terrence721.github.io/eshop-full/portfolio.html) — the numbered ledger of real bugs found and fixed, published but not linked from the portfolio hub's card by choice
