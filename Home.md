An independently modernized build of Microsoft's [dotnet/eShop](https://github.com/dotnet/eShop) reference app — a .NET Aspire microservices e-commerce platform — added **one file at a time**, each evaluated and upgraded against actual current-latest versions, not copied over wholesale.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, `docs/architecturedesign.md`, the commit that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/eshop-full#readme) and [`todo.md`](https://github.com/Terrence721/eshop-full/blob/main/todo.md) in the main repo.

**Status: early, but moving.** `src/Shared/`, `EventBus`, `EventBusRabbitMQ`, and `eShop.ServiceDefaults` are added and reviewed; `IntegrationEventLogEF` is in progress; the other 16 of 20 planned projects don't exist on disk yet. `eShop.ServiceDefaults`, `EventBus`, and `EventBusRabbitMQ` also have complete test coverage now (33, 16, and 17 passing tests respectively) — see [Testing](./⭐-Testing). See [Architecture Overview](./⭐-Architecture-Overview) for the full target shape this repo is being built toward.

## Foundation

- [Architecture Overview](./⭐-Architecture-Overview) — why this is microservices and not a monolith, the full 20-project target layout, what's real today
- [SDK and Build Config](./⭐-SDK-and-Build-Config) — `global.json`, `Directory.Build.props`, the preview-to-stable moves
- [Package Versions](./⭐-Package-Versions) — ~50 central package pins, individually researched, not copied
- [CI and Tooling](./⭐-CI-and-Tooling) — what got excluded as Microsoft-internal, and the CI policy behind why every workflow is green today
- [Testing](./⭐-Testing) — MSTest on .NET's newer Microsoft.Testing.Platform runner, testing per-project as it's added rather than as one batch at the end

## Projects

- [Shared](./⭐-Shared) — the two linked-source files, and why their "obvious" quirks are load-bearing
- [EventBus](./⭐-EventBus) — done: all 8 source files added and reviewed
- [EventBusRabbitMQ](./⭐-EventBusRabbitMQ) — done: two real bugs found and fixed, split into a Decorator chain
- [eShop.ServiceDefaults](./⭐-eShop.ServiceDefaults) — done: all 7 source files reviewed, several real fixes (a disabled JWT audience check, a hidden order-dependency, dead code)
- [IntegrationEventLogEF](./⭐-IntegrationEventLogEF) — in progress: 5 of 7 source files added

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/5)
- [Portfolio hub](https://terrence721.github.io/) — listed as an in-progress 5th card until a real case-study page exists
