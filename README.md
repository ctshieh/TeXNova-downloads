# TeXNova Downloads and Bundles

This repository is the public distribution index for TeXNova. Approved app and bundle files are hosted as GitHub Release assets. The catalog is currently empty. A release appears here only after its redistribution and platform checks are complete.

## Catalog

catalog.json lists the current version of each separately downloadable component. Each bundle has a category, version, compatibility details and a complete list of the packages or resources it contains.

Fields per entry: id, kind (app or bundle), category, name, version, revision (increasing integer), channel (alpha, beta, rc, stable), platform (win-x64, mac-arm64, mac-x64, mac-universal, linux-x64, linux-arm64, any), engines, description, tag, fileName, bytes, sha256, and contents (name, version, license per item). Use platform any only for platform-independent bundles.

## Release procedure

1. Confirm redistribution rights. Include the applicable license and notices inside each artifact. Preserve original font filenames. Record platform, engine and component versions.
2. Build and test through the appropriate native desktop entry point. Publish only approved artifacts to a versioned GitHub Release, using a new tag and asset name for each revision.
3. Compute SHA-256 and byte size from the final asset, update catalog.json on main, then read back the public catalog and test a download. Do not replace an existing asset at the same version.
4. Keep unreleased source, private data, credentials and signing keys outside this distribution repository.

TeXNova checks the catalog on request and verifies the file size and SHA-256 before keeping a download. Downloads require review and manual installation.
