# Changelog

All notable changes to this package are documented in this file. The entries after 0.1.0 are written by
[Changesets](https://github.com/changesets/changesets) when the release pull request is merged; do not edit
the new sections by hand. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
the package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.1.0

- `CameraShotVolume`: a box that picks a fixed shot, with priority, cut or blend, field of view and a shot id.
- `FixedViewCamera`: follows a subject by choosing the shot of the volume it stands in, with hysteresis at the borders, and an inspection override for close-ups.
- `CameraShotVolume.Select`: the pure choice, usable in tests.
