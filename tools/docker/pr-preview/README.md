<!--
 Licensed to the Apache Software Foundation (ASF) under one
 or more contributor license agreements.  See the NOTICE file
 distributed with this work for additional information
 regarding copyright ownership.  The ASF licenses this file
 to you under the Apache License, Version 2.0 (the
 "License"); you may not use this file except in compliance
 with the License.  You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing,
 software distributed under the License is distributed on an
 "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 KIND, either express or implied.  See the License for the
 specific language governing permissions and limitations
 under the License.
 -->

# CloudStack PR preview

Run any open pull request's build locally, with the simulator, in one
container, without building CloudStack yourself:

```bash
export RUNNER_IMAGE=ghcr.io/shwstppr/cloudstack-pr-preview-runner:main   # optional, see below
./cs-pr-preview.sh up 15131
```

This downloads the build that **Simulator CI** (`.github/workflows/ci.yml`)
already made for the PR's latest commit, starts MySQL and the management
server from it, deploys simulator zones and serves the PR's UI.

> **Not an Apache CloudStack release.** These are unreleased development
> builds of unreviewed code, for testing pull requests only. The simulator
> exercises business logic and APIs; there are no real hypervisors, system
> VMs, networking or storage.

## Requirements

- Linux or macOS, with Docker and the Docker Compose plugin
- [GitHub CLI](https://cli.github.com/) **logged in** (`gh auth login`).
  GitHub requires a token to download Actions artifacts, even for public
  repositories. Any account works; no special permissions are needed.
- `jq`, `curl`, `unzip`, `tar`
- About 2 GB free memory for the container; about 4 GB more while the UI
  builds

## Usage

```bash
./cs-pr-preview.sh up <pr>                 # fetch the PR build and start it
./cs-pr-preview.sh logs <pr>               # follow startup and the management server log
./cs-pr-preview.sh down <pr>               # stop and remove the container
./cs-pr-preview.sh clean [<pr>|--all]      # delete cached builds (--all: also shared caches)
```

When it's up:

| What | Where |
|---|---|
| UI | `http://localhost:8080/client/` (admin / password) |
| API | `http://localhost:8080/client/api` |
| Unauthenticated admin API (Marvin, cmk) | `http://localhost:8096/client/api` |

If 8080 or 8096 is taken, the next free port is used and printed. Ports are
bound to `127.0.0.1` only, because 8096 needs no login.

Startup ends with `==> Ready` in `logs`. Management server output is
prefixed `[ms]`; inside the container it is
`/var/log/cloudstack/management/management-server.out`.

### Options

| Option | Meaning |
|---|---|
| `--zone <cfg>` | Simulator zones to deploy. Default `advdualzone` (two advanced zones, as CI uses). Also `advanced`, `advancedsg`, `basic`, `dualsim` (from `setup/dev/` at the PR commit), a path to your own Marvin `.cfg`, or `none`. |
| `--no-ui` | API only; skips getting the UI. |
| `--run <run-id>` | Use a specific Simulator CI run instead of the one for the PR's latest commit. |
| `--fetch-only` | Download and prepare, but don't start a container. |

| Environment | Default | Meaning |
|---|---|---|
| `HTTP_PORT`, `API_PORT` | first free from 8080 / 8096 | Host ports |
| `BIND` | `127.0.0.1` | Host address to bind; `0.0.0.0` exposes it to your network |
| `CS_PREVIEW_HOME` | `~/.cache/cs-pr-preview` | Cache folder |
| `DL_JOBS` | `8` | Parallel connections for artifact downloads |
| `KEEP_ARTIFACT` | `false` | Keep the downloaded zip and tarball after extracting |
| `UI_FROM` | `auto` | `artifact`, `build`, or `auto` (artifact, else build); see below |
| `UI_NODE` | `16` | Node version for UI builds (matches `ui.yml`) |
| `UI_BUILD_MEM_MB` | `8192` | Node heap for UI builds |
| `UI_BUILD_CPUS` | unlimited | CPU limit for the UI build container |
| `KEEP_UI_SRC` | `false` | Keep the fetched `ui/` source after building |
| `JAVA_OPTS` | `-Xmx2G` | Management server JVM options |
| `RUNNER_IMAGE` | unset | Hosted runner image to pull, e.g. `ghcr.io/<owner>/cloudstack-pr-preview-runner:main`; unset builds it locally |

Several PRs can run at once; each is its own Compose project
(`cs-pr-<pr>`) on its own ports.

## How it works

1. `gh` finds the PR's latest commit and the Simulator CI run for it.
2. The run's `build-artifacts` artifact (about 1 GB) is downloaded in
   parallel ranged chunks and checked against the SHA-256 GitHub reports.
   Artifact storage limits each connection (about 200 KB/s has been seen),
   so one connection can take over an hour; eight take a few minutes.
3. Only what the runner needs is extracted (about 160 MB): the shaded
   management server jar and `client/target/lib`, config, database scripts,
   system VM template metadata and Marvin. A few small source files
   (`developer-prefill.sql`, zone configs) come from
   `raw.githubusercontent.com` at the same commit.
4. The UI for that commit is put in `ui/dist` (see below).
5. The runner container mounts it all read-only, deploys the schema with
   `DatabaseCreator` (what `mvn -Pdeveloper -Ddeploydb` runs), starts
   `ServerDaemon` the way the packages do, and deploys zones with Marvin.

### Runner image

The runner image (`Dockerfile`) holds no CloudStack code: one image serves
every PR. Set `RUNNER_IMAGE` to pull a hosted copy (about 1 minute, 282 MB
compressed); otherwise it is built locally on first use (about 7 minutes).

A public copy is currently hosted, temporarily, on a personal account:

- Image: `ghcr.io/shwstppr/cloudstack-pr-preview-runner:main`
- Page: <https://github.com/users/shwstppr/packages/container/package/cloudstack-pr-preview-runner>

To publish one elsewhere:

```bash
docker build -t ghcr.io/<owner>/cloudstack-pr-preview-runner:main .
docker push ghcr.io/<owner>/cloudstack-pr-preview-runner:main
```

### Cache layout

```
$CS_PREVIEW_HOME/
  pr-<pr>/<commit>/   extracted build + ui/dist for one commit; reused by later `up`s
  ui-cache/           node_modules per package-lock.json hash (shared between PRs)
  npm-cache/          npm download cache (shared)
```

A new commit on the PR gets its own folder. `clean <pr>` removes one PR,
`clean` all PRs, `clean --all` also the shared UI caches.

## UI

The UI always ends up as `pr-<pr>/<commit>/ui/dist`, which the container
serves at `/client/` exactly as the packages do. Where it comes from is
swappable with `UI_FROM`:

- **`build`**: fetch `ui/` at the commit from `codeload.github.com` and run
  `npm install && npm run build` in a throwaway `node:16` container, the
  same steps as `ui.yml`. `node_modules` is shared between PRs with the same
  `package-lock.json`, which skips `npm install` and keeps webpack's build
  cache warm.
- **`artifact`**: download an artifact named `ui-dist` (override with
  `UI_ARTIFACT`) from the `ui.yml` run for the commit, containing the
  contents of `ui/dist`. CI doesn't upload this today; see the proposal
  below.

- **`auto`** (default): `artifact` if it exists, otherwise `build`.

## Proposal: CI changes

Neither change below is needed for this tool to work. Each removes a
step's cost: the first, the local UI build; the second, most of the
server artifact download.

### Publish the UI build from `ui.yml`

`ui.yml` already runs `npm run build` for every PR and push, then discards
the result. Uploading it would let this tool download the UI (about 15 MB,
in parallel with the server build) instead of building it locally. That
saves 5–12 minutes per PR, removes the need for Node, and gives every
tester the same bytes CI built.

Measured on PR 15131 (12-core laptop, about 8.5 MB/s total download over
8 connections), in minutes:

| Step | UI built locally, first time | UI built locally, caches warm | UI from `ui-dist` artifact |
|---|---|---|---|
| Server artifact download | 5 | 5 | 5 |
| UI download | — | — | 0 (about 1, in parallel with the server artifact) |
| Extract | 0.5 | 0.5 | 0.5 |
| UI build | 12.5 | 4.7 | — |
| Schema and management server start | 5 | 5 | 5 |
| **Time to UI login** | **~23** | **~15** | **~10.5** |
| Node and npm on the tester's machine | needed | needed | not needed |
| Disk for UI caches | ~1.4 GB | ~1.4 GB | none |

All three assume the runner image is already present (add about 1 minute
to pull it, or about 7 to build it, once per machine). "First time" means
the first build for a given `package-lock.json`; it also pulls `node:16`
once. Zone deployment (`advdualzone`) adds about 2.5 minutes after login in
every case.

The change only adds a step after the existing "Build UI" step; nothing
else in the workflow changes:

```yaml
      - name: Upload UI build
        uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7.0.1
        with:
          name: ui-dist
          path: ui/dist/
          retention-days: 7
```

- It runs only if "Build UI" succeeds, which includes lint and unit tests.
- Storage: one ~15 MB zip per run, kept 7 days.
- No change is needed here: `UI_FROM=auto` (the default) uses `ui-dist`
  whenever the commit has one and builds locally otherwise.

### Smaller server artifact from `ci.yml`

`build-artifacts` is about 1 GB: every `target/` directory plus the
CloudStack part of `~/.m2`, in one zip. GitHub serves an artifact only as a
single zip, so this tool downloads all of it and then extracts the roughly
150 MB it needs. With artifact storage limiting each connection, that
download takes about 5 of the 10 minutes in the best case above.

The fix is to split the same files into two artifacts, without
duplicating anything:

- a small runtime artifact with only what a running management server
  needs (the shaded client jar and its libraries, config, database
  scripts, system VM template metadata and Marvin), about 150 MB
  compressed, measured on a PR's extracted files;
- the rest of the build output and `~/.m2` part, as now.

The test jobs would download and extract both, so they get exactly the
files they get today, and storage per run stays the same. This tool would
download only the runtime artifact, falling back to `build-artifacts` for
older runs.

Retention could also differ between the two. `build-artifacts` sets no
`retention-days` today, so the repository default applies; there are about
1,650 of them, roughly 1.7 TB. The large artifact only needs to live long
enough to re-run failed test jobs, while the small runtime one could be
kept longer so older PRs can still be previewed.

Expected effect, from the measured download speed (about 8.5 MB/s):

| Step | Today | With a runtime artifact |
|---|---|---|
| Server artifact download | ~5 min (1 GB) | under 1 min (~150 MB) |
| Extract | ~0.5 min | ~0.2 min |
| Time to UI login with `ui-dist` (warm machine) | ~10.5 min | ~6 min |
| Disk needed during download | ~2 GB | ~0.3 GB |

## Timings seen

PR 15131 on a 12-core laptop, with about 8.5 MB/s total download over 8
connections:

| Step | Time |
|---|---|
| Runner image: pull hosted copy / build locally (once) | about 1 min / about 7 min |
| Server artifact download (1 GB, 8 connections) | about 4–6 min |
| UI build: first for a `package-lock.json` / later PRs with the same lock | about 12.5 min / about 4.7 min |
| Container start to `==> Ready` (schema, management server, `advdualzone`) | about 7.5 min, UI login usable after about 5 |

Putting those together, to UI login:

| Scenario | About |
|---|---|
| Clean machine, UI built locally | 25 min |
| Warm machine (runner image and UI caches present) | 15 min |
| Warm machine, UI from the proposed `ui-dist` artifact | 10 min |
| Same commit again (everything cached) | 5 min |

## Troubleshooting

- **`No ci.yml run found` / `no 'build-artifacts' artifact yet`**: CI hasn't
  built the PR's latest commit yet. Wait for the Simulator CI build job, or
  use `--run` with an earlier run.
- **Artifact expired**: GitHub deletes artifacts after their retention
  period; push a new commit or re-run CI.
- **Download stopped**: run `up` again; finished chunks are reused.
- **`another download (pid …) is using …`**: a second `up` for the same
  commit is running; wait for it.
- **UI build failed**: see the npm output; `--no-ui` still gives you the API.
- **Debugging**: `docker exec -it cs-pr-<pr>-cloudstack-1 bash`.
