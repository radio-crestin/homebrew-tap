# Church Hub for Homebrew

```bash
brew install --cask radio-crestin/tap/church-hub
```

Installs [Church Hub](https://github.com/radio-crestin/church-hub), signed and notarized, for Apple Silicon or Intel Macs (macOS 13 or later). The app updates itself afterwards, so `brew upgrade` leaves it alone.

`brew uninstall --cask church-hub` removes the app; `brew uninstall --zap --cask church-hub` also removes its songs, programs, settings and logs.

`Casks/church-hub.rb` is written by Church Hub's release (`scripts/release.sh promote`, from `app/scripts/release/homebrew/church-hub.rb` in the main repo): change the cask there, not here.
