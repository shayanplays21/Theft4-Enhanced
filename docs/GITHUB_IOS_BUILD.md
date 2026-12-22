# GitHub Actions iOS build

The **iOS iPad Release** workflow builds an unsigned ARM64 IPA on a GitHub-hosted
macOS runner. It prepares the repository's pinned dependencies, exports and
compiles the complete Theft4 Metal shader corpus, then invokes the repository's
own Release/IPA packaging script. The direct Metal build skips the optional
XeniOS/MoltenVK Vulkan capability probe; it does not try to build XeniOS's
macOS-only MoltenVK targets for iOS.

## Run it

1. Open the repository's **Actions** tab.
2. Select **iOS iPad Release**.
3. Choose **Run workflow** and keep the app version at `0.3.2` unless the
   `CFBundleShortVersionString` in `ios/Theft4/Info.plist.in` has changed.
4. Open the completed run and download **Theft4-iPad-unsigned-IPA** from its
   Artifacts section.

The workflow does not require an Apple signing certificate. The resulting IPA
is deliberately unsigned and must be re-signed with a compatible sideloading
tool before installation. It does not package GTA game files, an AES key, or
user texture caches.

## What the workflow checks

- Xcode and the iPhoneOS SDK are available.
- The direct Metal release is configured without the optional Vulkan probe.
  If a complete iPhoneOS MoltenVK archive set is explicitly supplied, the
  release script validates all five archives before enabling that probe.
- Both game and host Metal shader compilations produce non-empty, rejection-free
  reports and their manifests.
- The Theft4 Release build passes the repository's optimization/privacy checks.
- The packaged IPA contains an ARM64 device executable and a valid app Info.plist.
- The IPA and its SHA-256 checksum are uploaded as a 14-day Actions artifact.

A successful workflow run proves that the IPA was produced. It does not prove
that the app launches or performs acceptably on an iPad 8th generation; that
still requires installation and device testing.
