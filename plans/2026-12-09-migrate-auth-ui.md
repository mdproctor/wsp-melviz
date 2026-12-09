# Migrate Auth UI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** docs/specs/issue-790-migrate-auth-ui/2026-12-09-migrate-auth-ui-design.md
**Focal issue:** #790 — migrate auth UI from mosaic to pages
**Issue group:** #790

**Goal:** Create `@casehubio/pages-auth` package by migrating all auth
UI components from casehub-mosaic, then cleanly removing them from mosaic.

**Architecture:** Port mosaic's three-layer auth UI (types → controllers →
primitives → composed pages) into a single new pages package. Rename all
tags from `mosaic-*` to `pages-*`, rename topic namespace from
`ConnectionManagerTopics` to `AuthTopics`, add Apple to the brand
registry. Wire into pages gallery. Clean delete from mosaic.

**Tech Stack:** TypeScript, Lit 3, vitest, jsdom, pages-data
(`emitPagesEvent`), pages-primitives

## Global Constraints

- Tag prefix: `pages-` for all web components
- Class prefix: `Pages` for web component classes (controllers keep original names)
- Topics: `AuthTopics` (renamed from `ConnectionManagerTopics`), topic string values unchanged
- Types co-located in `pages-auth/src/types/` (not a separate package)
- Dependencies: `lit ^3.0.0`, `@casehubio/pages-data`, `@casehubio/pages-primitives` (match existing pages packages)
- Dev dependencies: `@casehubio/pages-tsconfig` (workspace), `@open-wc/testing ^4.0.0`, `jsdom ^25.0.0`, `vitest ^3.2.1`, `typescript ~5.8.0`
- Test pattern: vitest + jsdom, `document.createElement`, set properties, assert shadow DOM + event emission
- No fetch logic inside components — pure-view pattern preserved

---

## Batch 1: Package Foundation — types, topics, controllers

After this batch: `pages-auth` package exists with types, topics, and
controllers. All controller tests pass. No web components yet.

### Task 1: Package scaffold + types + topics

**Files:**
- Create: `packages/pages-auth/package.json`
- Create: `packages/pages-auth/tsconfig.json`
- Create: `packages/pages-auth/tsconfig.build.json`
- Create: `packages/pages-auth/vitest.config.ts`
- Create: `packages/pages-auth/src/types/connection.ts`
- Create: `packages/pages-auth/src/types/credential.ts`
- Create: `packages/pages-auth/src/types/brand.ts`
- Create: `packages/pages-auth/src/types/index.ts`
- Create: `packages/pages-auth/src/topics.ts`

**Interfaces:**
- Produces: `ServiceConnection`, `ServiceConnectionStatus`, `ConsentRequest` (from `types/connection.ts`)
- Produces: `WebAuthnCredential`, `AuthenticatorTransport` (from `types/credential.ts`)
- Produces: `ProviderBrand` (from `types/brand.ts`)
- Produces: `AuthTopics` constant (from `topics.ts`)

- [ ] **Step 1: Create package.json**

```json
{
  "name": "@casehubio/pages-auth",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "clean": "rimraf dist"
  },
  "dependencies": {
    "@casehubio/pages-data": "workspace:*",
    "@casehubio/pages-primitives": "workspace:*",
    "lit": "^3.0.0"
  },
  "devDependencies": {
    "@casehubio/pages-tsconfig": "workspace:*",
    "@open-wc/testing": "^4.0.0",
    "jsdom": "^25.0.0",
    "rimraf": "^6.1.0",
    "typescript": "~5.8.0",
    "vitest": "^3.2.1"
  },
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  },
  "files": [
    "dist",
    "package.json"
  ]
}
```

- [ ] **Step 2: Create tsconfig.json**

```json
{
  "extends": "@casehubio/pages-tsconfig/tsconfig.json",
  "compilerOptions": {
    "outDir": ".typecheck",
    "emitDeclarationOnly": true,
    "experimentalDecorators": true,
    "useDefineForClassFields": false
  },
  "include": ["src"],
  "references": []
}
```

- [ ] **Step 3: Create tsconfig.build.json**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "dist",
    "emitDeclarationOnly": false,
    "composite": false
  },
  "exclude": ["src/**/*.test.ts"]
}
```

- [ ] **Step 4: Create vitest.config.ts**

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    include: ['src/**/*.test.ts'],
  },
});
```

- [ ] **Step 5: Create types — connection.ts, credential.ts, brand.ts, index.ts**

`src/types/connection.ts` — verbatim from mosaic-core:
```typescript
export type ServiceConnectionStatus = 'CONNECTED' | 'PARTIAL' | 'DISCONNECTED';

export interface ServiceConnection {
  readonly provider: string;
  readonly status: ServiceConnectionStatus;
  readonly grantedScopes: readonly string[];
  readonly missingScopes: readonly string[];
  readonly connectedAt: string | null;
}

export interface ConsentRequest {
  readonly authorizationUrl: string;
  readonly provider: string;
  readonly requestedScopes: readonly string[];
  readonly state: string;
}
```

`src/types/credential.ts` — verbatim from mosaic-core:
```typescript
export type AuthenticatorTransport = 'usb' | 'ble' | 'nfc' | 'internal' | 'hybrid';

export interface WebAuthnCredential {
  readonly credentialId: string;
  readonly displayName: string;
  readonly transports: readonly AuthenticatorTransport[];
  readonly discoverable: boolean;
  readonly createdAt: string;
  readonly lastUsedAt: string | null;
}
```

`src/types/brand.ts` — extracted from mosaic-core ProviderBrand:
```typescript
export interface ProviderBrand {
  readonly providerId: string;
  readonly displayName: string;
  readonly icon: string;
  readonly brandColor: string;
}
```

`src/types/index.ts` — barrel:
```typescript
export type { ServiceConnectionStatus, ServiceConnection, ConsentRequest } from './connection.js';
export type { AuthenticatorTransport, WebAuthnCredential } from './credential.js';
export type { ProviderBrand } from './brand.js';
```

- [ ] **Step 6: Create topics.ts**

Rename `ConnectionManagerTopics` → `AuthTopics`. Keep topic string
values unchanged (consumers may already listen on these strings):
```typescript
export const AuthTopics = {
  CONNECT: 'connection.connect',
  DISCONNECT: 'connection.disconnect',
  CONSENT: 'connection.consent',
  OAUTH_COMPLETE: 'oauth.complete',
  OAUTH_ERROR: 'oauth.error',
  PASSKEY_REGISTER_REQUEST: 'passkey.register-request',
  PASSKEY_REGISTERED: 'passkey.registered',
  PASSKEY_REGISTER_ERROR: 'passkey.register-error',
  PASSKEY_AUTHENTICATE_REQUEST: 'passkey.authenticate-request',
  PASSKEY_AUTHENTICATED: 'passkey.authenticated',
  PASSKEY_AUTHENTICATE_ERROR: 'passkey.authenticate-error',
  PASSKEY_REVOKE: 'passkey.revoke',
} as const;
```

- [ ] **Step 7: Run typecheck**

Run: `yarn --cwd packages/pages-auth typecheck`
Expected: PASS (types-only, no implementation to fail)

- [ ] **Step 8: Commit**

```bash
git add packages/pages-auth/
git commit -m "feat(pages-auth): scaffold package with types and topics Refs #790"
```

### Task 2: Controllers — OAuthFlowController + ProviderBrandRegistry

**Files:**
- Create: `packages/pages-auth/src/controllers/oauth-flow-controller.ts`
- Create: `packages/pages-auth/src/controllers/oauth-flow-controller.test.ts`
- Create: `packages/pages-auth/src/controllers/provider-brand-registry.ts`
- Create: `packages/pages-auth/src/controllers/provider-brand-registry.test.ts`

**Interfaces:**
- Consumes: `ProviderBrand` from `../types/brand.js`
- Produces: `OAuthFlowController`, `OAuthFlowOptions`, `OAuthFlowResult` (from `oauth-flow-controller.ts`)
- Produces: `ProviderBrandRegistry`, `defaultBrandRegistry` (from `provider-brand-registry.ts`)

- [ ] **Step 1: Write OAuthFlowController tests**

Port from mosaic `oauth-flow-controller.test.ts`. Key changes:
- Import from `./oauth-flow-controller.js` (local, not `@casehubio/mosaic-connection-manager`)

7 tests: popup open, origin rejection, state rejection, popup blocked,
redirect return null, cleanup on double-start, popup closed rejection.

Source reference: `/Users/mdproctor/claude/casehub/casehub-mosaic/components/connection-manager/src/controllers/oauth-flow-controller.test.ts`

- [ ] **Step 2: Run tests to verify they fail**

Run: `yarn --cwd packages/pages-auth vitest run src/controllers/oauth-flow-controller.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Port OAuthFlowController**

Port from mosaic. No import changes needed — this class has no
mosaic-specific imports (uses only DOM APIs: `window.open`,
`postMessage`, `sessionStorage`).

Source reference: `/Users/mdproctor/claude/casehub/casehub-mosaic/components/connection-manager/src/controllers/oauth-flow-controller.ts`

- [ ] **Step 4: Run tests to verify they pass**

Run: `yarn --cwd packages/pages-auth vitest run src/controllers/oauth-flow-controller.test.ts`
Expected: PASS (7 tests)

- [ ] **Step 5: Write ProviderBrandRegistry tests**

Port from mosaic `provider-brand-registry.test.ts`. Key changes:
- Import from `./provider-brand-registry.js`
- Add test for Apple brand entry (5th built-in)

8 tests (7 ported + 1 new): default has google/github/slack/discord/apple,
null for unknown, custom registration, override built-in, apple has
display name and color but empty icon string.

- [ ] **Step 6: Run tests to verify they fail**

Run: `yarn --cwd packages/pages-auth vitest run src/controllers/provider-brand-registry.test.ts`
Expected: FAIL — module not found

- [ ] **Step 7: Port ProviderBrandRegistry + add Apple**

Port from mosaic. Changes:
- Import `ProviderBrand` from `../types/brand.js` (was `@casehubio/mosaic-core`)
- Add Apple brand entry: `{ providerId: 'apple', displayName: 'Apple', icon: '', brandColor: '#000000' }`
  (empty icon per Apple trademark — apps use Apple's JS SDK or register their own)

Source reference: `/Users/mdproctor/claude/casehub/casehub-mosaic/components/connection-manager/src/controllers/provider-brand-registry.ts`

- [ ] **Step 8: Run tests to verify they pass**

Run: `yarn --cwd packages/pages-auth vitest run src/controllers/provider-brand-registry.test.ts`
Expected: PASS (8 tests)

- [ ] **Step 9: Commit**

```bash
git add packages/pages-auth/src/controllers/
git commit -m "feat(pages-auth): port OAuthFlowController and ProviderBrandRegistry Refs #790"
```

---

## Batch 2: Components — primitives + composed pages + barrel

After this batch: all 8 web components work with tests passing.
Package is fully functional and importable.

### Task 3: Primitives — all 6 web components

**Files:**
- Create: `packages/pages-auth/src/primitives/connect-button.ts`
- Create: `packages/pages-auth/src/primitives/connect-button.test.ts`
- Create: `packages/pages-auth/src/primitives/provider-status-row.ts`
- Create: `packages/pages-auth/src/primitives/provider-status-row.test.ts`
- Create: `packages/pages-auth/src/primitives/scope-list.ts`
- Create: `packages/pages-auth/src/primitives/scope-list.test.ts`
- Create: `packages/pages-auth/src/primitives/passkey-row.ts`
- Create: `packages/pages-auth/src/primitives/passkey-row.test.ts`
- Create: `packages/pages-auth/src/primitives/passkey-register-button.ts`
- Create: `packages/pages-auth/src/primitives/passkey-register-button.test.ts`
- Create: `packages/pages-auth/src/primitives/passkey-authenticate-button.ts`
- Create: `packages/pages-auth/src/primitives/passkey-authenticate-button.test.ts`

**Interfaces:**
- Consumes: `AuthTopics` from `../topics.js`
- Consumes: `ProviderBrand` from `../types/brand.js`
- Consumes: `ServiceConnection`, `ServiceConnectionStatus` from `../types/connection.js`
- Consumes: `WebAuthnCredential`, `AuthenticatorTransport` from `../types/credential.js`
- Consumes: `ProviderBrandRegistry`, `defaultBrandRegistry` from `../controllers/provider-brand-registry.js`
- Consumes: `OAuthFlowController` from `../controllers/oauth-flow-controller.js`
- Consumes: `emitPagesEvent` from `@casehubio/pages-data`
- Produces: `PagesConnectButton` (`<pages-connect-button>`)
- Produces: `PagesProviderStatusRow` (`<pages-provider-status-row>`)
- Produces: `PagesScopeList` (`<pages-scope-list>`)
- Produces: `PagesPasskeyRow` (`<pages-passkey-row>`)
- Produces: `PagesPasskeyRegister` (`<pages-passkey-register>`)
- Produces: `PagesPasskeyAuthenticate` (`<pages-passkey-authenticate>`)

The 6 primitives follow an identical migration pattern. For each file:

**Migration transform (applied to every primitive):**
1. `@customElement('mosaic-*')` → `@customElement('pages-*')`
2. Class name: `ConnectButton` → `PagesConnectButton`, etc.
3. `import { ... } from '@casehubio/mosaic-core'` → `import { ... } from '../types/connection.js'` (or `credential.js` / `brand.js`)
4. `import { ConnectionManagerTopics } from '../topics.js'` → `import { AuthTopics } from '../topics.js'`
5. All references to `ConnectionManagerTopics.X` → `AuthTopics.X`

**Migration transform (applied to every test):**
1. `document.createElement('mosaic-*')` → `document.createElement('pages-*')`
2. Import from local path, not `@casehubio/mosaic-connection-manager`
3. Class name references updated

- [ ] **Step 1: Write all 6 primitive test files**

Port tests from mosaic. Apply test migration transform above.

Source references:
- `casehub-mosaic/components/connection-manager/src/primitives/connect-button.test.ts` (87 lines, 9 tests)
- `casehub-mosaic/components/connection-manager/src/primitives/provider-status-row.test.ts` (159 lines, 13 tests)
- `casehub-mosaic/components/connection-manager/src/primitives/scope-list.test.ts` (50 lines, 4 tests)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-row.test.ts` (65 lines, 6 tests)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-register-button.test.ts` (61 lines, 6 tests)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-authenticate-button.test.ts` (54 lines, 5 tests)

- [ ] **Step 2: Run tests to verify they fail**

Run: `yarn --cwd packages/pages-auth vitest run src/primitives/`
Expected: FAIL — modules not found

- [ ] **Step 3: Port all 6 primitives**

Apply source migration transform to each file.

Source references:
- `casehub-mosaic/components/connection-manager/src/primitives/connect-button.ts` (102 lines)
- `casehub-mosaic/components/connection-manager/src/primitives/provider-status-row.ts` (160 lines)
- `casehub-mosaic/components/connection-manager/src/primitives/scope-list.ts` (49 lines)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-row.ts` (107 lines)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-register-button.ts` (70 lines)
- `casehub-mosaic/components/connection-manager/src/primitives/passkey-authenticate-button.ts` (70 lines)

- [ ] **Step 4: Run tests to verify they pass**

Run: `yarn --cwd packages/pages-auth vitest run src/primitives/`
Expected: PASS (43 tests across 6 files)

- [ ] **Step 5: Commit**

```bash
git add packages/pages-auth/src/primitives/
git commit -m "feat(pages-auth): port all 6 auth primitives with tests Refs #790"
```

### Task 4: Composed pages + barrel export

**Files:**
- Create: `packages/pages-auth/src/pages/connection-management.ts`
- Create: `packages/pages-auth/src/pages/connection-management.test.ts`
- Create: `packages/pages-auth/src/pages/login-page.ts`
- Create: `packages/pages-auth/src/pages/login-page.test.ts`
- Create: `packages/pages-auth/src/index.ts`

**Interfaces:**
- Consumes: all primitives from Task 3
- Consumes: types from Task 1
- Produces: `PagesConnectionManagement` (`<pages-connection-management>`)
- Produces: `PagesLoginPage` (`<pages-login-page>`)
- Produces: barrel export of entire package

- [ ] **Step 1: Write composed page tests**

Port from mosaic. Changes:
- `document.createElement('mosaic-connection-management')` → `document.createElement('pages-connection-management')`
- `document.createElement('mosaic-login-page')` → `document.createElement('pages-login-page')`
- Inner component tag assertions: `mosaic-provider-status-row` → `pages-provider-status-row`, etc.
- Import from local paths

Source references:
- `casehub-mosaic/components/connection-manager/src/connection-management-page.test.ts` (71 lines, 6 tests)
- `casehub-mosaic/components/login-page/src/login-page.test.ts` (91 lines, 9 tests)

- [ ] **Step 2: Run tests to verify they fail**

Run: `yarn --cwd packages/pages-auth vitest run src/pages/`
Expected: FAIL — modules not found

- [ ] **Step 3: Port connection-management page**

Port from mosaic `connection-management-page.ts`. Changes:
- `@customElement('mosaic-connection-management')` → `@customElement('pages-connection-management')`
- Class: `ConnectionManagementPage` → `PagesConnectionManagement`
- Inner tag references in template: `mosaic-provider-status-row` → `pages-provider-status-row`, `mosaic-passkey-row` → `pages-passkey-row`, `mosaic-passkey-register` → `pages-passkey-register`
- Imports from local paths instead of `@casehubio/mosaic-core`

Source: `casehub-mosaic/components/connection-manager/src/connection-management-page.ts` (88 lines)

- [ ] **Step 4: Port login page**

Port from mosaic `login-page.ts`. Changes:
- `@customElement('mosaic-login-page')` → `@customElement('pages-login-page')`
- Class: `LoginPage` → `PagesLoginPage`
- Inner tags: `mosaic-connect-button` → `pages-connect-button`, `mosaic-passkey-authenticate` → `pages-passkey-authenticate`
- Import from local paths (was `@casehubio/mosaic-connection-manager` and `@casehubio/mosaic-core`)

Source: `casehub-mosaic/components/login-page/src/login-page.ts` (71 lines)

- [ ] **Step 5: Run tests to verify they pass**

Run: `yarn --cwd packages/pages-auth vitest run src/pages/`
Expected: PASS (15 tests across 2 files)

- [ ] **Step 6: Create barrel export (index.ts)**

```typescript
export { AuthTopics } from './topics.js';

export type { ServiceConnectionStatus, ServiceConnection, ConsentRequest } from './types/connection.js';
export type { AuthenticatorTransport, WebAuthnCredential } from './types/credential.js';
export type { ProviderBrand } from './types/brand.js';

export { ProviderBrandRegistry, defaultBrandRegistry } from './controllers/provider-brand-registry.js';
export { OAuthFlowController } from './controllers/oauth-flow-controller.js';
export type { OAuthFlowOptions, OAuthFlowResult } from './controllers/oauth-flow-controller.js';

export { PagesScopeList } from './primitives/scope-list.js';
export { PagesConnectButton } from './primitives/connect-button.js';
export { PagesProviderStatusRow } from './primitives/provider-status-row.js';
export { PagesPasskeyRow } from './primitives/passkey-row.js';
export { PagesPasskeyRegister } from './primitives/passkey-register-button.js';
export { PagesPasskeyAuthenticate } from './primitives/passkey-authenticate-button.js';

export { PagesConnectionManagement } from './pages/connection-management.js';
export { PagesLoginPage } from './pages/login-page.js';
```

- [ ] **Step 7: Run full test suite**

Run: `yarn --cwd packages/pages-auth vitest run`
Expected: PASS (all 73 tests — 15 controllers + 43 primitives + 15 pages)

- [ ] **Step 8: Run typecheck**

Run: `yarn --cwd packages/pages-auth typecheck`
Expected: PASS

- [ ] **Step 9: Commit**

```bash
git add packages/pages-auth/src/pages/ packages/pages-auth/src/index.ts
git commit -m "feat(pages-auth): composed pages and barrel export Refs #790"
```

---

## Batch 3: Gallery + workspace wiring

After this batch: pages-auth appears in the gallery, workspace builds
include it, `yarn install` resolves it.

### Task 5: Gallery integration + workspace wiring

**Files:**
- Create: `packages/pages-auth/gallery.html`
- Create: `examples/samples/Custom Components/Login Page.page.yaml`
- Create: `examples/samples/Custom Components/Login Page.ts`
- Create: `examples/samples/Custom Components/Connection Management.page.yaml`
- Create: `examples/samples/Custom Components/Connection Management.ts`
- Modify: `examples/src/casehub-entry.ts` (add import)
- Modify: `examples/scripts/generate-samples.js` (add tags)

**Interfaces:**
- Consumes: all exports from `@casehubio/pages-auth`

- [ ] **Step 1: Create per-package gallery.html**

Standalone dev gallery with all components demonstrated. Follow the
pattern from `packages/pages-step-viewer/gallery.html` — inline styles,
multiple sections, `<script type="module">` imports.

Sections:
1. **Connect Buttons** — one per provider (google, github, slack, discord, apple) in both modes (connect/signin)
2. **Provider Status Rows** — CONNECTED, PARTIAL, DISCONNECTED states
3. **Scope List** — with granted and missing scopes
4. **Passkey Components** — passkey-row, register, authenticate
5. **Connection Management Page** — full composed page with mock data
6. **Login Page** — full composed page with mock providers

Mock data inline in script tag (matches mosaic demo.html patterns).

- [ ] **Step 2: Verify gallery.html renders**

Run: `npx vite --open packages/pages-auth/gallery.html`
Expected: all sections render with styled components

- [ ] **Step 3: Add import to casehub-entry.ts**

Add to `examples/src/casehub-entry.ts`:
```typescript
import "@casehubio/pages-auth";
```

Place alphabetically with other `@casehubio/pages-*` imports.

- [ ] **Step 4: Create Login Page gallery sample**

`examples/samples/Custom Components/Login Page.page.yaml`:
```yaml
title: Login Page
layout:
  columns: 12
  panels:
    - title: All Providers + Passkey
      position: { col: 0, row: 0, width: 6, height: 8 }
      items:
        - type: html
          position: { col: 0, row: 0, width: 12, height: 8 }
          html: '<pages-login-page id="login-full"></pages-login-page>'
    - title: Social Only (No Passkey)
      position: { col: 6, row: 0, width: 6, height: 8 }
      items:
        - type: html
          position: { col: 0, row: 0, width: 12, height: 8 }
          html: '<pages-login-page id="login-social"></pages-login-page>'
```

`examples/samples/Custom Components/Login Page.ts`:
```typescript
// pages-auth registered via casehub-entry.ts

const loginFull = document.getElementById('login-full');
loginFull.providers = ['google', 'github', 'slack'];
loginFull.passkeyEnabled = true;

const loginSocial = document.getElementById('login-social');
loginSocial.providers = ['google', 'github'];
loginSocial.passkeyEnabled = false;

document.addEventListener('pages-event', (e) => {
  console.log('Auth event:', e.detail.topic, e.detail);
});
```

- [ ] **Step 5: Create Connection Management gallery sample**

`examples/samples/Custom Components/Connection Management.page.yaml`:
```yaml
title: Connection Management
layout:
  columns: 12
  panels:
    - title: Connection Management
      position: { col: 0, row: 0, width: 12, height: 12 }
      items:
        - type: html
          position: { col: 0, row: 0, width: 12, height: 12 }
          html: '<pages-connection-management id="conn-mgmt"></pages-connection-management>'
```

`examples/samples/Custom Components/Connection Management.ts`:
```typescript
// pages-auth registered via casehub-entry.ts

const mgmt = document.getElementById('conn-mgmt');
mgmt.connections = [
  { provider: 'google', status: 'CONNECTED', grantedScopes: ['email', 'profile', 'calendar.readonly'], missingScopes: [], connectedAt: '2026-11-15T10:30:00Z' },
  { provider: 'github', status: 'PARTIAL', grantedScopes: ['user:email'], missingScopes: ['repo', 'read:org'], connectedAt: '2026-10-20T14:00:00Z' },
  { provider: 'slack', status: 'DISCONNECTED', grantedScopes: [], missingScopes: ['channels:read', 'chat:write'], connectedAt: null },
];
mgmt.credentials = [
  { credentialId: 'cred-1', displayName: 'MacBook Touch ID', transports: ['internal'], discoverable: true, createdAt: '2026-09-01T08:00:00Z', lastUsedAt: '2026-12-08T16:30:00Z' },
  { credentialId: 'cred-2', displayName: 'YubiKey 5', transports: ['usb', 'nfc'], discoverable: false, createdAt: '2026-06-15T12:00:00Z', lastUsedAt: null },
];

document.addEventListener('pages-event', (e) => {
  console.log('Auth event:', e.detail.topic, e.detail);
});
```

- [ ] **Step 6: Add sample tags to generate-samples.js**

Add entries to the `SAMPLE_TAGS` map in `examples/scripts/generate-samples.js`:
```javascript
'Custom Components/Login Page': ['auth', 'login', 'oauth', 'passkey', 'social'],
'Custom Components/Connection Management': ['auth', 'connection', 'oauth', 'passkey', 'credentials'],
```

- [ ] **Step 7: Run yarn install to wire workspace**

Run: `yarn install`
Expected: `@casehubio/pages-auth` resolves as workspace package

- [ ] **Step 8: Run full typecheck**

Run: `yarn typecheck` (or project-level typecheck)
Expected: PASS

- [ ] **Step 9: Commit**

```bash
git add packages/pages-auth/gallery.html examples/
git commit -m "feat(pages-auth): gallery and workspace integration Refs #790"
```

---

## Batch 4: Mosaic cleanup

After this batch: mosaic no longer contains any auth UI components.

### Task 6: Delete auth packages from mosaic

**Files (in casehub-mosaic repo):**
- Delete: `components/connection-manager/` (entire directory)
- Delete: `components/login-page/` (entire directory)
- Modify: `examples/src/main.ts` (remove PAGE_MODULES entries for login-page and connection-manager)
- Modify: `examples/src/shell.ts` (remove nav entries for login-page and connection-manager under Sessions)
- Delete: `examples/src/pages/login-page-page.ts`
- Delete: `examples/src/pages/connection-manager-page.ts`
- Modify: root `package.json` (remove workspace entries for connection-manager and login-page)
- Modify: `docs/guides/consumer-guide.md` (remove connection-manager and login-page from module table, add note pointing to `@casehubio/pages-auth`)
- Modify: `docs/guides/contributor-guide.md` (remove three-layer auth architecture reference)

**Interfaces:**
- Consumes: nothing (pure deletion)
- Produces: nothing

- [ ] **Step 1: Verify no mosaic consumers import the auth packages**

Run in mosaic repo:
```bash
grep -r "mosaic-connection-manager\|mosaic-login-page" --include="*.ts" --include="*.json" src/ packages/ components/ | grep -v "components/connection-manager" | grep -v "components/login-page" | grep -v node_modules
```
Expected: only `examples/` references and root `package.json` workspace entries

- [ ] **Step 2: Delete component directories**

Delete `components/connection-manager/` and `components/login-page/`.

- [ ] **Step 3: Remove example pages**

Delete `examples/src/pages/login-page-page.ts` and `examples/src/pages/connection-manager-page.ts`.

Remove from `examples/src/main.ts` PAGE_MODULES:
- `{ path: 'login-page', module: () => import('./pages/login-page-page.js') }`
- `{ path: 'connection-manager', module: () => import('./pages/connection-manager-page.js') }`

Remove from `examples/src/shell.ts` nav entries:
- `nav('login-page', 'Login Page', 'sessions', 'agency-example-login-page')`
- `nav('connection-manager', 'Connection Manager', 'sessions', 'agency-example-connection-manager')`

- [ ] **Step 4: Update workspace config**

Remove from root `package.json` workspaces array:
- `components/connection-manager`
- `components/login-page`

- [ ] **Step 5: Check if auth types in mosaic-core have other consumers**

Run in mosaic repo:
```bash
grep -r "ServiceConnection\|WebAuthnCredential\|ProviderBrand\|AuthenticatorTransport\|ConsentRequest" --include="*.ts" packages/ components/ src/ | grep -v "mosaic-core/src/types" | grep -v node_modules | grep -v ".d.ts"
```

If other mosaic components still import these types, leave them in
mosaic-core. If only the deleted packages used them, remove the type
files and their re-exports from mosaic-core's barrel.

- [ ] **Step 6: Update documentation**

In `docs/guides/consumer-guide.md`:
- Remove `connection-manager` and `login-page` rows from the module table
- Add a note: "Auth UI components (OAuth, passkeys, login) have moved to `@casehubio/pages-auth`. See the pages-auth package documentation."

In `docs/guides/contributor-guide.md`:
- Remove the section describing the three-layer auth architecture (if it only applies to the deleted packages)

- [ ] **Step 7: Run yarn install + build**

Run: `yarn install && yarn build`
Expected: clean install and build without the deleted packages

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat: remove auth UI packages — migrated to pages-auth Refs casehubio/casehub-pages#790"
```

---

## References

- [docs/specs/issue-790-migrate-auth-ui/2026-12-09-migrate-auth-ui-design.md] — design spec
- [casehub-mosaic/components/connection-manager/] — source components
- [casehub-mosaic/components/login-page/] — source login page
- [casehub-mosaic/packages/mosaic-core/src/types/] — source types
- [casehub-mosaic/examples/src/pages/] — source example pages
- [packages/pages-step-viewer/] — reference for pages package patterns (package.json, tsconfig, gallery)
- [examples/src/casehub-entry.ts] — gallery entry point
- [examples/scripts/generate-samples.js] — sample tag registry
- [GitHub #790] — focal issue
- [GitHub mosaic#328] — MCP server auth management (unblocked by this)
