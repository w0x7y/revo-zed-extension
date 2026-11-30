# revo for zed

[revo](https://revo.lung.fyi) in [zed](https://zed.dev).

syntax highlighting for `.rv` and `.revo` files.
completion, hover, diagnostics, go to definition, rename, and formatting through
revolt, the language server bundled with revo.

## install

you need [zed](https://zed.dev/download), [revo](https://revo.lung.fyi/#get),
and [rust through rustup](https://rustup.rs). restart zed after installing rust.

```sh
# check that revo is on your PATH and lists the lsp command
revo --help

git clone https://github.com/w0x7y/revo-zed-extension.git
```

your Revo executable must include the `lsp` command. Revo's default native
build includes it from revision `d2f1644`; older builds leave it out. if
`revo --help` doesn't list it, update your Revo source checkout and rebuild
with exact Zig 0.17.0 on your PATH:

```sh
zig build -Doptimize=safe
install -Dm755 zig-out/bin/revo "$HOME/.local/bin/revo"
mkdir -p "$HOME/.local/lib/revo" && cp -r zig-out/lib/std "$HOME/.local/lib/revo/"
export PATH="$HOME/.local/bin:$PATH"
revo --help
```

revo loads `std:` modules, as in `use "std:testing"`, from `lib/revo/std`
beside its `bin` folder. check that the help now lists `lsp`, then restart
Zed. if you pass
`-Dfeatures`, keep `lsp` in the list. see [Revo's source installation guide](https://github.com/if-not-nil/revo#install-from-source)
for checkout and toolchain setup.

in zed:

1. open zed's command palette, `Ctrl+Shift+P` or `Cmd+Shift+P` on macOS
2. run `zed: install dev extension`
3. select the cloned `revo-zed-extension` folder
4. wait for the build, then open a `.rv` or `.revo` file. trust the project if asked

zed builds the extension and grammar for you. the first install needs internet.

## try it

try opening [connection-check.rv](connection-check.rv):

```revo
fn greet(name: string) -> string do
  "Hello, " ~ name
end

print(greet("Zed"))
```

look for `Revo` in the status bar and colors in the code.
hover over `greet` on the last line to check revolt.

## settings

the extension runs `revo lsp` from your project's `PATH`.
if zed can't find it, add this to your zed settings:

```json
{
  "lsp": {
    "revolt": {
      "binary": {
        "path": "/absolute/path/to/revo",
        "arguments": ["lsp"]
      }
    }
  }
}
```

replace the path with your revo executable. keep `"arguments": ["lsp"]`;
zed doesn't add it when you set a path. `lsp.revolt.binary.env` sets environment variables.

update revo to update revolt. check your version with `revo version`.
revolt also formats code, the same way `revo fmt` does. zed uses it when you
run `editor: format` and when it formats on save.

optional: let revolt help color your code. add this to your existing zed settings:

```json
{
  "languages": {
    "Revo": {
      "semantic_tokens": "combined"
    }
  }
}
```

zed already colors code based on its syntax. with this enabled, revolt also
helps color names based on what they refer to, such as functions or variables.
`"combined"` adds this information on top of the usual highlighting.
zed leaves this off by default.

if the colors don't update, run `editor: restart language server`.
see [zed's semantic token docs](https://zed.dev/docs/semantic-tokens) for more.

## if something breaks

- no revolt? check that `revo --help` lists `lsp` and the project is trusted.
  try setting the path above
- `error: FileNotFound 'lsp'`? the selected Revo executable was built without
  LSP support. rebuild with the `lsp` feature as shown above, replace that
  executable and run `editor: restart language server`. changing the `lsp`
  argument won't enable a missing build feature
- build failed? install rust through rustup, restart zed, and try again
- still stuck? run `zed: open log`, look for `revo` or `revolt`, and include
  those messages in an [issue](https://github.com/w0x7y/revo-zed-extension/issues)

to uninstall, remove revo from zed's extensions page and delete any
`lsp.revolt` or `languages.Revo` settings you added.

## develop

the adapter is in [src/lib.rs](src/lib.rs), the grammar revision is in
[extension.toml](extension.toml), and the queries are in [languages/revo](languages/revo).
use `zed: install dev extension` to build both the adapter and grammar.
see [zed's extension docs](https://zed.dev/docs/extensions/developing-extensions).

to build just the adapter:

```sh
rustup target add wasm32-wasip2
cargo build --locked --release --target wasm32-wasip2
cp target/wasm32-wasip2/release/revo_zed.wasm extension.wasm
```

restart zed afterward.

the [CI workflow](.github/workflows/ci.yml) builds the Wasm adapter and runs
the grammar, editor query, patch reproduction, and audited compiler fixture
checks on pull requests and pushes to `main`.

the [grammar report](docs/grammar-continuation.md) has the check commands and
known limitations. checks need python 3.11+, git, tree-sitter CLI 0.26.9, and
a C compiler. the patch check also needs node.js. the pinned grammar already
includes the patch.

## credits

original extension by [scout0773](https://github.com/scout0773),
with updates by [w0x7y](https://github.com/w0x7y). licensed as [MIT](LICENSE).

syntax queries adapted from [doomy's tree-sitter-revo](https://codeberg.org/doomy/tree-sitter-revo),
with the maintained grammar at [w0x7y/tree-sitter-revo](https://github.com/w0x7y/tree-sitter-revo).
see [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for attribution.
