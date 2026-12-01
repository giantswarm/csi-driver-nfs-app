# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update upstream csi-driver-nfs chart to v4.13.6.
- Update architect to v10.17.4 (giantswarm/csi-driver-nfs-app#92)
- Update mikefarah/yq to v4.54.3 (giantswarm/csi-driver-nfs-app#93)
- Align vendir configuration and generate values.schema.json on changes.
- Update architect to v10.18.0 (giantswarm/csi-driver-nfs-app#101)
- Update architect to v10.19.0 (giantswarm/csi-driver-nfs-app#105)

### Added

- Run the sync script automatically on Renovate vendir branches and push the result for review.
- Add a check which fails a pull request if the sync script was not run.
- Add shared helpers file to sync dir.
- Add Github action to create an issue in `giantswarm/giantswarm` for Team Rocket on vendir updates.
- Swapped helm schema gen plugin to use a maintained plugin.

- Create the vendir update issue as the `giantswarm-project-automation` GitHub App instead of architectbot's `ISSUE_AUTOMATION` token, and take the board item when the board's auto-add adds it first (giantswarm/giantswarm#38800).
- Use the `giantswarm-release` GitHub App instead of the taylorbot personal access token to push sync commits.
- Update upstream csi-driver-nfs chart to v4.13.5.
- Update architect to v10.10.0 (giantswarm/csi-driver-nfs-app#57)
- Update architect to v10.11.1 (giantswarm/csi-driver-nfs-app#58)
- Update carvel-dev/vendir to v0.46.3 (giantswarm/csi-driver-nfs-app#70)
- Update architect to v10.14.9 (giantswarm/csi-driver-nfs-app#73)
- Update architect to v10.14.10 (giantswarm/csi-driver-nfs-app#74)
- Update architect to v10.14.18 (giantswarm/csi-driver-nfs-app#79)
- Update architect to v10.15.1 (giantswarm/csi-driver-nfs-app#81)
- Update architect to v10.16.3 (giantswarm/csi-driver-nfs-app#82)
- Update architect to v10.16.6 (giantswarm/csi-driver-nfs-app#86)
- Update upstream csi-driver-nfs chart to v4.13.6.
- Update architect to v10.16.7 (giantswarm/csi-driver-nfs-app#88)

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Fix changelog generation script.
- Use Linux tools to manipulate chart label instead of an inscrutable Perl command.
- Ensure Renovate always updates all instances of the release version in `vendir.yml`.

## [1.3.0] - 2026-03-23

### Changed

- Update to upstream `v4.13.1` to mitigate CVE-2026-3864.

## [1.2.0] - 2026-01-26

### Added

- Added additional annotations to Chart.yaml.

## [1.1.1] - 2025-10-20

### Changed

- Update to oficial Giant Swarm catalog.

## [1.1.0] - 2025-09-29

### Changed

- Upgrade app to upstream version `4.11.0`

## [1.0.0] - 2024-11-05

### Added

- Initial release of upstream version `4.9.0`

## [0.1.0] - 2024-11-05

- changed: `app.giantswarm.io` label group was changed to `application.giantswarm.io`

[Unreleased]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/csi-driver-nfs-app/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/giantswarm/csi-driver-nfs-app/releases/tag/v0.1.0
