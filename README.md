# Supporting Rzk in VSCode (`rzk-1-experimental-highlighting`)

[![Visual Studio Marketplace Version (including pre-releases)](https://img.shields.io/visual-studio-marketplace/v/NikolaiKudasovfizruk.rzk-1-experimental-highlighting)](https://marketplace.visualstudio.com/items?itemName=NikolaiKudasovfizruk.rzk-1-experimental-highlighting)
![Open VSX Version](https://img.shields.io/open-vsx/v/NikolaiKudasovfizruk/rzk-1-experimental-highlighting)


Syntax and semantic highlighting for [`rzk`](https://rzk-lang.github.io/rzk/), an experimental proof assistant for synthetic ∞-categories, as well as automatic typechecking.

![Syntax highlighting example.](images/example-unfolding-square.png)

Features:

1. Basic syntax highlighting with a simple TextMate grammar (for `*.rzk`, `*.rzk.md`, and `*.rzk.tex` files).
2. Semantic highlighting via LSP (you must have `rzk` version v0.11.0 or above).
3. Prompts for installing/updating `rzk` binaries from GitHub Releases automatically (usable from local Terminal). Set `rzk.manageInstallation` to `"always"` to let the extension install and update `rzk` for you even when `rzk` is already available in `PATH`.
4. Markdown Preview button for `*.rzk.md` files.
5. Automatic typechecking for all files listed in `rzk.yaml`, with a progress indicator.
6. Automatic code formatting on save (can be disabled via the `rzk.format.enable` setting).
7. Code navigation across the project: hover, go to definition and references, and workspace symbol search (<kbd>CTRL + T</kbd> on Windows/Linux, <kbd>⌘ + T</kbd> on macOS).
8. A choice between the classic and normalisation-by-evaluation checkers via the `rzk.lsp.checker` setting (requires an Rzk version with `rzk lsp --checker` support).

See [Changelog](CHANGELOG.md) for recent updated and changes.

More examples:

![Syntax highlighting example.](images/example-relfunext2.png)

## Typechecking

The extension typechecks files in the open project automatically and reports all errors as diagnostic messages.
To define a Rzk project, simply create a file called `rzk.yaml` (**not** `.yml`!) that lists all the files to be typechecked under the `include` field. All paths are relative to the project root and support wildcards (for supported operators, see [glob](https://hackage.haskell.org/package/Glob-0.10.2/docs/System-FilePath-Glob.html#v:compile)).

For example, a typcial `rzk.yaml` would look like so:

```yaml
include:
  - 'src/**/*.rzk'
  - 'src/**/*.rzk.md'
```

Typechecking takes place automatically once the project is first opened and upon _saving_ changes to any of the source files or the configuration file. Both checkers allow unsolved holes and report their goals as diagnostics.

## Configuration

Extension settings can be configured by going to the settings page (using the menu `File > Preferences > Settings`, or using the shortcut <kbd>CTRL + ,</kbd> on Windows/Linux or <kbd>⌘ + ,</kbd> on macOS).

The currently available settings are:

| Name                             | Type      | Default value | Description                                                                                                                                                                                                                  |
| -------------------------------- | --------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rzk.path`                       | `string`  | `""`          | The path to the `rzk` executable to use for the language server. `""` (default) means that `rzk` executable available in `PATH` will be used. Takes precedence over `rzk.manageInstallation`.                                |
| `rzk.manageInstallation`         | `string`  | `"auto"`      | Whether the extension should install and update its own copy of `rzk`. `"auto"` installs `rzk` only when it cannot be found on the system; `"always"` uses an extension-managed (automatically updated) `rzk` even when `rzk` is available in `PATH`; `"never"` never downloads `rzk`. |
| `rzk.fetchPrereleases`           | `boolean` | `false`       | If true, will include releases marked as \"pre-release\" on GitHub when fetching the latest binaries.                                                                                                                        |
| `rzk.format.enable`              | `boolean` | `true`        | Enable the Rzk formatter (provided via LSP). Disable to opt out of formatting on save.                                                                                                                                       |
| `rzk.lsp.checker`                | `string`  | `"default"`   | Checker used by the language server: `"default"` passes no flag, `"classic"` passes `--checker=classic`, and `"nbe"` passes `--checker=nbe`. Changing this setting restarts the server. The explicit choices require an Rzk version with `rzk lsp --checker` support.               |
| `rzk.updateCheckIntervalMinutes` | `number`  | `60`          | How often (in minutes) to check GitHub for new releases of `rzk`. Only applies to extension-managed installations; set to `0` to disable periodic checks. You can always trigger a check via the `Rzk: Check for updates` command. |
