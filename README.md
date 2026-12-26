# Ladybug Extension Template

A starting point for developing your own Ladybug extension in its own
repository, instead of adding it to the official
[LadybugDB/extensions](https://github.com/LadybugDB/extensions) tree.
It is modelled on DuckDB's
[extension-template](https://github.com/duckdb/extension-template):
create a repository from it, rename the placeholder extension, write
your code, build, and load the resulting `.lbug_extension` binary by
path.

The example extension registers one scalar function:

```cypher
LOAD EXTENSION '/path/to/libhello.lbug_extension';
RETURN hello('World');
// Hello, World!
```

## Getting started

Click **Use this template** on GitHub, clone your new repository, and
fetch Ladybug, which is a submodule pinned to the release your
extension targets:

```bash
git submodule update --init ladybug
```

Ladybug's own submodules (datasets, language bindings) are not needed.
Alternatively, point the build at an existing Ladybug checkout with
`-DLADYBUG_SOURCE_DIR=/path/to/ladybug` and skip the submodule.

Rename the placeholder `hello` extension to your own name:

```bash
python3 scripts/bootstrap-template.py myextension
# delete scripts/bootstrap-template.py afterwards
```

Add your own copyright line to [LICENSE](LICENSE), or choose another
license for your code; keep the existing notice for the template code
you reuse.

## Building

Requires a C++20 compiler, CMake, and (recommended) Ninja and ccache.
Ladybug also needs OpenSSL 3 and Python 3.9 or newer; see the
[Ladybug developer guide](https://docs.ladybugdb.com/developer-guide/).

```bash
make            # configure + build (into ./build)
make test       # build, then load the extension and run the smoke test
```

This builds Ladybug itself (from the `ladybug/` submodule) plus:

- `build/ladybug/src/liblbug.so` (the engine library, on Linux)
- `build/libhello.lbug_extension` (your extension)
- `build/hello_extension_test` (smoke-test harness)

Use `make GEN="Unix Makefiles"` if Ninja is not available.

## Running your extension

Load the built binary by absolute or relative path from any Ladybug
client (shell, Python, C++, ...) of the release it was built against.
The build does not include the shell; use the one from the matching
[Ladybug release](https://github.com/LadybugDB/ladybug/releases):

```cypher
LOAD EXTENSION '/path/to/your-repo/build/libhello.lbug_extension';
RETURN hello('World');
```

Give the path with a folder, for example `./libhello.lbug_extension`:
Linux does not look for a bare file name in the current folder.

`INSTALL` and `UNINSTALL` only accept official extensions, so
distribute the binary itself and have users load it by path.

CI (`.github/workflows/ci.yml`) builds and tests the extension on Linux
x86_64, macOS arm64 and Windows x86_64, and uploads each binary as an
artifact. Distribute that Linux binary: it is built in a manylinux_2_28
container, while one built on a recent distribution may not load on
older ones.

## Ladybug versions

Build against the Ladybug release your users run. Extensions use
Ladybug's internal C++ classes. Ladybug aims to keep them compatible
across the patch releases of one minor version (0.24.x), but not
between minor versions. `LOAD EXTENSION '<path>'` does not check which
release a binary was built for: a mismatched one can load without an
error and then crash or return wrong results.

To move to another release, update the submodule pin and rebuild:

```bash
git -C ladybug fetch origin tag vX.Y.Z
git -C ladybug checkout vX.Y.Z
git add ladybug
make test
```

## Writing your extension

- `src/hello_extension.cpp`: `HelloExtension::load()` runs when the
  extension is loaded. Register functions, types, and options there,
  e.g. `extension::ExtensionUtils::addScalarFunc<MyFunction>(db)`.
  The `extern "C"` `init`/`name` functions at the bottom are the entry
  points Ladybug looks up when loading by path; keep them.
- `src/hello_function.*`: the example scalar function. Copy its shape
  (`ScalarFunction::UnaryStringExecFunction<...>`) for a string
  function, or look at the official extensions in
  [LadybugDB/extensions](https://github.com/LadybugDB/extensions) for
  table functions, types, file systems, and other registration kinds.
- `test/hello_test.cpp`: smoke test that loads the built extension
  into an in-memory database and calls the example function. Extend
  it as you add features. `make test` runs it via CTest.

## License

MIT, see [LICENSE](LICENSE).
