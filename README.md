# Log10x Homebrew Tap

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Install [Log10x](https://www.log10x.com/?utm_source=github&utm_medium=readme&utm_campaign=homebrew-tap&utm_content=hero) on macOS with Homebrew. Log10x cuts log costs before logs reach Splunk, Elastic, Datadog or CloudWatch.

## Install

```sh
brew trust log-10x/tap

# runtime: native CLI binary
brew install log-10x/tap/log10x

# compiler: adds symbol compilation
brew install --cask log-10x/tap/log10x-cloud
```

Both install the `tenx` command on your PATH.

Next: [run it on a local log file](https://doc.log10x.com/engine/launcher/dev/).

## Packages

Pick `log10x` to run the Reporter, Receiver, Retriever, MCP server and CLI. Pick `log10x-cloud` to also run `generate`, compile and link.

| Name | Type | Flavor | Contents |
|------|------|--------|----------|
| `log10x` | Formula | runtime | `tenx-edge` native binary, pipeline modules, configuration, symbol libraries |
| `log10x-cloud` | Cask | compiler | `tenx-cloud.app` (bundled JRE), configuration, symbol libraries |

## Update

```sh
brew update
brew upgrade log10x          # formula
brew upgrade --cask log10x-cloud   # cask
```

## Uninstall

```sh
brew uninstall log10x
brew uninstall --cask log10x-cloud
```

## Price

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

## License

The formulae and casks are licensed under the [MIT License](LICENSE).

Help: [documentation](https://doc.log10x.com) or [sales@log10x.com](mailto:sales@log10x.com).
