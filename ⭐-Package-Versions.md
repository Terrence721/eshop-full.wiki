Every one of ~50 central package pins in `Directory.Packages.props` was checked against its actual current-latest version — a web search, not an assumption — rather than copied from source. The notable deviations, not routine patch bumps:

- **`Duende.IdentityServer*` bumped 7.x → 8.x**, a deliberate major-version call with real breaking-change risk. The source's own `DuendeVersion` variable was unused (every package was hardcoded to `7.3.2` instead of referencing it) — wired up properly as part of the same pass. **Verified clean**: `Identity.API` (built against `Duende.IdentityServer 8.0.6`) ran standalone against a real Postgres instance, applied a real EF Core migration, seeded 10 users, and served a real request end-to-end — no breaking-change fallout found.
- **`IdentityModel` → `Duende.IdentityModel`, `7.0.0` → `8.1.0`.** Upstream `IdentityModel` is archived; `Duende.IdentityModel` is the maintained successor (still Apache-2.0). Any `using IdentityModel;` in code added later will need a namespace update.
- **`MediatR` pinned to `12.5.0`, a deliberate user decision** — MediatR v13+ moved to a dual RPL-1.5/commercial license (LuckyPenny Software, July 2025). `12.5.0` is the last MIT/Apache-2.0 release. Flagged for verification once `Ordering.API` lands, since it's pinned below the source's original version.
- **`Asp.Versioning.Http.Client` split onto its own `8.1.0`** — it diverged from the rest of the `Asp.Versioning.*` family's shared version variable; pinning it to that variable would have been wrong.
- **`Microsoft.VisualStudio.Web.CodeGeneration.Design`**: was stuck on a `.NET-8-RC`-era prerelease (`8.0.0-rc.1.23461.3`); a real stable `10.0.2` release exists now.

See [Architecture Overview](./⭐-Architecture-Overview) for which projects these packages actually gate.

## Recent patch upgrades (2026-10-24)

Applied and verified against a full `dotnet build eShop.slnx` (0 errors / 0 warnings) plus the WebApp production build:

- `AspireVersion` `13.6.3` → `13.6.4` (all `Aspire.*` pins)
- `Confluent.Kafka` `2.15.0` → `2.16.0`
- `Polly.Core` `8.7.0` → `8.8.0`
- `Scalar.AspNetCore` `2.17.1` → `2.18.3`
- Frontend: `dotenv` `18.0.7` → `18.0.9`, `vite` `8.3.4` → `8.3.5` (lockfile repaired)

Deliberately not bumped: `Asp.Versioning.*` (`10.2.3` / `Microsoft.OpenApi` 3.x) are not actually resolvable against the ASP.NET 10 stack, so they stay at `10.2.1` / `2.12.2`. No NuGet or npm vulnerabilities were found in the scan.

## ClientApp catalog images (2026-10-24)

Embedded all 101 catalog pictures and the catalog seed data into `ClientApp/Assets`, rewrote `CatalogMockService` to surface all 101 products, and added a cached `StringToImageConverter` (avares/HTTP) so the template and detail modal render them on desktop, browser, and Android.

## ClientApp catalog filters (2026-10-24)

Added type/brand filter bars to the Avalonia CatalogView, wired to the existing Select/Apply/Clear logic, with client-side filtering across all 101 products. Verified on desktop, browser, and Android.

## Dead-code cleanup (2026-10-24)

Removed unused `Campaign`/`CampaignItem`/`CampaignRoot`, `PermissionStatus`, `TabParameter`, and `LogoutParameter` (plus `FixCampaignItemPictureUri`) after confirming they had zero runtime references. Full suite stays at 650/650 passing.
