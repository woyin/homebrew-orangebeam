# Homebrew tap for Orange Beam（橙现）

[Orange Beam](https://github.com/woyin/OrangeBeam) is a macOS menu bar app that
brings presentation effects (spotlight, digital laser, magnifier, box highlight),
remote gestures and timer reminders to the first-generation Logitech Spotlight.

```sh
brew install --cask woyin/orangebeam/orange-beam
```

The app is ad-hoc signed and not notarized, so macOS blocks the first launch:
allow it once in System Settings > Privacy & Security, or run
`xattr -dr com.apple.quarantine "/Applications/Orange Beam.app"`.

Apple Silicon and macOS 13 or newer. `Casks/orange-beam.rb` is updated
automatically from the latest release of the main repository.
