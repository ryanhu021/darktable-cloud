# Brainstorm notes, December 2026

A record of the brainstorm held from 11 to 14 December 2026 between the owner and Claude. `docs/brainstorming.md` holds the owner's tenets and ideas and was not changed.

## 1. Status

The project is paused. The brainstorm produced a design for a self-hosted cloud catalog built around darktable (sections 6 to 8). Research into existing software, and the owner's own restatement of the problem, then showed that most of the need can be met by changing the current workflow. The next step is to use the workflow in section 3 for a few weeks and build only what still hurts.

Nothing in sections 6 to 8 has been built or tested. Prices and free-tier limits in this document were quoted from memory unless a source is linked.

## 2. The problem

In the owner's words:

> currently, i import my raws from sd card to apple photos, copy them to my darktable catalog, do the edits in darktable, export, and drag back into apple photos to share. i want a raw workflow like lightroom cc with its cloud storage and occasional mobile editing but with the power of spektrafilm.

Background from the session:

- The owner uses desktop darktable, and used Lightroom CC and Classic until a student discount ended.
- The two pains that matter most are no cross-device sync and fragile manual storage. The lack of phone editing matters less: in Lightroom mobile the owner mostly looked at, organized, and shared photos.
- The library is under 5,000 raws (up to about 150 GB). Most are Fujifilm RAF, with some Nikon, Leica, and iPhone raw.
- Raws are also kept on an external drive.
- The library is on an Apple silicon Mac, which is a different machine from the one used for development.

## 3. Workflow to try first

| Step today | Change |
| --- | --- |
| Import the card into Apple Photos, then copy to the darktable folder | Import the card straight into the darktable folder. Stop putting raws in Photos. |
| Photos is the cloud copy of the raws | Keep the darktable folder in iCloud Drive on the plan already paid for, or run a versioned backup tool to Backblaze B2 for about a dollar a month. |
| Export, then drag the files into Photos | Export to one folder. A small script imports new files into Photos, which is scriptable on macOS. A darktable Lua hook can run the script so that export is one click. |
| Share from Photos | No change. The export reaches the phone through iCloud Photos. |

This makes the loop import, edit, export.

An untested sketch of the import command:

```applescript
tell application "Photos"
    import {POSIX file "/path/to/export/IMG_0001.jpg" as alias} skip check duplicates yes
end tell
```

Two things to check before relying on this workflow: how darktable behaves when iCloud Drive offloads a raw to save disk space, and how reliable the Photos import is when a script calls it.

The workflow does not provide three things:

- Edits that appear on the phone without an export.
- Browsing of unexported raws on the phone.
- Phone editing with spektrafilm. No existing tool offers this. A version that applies a saved style and waits a minute for the render is moderate work. A version that feels like editing needs a persistent render engine and a GPU, which does not fit the cost ceiling in section 6.1.

If one of these still hurts after a few weeks, it becomes the project.

## 4. Existing software

Researched on 14 December 2026. The researcher read each linked page that day.

| Software | Covers | Does not cover |
| --- | --- | --- |
| [Immich](https://docs.immich.app/features/xmp-sidecars/) v3.3.0 | Hash-checked upload, trash, web and phone apps, raw files, star rating and tags merged into the existing sidecar | Native S3 storage, previews that show darktable edits, color labels. Needs 6 GB of memory. |
| [PhotoPrism](https://docs.photoprism.app/developer-guide/metadata/xmp/) | Converts raws with `darktable-cli` and passes the sidecar, so the edit shows | Re-rendering when the sidecar changes, reading ratings from the sidecar, writing back |
| [darktable-api-web](https://github.com/mmcc-xx/darktable-api-web) with a darktable fork | A phone-friendly web interface on a headless darktable engine, with full edits | Authentication, storage, sync. Experimental, one author. |
| Syncthing or a cloud drive, the recipe in [darktable's manual](https://darktable-org.github.io/dtdocs/en/special-topics/multiple-computers/) | Two-way file sync between machines | Per-field merging of sidecars, protection from propagated deletes |
| RapidRAW with Immich | Edits and ratings synced through Immich | darktable's engine and spektrafilm |

Nothing covers the whole plan. No existing project provides previews that follow the current sidecar, round trips of darktable's color labels and reject mark, or write-once S3 storage of originals with strict deletion rules.

The darktable maintainers do not plan to build any of this. They closed a [sync request](https://github.com/darktable-org/darktable/issues/18599) with the comment that it "needs to be an add on package", closed a [mobile request](https://github.com/darktable-org/darktable/issues/14876) with "we probably never have darktable on such platforms", and closed a [server request](https://github.com/darktable-org/darktable/issues/5904) in 2020. A 2026 [proposal for a headless API](https://github.com/darktable-org/darktable/issues/21340) is open and has met objections.

Lightroom with 1 TB costs 11.99 US dollars a month. The owner's cost target for a full build is to stay under that.

## 5. Findings that any build must respect

- At startup darktable shows a dialog and keeps either the sidecar or its own database for each changed photo. A running darktable can overwrite a sidecar that another program changed.
- Parallel `darktable-cli` runs collide on a database lock unless each has its own configuration directory. With a shared directory, a run can write no output and still exit with success.
- `darktable-cli` reloads the raw on every call. darktable developers called it a poor base for interactive editing.
- spektrafilm is a native module in darktable's main branch and in the 5.8 manual. It needs a data pack, and each edit records the pack's hash, so a server needs the identical pack. Release 5.8.0 was reported for 21 December 2026; this was not verified.
- No render timing was found for a 2-core ARM server. An M4 Pro takes 7 to 38 seconds on its CPU for a 40-megapixel Fujifilm edit.
- The server must run the same darktable version as the desktop, or a newer one.
- The size of the preview that Fujifilm cameras embed in a raw is unknown and may be smaller than the sensor resolution.

## 6. Design reached before the pause

The owner made these decisions one question at a time. Many were made before the problem statement in section 2 and may no longer apply. Section 6.7 says which.

### 6.1 Goals and constraints

| Topic | Decision |
| --- | --- |
| Purpose | A tool the owner needs, built well enough to become an open source product or a portfolio piece |
| Cost | As close to free as possible, with a ceiling of 5 US dollars a month for the owner's instance |
| Trust | The owner must be able to trust it with the whole library before switching |
| Users | The owner only. The data model allows more users, and nothing is built for them. |
| Catalog contents | Raw files only |
| Engine | darktable's own engine and sidecar format. A browser port can come later and be checked against the real engine with pixel comparisons. |
| First version | A synced catalog. Editing stays in desktop darktable. |
| Later editing targets | Full edits in a laptop browser, light edits on a phone |
| Timeline | No deadline. Order the work by risk. |
| Name | darktable-cloud, with a README notice that the project is unofficial. Rename only if the darktable maintainers object. No darktable trademark policy was found. |

### 6.2 Safety rules

- The sync agent has no code that removes files until an eviction system exists and is tested.
- Originals are write-once and verified by checksum on upload and on a schedule.
- A raw that goes missing on the laptop is treated as not downloaded. Only an explicit action in the web app deletes a photo, and that action moves the photo to a trash.
- The trash is emptied only by a separate confirmed action. The storage layer then keeps the objects for a further period.
- Every sidecar change is stored as a new version. Version history is a safety net with no interface, and a restore writes a new version.
- The whole library can be exported at any time as raws with sidecars that desktop darktable opens.
- A second bucket in another region is enough for a second copy, and is optional if deletion is hard enough.
- Before the sync agent touches the real library it runs once against a copy of the library, and the copy is compared byte for byte with the original. A fault-injection test suite also runs in CI.
- The owner declined operating-system file locks on the raws.

Each failure that a review looks for should have a mechanism that prevents it before review:

| Failure | Mechanism |
| --- | --- |
| A raw is lost or altered on the laptop | The sync agent has no code that writes or removes raws, and a CI check enforces this |
| A raw is lost in the cloud | The storage credentials cannot delete, and the bucket keeps versions |
| A local delete reaches the cloud | The sync agent's token has no delete permission in the API |
| A merge drops a field | A property test shows that a patch changes only its target fields |
| A stale preview is shown as current | A preview is addressed by the hash of the edit it was rendered from |
| A presigned URL is too broad | One function issues them, and tests assert one object and a short expiry |

### 6.3 Sync and data model

| Topic | Decision |
| --- | --- |
| Photo identity | The SHA-256 hash of the raw. Paths are metadata. |
| Source of truth | Versioned sidecars in object storage. The database is an index that can be rebuilt from the bucket. |
| Import | On the laptop, copy the card into the library folder and the sync agent uploads. Browser upload is for devices without the sync agent. |
| Local mirror | A cache. New imports stay local, older ones are evicted after a set age, and pinned albums are exempt. Eviction needs a verified cloud copy and synced sidecars. |
| Existing library | Adopt the current darktable folder in place |
| Metadata | Ratings, reject, color labels, and albums can change on the desktop and on the web. They merge per field, and the latest change wins. |
| Edit history stack | One unit that is never merged step by step. Only the desktop writes it in the first version. |
| Albums | Files stay in folders by import. Album membership is a tag in the sidecar. |
| Culling marks | darktable's own set: 0 to 5 stars, reject, five color labels |
| Change feed | The server keeps an ordered change log. The sync agent stores a cursor and polls about every 30 seconds. |
| darktable is running | The sync agent keeps uploading desktop edits and holds incoming changes until darktable quits |
| Sync agent state | A local database outside the photo folder, treated as a cache that can be rebuilt |
| Sync agent interface | A background service that starts at login, with a command line tool for status |
| Sync agent updates | Homebrew, upgraded by the owner. The sync agent does not update itself. |

### 6.4 Rendering

- The server runs headless darktable as background jobs. Slow renders are acceptable in the first version.
- Unedited photos show the preview that the camera embedded in the raw. The server renders only photos that have an edit.
- A full-size export is rendered on the first request and cached until the edit changes.
- Browsing uses screen-size previews. Full resolution loads on demand when the owner zooms, and a wait of several seconds is acceptable.
- The cache key for a render covers the edit history stack only, so a rating change does not cause a render.
- Desktop and server use the same pinned nightly build until darktable 5.8 is released, then 5.8 stable.

### 6.5 Server and storage

| Topic | Decision |
| --- | --- |
| Languages | Go for the server, sync agent, and render worker. TypeScript and React for the web app. Go was chosen over Rust for build speed, plain code, and prior art in file sync. |
| Deployment shape | One machine with Docker Compose, plus S3-compatible object storage |
| Compute | The owner's existing Oracle Cloud always-free ARM instance, 2 cores and 12 GB of memory, with nothing else on it |
| Object storage | Backblaze B2 to start, pending a check of presigned multipart upload, checksum verification, versioning, and object lock |
| Database | Postgres in a container, also holding the render job queue. The server takes a connection string, so a managed service is a configuration change. Tables that cannot be rebuilt from the bucket get a nightly dump to the bucket. |
| File transfer | Clients upload and download directly to storage with presigned URLs. The server never carries file bytes. |
| API | REST with a spec-first OpenAPI file, generated clients, a breaking-change check in CI, and Server-Sent Events for progress. Chosen over Connect. |
| Access | A public address with passkey login and device tokens for the sync agent. External sign-in can come later. |
| Privacy | The storage provider's encryption at rest is enough |
| Alerts | A health page in the web app, and email for a checksum mismatch or a device that stays silent |
| Deploy | CI publishes an image when a release is tagged. A timer on the server pulls newer tags and rolls back if the health check fails. |
| Releases | A bot keeps a release pull request open. The owner merges it, which creates the tag, the image, and the sync agent binaries. |

### 6.6 Web and phone app

- Lightroom CC is the reference for layout.
- The home view is all photos by capture date, newest first, with albums in a side rail and filters for stars, reject, and color label.
- The owner culls one photo at a time, full screen, and does not use keyboard shortcuts. The single-photo view comes first. Shortcuts with darktable's keys are a later addition.
- The phone can browse rendered previews, set ratings and albums, and save or share a full-quality render. It does not upload or work offline in the first version.
- The first slice the owner would adopt was a verified backup with a gallery: an upload-only sync agent, embedded previews by date, and the health page.
- The edits wanted on web and phone after the first version: apply a saved style, copy edits between photos, exposure and white balance, crop and rotate, a border on export, and switching film stocks in spektrafilm.

### 6.7 What the problem statement changes

Measured against section 2, the service that keeps a current darktable render of every photo in the cloud does most of the work, and it is the part that no existing tool provides. It was planned as a later slice and would move to the first.

The first version would need only one-way upload. A sync agent that never writes or removes anything on the laptop meets the safety rules by construction, and darktable's startup dialog stops mattering.

Phone ratings that merge into desktop sidecars, albums as tags, eviction, and pulling raws down to the laptop came from questions in the brainstorm and are not in the problem statement. They would wait for phone editing, which needs two-way sync anyway, or be dropped.

The owner did not confirm this smaller plan before the pause.

## 7. Development workflow

The model follows Anthropic's post [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), which the owner already applies in two earlier projects.

### 7.1 Decisions

| Topic | Decision |
| --- | --- |
| Hosting | A public GitHub repository with GitHub Actions |
| Outside contributions | Issues are welcome. No outside pull requests until the owner uses the project daily. |
| Instruction files | A root `AGENTS.md` of 40 to 100 lines with exact commands and the rules that apply everywhere. Component rules live in path-scoped rule files. The reviewer reads `REVIEW.md`, and it is not loaded in every session. Rules that must always hold are enforced in CI. |
| Enforcing the High tier | Coding agents push and merge as a separate GitHub account with write access only. `CODEOWNERS` lists the High paths, and branch protection requires the owner's approval for them. |
| CI time | Checks that block a pull request finish within 5 minutes, enforced with job timeouts. Slow tests run nightly and on High pull requests. |
| Tests | All automated tests run on fixtures in GitHub Actions and never on the owner's computer. Each incident becomes a test. |
| Fixtures | Freely licensed sample raws, fetched in CI and not committed, with sidecars written for the tests. Sync agent tests use synthetic bytes. The owner's photos never enter the repository. |
| Documents | Decisions go into a draft. The spikes in section 8 test it. The design is then published as `docs/design.md` and frozen, and later changes become decision records. |

Risk tiers:

| Tier | Touches | Checks | Who merges |
| --- | --- | --- | --- |
| Low | Docs, copy, styling | CI | A coding agent |
| Medium | Ordinary product code | CI and one Claude review | A coding agent, after every finding is answered |
| High | Anything that can lose, alter, or expose data, plus CI workflows and releases | CI, Claude review, security review, and the slow tests | The owner |

### 7.2 Running Claude in CI on a public repository

By default [`claude-code-action`](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) runs only for users with write access, rejects bots, and skips pull requests from forks. Text that outsiders write in issues and pull requests still reaches Claude when the owner starts a run on them. Several incidents in 2025 and 2026 used that path, including one that ended with stolen release credentials ([write-up](https://adnanthekhan.com/posts/clinejection/)).

Settings to apply, in priority order:

1. Restrict both Claude jobs to the owner and the coding agents' account with a job-level `if:` on `github.actor`.
2. Remove `show_full_output`. Its logs are public on a public repository.
3. Leave `allowed_non_write_users`, `allowed_bots`, and `allow_fork_prs` unset. Do not use `pull_request_target`.
4. Set `include_comments_by_actor` to the owner's login.
5. Give the job that holds the token no other secrets, read-only permissions, a narrow tool list without Bash, and a checkout with `persist-credentials: false`. Release jobs share no cache with it.
6. Require approval before workflows run for all outside contributors.
7. Pin the action at version 1.0.94 or later.

Standard GitHub runners, macOS included, are free and unlimited on public repositories.

### 7.3 Length of instruction files

No study found an optimal length. An [evaluation from ETH Zurich](https://arxiv.org/abs/2602.11988) found that instruction files do not generally raise task success and can raise cost by about 20 percent. Repository overviews did not help, and rules that an agent cannot infer from the code did. [Anthropic's guidance](https://code.claude.com/docs/en/memory) is under 200 lines per file, with only what Claude cannot find in the code. Imports do not reduce context cost. Rule files with a `paths:` header load only when matching files are read. The `AGENTS.md` files of Gitea, Kubernetes, Ghostty, Navidrome, Coder, and Grafana run from 28 to 191 lines.

## 8. Spikes planned before any building

The owner wanted three throwaway experiments run in parallel, all driven from the development machine, which would get SSH access to the server and a nightly darktable install.

1. Headless render. Run `darktable-cli` in a container on the 2-core ARM server against sample Fujifilm raws and sidecars, including a spektrafilm edit with its data pack. Measure seconds and memory for a screen-size preview and for a full-size export, check that the output matches the desktop, and measure the size of the embedded preview.
2. Sidecar round trip. Change a rating and a tag in a sidecar from outside darktable and confirm what the desktop app does at startup, including its dialog, and the reverse direction. The smaller plan in section 6.7 does not need this.
3. Sync agent upload. Prototype a read-only uploader that watches a folder, hashes, uploads, verifies, and resumes after a crash or a dropped connection. Check B2's features at the same time.

Open questions:

- Whether to build at all, which depends on how the workflow in section 3 holds up.
- A rule for two writers of the edit history stack, needed once the web can edit.
- For web editing, whether to build on `darktable-cli` or on the headless API work listed in section 4.
- Whether GitHub's terms allow the second account for coding agents, or whether a GitHub App identity is needed.
