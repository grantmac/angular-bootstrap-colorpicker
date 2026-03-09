# AGENTS.md

## Cursor Cloud specific instructions

This is **angular-bootstrap-colorpicker** — a standalone AngularJS 1.x directive (no jQuery dependency). It is a pure front-end UI component library with no backend services.

### Running tests

```
CHROME_BIN=$(which google-chrome) npx karma start test/karma.conf.js --single-run --browsers ChromeHeadless --no-auto-watch
```

The vendored `test/libs/angular-mocks.js` is AngularJS v1.0.7 and requires **Jasmine 1.x** (via `karma-jasmine@0.1.6`). Using `karma-jasmine` 1.x+ (Jasmine 2.x+) will cause all tests to fail with `Cannot read properties of undefined (reading '$injector')`.

### Serving the demo

```
npx http-server -p 8080 -c-1
```

Then open `http://localhost:8080/demo.html` in the browser.

### Key files

- `js/bootstrap-colorpicker-module.js` — main source (directive + Color/helper factories)
- `css/colorpicker.css` — compiled styles
- `test/karma.conf.js` — Karma config
- `test/unit/colorpickerSpec.js` — unit tests (12 specs)
- `demo.html` — interactive demo page

### Notes

- No build step required; the JS and CSS are used directly.
- No lint tooling is configured in this repo.
- `CHROME_BIN` must be set when running tests in CI or headless environments.
