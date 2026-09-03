# dynwinrt Wiki

**Call Windows Runtime (WinRT) APIs from JavaScript, TypeScript, or Python without writing a native extension.**

`dynwinrt` reads Windows metadata at runtime, generates typed language wrappers, and dynamically invokes the underlying APIs through a shared Rust and libffi runtime.

> This wiki is a curated entry point. Versioned documentation and implementation details remain in the [main repository](https://github.com/microsoft/dynwinrt).

## Start here

- [Project overview and quick start](https://github.com/microsoft/dynwinrt#quick-start)
- [JavaScript and TypeScript runtime](https://github.com/microsoft/dynwinrt/blob/main/bindings/js/README.md)
- [Python runtime](https://github.com/microsoft/dynwinrt/blob/main/bindings/py/README.md)
- [Code generator overview](https://github.com/microsoft/dynwinrt/blob/main/tools/dynwinrt-codegen/README.md)
- [JavaScript and TypeScript codegen](https://github.com/microsoft/dynwinrt/blob/main/tools/dynwinrt-codegen/npm/README.md)
- [Python codegen](https://github.com/microsoft/dynwinrt/blob/main/tools/dynwinrt-codegen/python/README.md)

## Common tasks

| Task | Guide |
| --- | --- |
| Use generated JavaScript during local development | [Node.js development mode](https://github.com/microsoft/dynwinrt/blob/main/docs/guides/node/dev-mode.md) |
| Integrate Python with Windows UI frameworks | [Python UI ecosystem](https://github.com/microsoft/dynwinrt/blob/main/docs/guides/python/python-ui-ecosystem.md) |
| Package a Windows application | [MSIX packaging](https://github.com/microsoft/dynwinrt/blob/main/docs/guides/windows/msix-packaging.md) |
| Call Classic COM APIs | [Classic COM usage (Preview)](https://github.com/microsoft/dynwinrt/blob/main/docs/guides/windows/classic-com-usage.md) |

## Architecture and support

- [Project design](https://github.com/microsoft/dynwinrt/blob/main/design.md)
- [Classic COM architecture and support](https://github.com/microsoft/dynwinrt/blob/main/docs/architecture/classic-com-support.md)
- [Current limitations and planned work](https://github.com/microsoft/dynwinrt/blob/main/docs/status/TODO.md)
- [Releases](https://github.com/microsoft/dynwinrt/releases)

## Contributing

- [Contribution guide](https://github.com/microsoft/dynwinrt/blob/main/CONTRIBUTING.md)
- [Report a bug or request a feature](https://github.com/microsoft/dynwinrt/issues)
- [Support policy](https://github.com/microsoft/dynwinrt/blob/main/SUPPORT.md)
- [Security policy](https://github.com/microsoft/dynwinrt/blob/main/SECURITY.md)
