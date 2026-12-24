# Homebrew Tap

Homebrew packages published by [Recai Oktaş](https://github.com/roktas).

## Toji

[Toji](https://github.com/elifba/toji) creates editable PDFs from SVG and provides tools for PDF composition and styling.

```sh
brew install elifba/tap/toji
```

## Onyx

[Onyx](https://github.com/elifba/onyx) is a Ruby toolkit for creating SVG programmatically.

```sh
brew install elifba/tap/toji elifba/tap/onyx
```

The formula installs the Ruby API, `onyx` and `imus`, the native export stack, Toji, and PDF tools.
It also installs the agent skill and RuboCop plugin. `onyx --skill` prints the skill's Homebrew path.

Inkscape remains an optional external backend and is not installed with Onyx. On macOS, install it separately when
needed:

```sh
brew install --cask inkscape
```
