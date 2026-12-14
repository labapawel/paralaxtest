# Angular 20 security migration

Use Node.js 20.19+, 22.12+, or 24.x (validated with 24.18.0), and npm 11.
Run `npm ci`, `npm run build`, and `npm test -- --watch=false --browsers=ChromeHeadless`.
Chrome must be installed, or set `CHROME_BIN` to a Chromium-compatible browser.
Use the local CLI through `npm start`; a global Angular CLI is unnecessary.

Angular framework packages move together from 8 to 20.3.36. CLI/build move to
20.3.43, TypeScript to 5.9, RxJS to 7.8, and ZoneJS to 0.15. Components remain
NgModule declarations through explicit `standalone: false` metadata.

The application builder replaces the retired webpack toolchain, including its
bundled fsevents/tar dependencies. Production output is now under
`dist/webstart2019/browser`; update deployment paths accordingly. IE support is
removed. Development builds use `npm run build -- --configuration development`.

Karma/Jasmine tests are retained, with modern ZoneJS setup and automatic spec
discovery. `waitForAsync` replaces the removed Angular testing `async` helper.
The obsolete Protractor runner is removed; its source files remain in `e2e/`
as migration references. `npm run lint` now performs TypeScript checking because
the old TSLint builder is retired; it does not enforce formatting rules.

Unused ng-bootstrap and core-js 2 are removed. Bootstrap 4 markup is preserved,
with Bootstrap 4.6 and its Popper dependency. No router-only overrides or forced
peer dependency resolution are used.

The CLI still uses tar through pacote/node-gyp. The tar override requires
8.0.2 or newer, including the additional denial-of-service fix beyond 8.0.0.

The former README describes the historical Angular 8 setup; use this document
for current installation and build requirements.

## Validation on 2026-12-14

- Production build and TypeScript checking passed.
- All 20 Jasmine tests passed in headless Edge 159 via `CHROME_BIN`. The Edge
  launcher reported shutdown timeouts after success and required interruption.
- `npm ls node-forge compression @angular/router tar`: router 20.3.36 and tar
  8.1.8; node-forge and compression are absent. Optional fsevents 2.3.3 remains
  without bundled dependencies; the vulnerable legacy fsevents/tar chain is gone.
- `npm audit --json`: none of the four requested packages is vulnerable;
  18 moderate development-tool findings remain, with zero high or critical.
  The prior audit had 169 findings, including 73 high and 31 critical.
- Tar archive creation/extraction passed a local roundtrip smoke check.

Known existing issue: the gallery test requests missing `assets/Reno-NV.jpg`;
this produces a 404 warning without failing the suite.
