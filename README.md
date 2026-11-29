# nicolasleal570/tap

Homebrew casks for my apps.

```sh
brew tap nicolasleal570/tap
brew install --cask <name>
```

Or in one go: `brew install nicolasleal570/tap/<name>`.

## Apps

| Cask | App | |
| --- | --- | --- |
| `wispbar` | Wispbar | Keyboard-first launcher for macOS: apps, files, clipboard, snippets and windows from one line |

## About the signatures

These apps are signed with my own certificate, not yet with an Apple Developer ID, so they
aren't notarized. Each cask removes the download quarantine from the app it installs; without
that, macOS would refuse to open it. Once an app is notarized, its cask stops doing this.

## Adding an app

Each app's release script writes its cask to `Casks/<name>.rb` here and commits it. By hand:

```sh
brew style Casks/<name>.rb
brew audit --cask --strict nicolasleal570/tap/<name>
```
