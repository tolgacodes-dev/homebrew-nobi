# homebrew-nobi

A Homebrew tap for [Nobi](https://github.com/tahap0l/nobi), the island that shows coding agent
sessions and their permission requests.

```sh
brew tap tolgacodes-dev/nobi
brew trust --cask tolgacodes-dev/nobi/nobi
brew install --cask nobi
```

Homebrew refuses to load a cask from a tap you haven't trusted; the second line is where you say
you trust this one. Read `Casks/nobi.rb` first: it is short.

The cask downloads the macOS disk image from Nobi's own releases page and checks it against the
SHA-256 published there. Nobi is not notarized by Apple yet: the first time, open it through
System Settings > Privacy & Security > Open Anyway.

This tap is kept by a contributor, not by the owner of the Nobi repository. The cask file is a copy
of `packaging/homebrew/nobi.rb` in that repository.
