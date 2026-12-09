## D1: Package structure

**Choice:** Single new `pages-auth` package containing all primitives, controllers, types, and composed pages
**Alternatives:**
- Two new packages (mirror mosaic split) — adds build/dependency overhead for no isolation benefit given the login-page is 72 lines and depends entirely on connection-manager
- Into existing pages-ui — mixes dev-only and production auth in one package
**Rationale:** One dependency to get everything. The login-page package in mosaic existed for deployment context separation that doesn't apply in pages (pages-auth is always a library, never independently deployed).
**Trade-offs:** Consumers who only want types must pull in the Lit dependency. Acceptable — the types are tiny and Lit is already ubiquitous in pages consumers.
**Sources:** mosaic components/connection-manager, components/login-page, issue #790
**Exploration:** quick
**Status:** captured

## D2: Type ownership

**Choice:** Auth data types (ServiceConnection, ProviderBrand, WebAuthnCredential, ConsentRequest, AuthenticatorTransport) co-located in pages-auth
**Alternatives:**
- In pages-runtime — creates circular feel since components import types from a different package
- Separate pages-auth-types package — adds a package for 45 lines of type definitions
**Rationale:** Self-contained package. Consumers import types and components from the same place. The types exist to serve the components.
**Trade-offs:** Code that needs only the types (e.g., a backend adapter) also gets the component dependency. Minimal cost.
**Sources:** mosaic-core types/connection.ts, types/credential.ts, types/identity.ts
**Exploration:** quick
**Status:** captured

## D3: Tag prefix

**Choice:** `pages-` prefix — pages-connect-button, pages-passkey-row, pages-login-page, etc.
**Alternatives:**
- casehub- prefix — brand-neutral but inconsistent with every other pages package
- Keep mosaic- prefix — avoids breaking consumers but confusing long-term
**Rationale:** Consistent with all other pages packages. Clean break. Alpha maturity with no external consumers outside CaseHub org.
**Trade-offs:** Breaking change for any mosaic consumer currently using these tags. Mitigated by Alpha status and clean delete from mosaic.
**Sources:** pages package naming conventions, mosaic consumer guide (Alpha maturity)
**Exploration:** quick
**Status:** captured

## D4: Mosaic removal

**Choice:** Clean delete — remove connection-manager and login-page packages from mosaic entirely
**Alternatives:**
- Re-export shims for one release — more work for a temporary bridge
- Defer mosaic cleanup — leaves duplication, separate issue coordination
**Rationale:** Alpha maturity, no external consumers. Clean cut avoids carrying dead code.
**Trade-offs:** Any mosaic consumer must update imports immediately. Acceptable given org-only consumers.
**Sources:** Issue #790 ("nothing stays in mosaic"), mosaic consumer guide maturity table
**Exploration:** quick
**Status:** captured

## D5: Dev-auth relationship

**Choice:** Coexist with separate concerns — pages-auth is production auth UI, dev-auth-gate stays in pages-ui as dev/test convenience
**Alternatives:**
- Move dev-auth into pages-auth — mixes dev tooling with production components
- Replace dev-auth — loses the zero-config dev experience
**Rationale:** Different purposes, different consumers, different environments. SiteOptions can gain an `auth` config alongside existing `devAuth`. Unification considered out of scope for now.
**Trade-offs:** Two auth systems in pages. Acceptable — they serve different purposes and environments.
**Sources:** pages-ui/src/auth/dev-auth-gate.ts, pages-runtime/src/dev-auth.ts, ARC42STORIES.MD boundary
**Exploration:** quick
**Status:** captured

## D6: Provider scope

**Choice:** Migrate existing 4 brands (Google, GitHub, Slack, Discord) + add Apple brand entry
**Alternatives:**
- Migrate as-is only — defers Apple to separate issue
- Align with platform backends only — removes Slack/Discord brands, tighter but more restrictive
**Rationale:** The brand registry is UI metadata (icon, color, name) — it doesn't require a backend provider to exist. Apple's addition is trivial. Apple trademark notice means shipping via JS SDK integration or app-registered icon.
**Trade-offs:** Slack/Discord brands exist without platform provider implementations. Acceptable — the registry is extensible and the brand entries enable future providers.
**Sources:** mosaic ProviderBrandRegistry, platform AuthenticationProvider implementations, TRADEMARK-NOTICE.md
**Exploration:** quick
**Status:** captured

## D7: Internal architecture

**Choice:** Mirror mosaic's three-layer structure (types → controllers → primitives → composed pages)
**Alternatives:**
- Flat by feature (oauth/, passkey/, connection/, login/) — better discoverability by domain but breaks natural dependency flow
- Completely flat — 15 files, simple but loses visual grouping
**Rationale:** The mosaic architecture is proven and well-tested. This is a migration, not a redesign. Minimal diff reduces risk. Each layer is individually importable from the barrel export.
**Trade-offs:** Preserving mosaic's structure means inheriting any limitations of that design. Acceptable — the design is clean.
**Sources:** mosaic connection-manager src/ structure, mosaic contributor-guide.md three-layer architecture
**Exploration:** quick
**Status:** captured
