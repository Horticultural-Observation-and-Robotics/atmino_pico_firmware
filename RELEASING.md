# Releasing and maintaining

For maintainers of atmino_pico_firmware. To install the firmware, see the [README](README.md).

**Contents:** [Versions](#versions) · [Releasing a new version](#releasing-a-new-version) ·
[When a release fails](#when-a-release-fails) · [Publishing an existing tag](#publishing-an-existing-tag) ·
[Test builds](#test-builds) · [Updating the libraries](#updating-the-libraries) ·
[Updating the Pico SDK](#updating-the-pico-sdk) · [How the workflow works](#how-the-workflow-works)

## Versions

The version is set in one place, `project(atmino VERSION x.y.z ...)` in `CMakeLists.txt`. The
firmware prints it at boot and the `.uf2` carries it (`picotool info`); both take it from there.

Use [semantic versioning](https://semver.org/):

| Change | Example | Bump |
|---|---|---|
| Something that talks to the node has to change too: MQTT topics, payload keys, commands | topics gained the hostname (1.0.0) | major: 1.4.2 → 2.0.0 |
| A new feature that older receivers can ignore | a new sensor value in the JSON | minor: 1.4.2 → 1.5.0 |
| A fix with no change to what the node sends or accepts | a sensor read retry | patch: 1.4.2 → 1.4.3 |

A major version needs a note in `CHANGES.md` on what to update (HORTIS, scripts, other
subscribers), as in 1.0.0.

## Releasing a new version

Releases are built by GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)):
pushing a version tag builds the firmware for the Pico 2 W and the Pico W and publishes a release
with the files.

1. Change the version in `CMakeLists.txt`. Nothing else holds the version: the README links to the
   latest release, and its `v1.0.1` boot line is only an example.
2. Add a section at the top of `CHANGES.md`, headed `## x.y.z (YYYY-MM-DD)`. It becomes the release
   notes, so write it for the people who flash the nodes.
3. Commit, tag and push:
   ```bash
   git commit -am "Release vX.Y.Z"
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push && git push --tags
   ```
4. Follow the build in the repository's **Actions** tab. A few minutes later the release appears
   under **Releases** with the `.uf2` and `.elf` files for both boards, `SHA256SUMS`, the
   CHANGES.md section and installing instructions.
5. Flash one node of each board type from the release and check the boot line
   (`[BOOT] atmino firmware vX.Y.Z ...`) and its MQTT messages.

A tag with a suffix (`v1.1.0-rc1`) makes a **pre-release** of that version: it isn't shown as the
latest release, so the README's download link keeps pointing at the last full one. The version in
`CMakeLists.txt` stays `1.1.0`.

The release notes are read from `CHANGES.md` on `main` (or from the tag, if `main` has no section
for the version), so a typo fixed on `main` after tagging still reaches the release when it is
published. Once published, edit the text on GitHub directly.

## When a release fails

The workflow stops and publishes nothing when:

- the tag doesn't match the version in `CMakeLists.txt` (tag `v1.0.1`, CMake `1.0.0`);
- `CHANGES.md` has no `## x.y.z` section for the version;
- a build fails, or the `.uf2` doesn't carry the expected version.

The run in the Actions tab shows which. Fix the cause on `main`, then move the tag to the fixed
commit, which starts the workflow again:

```bash
git tag -fa vX.Y.Z -m "vX.Y.Z"
git push --force origin vX.Y.Z
```

Only move a tag that has no published release yet. Once people may have downloaded a version,
release a new patch version instead.

If the build works but publishing fails with a permission error, check **Settings → Actions →
General → Workflow permissions**: the workflow asks for `contents: write` in its release job, which
an organisation policy can forbid.

## Publishing an existing tag

A tag pushed before the workflow existed (like `v1.0.0`), or one whose release was deleted, can be
published by hand: **Actions → Build and release → Run workflow**, enter the tag (`v1.0.0`) and
run. It builds the code at that tag, not `main`. Running it for a tag that already has a release
replaces the release's files and keeps its text.

## Test builds

Every push to `main` and every pull request is built for both boards, without a release. Each run
in the Actions tab has the files as downloadable artifacts (`firmware-pico2_w`,
`firmware-pico_w`), for trying a change on a node before releasing it. **Run workflow** with the
tag left empty does the same for any branch.

## Updating the libraries

The libraries are git submodules in `lib/`, pinned to a tagged version. To move to a new one:

```bash
cd lib/pico_captive_connect && git fetch --tags && git checkout v0.2.0 && cd ../..
cd lib/pico_common_sensors_lib && git fetch --tags && git checkout v0.2.0 && cd ../..
git add lib && git commit -m "Update libraries to v0.2.0"
```

Build, flash and check a node, then release. The libraries' versions are printed at boot next to
the firmware's.

## Updating the Pico SDK

Release builds use a fixed Pico SDK release, `PICO_SDK_VERSION` near the top of the workflow
(`2.3.1`), so the same tag always builds the same firmware. A local build without `PICO_SDK_PATH`
downloads the SDK's `master` branch unless `PICO_SDK_FETCH_FROM_GIT_TAG` is set (the README sets
it to the same version).

To move to a newer SDK, change `PICO_SDK_VERSION` in the workflow and the version in the README's
build instructions, check that the test build passes, and mention it in `CHANGES.md`.

## How the workflow works

`.github/workflows/release.yml` has two jobs:

**build** runs once per board (`pico2_w`, `pico_w`), side by side:
1. checks out the code (the tag, when releasing) and fetches the libraries. `.gitmodules` uses SSH
   addresses (`git@github.com:...`), which GitHub's machines can't use without a key; the
   libraries are public, so the workflow fetches them over HTTPS instead;
2. reads the version from `CMakeLists.txt` and, when releasing, compares it with the tag;
3. installs the ARM compiler from Ubuntu and downloads the pinned Pico SDK;
4. builds, names the files `atmino-<version>-<board>.uf2` / `.elf`, and checks with picotool that
   the `.uf2` carries the version;
5. keeps the files as the run's artifacts.

**release** runs only for a tag (pushed, or entered in Run workflow), after both builds succeed: it
collects the files, writes `SHA256SUMS`, writes the notes (the `CHANGES.md` section plus
installing instructions) and creates the GitHub release, or replaces the files of an existing one.

It needs no secrets: the libraries are public, and the release is created with the token GitHub
gives every run.
