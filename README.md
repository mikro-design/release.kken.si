# release.kken.si

Public releases of the tools on [kken.si](https://kken.si/). The source
repositories are private; each one's release workflow publishes here.

| Product | Site | Tags |
| --- | --- | --- |
| embsim | [re.kken.si](https://re.kken.si/) | `embsim-v*` |
| Airwolf | [airwolf.kken.si](https://airwolf.kken.si/) | `airwolf-v*` |

## Layout

- **Releases** are tagged `<product>-v<version>`, with the binaries and their
  checksums as assets.
- **`<product>/`** holds that product's README, changelog, licence and manual,
  committed at the same tag, so the documentation at a tag matches the
  binaries released with it.

The sites read the newest release for their product from the GitHub API and
the manual from this repository at that tag, so a release appears on kken.si
without a deploy.

Each product keeps its own licence: see `<product>/LICENSE`.
