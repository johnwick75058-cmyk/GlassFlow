# GlassFlow

Native iOS 26 offline music player built with pure Swift 6, SwiftUI, and Apple Liquid Glass APIs (`GlassEffectContainer`, `.glassEffect`, and `glassEffectID`).

## Project Structure

- `project.yml` — XcodeGen specification targeting `iOS 26.0`, `Swift 6`, bundle ID `com.glassflow.music`, background audio, file sharing, and open-in-place support.
- `GlassFlow/App/` — App entry point (`GlassFlowApp`).
- `GlassFlow/Models/` — Track, tab, sleep timer, and `@AppStorage` appearance models.
- `GlassFlow/Services/` — `AudioLibraryStore` (`Documents/Music/` offline storage + `AVURLAsset` metadata extraction), `AudioPlayerEngine` (`AVAudioPlayer` + `AVAudioSession` + `MPNowPlayingInfoCenter` + `MPRemoteCommandCenter`), and `SleepTimerController`.
- `GlassFlow/Views/` — Bolero-style snap-paging blur carousel player, Files library + Music Info sheet, Sleep Timer with countdown ring & 15s fade-out, Settings, and persistent floating Liquid Glass pill tab bar.
- `GlassFlow/Resources/Assets.xcassets` — Empty `AppIcon` and `AccentColor` asset catalogs.
- `.github/workflows/build-ipa.yml` — Automated unsigned `.ipa` archive & packaging workflow for Xcode 26.6 on `macos-26`.

## Generating the Xcode Project Locally

```bash
brew install xcodegen
xcodegen generate
open GlassFlow.xcodeproj
```

## Unsigned `.ipa` CI Build

Push to `main` / `master` or trigger the **Build Unsigned IPA** workflow manually from the GitHub Actions tab to produce the `GlassFlow-unsigned-ipa` artifact (`GlassFlow.ipa`).
