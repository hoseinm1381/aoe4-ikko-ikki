# Ikkō-ikki 0.2.6

Refresh the catalog flag to match the in-game artwork. Keep the existing Dominion fix and gameplay unchanged.

## Release on merge

Merging this change into the upstream main branch triggers **Release Ikkō-ikki 0.2.6**.
The workflow downloads the exact 0.2.5 release, verifies its ZIP and archive,
builds the package with the new lossless flag and checks its SHA-256 against the reviewed build.
It publishes ikko_ikki-v0.2.6 in this repository, verifies the GitHub asset and then updates
garrison-publish.json. It preserves the selection tags and refuses a superseded version
or a conflicting asset. The catalog checks opted-in updates every 30 minutes.

Actions must be enabled and the job needs permission to write repository contents.
The workflow only runs for this release script on main or by manual dispatch.
If a run is interrupted, check the Actions log and retry it on main. A matching
release can be reused without uploading a second ZIP. Do not replace release assets.

## Local build

Use Python 3.13.3 on Windows with the published 0.2.5 ZIP.
Run this from the repository root in a fresh output directory.

    python release-build/catalog.py ikko_ikki-0.2.5.zip --out dist

Expected SHA-256 for ikko_ikki-0.2.6.zip

    ebe8386c7f64a046e12deaed05ecd4c4c29f54db1eff1c7efa8a4e971ea221b0

The local build stops after validation. The publisher script is restricted to the upstream workflow.
