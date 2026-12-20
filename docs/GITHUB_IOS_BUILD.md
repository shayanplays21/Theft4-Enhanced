# GitHub Actions iOS build

The iOS target is not self-contained in the source checkout. The release script
requires five prebuilt iPhoneOS ARM64 MoltenVK/SPIRV archives, a complete compiled
Metal shader bundle, and the XeniOS-generated shader directory. The workflow
therefore does not pretend it can manufacture those proprietary/game-derived
inputs from source alone.

## Prepare one dependency archive

Create a `.tar.gz` with these exact top-level directories:

```
MoltenVK/
  libMoltenVK.a
  libMoltenVK_ShaderConverter.a
  libMoltenVK_Common.a
  libspirv-cross.a
  libSPIRV-Tools.a
metal/
  manifest.tsv
  *.metallib
  Host/
    HOST_SHADER_MANIFEST.json
    *.metallib
generated/
  (the generated XeniOS shader files expected by the CMake build)
```

Use real iPhoneOS device archives, not macOS or simulator builds. Include the
full shader set and its manifests, not only a sample subset. Do not put GTA game
files, AES keys, private captures, or user texture caches in this archive.

Host the archive at an HTTPS URL accessible to GitHub Actions and calculate its
SHA-256:

```sh
shasum -a 256 theft4-ios-deps.tar.gz
```

## Run the build

1. Open the repository's **Actions** tab.
2. Select **iOS iPad Release** and choose **Run workflow**.
3. Enter the HTTPS dependency archive URL, its SHA-256, and the expected app
   version (currently `0.3.2`).
4. Wait for the run to finish, then open its **Artifacts** section and download
   `Theft4-iPad-unsigned-IPA`.

The workflow verifies the archive checksum and required files, initializes the
pinned public source dependencies, runs the repository's Release build and
privacy/optimization checks, packages the app, and uploads an unsigned IPA plus
a SHA-256 checksum. The IPA must be re-signed with a compatible sideloading tool
before installation. This workflow does not need an Apple signing certificate
or a game AES key.

A successful workflow run is the first proof that the IPA was built. A green
workflow alone does not prove the app launches or runs smoothly on an iPad 8th
generation; that still requires installation and device testing.
