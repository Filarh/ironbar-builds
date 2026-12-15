# ironbar-builds

CI builds of [ironbar](https://github.com/JakeStanger/ironbar) including the not-yet-merged
PR [#1729](https://github.com/JakeStanger/ironbar/pull/1729) by MrFantOlas
("feat(volume): hide application's input/output from the device box", adds `app_blacklist`).

- Built unmodified from `refs/pull/1729/head` as an Arch package (`PKGBUILD`, based on the official Arch one), in an `archlinux:latest` container, `RUSTFLAGS=-C target-cpu=haswell`.
- Runs daily; rebuilds only when the PR head changes. Once the PR is merged it builds upstream master once (tag `upstream-<sha>`) and the release notes say so.
- Releases: tag `pr1729-<shortsha>`, asset `ironbar-<ver>-x86_64.pkg.tar.zst`.
