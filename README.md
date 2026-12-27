## `some-sample`

Build a runnable Java JAR and verify its greeting with Elide 1.7.0-rc.4 and bundled JUnit.

### Run it

Install Elide (see [elide.help](https://elide.help)), or use [mise](https://mise.jdx.dev) with the pinned version in
`mise.toml`:

```bash
mise install
elide install
elide check --only types src/main/java
elide build app
elide test --coverage --report html,junit,lcov --report-dir .dev/reports/ci
elide java -- -jar .dev/artifacts/jar/app/app.jar
```

### Issues

Found a problem with this sample or with Elide? Report it through [elide.help](https://elide.help/docs/reporting-issues).
Coding agents can file a report through the docs MCP server at `https://elide.help/mcp`.

### License

Licensed under either of

- Apache License, Version 2.0 ([`LICENSE-APACHE`](LICENSE-APACHE) or https://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([`LICENSE-MIT`](LICENSE-MIT) or https://opensource.org/licenses/MIT)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as
defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.

### Local checks

After `mise install`, run `mise exec -- hk install --mise` to enable the optional pre-commit hook.
It formats staged source files and runs `elide check --only types src/main/java`.
