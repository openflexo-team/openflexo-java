# openflexo-java — Java technology adapter

**Status:** Frozen <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Reads Java source code: packages and compilation units, with a role for classes; read only (saving is not implemented).

| | |
|---|---|
| Technology | Java sources, through Spoon |
| Libraries | `spoon-core` 9.1.0 |
| Family | `DOC` · `R` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `JavaPackageResourceFactory`, `JavaCompilationUnitResourceFactory` (.java) |
| Test resource center | `http://openflexo.org/java-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `JavaPackageModelSlot` | `JavaPackageModelSlot` | `JavaClassRole` | — | — |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `java-ta` | adapter, model slots, resources, domain model, dictionaries |
| `java-ta-ui` | controller, icons, module views, inspectors |
| `java-ta-test` | tests |
| `java-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-java:java-ta-test:cleanTest :openflexo-java:java-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`JAVA-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`JAVA-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-java/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
