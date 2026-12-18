# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the project's checks** (tests, lint, type checks) before you push. See [Development](#development) below.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Development

Node 22+ is recommended (`mise.toml` is included if you use mise).

```bash
npm install
npm run dev       # http://127.0.0.1:4173
```

Checks (CI runs all of these on every push):

```bash
npm run typecheck
npm test                                # Vitest
npm run build                           # plugin + demo
npx playwright install chromium         # first time only
npm run test:e2e                        # Playwright
```

The published package lives in `packages/swagger-ui-webmcp/`.

## License

By contributing, you agree that your contribution is licensed under the [Apache License, Version 2.0](LICENSE), the same license as the repository.
