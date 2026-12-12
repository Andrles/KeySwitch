<img src="docs/assets/app-icon.png" width="64" alt="KeySwitch app icon">

# KeySwitch

Fixes words typed with the wrong Russian or English keyboard layout. Runs in the macOS menu bar and processes text locally.

**macOS 13+ · Apple Silicon and Intel · Swift, AppKit**

[Download](https://github.com/Andrles/KeySwitch/releases/latest) · [Installation](#installation) · [Features](#features) · [Documentation](#documentation) · [Report a bug](https://github.com/Andrles/KeySwitch/issues/new) · [Русский](README.md)

## Features

- Automatic Russian and English layout correction at word boundaries.
- Spelling suggestions and optional automatic correction of curated common typos.
- Manual word or selection conversion, selection case changes, and undo for the last automatic replacement.
- A personal dictionary, correction pairs, exclusions, and text expansion.
- Per-app rules, an entry language, and a soft correction profile for IDEs and terminals.
- Explicit preferences for ambiguous pairs: `vs / мы`, `dr / вк`, `nu / тг`.
- A global pause, System, Light and Dark appearances, and optional update checks.

### Examples

| Typed | Result |
| --- | --- |
| `Ghbdtn` | `Привет` |
| `руддщ` | `hello` |
| `vj;tn` | `может` |
| `Ьщысщц` | `Moscow` |
| `ghtdtn` | A `привет` suggestion that requires confirmation |

## Requirements

| Component | Requirement |
| --- | --- |
| System | macOS 13 Ventura or later |
| Processor | Apple Silicon or Intel; universal build |
| Permission | Accessibility |
| Internet | Optional; used for update checks |

The primary supported layout pair is English QWERTY and Russian ЙЦУКЕН. Other layouts require separate verification. The current verification reports do not establish physical Intel testing or an upgrade on a separate Mac.

## Installation

### Terminal

```sh
installer_script="$(mktemp -t keyswitch-install)" &&
curl -fsSL https://raw.githubusercontent.com/Andrles/KeySwitch/main/scripts/install.sh -o "$installer_script" &&
/bin/zsh "$installer_script"
```

The command selects a `.pkg` from the latest published GitHub Release, asks for an administrator password to install into `/Applications`, and launches the app. It replaces the previous version and removes only recognized KeySwitch duplicates in `/Applications` after verifying the new copy. Preferences are preserved; unrelated apps and symbolic links are left intact.

[Review the installation script](https://github.com/Andrles/KeySwitch/blob/main/scripts/install.sh) before running it.

### Manual installation

1. Download `KeySwitch-*.pkg` or `KeySwitch-*.zip` from the [latest release](https://github.com/Andrles/KeySwitch/releases/latest).
2. Open the PKG to replace the previous version and remove verified duplicates. With ZIP, replace the app in `/Applications` manually.
3. Launch KeySwitch and grant access in **System Settings → Privacy & Security → Accessibility**.

The app is ad-hoc signed; the package has no Developer ID signature and is not notarized. macOS may require first-launch approval and Accessibility reauthorization after an update. Use the launch approval in macOS Privacy & Security settings if the app is blocked.

## Usage

1. Type normally. KeySwitch checks words after a space or separator.
2. Use double Shift or an assigned command for manual layout conversion. The layout-only double-Shift setting limits that shortcut to layout conversion.
3. In contextual mode, double Shift accepts a suggestion or restores the original immediately after a correction, before further input, a field change or 15 seconds. In layout-only mode, use the dedicated commands or suggestion buttons instead.
4. Use the menu bar to pause corrections, open settings or configure the active app.

“Replace” accepts a suggestion; “Skip” keeps the original. Escape dismisses the suggestion. Tab dismisses it and is passed to the editor. “Never suggest this word again” saves an exclusion with an immediate undo option.

KeySwitch defaults to menu-bar-only mode. The appearance/startup section can restore the Dock icon. Closing the window keeps the app running; quit through its menu. The example in settings checks the language engine, not compatibility with an external editor.

<details>
<summary>Manual commands, personal dictionary and app rules</summary>

### Manual commands

Convert the word or selection, apply a suggestion, undo the last automatic correction, or change selection case. Automatic undo expires after further input, a field change or 15 seconds.

Record a shortcut with Command or Control in the “Ручные действия” section. Delete clears it; Escape cancels recording. New shortcuts are disabled by default. KeySwitch checks its own command conflicts and known system shortcuts, including Control + Option + U; check shortcuts belonging to other apps yourself.

Selection editing requires writable AXSelectedText and does not use the clipboard. Selection layout conversion expects a phrase in one source layout; inspect mixed RU/EN text before using it. Undo manual edits through the editor's undo command.

### Personal dictionary

Add correct words, exclusions, correction pairs and abbreviations. A word can contain up to 64 characters. Pairs use two fields, for example `кейсвич` → `KeySwitch`. Digit-only and mixed RU/EN corrections are not saved. Unsaved or invalid input blocks navigation until saved or cancelled.

Pairs apply at word boundaries while corrections are enabled, regardless of spelling mode. Exclusions take priority. JSON import merges entries; incoming pairs replace matching keys.

For text expansion, choose “Сокращение → фраза”, for example `спс` → `Спасибо, хорошего дня!`, and enable expansion after a space. The phrase is one line, up to 256 characters and 512 UTF-16 units. Enter, Tab and punctuation do not trigger it. Layout is unchanged. Older app versions do not support phrase entries.

### App rules

Control layout correction, spelling and text expansion independently per app. Partial rules preserve manual commands; full exclusions block all edits. Removing the rule restores global settings.

Repeated undo actions may trigger a suggestion to exclude the word, requiring explicit confirmation. Undo counters remain in memory.

</details>

### Editing limits

KeySwitch verifies the field, original text and caret before replacement. Secure fields and editors without enough Accessibility context are skipped. Accessibility writes are checked by reading the result; unsupported commands report a failure.

Correct words, known names and technical identifiers are protected. Quotes, brackets and case are preserved. Ambiguous short words, addresses, paths and unknown mixed identifiers may remain unchanged. Regression checks do not guarantee the same accuracy for every text or editor.

<a id="privacy"></a>

## Data and privacy

Processing happens locally. KeySwitch does not store typing history or send words to third-party services. Optional update checks contact GitHub Releases without typed text. Run them manually or enable daily checks in the About section.

See the [privacy policy](PRIVACY.md).

## Troubleshooting

**No corrections.** Check Accessibility permission and the active app's rules. After an update, quit KeySwitch, remove the outdated permission entry, add the current app copy again and restart it. The permissions section helps locate the exact copy in Finder.

**Pause corrections.** Open the KeySwitch menu and enable the global pause.

If the problem continues, [open an issue](https://github.com/Andrles/KeySwitch/issues/new) with the macOS and KeySwitch versions, editor, original word and expected result.

<a id="build-from-source"></a>

## Development

Requires macOS and Xcode Command Line Tools.

```sh
git clone https://github.com/Andrles/KeySwitch.git
cd KeySwitch
./scripts/test.sh
./scripts/build.sh
./scripts/package.sh
```

Universal `arm64` and `x86_64` artifacts are written to `build/`.

Additional checks:

```sh
KEYSWITCH_DISABLE_SYSTEM_DICTIONARY=0 scripts/test.sh
./scripts/stress-audit.sh
```

System dictionaries need access to the macOS spelling service; a sandbox may restrict it. Set `KEYSWITCH_SIGN_IDENTITY` when building and packaging with a consistent Apple signing identity. This does not replace notarization.

Sources are in `Sources/`, resources in `Resources/`, checks in `Tests/`, and build scripts in `scripts/`. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Documentation

- [Changelog](CHANGELOG.md) · [All releases](https://github.com/Andrles/KeySwitch/releases).
- [3.6.0 verification](RELEASE_VERIFICATION_3.6.0.md) · [3.5.1 verification](RELEASE_VERIFICATION_3.5.1.md).
- [Known issues](docs/KNOWN_ISSUES.md) · [Installer verification](INSTALLATION-VERIFICATION.md).
- [Suggestion checks](POPUP_IMPROVEMENTS_2026-10-12.md) · [Physical TextEdit checks](RUNTIME_VALIDATION_2026-10-17.md).
- [Language fixes](CARAMBA_FIXES_2026-10-16.md) · [Interface changes](DESIGN_REFRESH_2026-10-16.md).
- [Roadmap](ROADMAP.md) · [Security reporting](SECURITY.md).

Current work focuses on reliability of the macOS utility. Voice, AI, Windows and Linux are deferred.

## License

Source available, all rights reserved. See [LICENSE.md](LICENSE.md).
