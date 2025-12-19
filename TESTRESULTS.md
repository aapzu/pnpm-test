## Test Results

### Test Environment

- Node.js: 24.4.1
- pnpm: 10.13.0
- npm: 11.4.2

#### package.json

```
{
  "name": "pnpm-test",
  "scripts": {
    "postinstall": "node postinstall.mjs"
  },
  "dependencies": {
    "@lavamoat/preinstall-always-fail": "*"
  }
}
```

## Tests

Running `rm -rf node_modules .npmrc pnpm-lock.yaml pnpm-workspace.yaml` and `pnpm store prune` before each test. `npm` commands ran with `--cache /tmp/empty-cache` to ensure no cached packages are used.

| Command used                    | Configuration                                                   | Local postinstall ran | Dependency preinstall hook ran |
| ------------------------------- | --------------------------------------------------------------- | --------------------- | ------------------------------ |
| `pnpm install`                  |                                                                 | ✅                    | ❌                             |
| `npm install`                   |                                                                 | ✅                    | ✅                             |
| `pnpm install --ignore-scripts` |                                                                 | ❌                    | ❌                             |
| `npm install --ignore-scripts`  |                                                                 | ❌                    | ❌                             |
| `pnpm install`                  | `onlyBuiltDependencies` set                                     | ✅                    | ✅                             |
| `npm install`                   | `onlyBuiltDependencies` set                                     | ✅                    | ❌                             |
| `pnpm install --ignore-scripts` | `onlyBuiltDependencies` set                                     | ❌                    | ❌                             |
| `npm install --ignore-scripts`  | `onlyBuiltDependencies` set                                     | ❌                    | ❌                             |
| `pnpm install`                  | `ignore-scripts=true` in .npmrc, `false` in pnpm-workspace.yaml | ✅                    | ✅                             |
| `npm install`                   | `ignore-scripts=true` in .npmrc, `false` in pnpm-workspace.yaml | ❌                    | ❌                             |
| `pnpm install`                  | `ignoreScripts: true` in pnpm-workspace.yaml                    | ❌                    | ❌                             |
| `npm install`                   | `ignoreScripts: true` in pnpm-workspace.yaml                    | ✅                    | ✅                             |
| `pnpm install --ignore-scripts` | `ignore-scripts=true` in .npmrc, `onlyBuiltDependencies` set    | ❌                    | ❌                             |
