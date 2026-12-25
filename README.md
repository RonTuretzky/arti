# Temporary Arti descriptor phase-budget backport

This user-controlled source fork contains the published `tor-dirclient` and `tor-hsclient` 0.46.0 crates from the Tor Project, with their original source attribution and MIT/Apache-2.0 licensing retained. It is not the official Arti repository. Canonical upstream: https://gitlab.torproject.org/tpo/core/arti . Archive checksums and the upstream source commit are recorded in PROVENANCE.json. Published manifests intentionally keep the other dependencies on crates.io; this avoids moving or downgrading unrelated Arti components when only these two crates are patched.

The correction preserves the circuit-derived request write/flush/header deadline and lets the body use the existing fixed ten-second read limit. Progress does not reset that limit. Timeout classification, retries, request count, byte/decompression bounds and descriptor validation are preserved. No diagnostics or deployment data are included.

This is temporary pending upstream acceptance and a compatible release. ShadeNet pins an exact commit, never a moving branch. Remove the overrides after upstream provides the correction. Current upstream has a different body default, so consuming a future release requires checking that policy explicitly.

Run the complete tests for these two crates with `cargo test --workspace --all-features --locked`. The focused in-memory regression uses Arti's existing mock runtime and does not make network requests. The full Arti application workspace is not part of this two-crate backport.

Related: https://github.com/dmarzzz/shade-tree-node/issues/555
