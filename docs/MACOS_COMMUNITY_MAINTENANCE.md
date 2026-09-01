# Temporary macOS community maintenance

## Status

`pgarciagon/kaiapp` maintains an Apple Silicon distribution while the upstream
maintainer reviews or prepares an official macOS release. This is a packaging
and release channel, not a transfer of the Koinos AI project or its authorship.

- Upstream: [`therexdev/kaiapp`](https://github.com/therexdev/kaiapp)
- Community distribution: [`pgarciagon/kaiapp`](https://github.com/pgarciagon/kaiapp)
- Supported architecture: Apple Silicon (`arm64`)
- Bundle identifier: `io.github.pgarciagon.koinosai.macos`
- Signing team: `W44ZWJHNYW`
- Update and release-note source: the community fork's GitHub releases

## Version policy

Community releases use the upstream baseline followed by a macOS maintenance
suffix, for example `0.52.0-macos.2`. Never reuse an upstream tag or attach
community-signed assets to an upstream release.

Each release records both the selected upstream baseline and the exact fork
commit. Source changes remain on a reviewable branch and should be rebased or
merged deliberately when upstream advances; do not assume that the latest
upstream tag contains the macOS changes.

## Release contract

A maintained release must be:

1. built from a clean, tagged source commit;
2. tested on native macOS and packaged only for ARM64;
3. signed throughout with the stated Developer ID and Hardened Runtime;
4. accepted by Apple's notarization service and stapled;
5. Gatekeeper-accepted without bypasses;
6. published with updater metadata, blockmaps, and SHA-256 checksums;
7. downloaded again from GitHub and independently revalidated.

Unsigned previews may remain for historical traceability, but they must stay
marked as testing-only and must never be promoted to the maintained update feed.

## Secrets

Signing certificates, private keys, passwords, App Store Connect keys, and
notarization profiles are maintainer credentials. They belong in the macOS
Keychain or encrypted GitHub Actions secrets and must not enter Git history,
release assets, CI logs, support bundles, or handoff documents.

## Upstream handoff

Upstream may adopt the source, packaging configuration, entitlements, workflow,
tests, and documentation. It must create fresh artifacts with its own Developer
ID and notarization credentials; this fork's private signing material is never
transferred.

Apple's update trust is tied to the signer. If the official edition uses another
team, do not silently replace the community app through its updater. Publish a
final community notice, freeze the update feed, and provide an explicit manual
migration with backup and rollback instructions. Keep the last community
release available until that transition has been tested.
