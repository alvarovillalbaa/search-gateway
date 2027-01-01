# Contributing

Last updated: 2026-10-19

Use Node 22+ and Python 3.11+. Start with README.md and AGENTS.md. `npm ci` installs development dependencies; SDK runtime dependencies are intentionally minimal.

Run `npm run check`, `npm test`, `npm run test:python`, and `git diff --check` for code changes. Provider tests use fabricated T2 data. Do not add live API requests to default tests or include real search responses or credentials in fixtures.

When adding a provider, cite primary API documentation, update the provider IDs/environment map in Node and the Python transport mirror, document capabilities in PROVIDERS.md, and add request/normalization fixtures. Treat snippets, generated answers and retrieved page content as different fields. Add extraction only when its documented contract is implemented.

For distribution changes, run `npm run schema`, `npm run pack:sdk`, `python -m build python`, and `npm run verify:artifacts`. Commit generated openapi.json alongside its generator. Test actual installable packages in fresh consumers. Do not infer live-provider compatibility from mocked contract tests.

## Reviewing Search Gateway examples

Use provider fixtures with scrubbed URLs and no live secrets. Test errors, empty results and repeated sources. Keep routes and capabilities aligned with the provider table.

1. Reproduce the smallest case. Record the platform and runtime version, the expected result and the observed result. Use synthetic data and leave out secrets and identifying information.
2. For a change under `docs`, add a focused regression check or reproducible example. Keep the existing behavior for unrelated cases.
3. For an edit to the [portable exercise](docs/launch/index.html), disconnect from the network and try all five examples. Change **Group by** with the keyboard. Check the saved JSON against the selected values, then reset. Update the [recipes](docs/launch/use-cases.md), image and captioned film if the interaction changes.
4. Open a pull request with the rationale, a before/after example, the checks you ran and anything still untested. Keep generated data, local configuration and unrelated changes out of the diff. Respect the [project license](LICENSE) and separate third-party terms.
