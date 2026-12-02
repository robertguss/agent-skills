# OSS Release & Distribution Checklists

## 1. Homebrew Tap Formula Conventions (e.g. `~/code/homebrew-tap`)

Structure multi-platform formulas cleanly:
- **Prebuilt binaries:**
  - macOS Apple Silicon (`on_macos` → `on_arm`): `<name>-v<ver>-aarch64-macos.tar.gz`
  - Linux `x86_64` (`on_linux` → `on_intel`): `<name>-v<ver>-x86_64-linux.tar.gz`
- **Source fallback:** `on_intel` (macOS) and `on_arm` (Linux) + `head` block pointing to `main` so source builds still work.
- **Test block:** Verify `--version` matches `"<name> v#{version}"` (or regex for `HEAD`) plus a minimal smoke execution (compile/run a tiny fixture).
- **Verify locally/CI:**
  ```bash
  brew trust <owner>/tap
  brew update && brew install <owner>/tap/<name>   # or brew upgrade <name>
  brew test <owner>/tap/<name>
  ```

## 2. macOS `.dmg` Signing & Notarization (One Step at a Time)

Guide the user locally on macOS one command at a time:
1. Verify Developer ID Application identity:
   ```bash
   security find-identity -v -p codesigning
   ```
2. Sign app bundle cleanly with hardened runtime & timestamps:
   ```bash
   codesign --deep --force --verify --verbose --options runtime --timestamp \
     --sign "Developer ID Application: <Name> (<TEAM_ID>)" "<App>.app"
   ```
3. Store notarytool credentials once in Keychain (using an App-Specific Password or App Store Connect API key via `notarytool store-credentials`).
4. Build `.dmg`, sign it, submit & wait:
   ```bash
   xcrun notarytool submit "<App>-<ver>-arm64.dmg" --keychain-profile "<profile>" --wait
   ```
5. Staple & verify Gatekeeper acceptance:
   ```bash
   xcrun stapler staple "<App>-<ver>-arm64.dmg"
   spctl -a -vvv -t install "<App>-<ver>-arm64.dmg"
   ```
