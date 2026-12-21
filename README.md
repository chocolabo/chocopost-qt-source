# ChocoPost Qt Source

This public repository provides corresponding source materials for the Qt,
Qt for Python (PySide6), Shiboken6, and other third-party components included
in ChocoPost Windows x64 binary distributions.

**This repository does not contain the ChocoPost application source code.**
The application source repository is maintained separately:
https://github.com/chocolabo/chocopost

## Corresponding source releases

Source packages are intended to correspond to a specific ChocoPost binary
release and architecture. Do not assume that a source package is suitable for
a different binary merely because the Qt version is the same.

- [Source releases](https://github.com/chocolabo/chocopost-qt-source/releases)

Each release should identify the exact ChocoPost version, target architecture,
Qt / PySide6 / Shiboken6 versions, OpenSSL version where applicable, and the
matching binary build.

## Initial target

The initial source package is being prepared for ChocoPost Windows x64 1.0.0.

| Component | Version |
|---|---|
| Qt Base | 6.12.1 |
| Qt SVG | 6.12.1 |
| Qt Image Formats | 6.12.1 |
| PySide6 | 6.12.1 |
| Shiboken6 | 6.12.1 |
| Python | 3.14.11 |
| OpenSSL | 3.5.10 |

The exact binary identity and corresponding runtime file information must be
included in the release-specific manifest before publication.

## Expected release assets

A corresponding-source release is expected to provide:

- The complete source archives for the relevant components.
- The source package manifest containing SHA-256 hashes and file sizes.
- Build instructions for the relevant target platform.
- A modified-library replacement and verification guide.
- Applicable license texts, notices, and third-party attribution information.
- A checksum file for the downloadable source archive.

Read the release documentation and verify the checksums before using the
source materials.

## Licensing

This repository is intended to help recipients locate source materials and
the information needed to exercise rights under the applicable third-party
licenses.

A source archive being available does not, by itself, establish that all
license obligations have been satisfied. The exact binary-to-source
correspondence, applicable license for each distributed component, required
application code or relinking materials, and practical modified-library
replacement procedure must be reviewed for each release.

Third-party license terms take precedence over any conflicting repository
statement. This repository does not grant additional rights to third-party
software.

## Important

Do not use a source package for a binary unless its release documentation
identifies that binary as the corresponding build.

ChocoPost application source code is not included in this repository.
