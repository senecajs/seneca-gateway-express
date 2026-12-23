# Changes

## 2.0.0 2026-11-22

First entry of this change log. Earlier versions are on npm and in the git
history.

* Seneca 4: the peer dependency is `seneca` `^4.0.0` (was
  `>=3||>=4.0.0-rc2`). Seneca 3 users stay on `@seneca/gateway-express@1`.
* The peer dependency `@seneca/gateway` is `^2.0.0` (was `>=1.3.0`), the
  Seneca 4 release of the gateway.
* Node.js 24 or later (`engines.node` `>=24`).
* The peer dependency `seneca-promisify` is removed. Seneca 4 has
  promises built in, and the tests no longer load the plugin (D4).
* The option defaults are built with the validator that Seneca passes to
  the plugin: `defaults` is now a function of `{ valid }` (B1). Seneca 4
  validates options with shape and rejects defaults built with Gubu, so
  1.0.0 stops at startup there with `plugin_gubu_shape`. The gubu import
  is removed; gubu was never a declared dependency. The option keys and
  values are unchanged. `auth.cookie` stays open, so it accepts cookie
  fields that the defaults do not name, such as `domain`. Other unknown
  option keys, at the top level or in `auth.token` and `error`, are
  rejected with `invalid_plugin_option` (B13).
* TypeScript: the plugin function is typed `this: Seneca.Instance`, with
  a type-only import of `seneca` (B10).
* The tests load plugins by their full names (`@seneca/gateway`, B14) and
  cover the auth cookie, the `modify` options, the response directives and
  the webhook handler. The example in `example/basic` no longer loads
  `promisify`, `entity` or `repl`, and loads `@seneca/gateway` by its full
  name.
* Tests run on the Node.js test runner (`node:test`) with
  `node:assert/strict` instead of jest 29. The tests stay in TypeScript:
  `npm test` compiles them with `src/` into `dist-test/` (`tsc -p test`,
  ignored by git) and runs them. The 9 tests are the same; the two `done`
  tests use the `node:test` callback form. `toEqual` is `equal` or
  `deepEqual`, `toMatchObject` is `partialDeepStrictEqual`, and
  `toBeUndefined` is `equal` to `undefined`. The error given to the Express
  `next` callback is checked by its `name` and `code`, as `toMatchObject`
  did, and a failed check there now goes to `done`. `npm test` prints a
  coverage report of `src/`, as jest did, with no threshold. jest,
  `@types/jest`, esbuild, esbuild-jest, `jest.config.js` and the
  `test-watch` script are removed. `@types/node` `^24.0.0` is a declared
  development dependency, since `npm run build` needs it and jest no longer
  brings it in. The repository has an `.nvmrc` that selects Node.js 24.
* The `name` and `code` of a webhook message come from the URL path, so
  they are strings. A pattern value matches a value of the same type only
  on Seneca 4: an action for `handle:hook,code:"123"` takes a webhook with
  the code 123, and one for `code:123`, which Seneca 3 ran, does not. The
  values in a JSON body have the types that they have there.
