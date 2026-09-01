An independently modernized build of Microsoft's [dotnet/eShop](https://github.com/dotnet/eShop) reference app — a .NET Aspire microservices e-commerce platform — added **one file at a time**, each evaluated and upgraded against actual current-latest versions, not copied over wholesale.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, `docs/architecturedesign.md`, the commit that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/eshop-full#readme) and [`todo.md`](https://github.com/Terrence721/eshop-full/blob/main/todo.md) in the main repo.

**Status: early, but moving.** `src/Shared/`, `EventBus`, `EventBusRabbitMQ`, `eShop.ServiceDefaults`, `IntegrationEventLogEF`, and `Identity.API` are added and reviewed — all five also have complete test coverage now, 174 tests total, see [Testing](./⭐-Testing). `Identity.WebApp` (React, replacing Duende's Quickstart Razor UI) has its `Home` and `Account` areas both fully done — router wired, verified end-to-end with a real browser doing full login/logout round trips, 6 real bugs found and fixed along the way. Its `Consent` area is in progress: a real routing bug (Duende's default didn't match this fork's actual route) found and fixed, its page built and functionally verified, but blocked on a newly-found bug in the dev-proxy affecting Duende's own redirect chain. The other 15 of 21 planned projects don't exist on disk yet. See [Architecture Overview](./⭐-Architecture-Overview) for the full target shape this repo is being built toward.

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
- [Identity.API](./⭐-Identity.API) — done: full source tree (`Models`/`Configuration`/`Data`/`Quickstart`/`Services`/`Program.cs`, 129 files) and `tests/Identity.API.UnitTests` (91 tests) both complete, Quickstart UI converted straight to a JSON API rather than added as Razor first
- Identity.WebApp — in progress: a pure Yarn/Vite/React workspace (no `.csproj`), replacing Duende's Quickstart Razor UI. `Home` and `Account` areas both done, verified end-to-end; `Consent` area in progress (routing bug found and fixed, blocked on a dev-proxy issue); `Device`/`Diagnostics`/`Grants` not started

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/5)
- [GitHub Milestones](https://github.com/Terrence721/eshop-full/milestones) — Foundation, Domain APIs, Background Workers, Web Frontends, Orchestration & Tests
- [Portfolio hub](https://terrence721.github.io/) — this project's card
- [Case study](https://terrence721.github.io/eshop-full/portfolio.html) — the numbered ledger of real bugs found and fixed, published but not linked from the portfolio hub's card by choice
