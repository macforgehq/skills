# Skills for building Mac apps

Skills for agents that build native macOS apps — from the first `swift build` to a signed, notarized, downloadable `.app`.

These are the steps that are easy to get wrong once and then forget: the Info.plist keys, the icon pipeline, the signing ladder, notarization, TCC permission strings, sandbox entitlements, menu bar apps, and the local-first defaults.

## Install

```bash
npx skills@latest add macshed/skills
```

Or, in Claude Code, install it as a plugin:

```
/plugin marketplace add macshed/skills
/plugin install macshed@macshed
```

Plugin skills are namespaced, so you call this one as `/macshed:apple-app`. Claude still picks it up on its own when your request matches.

## Skills

- **[apple-app](skills/apple-app/SKILL.md)** — Build, sign, notarize and ship a native macOS app end to end: SwiftPM or Xcode bundle, Info.plist, icon, ad-hoc → Developer ID signing, notarization, DMG/ZIP, GitHub release, Homebrew cask, TCC permissions, menu bar apps, Sparkle updates, local-first defaults.

## License

MIT
