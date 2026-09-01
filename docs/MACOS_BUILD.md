# Community Apple Silicon build and release guide

This fork packages the maintained macOS edition exclusively for Apple Silicon.
The upstream project remains the source and owner of Koinos AI;
`pgarciagon/kaiapp` temporarily maintains only this community build, Developer ID
signature, Apple notarization, and update channel.

| Architecture | Package suffix | Intended machines | Support |
|---|---|---|---|
| `arm64` | `-arm64` | M1 and newer Apple Silicon Macs | Maintained; each release requires a fresh physical smoke test |
| `x64` | — | Intel Macs | Not built or supported by this edition |

The minimum deployment target is macOS 12.0 while the project remains on
Electron 43. Both a DMG and ZIP are generated. The ZIP and `latest-mac.yml` are
required by `electron-updater`; never publish the DMG by itself.

The community build uses bundle identifier
`io.github.pgarciagon.koinosai.macos`. Its source, release notes, issue tracker,
and update feed resolve to `pgarciagon/kaiapp`, so it cannot be mistaken for an
artifact signed and maintained by upstream.

## Local unsigned build

Requirements:

- macOS 12 or newer on Apple Silicon;
- Node.js 22 and npm;
- Xcode Command Line Tools;
- enough free disk space for Electron packaging.

From a clean checkout:

```bash
npm ci
npm test
CSC_IDENTITY_AUTO_DISCOVERY=false npm run dist:mac
```

Disabling certificate discovery is important for developer builds: it prevents
electron-builder from silently selecting a local identity. Outputs are written
to `dist/` and include:

- `koinos-ai-<version>-arm64.dmg` and `.zip`;
- their updater blockmaps;
- `latest-mac.yml`.

Inspect the packaged executable:

```bash
file "dist/mac-arm64/Koinos AI.app/Contents/MacOS/Koinos AI"
```

It must report `arm64`, never `x86_64` or a universal binary.

## Runtime behavior

The runtime catalog retains upstream definitions for both Darwin architectures,
but this edition packages and supports only ARM64. Apple Silicon selects the
official SHA-256-pinned llama.cpp `b10423` macOS ARM64 archive, tries Metal
acceleration first, and falls back to CPU execution with GPU layers disabled if
startup fails. Adjacent `.dylib` files resolve through `DYLD_LIBRARY_PATH`
scoped only to the child process.

The managed ARM64 Node.js package is also pinned, so MCP tools do not require a
separate system Node installation.

The managed Koinos node uses the official Compose template and image tags, with
one macOS-specific materialization step. Docker Desktop rejects file-backed
Compose `configs` whose targets sit inside the separately bind-mounted
`/koinos` tree. Core therefore copies `config.yml`, `genesis_data.json`, and
`koinos_descriptors.pb` into their normal paths under `BASEDIR` and removes only
those nested config mounts from the generated Compose file.

Mainnet JSON-RPC is exposed on `127.0.0.1:8085`. The service still listens on
port `8080` inside its container. Node startup requires Docker Desktop and
sufficient disk for chain data; release testing must not enable block production
or register a signing key.

Voice transcription remains gracefully unavailable because upstream
whisper.cpp `v1.9.2` does not publish the pinned macOS CLI archive. Do not
substitute an unversioned or unverified binary.

## CI artifacts

The `build-macos` job runs on `macos-latest`, executes the test suite, packages
only ARM64, validates the Mach-O architecture and updater metadata, and stores
the DMG, ZIP, blockmaps, update manifest, and SHA-256 manifest.

CI invokes electron-builder with `--publish never`. It attaches public assets
only after signing, notarization, and local validation have succeeded. A tag
must fail closed when release credentials are incomplete.

## Developer ID signing and notarization

Maintained releases use a `Developer ID Application` identity and Apple's
notarization service. Configure these encrypted repository secrets for CI:

| Secret | Purpose |
|---|---|
| `MAC_CSC_LINK` | Base64 certificate archive or private authenticated URL accepted by electron-builder |
| `MAC_CSC_KEY_PASSWORD` | Password for the certificate archive |
| `APPLE_API_KEY_BASE64` | Base64 contents of the App Store Connect `.p8` key |
| `APPLE_API_KEY_ID` | App Store Connect API key identifier |
| `APPLE_API_ISSUER` | App Store Connect API issuer UUID |

All five are mandatory for CI release publication. The API key is written only
to the ephemeral runner directory with mode `0600`, and secret values must never
be printed. A local release may instead use an owner-created `notarytool`
Keychain profile.

After packaging, verify the application extracted from the artifact:

```bash
codesign --verify --deep --strict --verbose=2 "Koinos AI.app"
spctl --assess --type execute --verbose=2 "Koinos AI.app"
xcrun stapler validate "Koinos AI.app"
```

The signing authority must be the intended `pgarciagon` Developer ID, Gatekeeper
must report acceptance, and stapler must validate the Apple ticket. Do not store
certificates, passwords, private keys, or API keys in the repository.

## Release acceptance checklist

- The root and Core package versions match the release tag.
- All tests pass on native macOS.
- The application executable reports Mach-O `arm64`.
- No Intel DMG, ZIP, or updater entry is present.
- DMG, ZIP, blockmaps, `latest-mac.yml`, and SHA-256 manifest exist.
- The update manifest points to `pgarciagon/kaiapp` and contains only ARM64.
- Strict code-signing verification passes for every nested component.
- Apple notarization is `Accepted`, and the stapled ticket validates.
- Gatekeeper accepts an ordinary quarantine-preserving download without an
  override.
- Install, isolated first launch, quit/relaunch, update metadata, and uninstall
  are exercised on a clean Apple Silicon profile.
- The release notes identify the upstream baseline, fork commit, community
  signer, known limitations, and temporary maintenance policy.
- The same validations pass on a fresh download of the public GitHub assets.

## Upstream handoff

Keep the macOS changes in reviewable commits and never transfer the community
maintainer's private signing material. Upstream can adopt the architecture,
workflow, entitlements, documentation, and tests, then sign fresh artifacts with
its own Apple Developer identity.

A future official app signed by a different team may not be eligible for a
silent in-place update. Deprecate the community feed and provide a transparent
manual migration path rather than weakening signature validation.

## Known limits

- Intel Macs are deliberately unsupported.
- Local unsigned builds are for development only and trigger Gatekeeper.
- Voice transcription is unavailable until a pinned, verified macOS CLI exists.
- Compilation, signing, and notarization do not prove wallet, blockchain,
  long-running model, or managed-node behavior; those require their own safe
  acceptance environments.
