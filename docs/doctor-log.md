# Doctor's log

One entry per incident: symptom first, then root cause, then the fix that
solved it, then what prevents a repeat. Newest first. If an incident
repeats, link the entries — a repeated incident means the prevention
failed and the entry needs revisiting.

New entries should also carry a **confidence** line — CONFIRMED, PROBABLE or
PROVISIONAL. The 2026-08-31 ghost entry said "root cause not fully pinned" and
everything downstream still treated it as settled, including a patch built on a
diagnosis that turned out to be wrong.

## Symptom index

**This index is the point of the file.** `scripts/doctor.sh <app>` greps here
by app name, and a model handed a symptom will grep for the error text. Search
the literal string you are seeing, then read the entry.

| If you are seeing… | Start at |
|---|---|
| Immich upload fails or takes minutes; Traefik `POST /api/assets` 502 / 499; `immich-server` pod at its CPU limit; `Machine learning request … failed for all URLs` | Immich uploads 502 with the server pinned at 1 CPU and the remote ML host unreachable — 2026-12-06 |
| A Job pod stuck in `Init:1/2` for the whole deadline; `Startup probe failed: Get "http://<pod-ip>:8686/ping": … connection refused` while the container's own log says it is ready on `127.0.0.1` | listener bound to loopback, probed by the kubelet on the pod IP — cellarr-shadow-diff-fresh, 2026-11-26 |
| `validate` red on every push and every Renovate PR: yamllint `[new-line-at-end-of-file] no new line character at the end of file` | trailing newline lost when the last entry was cut — 2026-11-26 |
| Octo admin panel shows Lidarr erroring; Lidarr pod `Running` but `0/1`, `OutOfMemoryException` in its log | Lidarr wedged by a .NET OOM, never OOMKilled — 2026-11-15 |
| Octo admin panel shows octo-sonic not set up; or `/health` takes 3-5 s and Octo says "no answer in 5 s" | octo-sonic not deployed, then NFS directory listing too slow — 2026-11-15 |
| Creating a file on any NFS volume takes seconds; Immich thumbnails slow | NFS single connection — 2026-11-21 |
| Octo `OOMKilled` (exit 137) at 1Gi after Navidrome started paging past 50k | Octo OOM after the offset fix — 2026-11-18 |
| Connection refused on a NodePort of the NAS, pod on another node | nyc-transit NodePort — 2026-11-18 |
| Navidrome 500 `ambiguous column name: id` on `/api/song` with `_start` >= 50000 | Navidrome offset-optimisation bug — 2026-11-18 |
| `Sign in to confirm you're not a bot` from the yt-dlp shim, Octo logs `shim /stream HTTP 502` | YouTube blocks the AirVPN exit — 2026-11-18 |
| `connection refused` from a pod that just started, where the NetworkPolicy allows it | kube-router race — 2026-08-29 (lidarr), 2026-09-03 (pg_dump) |
| `connection refused` between two namespaces, at any time | one-sided NetworkPolicy — 2026-09-03 (hermes → lidarr) |
| `ComparisonError`, `mapping key … already defined` | duplicate YAML key — 2026-09-03 |
| A pod Running and Healthy but doing nothing | one-sided NetworkPolicy — 2026-09-03; Obsidian never initialised — 2026-09-03 |
| Endless restarts behind a green dashboard | ghost probe redirect — 2026-09-03 |
| `Liveness probe failed: Get "https://…"` on a plaintext port | ghost probe redirect — 2026-09-03 |
| A Service with no endpoints after an edit | named-port contract — 2026-09-01; over-tight readiness probes — recurring |
| `[Unknown Album]` / `[Unknown Artist]` | Navidrome tags — 2026-08-29 |
| Backups "succeeding" with nothing stored | MinIO zero drives — 2026-08-29 |
| Everything on the host slow, API server 503 | swap thrash — 2026-08-31 |
| Nextcloud 1/2 Ready, `Startup probe failed … context deadline exceeded`, D-state `nfs_wait_bit_killable` | saturated NAS pool, tight probes — 2026-11-01 |
| `connection refused` on 127.0.0.1:6443, k3s restarting, `slow fdatasync` / `leaderelection lost` in its journal | etcd starved of disk I/O by parallel rollouts and pg_dumps — 2026-09-30 |
| Downloads at ~300 kB/s from anything backed by NFS | NFS readahead — 2026-09-12 |
| Sequential reads fast locally on the NAS but slow from a pod | NFS readahead — 2026-09-12 |
| Disk full, or pods evicted for ephemeral storage | disk-pressure churn — 2026-08-31; ganesha.log 26 GB — 2026-08-31; Wings pulls — 2026-08-29 |
| A host unreachable at `192.168.1.240` intermittently | duplicate ARP claim — 2026-08-26 |
| `CrashLoopBackOff` immediately after adding `command:` | `command:` replaces ENTRYPOINT — 2026-08-31 |
| An *arr app that cannot reach another service by name | bare short hostnames — recurring class |
| ArgoCD says Synced but the object is stale | ServerSideDiff bug — 2026-08-31 |
| Immich slow to browse, database is fine | thumbnails on NFS — 2026-09-12 |
| Immich CrashLoopBackOff, `Failed to read .../.immich` | missing marker file after a volume move — 2026-09-12 |
| `RESTORE_DRILL_FAILED` / `BackupRestoreDrillFailed` | drill counted a partition's `TABLE ATTACH` entry as a table (blinko 30 vs 29) — 2026-10-01 |
| `many-to-many matching not allowed` on a temperature rule | node-exporter rollout overlap, join without `instance` — 2026-10-01 |
| `qbittorrent login failed` right after "qbittorrent reachable" | qBittorrent 5.2 login body — 2026-09-30 |
| `must be owner of function …` during an app migration | DB objects owned by `postgres` after a restore — 2026-09-30 (immich) |
| Apps months behind upstream, no errors anywhere, Renovate PRs piling up | updates never landing — 2026-09-30 (ADR-0013) |
| Everything on NFS slow, but disks and network test fine | pool IOPS saturated by seeding — 2026-09-12 |
| A task or commit says a DNS leak is closed / DoT is on | DoT never landed — 2026-09-14 |
| CoreDNS config or image did not change after a k3s upgrade | coredns.yaml.skip — 2026-09-14 |
| A search in Octo takes several seconds | metadata through the VPN proxy — 2026-09-14 |
| CrowdSec LAPI pod restarts every time anything is pushed | chart random secrets — 2026-09-14 |
| qBittorrent `firewalled`, `dht_nodes: 0`, trackers `No such device` | stale tun0 after gluetun restart — 2026-09-14 |
| A node missing from node-exporter dashboards or disk alerts | :9100 egress rule — 2026-09-14 |
| `proxyconnect ... connect: connection refused` to a Service that has endpoints | namespaceSelector naming a deleted namespace — 2026-09-15 |
| An app behind Authentik "down" while its pod, endpoints and Authentik are all healthy; `/sw.js` repeating in Traefik's log | service worker in the forward-auth loop — 2026-09-19 (qui) |
| The same song listed twice on an album, one FLAC and one m4a | typography-blind matching — 2026-09-17 |
| `Song not found` / `data not found` spam for the same few ids, nothing actually broken | stale Octo preview ids — 2026-09-17 |
| A Tubifarry task is enabled but never runs on its own | plugin drops it at startup — 2026-09-17 |
| Tubifarry YouTube errors `Sign in to confirm you’re not a bot` | cookie-less YouTube — 2026-09-17 |
| Lidarr has no Soulseek/YouTube/Lucida clients, /api/v1/plugin 404s | Tubifarry lost in a config restore — 2026-09-15 |
| `failed to connect to socket HTTP error ... http://init-p01st.push.apple.com/bag ... Network is unreachable` from imessage-server | egress to Apple missed TCP 80 (plain-HTTP APNs bag) — 2026-10-20 (imessage) |
| `Failed to generate resource Registration Error Please try again (6004)` / `No identity for payload!` / `Reregistering now!` repeating, from imessage-server | no real device identity (relay not configured, Mac fallback rejected by Apple) — 2026-10-20 (imessage re-registration) |
| `Error: no Apple ID: expected /data/gsa.plist or the IMESSAGE_APPLE_ID ...` from imessage-server, pod CrashLoopBackOff | phone-only deployment still needs a placeholder Apple ID — 2026-10-20 (imessage) |
| `Waiting for HTTP-01 challenge propagation: wrong status code '502'` on a new app's Certificate | default-deny NetworkPolicy blocked Traefik from the ACME solver pod — 2026-10-20 (ejabberd) |
| A pod Running but its readiness probe fails forever, and every job that calls it gets `connection refused`; process alive, 25 threads, 0% CPU | frozen .NET thread pool — 2026-10-27 (lidarr) |
| Lidarr stops answering, its own log ends on Kestrel "heartbeat has been running longer than 1s" warnings | frozen .NET thread pool — 2026-10-27 (lidarr) |
| `zfs get used` grows after cloning files, and you conclude reflinks copied the data | block cloning is accounting, not copying — check `zpool get bclonesaved` — 2026-10-27 |
| Tracks all play at different volumes | no ReplayGain tags — 2026-09-15 |
| A database is slow but sequential file reads are fine | storage, not the app — 2026-09-12 |
| `Unrecognized host/PassKey` or `ASN mismatch` from MAM | session locked to the wrong ASN — 2026-09-12 |
| Moving big data off the NAS takes hours | stream over ssh, do not read via NFS — 2026-09-12 |
| Blocked from every published host, including Authentik itself | CrowdSec LAPI dead, frozen blocklist — 2026-09-11 |
| `403` in 0ms with no backend in the Traefik log | bouncer failing closed, restart Traefik — 2026-09-11 |
| "Broken for me, works for you" on a published host | you are probably in clientTrustedIPs — 2026-09-11 |
| A pod hung forever on a tiny read from an NFS volume, no error | stale NFSv4 delegation — 2026-09-11 |
| `(deleted)` in /proc/PID/fd for a file that plainly exists | stale NFS dentry cache — 2026-09-11 |
| A local `cp` on the NAS taking minutes for a few MB | delegation recall stalling local I/O — 2026-09-11 |
| ArgoCD `Synced` at the new revision but the change is not live | silent no-op sync — 2026-09-11 |
| A PostSync hook that never runs, with the manifest obviously correct | hooks create no diff — 2026-09-11 |
| `HTTP 401` on a call made AFTER authentication succeeded | remux auth headers are exclusive — 2026-09-11 |
| A CronJob failing every tick while the app it calls is merely busy | fatal transient — 2026-09-11 |
| Every downstream *arr broken after a key change | Prowlarr API key rotation — 2026-08-29 |
| Prowlarr's login form rejects a password that worked before, `Auth: Auth-Failure` for every name you try, no `Auth-Success` at all | the SQLite→Postgres cutover never copied `Users` — 2026-10-30 (prowlarr login) |
| A pod restarting on a rhythm with nothing in its own log, `exitCode: 137`, last state `OOMKilled` | memory limit reached, not a probe; read `memory.peak` vs `memory.max` — 2026-10-30 (prowlarr OOM) |
| A CronJob that vanishes seconds after you create it | manual CronJob run — 2026-08-29 |
| Stale NFS handles, pods stuck ContainerCreating | closet move — 2026-08-28 |
| SQLite slow to the point of unusable; `PRAGMA wal_checkpoint` taking seconds | SQLite on NFS — 2026-09-10 (remux) |
| `database disk image is malformed` after a migration | copied while the writer was running; `kubectl scale` loses to selfHeal — 2026-09-10 |
| Deployment 0/1 with NO pod and nothing to `kubectl logs` | PodSecurity rejection — read the ReplicaFailure condition, not the Deployment — 2026-09-27 (baseline namespace), 2026-09-10 (gluetun) |
| `no successful lookups` from a torrent client, forever | DHT is UDP and the egress path is a TCP-only SOCKS5 proxy — 2026-09-10 |
| High load average but `ps` shows few blocked tasks, disk barely busy | you are counting processes, not threads — 2026-09-10 (`ps -eLo`) |
| A pod running with no limits although the chart declares them | Helm values at a path the chart does not read — 2026-09-10 (immich), 2026-09-09 (monitoring) |
| Pod stuck ContainerCreating, no events, `unmounted volumes=[…]: context deadline exceeded`, but the volume IS mounted | fsGroup chowning a huge NFS volume — 2026-09-09 (**check `fsGroupChangePolicy`**) |
| A pod recreated every couple of minutes, Deployment revision in the dozens | ArgoCD vs image-updater — 2026-09-05 (gluetun), 2026-09-09 (navidrome) |
| An alert that has been firing for days and never clears | scraping something k3s does not expose / probes for deleted apps — 2026-09-09 |
| `ImagePullBackOff` on minio/mc or quay.io/minio/* (`404` / `UNAUTHORIZED`) | MinIO stopped publishing images; the pin lived only in the node cache — 2026-09-30 |
| k3s restarts with `leaderelection lost`, etcd `apply request took too long`, high iowait during a rollout | concurrent image pulls on k3s-server's disk — 2026-09-30 |
| Lidarr pod 0/1, log loops `Error starting with plugins enabled` / `Could not load file or assembly` | Lidarr build dropped an assembly a plugin links against — 2026-09-30 (3.1.6) |
| Lidarr's queue stuck at ~2,500 and never shrinking; qBittorrent at 0 B/s | stalled torrents holding every download slot — 2026-09-21 |
| A nightly job reports success but the thing it manages never shrinks | truncated fetch window / unreachable rule — 2026-09-21 |
| Lidarr grabs nothing from a streaming plugin although every search returns releases, with no warnings | disabled delay-profile protocol — 2026-09-23 (applemusicarr) |
| "No items are below cutoff" / the Wanted → Cutoff Unmet page is empty | profile `Cutoff` sitting at the bottom of the ladder — 2026-09-23 |
| `POST /v1/download HTTP/1.1" 400` from applemusic-decryptor, or an *arr logging only an opaque HTTP 400 | chunked body at a Content-Length-only server — 2026-09-23 |
| One endpoint on a service answers instantly and another never returns, same pod and port | use the liveness endpoint for liveness — wrapper /health vs /me, 2026-09-27 |
| A binary that works on the build host and fails inside the image, complaining about a missing bundled library | compile-time path from `runtime.Caller` — 2026-09-27 (Temari cdylib) |
| A pod resolves a name over HTTP but the app inside it cannot, and the app's own error mentions neither DNS nor the policy | two resolvers in one pod — a chroot with no `/etc/resolv.conf` — 2026-09-27 (applemusic-wrapper) |
| Every FairPlay key request fails with `Invalid CKC error` and the daemon logs `devtoken: fetch music.apple.com failed` | two resolvers in one pod — 2026-09-27 (applemusic-wrapper) |
| An edit to `apps/argocd/` is pushed and the cluster does not change | that path is applied by hand, not by ArgoCD — 2026-09-27 |
| `no bundled cdylib for linux-amd64 (bundled: … linux x86_64 …)` — a listing that contains the platform it says is missing | compile-time path from `runtime.Caller` — 2026-09-27 (Temari cdylib) |
| `cp: can't open '/plugin/…': Permission denied` in an initContainer, or an `Init:Error` pod right after an image bump | a 0600 payload built from disk — 2026-09-28 (applemusicarr plugin) |
| A rebuilt image at the tag you asked for, containing the previous build's files | the build script read a stale bundle; the upload filename did not match — 2026-09-28 |
| A queue bulk-delete returns `404`/`500` and clears only some items | one stale id aborts the whole batch — 2026-09-28 (Lidarr) |
| A dependency died and nothing noticed for hours; pod `Running`, `RESTARTS 0`, Service has no endpoints | readiness is not a liveness probe — 2026-09-30 (applemusic-wrapper) |
| A release is offered, ranks top, and is never grabbed | its quality definition has a `maxSize` the others do not — 2026-09-30 (AAC-VBR/Atmos) |
| A kube-state-metrics alert rule never fires, and the metric "does not exist" | the label is `exported_namespace`, not `namespace` — 2026-09-30 |
| ArgoCD `Synced`, deployed change not live, nothing red, third time | ServerSideDiff silent no-op — check `sync.revision` vs `operationState.finishedAt`; 2026-09-11, 2026-09-30 (lidarr) |
| A CronJob whose fixed template never runs; `ACTIVE 1`, `LAST SCHEDULE` days ago, an old Job still `Running` in `ImagePullBackOff` | `concurrencyPolicy: Forbid` held by a Job created before the fix — 2026-09-30 (games-mount-scan) |
| A published host answers `404` from Traefik; its Ingress is there but the backend Service is `NotFound` | component disabled, hand-written Ingress left behind — 2026-10-01 (grafana) |
| An album is downloaded over and over, `Import failed: Item removed by Queue Cleaner`, library never changes | a nightly importer racing a minutes-fast queue cleaner — 2026-10-02 (AppleMusicarr) |
| `adding IPv6 rule: adding ip rule 101: from all to all table 51820: file exists`; gluetun restarts in the hundreds; Octo previews `502`, yt-dlp `Unable to connect to proxy` | stale WireGuard ip rules in the pod netns — 2026-10-03 |
| Notesnook "error sending 2FA code"; identity-server log: MailKit `SslHandshakeException ... unable to get certificate CRL` | egress port 80 blocked, CRL fetch fails — 2026-10-06 |
| Notesnook login/2FA fails after an identity-server restart; its log says `IDX10501: Signature validation failed. Unable to match key` | signing key not persisted — 2026-10-06 |
| `BackupRestoreDrillFailed` emails repeating for days after a re-run passed | rule matched any failed drill Job still in history — 2026-10-06 |
| `ERROR:  syntax error at or near "$"` from SQL in a Job/initContainer, where the same SQL runs fine in psql | Kubernetes turns `$$` into `$` in container commands — 2026-10-05 |
| NAS kernel upgraded, and `/usr/lib/modules/<new kernel>` has no `zfs.ko` (or `zpool import` finds nothing after a reboot) | ZFS hand-built outside DKMS — 2026-10-04 |
| Atmos albums missing from the spatial library; sidecar `probe_failed` / permission denied on `media/music` m4a; files mode `-rw-------` | amdl writes 0600 and Lidarr copies it — 2026-10-09 (decryptor 0.3.3) |
| Nextcloud restarts every couple of hours while a large upload runs, with `Liveness probe failed … context deadline exceeded` | a 5s probe budget against a worker held by a multi-minute PUT — 2026-10-30 (nextcloud) |
| A WebDAV upload is stuck on one path: retries fail with `423 Locked … existing lock on file: exclusive`, roughly an hour apart | file-lock TTL is 3600s — 2026-10-29 (nextcloud) |
| A file lists at full size over WebDAV but GET fails `503 … file does seem to exist` | the size came from a filecache row and the body never landed — 2026-10-30 (nextcloud) |

### The traps that have bitten more than once

Each of these is now a check in `scripts/ci/check-invariants.py`, because the
prose version of the prevention failed:

- **kube-router race** (2×) — any Job whose first act is a network call needs a
  `wait-*` initContainer.
- **One-sided NetworkPolicy** (4×) — a cross-namespace flow needs egress in the
  source *and* ingress in the destination.
- **Duplicate YAML keys** (1×, but silent) — PyYAML accepts them, Go's yaml does
  not. Validate with the same parser as the consumer.

**Follow-up, same day: the restored clients were not all usable.** Testing each
one through `/api/v1/{downloadclient,indexer}/test` after the reinstall:

| Provider | Result |
|---|---|
| Slskd (client + indexer) | OK |
| Lucida (client + indexer, via `lucida-solver`) | OK |
| qBittorrent | OK |
| YouTube client, YouTube + Tubifarry indexers | **FAIL**: `Cookie file does not exist` for `/data/cookies/youtube.txt` |
| DABMusic | FAIL, and disabled: `dab.yeet.su` fails TLS |

The cookies directory on the media volume exists but is empty. Clearing
`cookiePath` made all three pass: `bgutil-provider` supplies the PO token, which
is what it was deployed for, so cookies are optional here. Saved with
`forceSave=true`.

Verified end to end rather than by test button - a real `/release?albumId=`
search on two missing albums returned 24 and 30 releases, 20 of each from
YouTube plus Soulseek and torrent results. Search Sniper was then triggered by
hand (`POST /command {"name":"SearchSniper"}`, the command class in the DLL):
"Collected 50 eligible album(s)... Queued 5 album(s) for search", completed in
3.7s.

**Prevention.** A plugin being loaded is not the same as its providers working.
After any plugin restore, POST every client and indexer to its `/test` endpoint
and then run one real search; the test button alone would not have caught an
empty cookie file being fine.

## 2026-12-06 — Immich uploads 502 / time out: server pinned at 1 CPU, remote ML host unreachable

**Symptom.** A friend uploading to a shared album (upload via share key) got a failed upload. Traefik logged `POST /api/assets` as 502 after 75 s and as 499 (client gave up); the owner's own uploads logged 502/499 at 17:31-17:33 UTC. Uploads that did succeed took 66-172 s. Pod restart count was 0.

**Root cause.** Two things at once. (1) `immich-server` ran at 999m of its 1-core limit, so it was throttled (1.5Gi of 2Gi memory; node `k3s-server` was at 27% CPU, so the limit was the constraint, not the machine). (2) The remote machine-learning host `192.168.1.153:3003` did not answer (curl from the NAS timed out; the server logged `fetch failed`, `other side closed`), so every upload queued face detection, Smart Search and OCR jobs that fail and retry, and the nightly thumbnail run logged many `Failed to decode DCT block` errors on top. The remote `immich-ml` container was also still to be moved to v3.3.6 by hand after #277.

**Fix.** immich-server CPU limit 1 to 3 cores (PR #311). This does not fix the ML host: the `immich-ml` container on the backup host has to be started and moved to v3.3.6 by hand.

**Prevention.** None yet. Worth adding: an alert on `immich-server` CPU throttling, and a probe on the ML host.

**Confidence.** PROBABLE. The throttling and the unreachable ML host were both observed directly. That they are what made the upload fail is inferred from the timing; it was not reproduced, and the ML host's state was not checked from the host itself.

## 2026-11-26 — cellarr-shadow-diff-fresh pod stuck in Init:1/2: startup probe "connection refused"

**Symptom.** The first manual run of the new nightly diff (`kubectl create job --from=cronjob/cellarr-shadow-diff-fresh`) sat in `Init:1/2` for 11 minutes. `migrate` had finished and imported the snapshot; the `cellarr` native sidecar logged `cellarr daemon ready` on `127.0.0.1:9494` and `Lidarr-compatible listener bound addr=127.0.0.1:8686`; the pod events showed `Startup probe failed: Get "http://10.42.1.226:8686/ping": dial tcp 10.42.1.226:8686: connect: connection refused` (x22). The `diff` container never started.

**Root cause.** The sidecar set `CELLARR_API__BIND=127.0.0.1`, chosen so the diff container could reach it over the pod's shared loopback. The `startupProbe` that gates the diff is made by the kubelet against the pod IP, not loopback, so a listener bound to 127.0.0.1 can never answer it. The probe is the only thing that ends the sidecar's start, so the pod would have waited out `failureThreshold: 60` x `periodSeconds: 10` and then failed. It only showed because the job was run by hand before its first 04:11 UTC run; PR #275's dry-run could not see it.

**Fix.** `CELLARR_API__BIND=0.0.0.0` on the sidecar, as the always-on `cellarr-shadow` Deployment already has. The diff container still reaches it on `127.0.0.1:8686`. Pod exposure: the namespace NetworkPolicy still governs who can reach it, and the throwaway shadow is read-only, same as the Deployment.

**Prevention.** `scripts/ci/check-invariants.py` `check_probe_reaches_listener`: a container with an httpGet/tcpSocket probe whose BIND/LISTEN env var is a loopback address is a finding. Verified that it fails on the original manifest and passes on the fixed tree. It keys on the variable's name, so an app that takes its bind address from a flag or a config file is not covered.

**Confidence.** CONFIRMED. The one-off Job rendered from the patched manifest (`fresh-test-2`) went through `migrate`, the sidecar (probe passed) and `diff` in 226 s, where the original stalled. The Job still reports `Failed`: the diff exits non-zero on any difference and found 3, all from one track file Lidarr imported at 14:32:24Z, three minutes after the 14:29:29Z snapshot.

## 2026-11-26 — validate red since Nov 21: yamllint "no new line character at the end of file"

**Symptom.** The `validate` workflow failed on every push to main from ff37d4e (2026-11-21) on, and on every Renovate PR. Only the `yamllint` job was red, with `[new-line-at-end-of-file] no new line character at the end of file` in `apps/doppler/dopplersecrets.yaml`, `security/registers/publication.yaml` and `security/registers/secrets.yaml`.

**Root cause.** ff37d4e and 670ecbd removed the last entries of those files, and the edit took the final newline with them (`\ No newline at end of file` in the diff). `.yamllint.yaml` keeps `new-line-at-end-of-file` as an error, so the lint job exits 1. Every other validate job passed.

**Fix.** Added the missing newline to the three files. Register signatures cover each entry's parsed content (`registers.py` `payload()`), not the file bytes, so no signature changes.

**Prevention.** The check already exists: yamllint caught it on the first push. What failed is that main kept taking commits while validate was red. Making `validate` a required status check on main (a repo setting) would stop that.

**Confidence.** CONFIRMED. `yamllint -c .yamllint.yaml` over `git ls-files '*.yaml' '*.yml'` reports the same three errors before the fix and none after; `registers.py check` reports 0 errors.

## 2026-11-24 — Immich "doubled": 252.6 GiB of untracked duplicate originals in upload/

**Symptom.** `/extra/nfs-csi/immich` measured 602 GB against about 300 GB remembered: library 263 GB, upload/ 258 GB, encoded-video 71 GB, two thumbs trees 6 GB each.

**Finding.** CONFIRMED by hashing every file in `upload/` (SHA-1) against `asset.checksum`: 9,690 files (252.6 GiB) were byte-identical to originals the database tracks under `library/admin/`, with the tracked copy present on disk for every one. 321 files (4.2 GiB) are tracked in upload/ (a second user's assets). 12 files matched nothing (the `.immich` marker, ten images from Feb-Mar 2026, one 22-byte stub). Nothing in the database pointed at the duplicates (asset_file 0 rows, `move_history` empty). All upload/ files are root:root; the library tree is uid 1000.

**Cause.** UNPROVEN. Immich's storage-template move has a path that leaves exactly this (rename EXDEV, copy, verify, then a failed `unlink` is only a `logger.warn` and the move still completes, `storage.core.ts` `moveFile`), but our mtimes do not fit it (upload files are dated 2026-08-21, the restore day; library copies keep the photo date). The data came from the 2026-09-04 migration, so the older install is the likely origin.

**Fix.** ZFS snapshot `tank/extra@immich-upload-dedupe-20261124`, then deleted the 9,690 verified duplicates and their `.xmp` sidecars by explicit list (nothing by pattern), and removed the empty hash folders. Verified afterwards: all 10,690 database assets exist on disk; 337 files remain in upload/ (321 tracked + 12 unmatched + 4 uploads that arrived during the run). The space returns to the pool only when the snapshot is destroyed.

**Prevention.** Not filed upstream: Immich's CONTRIBUTING requires human-written reports and the cause is unproven. Immich 3.2.4's Integrity "untracked files" report would list these files but cannot say they duplicate a tracked asset; check checksums before deleting from it.

## 2026-11-22 — Octo says "Lidarr is not one of your download sources"

**Symptom.** Octo (song lookups in the player) showed "Lidarr is not one of your download sources" although Lidarr was set up and reachable.

**Root cause.** CONFIRMED from `song_finder.rs:1673-1712`: a song-level lookup treats a source as "used" only when its `SongEnabled` is true. `apps/downloads/octo.yaml` had Lidarr first with `SongEnabled=false` (Lidarr is album-level), so every song lookup reported it unused.

**Fix.** Lidarr `SongEnabled=true`, moved behind YouTube (YouTube, Lidarr, Soulseek): a song heart tries the instant YouTube grab first, then Lidarr (which fetches the track's whole album, accepted by the owner), then Soulseek. Album hearts are unchanged (YouTube album off, Lidarr, Soulseek).

**Prevention.** The message names the toggle, not a fault: look at `Subsonic__HeartDownloadSources__*` before looking at Lidarr.

**Confidence.** PROVISIONAL until the message is confirmed gone in the player. If the error appears only on library-quality-upgrade lookups it comes from `UpgradeSources` (a different setting), not this one.

## 2026-11-22 — Every host returns 404: Traefik's crowdsec plugin middleware went invalid

**Symptom.** Every `*.sandstorm.chat` host answered `404 page not found` with no router name in the access log. Pods, ingresses and Services were all fine. Traefik logged, for every router: `invalid middleware "kube-system-crowdsec@kubernetescrd" configuration: invalid middleware type or middleware does not exist`.

**Trigger.** Started at 01:03:11Z, as 11 apps were removed from git and their Ingresses, Services and Applications disappeared in a burst (Traefik reloaded its Kubernetes provider dozens of times).

**Fix.** `kubectl rollout restart deploy/traefik -n kube-system`. All hosts answered again within seconds (200/302).

**Root cause.** PROVISIONAL: the crowdsec bouncer plugin middleware failed to re-initialise during the reload burst and stayed invalid until the process restarted; every router uses that middleware, so all of them were dropped. Not proven (no plugin-level error was logged).

**Prevention.** After removing several apps at once, check one host and restart Traefik if it 404s. If this recurs, the ticket is the plugin's behaviour on provider reload (Traefik 3.7.16).

## 2026-11-21 — Everything on NFS is slow (3-9 s to create a file): all pods share one TCP connection to the NAS

**Symptom.** Immich thumbnails would not load; creating a file on any NFS volume took 3-9 s (Octo config 5.9 s, Immich
thumbs 3.1 s); Octo's config writes stalled. The ZFS pool was healthy (transaction syncs ~1 s, `sync=disabled`), the network
RTT was 0.07 ms, and the NFS server threads were never saturated.

**Root cause.** CONFIRMED by measurement: `ss` shows ONE established TCP connection from the k3s-server node to the NAS
(`:2049`) for all ~21 NFS mounts. `/proc/self/mountstats` shows an average 136 ms *queue* time per GETATTR against ~3 ms on the
wire. One bulk client (qBittorrent with ~2,000 torrents, Octo library sweeps) fills the slot table and every other pod waits.

**Fix.** `nconnect=8` on the `nfs-csi` StorageClass, on the 7 static PVs in git, and live on the 77 existing nfs-csi PVs.
The kernel honours `nconnect` only for the first mount to a server on a node (tested: patched one PV, restarted its pod, the
mount command carried `nconnect=8` but the connection count stayed 1), so the node was restarted to drop every NFS mount.

**Prevention.** A StorageClass `mountOptions` is immutable; changing it means deleting and letting Argo recreate it. For a
heavy local consumer, prefer a local PV on the NAS node (see octo-sonic) over NFS.

**Second cause (found on the restart).** The Proxmox host's `/etc/fstab` mounts `/mnt/nas-nfs` (bind-mounted into CT 200 as mp0) with `nfsvers=4.1,hard`; as the FIRST mount to the NAS it created the shared client without nconnect, and the CSI mounts then inherited it. Fix: `nconnect=8` added to the host fstab line (backup `/root/fstab.bak-nconnect`), CT 200 stopped, host remounted, CT started.

**Follow-up (same day).** qBittorrent + slskd moved onto the NAS node with static local PVs for config (`qbittorrent-config-nas`, `slskd-config-nas`) and data (`media-data-nas`), all in the encrypted tank/extra dataset (D-10); the old local-path copies on k3s-server stay as a rollback and can be pruned later. On 2026-11-22 Octo followed: `octo-config-nas` (a copy, so the old nfs-csi directory stays as rollback) and `media-data-nas`, pod pinned to the NAS; it was Ready 45 s after the start. nfsd was already at 16 threads.

**Confidence.** CONFIRMED: 8 established connections to NAS:2049 and file create 1-5 ms (was 3-9 s).

## 2026-11-20 — Octo degrades after ~7 h (timeouts, cancelled requests) as memory climbs toward its limit

**Symptom.** Liked songs would not play. Octo answered `/rest` calls slowly or not at all (Traefik 499s on getCoverArt,
getPlaylist, savePlayQueueByIndex; one 500 on getPlaylists) and logged `could not reach Navidrome to check a sign-in
(TimeoutException)`. Navidrome itself answered pings in ~1 ms. Octo sat at 1795Mi of a 2Gi limit, 6 h 46 min after a
restart, from 116Mi at start. An earlier instance had hung silently at 1.2Gi (2026-11-20 ~16:02) while the NFS volume was full.

**Root cause.** PROBABLE: memory growth with the full 115k-song library listing (before the Navidrome offset workaround it sat
near 600Mi). Not profiled; the correlation and the growth curve are the evidence. Slow NFS (all cluster NFS traffic shares one
client connection, ~136 ms queueing per request) makes it worse.

**Fix.** Restarted Octo to recover; memory limit 2Gi -> 3Gi to buy time (request stays 512Mi).

**Prevention.** Not prevented: expect the same in ~10 h at this rate. Real fixes: an upstream Octo fix, `nconnect` on the
nfs-csi mounts, or backing out `ND_DEVOFFSETOPTIMIZE`. A liveness probe that checks `/rest/ping` rather than the TCP port
would have restarted the hung instance by itself.

**Confidence.** PROVISIONAL.

## 2026-11-18 — Octo OOMKilled at 1Gi right after the Navidrome offset fix

**Symptom.** Octo restarted twice; the last termination was `OOMKilled`, exit 137, at 20:27 UTC, 27 minutes after its
start. It sat at ~593Mi afterwards. Navidrome sign-in checks timed out at 20:26 just before.

**Root cause.** PROBABLE: with `ND_DEVOFFSETOPTIMIZE` set, Octo's library listing now reaches all 115,488 songs instead of
failing at offset 50,000, so it holds roughly twice the catalog it did. Not measured directly; the timing is the evidence.

**Fix.** Memory limit 1Gi -> 2Gi (request stays 512Mi). k3s-server was at 78% memory, so the headroom exists.

**Prevention.** Watch Octo's memory over a day. If it climbs past ~1.5Gi the listing needs paging or a cap, upstream.

**Confidence.** PROVISIONAL until a full day passes without an OOMKill.

## 2026-11-18 — nyc-transit moved to Tailscale only: a NodePort on the NAS refused connections

**Symptom.** After the public Ingress was removed and the Service made a NodePort (30880), `http://192.168.1.172:30880`
(the node running the pod) answered 200, but the NAS (the only tailnet node, 100.69.240.8) got `Connection refused` for the
same port, from itself and over the LAN. Nothing reachable over Tailscale.

**Root cause.** PROBABLE: the NAS agent does not forward node ports to a pod on the other node. Not diagnosed further
(no root on the NAS to read the iptables rules); a hostPort avoids needing it.

**Fix.** Pin the pod to the NAS (`kubernetes.io/hostname: nas`, with the `storage` toleration) and publish port 30880 as a
hostPort; Service back to ClusterIP; NetworkPolicy admits 100.64.0.0/10 and 192.168.1.0/24 on 8080.

**Prevention.** There is no public route any more, so HS-NET-06 no longer applies. A `lan-only` Ingress does not work for
`*.sandstorm.chat` hosts (they resolve to the public IP). If the NAS is down, the app is down: it is pinned there.

**Confidence.** PROVISIONAL until the hostPort is seen answering over 100.69.240.8.

## 2026-11-18 — Octo can't list ~64k of 115k songs: Navidrome `/api/song` returns 500 past offset 50,000

**Symptom.** Navidrome logged HTTP 500 `ambiguous column name: id` for `GET /api/song?_start=51000&_end=52000&_sort=id&_order=ASC`,
about 434 times in 6 h (every 50 s), from Octo's library listing. Songs past the first 50,000 by id were unreachable to it.

**Root cause.** A Navidrome 0.64.2 bug, already reported upstream as navidrome/navidrome#6285: above a 50,000 offset its
"skip earlier rows" optimisation selects only the rowid, so `id` becomes ambiguous in the joined query. Fixed in PR #6289, unreleased.

**Fix.** `ND_DEVOFFSETOPTIMIZE=1073741824` on Navidrome (upstream's suggested workaround) disables the optimisation.

**Prevention.** Remove the variable after upgrading to a release containing #6289. No Octo change: the defect is Navidrome's.

**Confidence.** CONFIRMED for cause (matches upstream triage). PROVISIONAL for the fix until the 500s are seen to stop.

## 2026-11-18 — Octo's YouTube previews fail (`shim /stream HTTP 502`): YouTube blocks the AirVPN exit

**Symptom.** Octo logged `shim /stream HTTP 502` for almost every YouTube video and `Stream size lookups pause for 30
minutes`. The shim logged `Sign in to confirm you're not a bot` for every yt-dlp run: 0 of 412 resolves in 2 h succeeded
(34 distinct videos), and the shim sat at ~1 CPU retrying. The 2026-10-31 entry had already counted 83% of resolves failing.

**Root cause.** YouTube rejects the AirVPN exit the shim proxied through (`HTTP_PROXY` to gluetun). Tested from the shim
pod: eight yt-dlp player clients (default, visionos, tv, web_embedded, mweb, android_vr, ios, web_safari) all got the bot
check on the same videos, and adding a bgutil PO token (plugin 2.0.2 plus a 2.0.2 sidecar) changed nothing, so it is the
IP and not a missing token. One famous video did resolve early in the test, so the block is intermittent, not total.

**Fix.** Owner decision: the shim connects directly, with no proxy variables. Same 20 videos, same yt-dlp: 0/20 through
the VPN, 20/20 direct. Torrent and Soulseek traffic still goes through gluetun. After the rollout the shim's real
traffic showed no bot checks and no 502s, and its CPU fell from ~1 core to ~0.

**Prevention.** Test a yt-dlp path with a fixed sample of real IDs and count successes before and after, not one video. A
datacenter or VPN exit is the first suspect for a bot check, and a PO token does not fix it. If the home IP is ever
flagged, the options are a cookies file or putting the proxy back (values are in the comment in
`apps/downloads/octo-yt-dlp-shim.yaml`). Note the exception this makes to "no Octo traffic leaves via the home WAN".

**Confidence.** CONFIRMED for the fix (measured). PROBABLE for why the exit is flagged. Not proven at full volume.

## 2026-11-15 — Octo shows octo-sonic as not set up, then it flaps: never deployed, then NFS listing too slow

**Symptom.** The Octo admin panel reported octo-sonic as not set up or erroring. Nothing named octo-sonic ran in the
cluster. After deploying it, `/health` took 2-5 s and Octo's analysis worker, which gives up on a health answer after 5 s,
waits 10 minutes between checks when it gets none.

**Root cause.** Two layers. (1) The sidecar was never deployed; Octo defaults to `http://octo-sonic:8080`, which did not
exist in `downloads`. (2) Its `/health` does a `read_dir` of the music root, and over the nfs-csi mount that listing (1303
entries) took 3-5 s every time, against 4 ms through the node-local volume Lidarr uses.

**Fix.** `apps/downloads/octo-sonic.yaml`: the same release as Octo, pinned by digest, read-only on the music, run on the
`nas` node over a `local` PV on the same directory (`media-data-downloads-nas`). `/health` then answered with the right
feature version, and Octo wrote `transition-profiles.json`.

**Prevention.** A sidecar that Octo health-checks with a 5 s timeout must read the library locally, not over NFS. Bump
Octo, the shim and octo-sonic together, because Octo treats a sidecar from another feature generation as off. When testing
reachability across nodes use a long-lived pod: a pod that lives ten seconds is refused until the other node's policy
sets catch up, which looks exactly like a real NetworkPolicy fault.

**Confidence.** CONFIRMED for both causes. Whether the full "Sounds alike" pass completes was not observed.

## 2026-11-15 — Octo shows Lidarr erroring: the Lidarr pod was Running but not Ready for 9 days

**Symptom.** The Octo admin panel showed Lidarr erroring. `lidarr` was `Running 0/1` with readiness probe failures (over
18,000 over 9 days), no restarts. Octo's `octo-artist-on-heart` and the `lidarr-search-sniper` and `lidarr-maintenance`
jobs failed with `connection refused` or Init:Error, because Lidarr never answered.

**Root cause.** After 19 days of uptime Lidarr reached ~1.7Gi of its 2Gi limit and threw `System.OutOfMemoryException`
from Kestrel's heartbeat and the thread pool, then stayed up but could not answer `/ping`. It was never OOMKilled, so
nothing restarted it. The earlier comment in `deployment.yaml` said not to raise the limit, based on a 24 h peak of 1508Mi.

**Fix.** Deleted the pod (the deployment is `Recreate`, config untouched; it came back at ~900Mi), then raised the limit
2Gi -> 3Gi and rewrote the comment. The jobs recovered on their next runs.

**Prevention.** A pod that is Running but not Ready for long is the signal, not the restart count. Alert on
`kube_pod_container_status_ready == 0` for hours on workloads that have no liveness probe. Re-measure peaks after weeks of
uptime, not 24 h, before calling a limit right.

**Confidence.** CONFIRMED (logs show the OOM; a restart cleared it). The 3Gi figure is a judgement, not a measurement.

## 2026-11-06 — Octo OOMKilled every few hours while streaming (12 restarts): request 128Mi, allocator keeps freed buffers

**Symptom.** `octo` in `downloads` restarted 12 times, `Last State: Terminated, Reason:
OOMKilled, exit 137`, most recently 2026-11-06 19:39 UTC after ~8 h up. Memory idled ~300Mi and climbed
a few Mi/min while Rhythm pulled YouTube previews (`Direct streaming track … youtube-m4a`, 2-5 MB each).

**Root cause.** Not proven. Octo is a Rust service (the old manifest comment about .NET GC was wrong), so there is no
GC ceiling to tune. The shape fits glibc arena fragmentation: freed stream buffers stay mapped. The 128Mi request also
hid the real footprint from the scheduler.

**Fix.** Request 128Mi -> 512Mi; `MALLOC_ARENA_MAX=2` and `MALLOC_TRIM_THRESHOLD_=131072`. Limit left at 1Gi.

**Prevention.** Compare `kubectl top pod` growth per hour before and after; if it still climbs to the limit, the cause is
a real leak or an unbounded buffer in Octo itself and needs an upstream report, not a bigger limit. Do not keep raising the limit.

**Confidence.** PROVISIONAL.

## 2026-11-01 — Nextcloud 1/2 Ready with 43 restarts, ghost/pelican/authentik restarting: the NAS pool was saturated and the probes were too tight

**Symptom.** Nextcloud down: pod 1/2 Ready, 43 restarts, ~3100 failed startup
probes (`context deadline exceeded` on `/status.php`). ghost, pelican and
authentik restarting on `Unhealthy` probes (timeouts, 503). pve load average
33-80, I/O pressure 23-40% "full", processes in D state on `nfs_wait_bit_killable`.

**Root cause.** `tank` (one two-disk HDD mirror) is 93% full and 49% fragmented:
disk wait was 46 ms reads / 259 ms writes at only ~8 MB/s, so NFS-backed pods
answered probes slowly. Free space was not the limit; operations per second were.
Contributors: a borg run on the NAS (1 d 8 h, stopped for ~20 min), and the
`games-mount-scan` CronJob execing `occ files:scan` into the live Nextcloud pod
every 20 minutes (killed, exit 137, each time). Nextcloud's startupProbe kept the
chart's 5 s timeout while liveness/readiness were 20 s; pelican's startupProbe
used the 1 s default.

**Fix.** Probe timeouts raised (nextcloud startup 20 s, pelican 15 s, authentik
server 30 s); `games-mount-scan` suspended. Borg paused, then resumed at idle I/O
priority (ionice -c3, nice 19). Follow-up PR moves Nextcloud's PHP code off NFS.

**Prevention.** Give every probe a timeout that covers the slowest dependency it
touches, startup probe included. Do not exec heavy scans into a serving pod. Keep
`tank` under ~80% full; the encrypted pool (policy 12.4) cannot be bypassed by
moving volumes to pve's plain LVM.

**Confidence.** PROBABLE. The pool and nfsd looked idle at the end of the
investigation while pve stayed stalled, so the final cause is not fully pinned.

**Update, 2026-11-01 evening.** Kubelet's recursive fsGroup chown over NFS
(31,905 files at ~0.1 s each on the saturated pool) held every new Nextcloud pod
at Init:0/1 for over an hour, and the Recreate strategy plus kubelet's
one-operation-per-volume lock meant the next pod could not mount until the walk
ended. Fixes: `fsGroupChangePolicy: OnRootMismatch` (#195); the application tree
moved to `fast`, an encrypted ZFS pool on a file vdev on the NAS NVMe, exported at
/fast (register D-11); an NVMe write log and L2ARC added to `tank`. Prevention:
keep small-file app trees off the HDD mirror, and never let a recursive chown run
on a volume that size.

## 2026-10-31 — Every Eaglercraft connection throws "Unable to access address of buffer": Paper 1.8.8's epoll Netty on Java 17

**Symptom.** With the pod Ready on the Java 17 image, every incoming connection,
including the kubelet's TCP probe, logged an exception that then repeated
without end (over 100,000 lines in a minute in a throwaway test):

```
java.lang.RuntimeException: Unable to access address of buffer
    at io.netty.channel.epoll.Native.read(Native Method)
```

**Root cause.** Paper 1.8.8 bundles an old Netty whose native epoll transport
reads direct-buffer addresses by reflection, which Java 17 blocks. EaglerXServer
needs Java 17, so the two requirements collide. `--add-opens` flags did not fix it
(still 105050 exceptions in the same test).

**Fix.** `USE_NATIVE_TRANSPORT=FALSE` (the `use-native-transport` server
property), so Netty uses its NIO transport. In the throwaway container the same
three probes produced 0 exceptions and EaglerXServer still loaded.

**Prevention.** A 1.8-era server on a modern JVM needs a connection test, not
only a startup test: it starts fine and fails on the first socket read.

**Confidence.** CONFIRMED that the exception loop is gone with native transport
off. A real Eaglercraft client join has still not been verified end to end.

## 2026-10-31 — Eaglercraft server never listens on 8081: EaglerXServer needs Java 17 and shares the Java port

**Symptom.** After the games-hub merge, the `minecraft` pod ran but never became
Ready: the readiness probe on 8081 failed with connection refused. The server log
showed Paper 1.8.8 finishing startup normally.

```
[ERROR]: Could not load 'plugins/EaglerXServer.jar'
UnsupportedClassVersionError: ... PlatformPluginBukkit ... class file version 61.0
```

**Root cause.** Two assumptions in the manifest were wrong. EaglerXServer v1.1.1
is compiled for Java 17 (class file 61), and the pod ran the `java8` image, so the
plugin never loaded and nothing listened on 8081. Separately, on the Bukkit
platform the plugin does not open its own websocket port at all: it injects into
the Java port, so the websocket and the Java protocol share 25565.

**Fix.** `itzg/minecraft-server:java17` (digest-pinned), the pod's only port is
25565, probes and the NetworkPolicy egress rule use it, and the Service still
exposes 8081 to nginx via `targetPort: java`. Checked in a throwaway container on
the backup server: with Java 17 the plugin logs `Loading EaglercraftXServer v1.1.1
(Platform: Bukkit)` and the server reaches Done.

**Prevention.** Read a plugin's Java requirement and listener model before wiring
ports and probes around it; a plugin that fails to load leaves the server healthy
and the probe red, which looks like a networking fault.

**Confidence.** CONFIRMED for the Java 17 requirement (class version 61 in the
log, plugin loads on java17). PROBABLE for the shared port: the plugin logs its
Bukkit platform and the Java port is open, but a real Eaglercraft client has not
connected yet. Raw HTTP and websocket probes were reset, so only a browser test
will settle it.

## 2026-10-30 — PeerTube's certificate stuck at pending: the ACME solver pod was blocked by the namespace policy

**Symptom.** Right after PeerTube was merged, `peertube-tls` stayed `Ready=False`
for ten minutes and `https://peertube.sandstorm.chat` failed with "no alternative
certificate subject name matches". The pod itself was healthy (database ready,
HTTP server listening on :9000).

```
challenge  peertube-tls-1-...  pending
Reason: Waiting for HTTP-01 challenge propagation: wrong status code '502', expected '200'
```

**Root cause.** `app-isolation` selects every pod in the namespace
(`podSelector: {}`) and only admitted Traefik on 9000. cert-manager's HTTP-01
solver pod listens on 8089 in the same namespace while a challenge runs, so
Traefik got a refusal and returned 502 to Let's Encrypt. The same trap is already
documented in `apps/ejabberd/networkpolicy.yaml`.

**Fix.** Allow TCP 8089 from `kube-system` in `apps/peertube/networkpolicy.yaml`.

**Prevention.** Any new app with a default-deny policy and its own certificate
needs 8089 from kube-system next to its service port. Check for this when
copying a policy from an app that never issued a certificate.

**Confidence.** CONFIRMED for the 502 and the policy selector; the certificate
should issue within a few minutes of the merge, which will confirm the fix.

## 2026-10-30 — Octo radio and search stall, and Octo restarts: the yt-dlp shim ran at its CPU ceiling and Octo hit 512Mi

**Symptom.** Octo's radio fills and searches were slow and sometimes dropped
tracks. The shim logged `ytsearch1:` resolves timing out and
`IncompleteRead`, and Octo had restarted twice:

```
octo:  restarts=2 last=OOMKilled exit=137 finishedAt=2026-10-27T07:00:28Z
       previous container log: "external id registry could not be written:
       System.OutOfMemoryException"
```

**Root cause.** Two separate ceilings, both measured rather than inferred.

1. The shim's cgroup was throttled in about one period in five against its
   1 CPU limit:

   ```
   octo-yt-dlp-shim  nr_periods=1,669,803  nr_throttled=329,948 (19.8%)
                     throttled_usec=38,638,335,588  (about 38,600 s)
   ```

   Each yt-dlp extraction spawns ffmpeg and a deno runtime, and the shim's gate
   (`MAX_CONCURRENT_YTDLP`, default 5, read in `app.py`) admits more concurrent
   extractions than one CPU can serve. Background work is shed after 10 s, which
   is why radio resolution dropped tracks quietly.
2. Octo's 512Mi limit was too tight for its peak. Steady state is about 351Mi
   now, but the OOM-killed container hit the ceiling inside a write.

Lidarr was ruled out: `/ping` answered in 2-14 ms, throttling was 1.6%, and
`/data/torrents` and `/data/media/music` share one ZFS dataset, so imports do
not copy across devices.

**Fix.** `apps/downloads/octo-yt-dlp-shim.yaml`: CPU limit `1` to `2` and
`MAX_CONCURRENT_YTDLP` set to `"3"` explicitly, so the gate and the CPU ceiling
are visible next to each other. `apps/downloads/octo.yaml`: memory limit `512Mi`
to `768Mi`. Requests are unchanged on purpose, since k3s-server sits at about
81% memory with 256% of memory limits already committed.

**Prevention.** Read `cpu.stat` (`nr_throttled` over `nr_periods`) and
`memory.peak` against the limit before blaming the upstream site or the
network. A concurrency gate and a CPU limit that are not set together will
disagree. A separate Octo change removes its global download lock, which was the
other reason one slow download blocked every new request.

**Confidence.** CONFIRMED for the shim throttling and the Octo OOM kill (both
read from the live cgroup and pod state). PROBABLE that the throttling is what
produced the dropped radio tracks; the gate-shedding path in `app.py` fits, but
no before and after comparison exists yet. Re-read `cpu.stat` after the rollout.

## 2026-10-30 — Prowlarr rejects the right password: the cutover copied every table but `Users`

**Symptom.** `prowlarr.sandstorm.chat` cleared the Authentik gate and then a
plain Prowlarr login form refused the password that has always worked. The pod's
log held nothing but refusals, every one arriving through Traefik:

```
[Warn] Auth: Auth-Failure ip 10.42.0.73 username 'tapeless'
[Warn] Auth: Auth-Failure ip 10.42.0.73 username 'admin'
[Warn] Auth: Auth-Failure ip 10.42.0.73 username 'prowlarr'
[Warn] Auth: Auth-Failure ip 10.42.0.73 username 'travis'
[Warn] Auth: Auth-Failure ip 10.42.0.73 username 'akadmin'
```

No `Auth-Success` anywhere in the tail, and `GET /login` returned the ordinary
form — **not** a first-run "create your account" page — so "this app has no
accounts" and "that password is wrong" look exactly the same from outside.

**Root cause.** `prowlarr_main."Users"` had **zero rows**, while `config.xml`
still carried `<AuthenticationMethod>Forms</AuthenticationMethod>` and
`<AuthenticationRequired>Enabled</AuthenticationRequired>`: the app was
demanding a login against an empty user table.

It was not lost recently. `/config/prowlarr.db.pre-postgres`, the SQLite file the
Aug-27 cutover left behind, still had it:

```
1|travis|edbd1b3e-…|10000
```

so the pgloader migration carried indexers, applications, config and tags into
Postgres and silently skipped `Users`. Nothing noticed for two months because
every *automated* caller authenticates with the API key (remux's Torznab addon,
bookdl via `bookdl-extras`) and the readiness probe hits `/ping`, which needs no
auth. The Forms login is the only consumer of that table and a human is the only
thing that touches it.

This is not the "Postgres starts empty and the app never migrated" trap described
in `apps/prowlarr/deployment.yaml` — that database was live, with 27 indexers.

**Fix.** The single row was re-inserted with its original hash, salt and
iteration count, then the sequence was moved past it:

```sql
INSERT INTO "Users" ("Id","Identifier","Username","Password","Salt","Iterations")
  SELECT 1,'…','…','…','…',10000
  WHERE NOT EXISTS (SELECT 1 FROM "Users");
SELECT setval(pg_get_serial_sequence('"Users"','Id'), (SELECT MAX("Id") FROM "Users"));
```

The values were read out of the SQLite file and piped into psql; neither the hash
nor the password was printed, and the stored password was never changed. Verified
with a real login POST from inside the pod's own netns — `302 →
http://…/` rather than `…/login?loginFailed=true`.

**Prevention.** After any app's SQLite→Postgres cutover, log in through the UI
once instead of only curling `/ping`, and compare row counts for the tables the
API key path never touches — `Users` first, then anything only a human writes.
The general rule: an app is not migrated until its *interactive* path has been
used once, and its `/ping` being green says nothing about that.

**Confidence.** CONFIRMED.

## 2026-10-30 — Prowlarr restarts ten times a day with nothing in its own log: 256Mi was the whole budget

**Symptom.** `kubectl -n prowlarr get pods` showed **93 restarts** on a pod nine
days old, with no CrashLoopBackOff and not one error line in Prowlarr's log — the
process just disappeared mid-work, roughly ten times a day. Last state:

```
prowlarr: restarts=93 last=OOMKilled exit=137
          startedAt=2026-10-30T04:36:05Z finishedAt=2026-10-30T09:25:55Z
```

**Root cause.** It had 256Mi and used 256Mi:

```
memory.current  239,222,784
memory.peak     268,398,592
memory.max      268,435,456   (256Mi)
```

A peak 36 KB under the limit is not a spike — the cgroup sat pinned against its
ceiling and any indexer test or sync pushed it over. Prowlarr is carrying 27
indexers plus a scheduled-task set that keeps state in memory. For comparison,
Lidarr, the same class of app in this repo, runs a **2Gi** limit.

**Fix.** `512Mi` limit and `256Mi` request in `apps/prowlarr/deployment.yaml`.
CPU left at 250m: throttling does not cause an OOM kill, so touching it would
have muddied which change did the work.

**Prevention.** An *arr app at a 256Mi limit is a restart generator. Before
blaming a probe or a crash, read `memory.peak` against `memory.max` — `exitCode:
137` with an empty application log is the signature, and a dashboard that only
reports "Running" hides it completely.

**Confidence.** CONFIRMED for the OOM kill (kernel-reported reason, peak at the
ceiling). PROVISIONAL for 512Mi being the right ceiling — re-read `memory.peak`
after a week of indexer syncs before treating it as settled.

## 2026-10-30 — a file listed at its full size that cannot be read: the row outlived the body

**Symptom.** After the uploading laptop lost power mid-transfer, three files sat
on the server at exactly their local byte counts:

```
2749012424   06-archives/Coding.7z
33414855783  06-archives/Old Files.7z
8589934592   08-keep/June 5th.zip.parts/June 5th.zip.part001
```

`rclone lsl` and `rclone size` both reported them complete, and each was still
named `*.part`, which reads as "the body arrived, the rename was lost" — so the
first move was `rclone moveto` to put them in place. All three renames succeeded.
A 64 KiB read of each then failed:

```
Failed to open: Could not open file: .../06-archives/Coding.7z (8644),
  file does seem to exist: Sabre\DAV\Exception\ServiceUnavailable: 503 Service Unavailable
```

while `Projects.tar.zst` (3.3 GiB), `Documents-small.tar.zst` (2.7 GiB) and
`June 5th.zip.part000` (8 GiB) each served their first 4 KiB without complaint,
in the same minute, from the same server.

**Root cause.** The size WebDAV reports comes from the `oc_filecache` row, and
that row is written from the length the client *declares* before the body
arrives. A PUT that dies partway leaves the row at full length with the object
short or absent; the GET then fails in the storage layer and Sabre surfaces it as
503. `file does seem to exist` is Nextcloud's own hedge, and it is exactly right:
the record exists, the bytes do not.

Two readings were wrong before the third was right, and both were reasonable:

- *"a `.part` name at full size means the rename was lost"* — the name only says
  the upload never reached its final MOVE; it says nothing about the body.
- *"the size matches the local file exactly"* — it matches because the client
  told the server how long the file was going to be.

**Fix.** Nothing server-side: the three records were deleted and the files
re-uploaded. The detail that makes this worth an entry is what `--ignore-existing`
does with a hollow record. It sees the path present at the correct size and skips
it — forever. A backup with that flag converges on "everything is there" while
three files are unreadable, and the only thing that would ever notice is a
restore.

**Prevention.** Size is not integrity on WebDAV, and `--size-only` is a
comparison of two statements written by the same optimistic client. The upload
gate now reads back a 64 KiB window at the head, the middle and the tail of every
part, compares it to the local source, and deletes the remote object on mismatch
so the retry cannot be skipped. The rule underneath: **prove it by reading, not
by listing.** A listing, a size, an `All checks passed`, and a green dashboard
are all claims about metadata.

See also 2026-10-29 — same upload session, different cause. The lock cost hours;
this one cost trust in the size field.

**Confidence: CONFIRMED.** Reproduced on three files, refuted by three controls
on the same server in the same minute.
## 2026-10-30 — Nextcloud restarts every couple of hours during a large upload: the probe was killing Apache mid-PUT

**Symptom.** While copying a laptop into Nextcloud, the pod restarted on a rhythm
of roughly every 20-40 minutes. The events said the same thing every time:

```
Warning  Unhealthy  kubelet  Liveness probe failed: Get "http://10.42.0.119:80/status.php":
                               context deadline exceeded (Client.Timeout exceeded while awaiting headers)
Normal   Killing    kubelet  Container nextcloud failed liveness probe, will be restarted
```

185 unhealthy events over 8 days, 7 kills in 18 hours, `exitCode: 137`. Every
restart destroyed the transfers in flight, and the files caught mid-PUT came
back listed at their full declared size and unreadable at GET (see 2026-10-30,
filecache entry).

**Root cause.** `/status.php` is served by the same prefork workers that long PUTs
occupy, and a single PUT of an 8 GiB part holds one for several minutes. The chart
default gives the probe a 5s timeout with `failureThreshold: 3`, so ~35 seconds of
worker contention is enough to kill the container. The probe was not measuring
whether Nextcloud was alive; it was measuring whether Nextcloud had spare
capacity, which is precisely what a server doing its job does not have.

**Fix.** Liveness becomes `timeoutSeconds: 20`, `failureThreshold: 6` — 60 seconds
of continuous failure, which is a hang. Readiness gets the same 20s timeout so a
busy pod is not pulled out of the Service mid-transfer. The startupProbe is
untouched; its 15 minutes exist for a different reason (a major-version `occ
upgrade`) and it is already generous.

**Prevention.** The invariant to keep: **a health probe's budget must exceed the
time a healthy request can legitimately hold a worker.** That is arithmetic, not a
policy, and it cannot be checked by `check-invariants.py` without knowing the
workload — so the arithmetic is written next to the values, in the kustomization,
where the next person to change a timeout will be standing.

**Confidence: CONFIRMED.** Events name the probe, the kills cluster inside upload
windows, and each one is followed within minutes by the hollow-file symptom it
causes.

## 2026-10-29 — a part upload rejected twice at 97 and 107 minute intervals: the WebDAV lock TTL is an hour

**Symptom.** A 55 GiB file going up in 8 GiB parts. Every part's PUT completes,
then the rename fails:

```
Failed to copy: unchunked simple update failed:
  ".../June 5th.zip.parts/June 5th.zip.part000" is locked,
  existing lock on file: exclusive:
  OCA\DAV\Connector\Sabre\Exception\FileLocked: 423 Locked
```

Attempt 1 at 15:48, attempt 2 at 17:25, attempt 3 at 19:12 **succeeded** — and
the committed part was byte-exact at 8,589,934,592 bytes. The committed file is
the point: nothing was wrong with the transfer.

**Root cause.** The retry gaps are 97 and 107 minutes, and the default
`filelocking.ttl` is 3600 s. `memcache.locking` is Redis here, so every WebDAV
write takes a transactional lock; a `MOVE` that loses the race with the
exclusive lock it just took leaves that lock in Redis, and the path stays
closed for the whole TTL. Every retry inside the window gets the same 423 from
the same abandoned lock.

The trap is the shape of the evidence, not the config: **a 3600-second lock is
indistinguishable from "uploads to this path are broken"** when the retry
interval is shorter than the lock. Two failures, then a success with no change
to the client, reads as flakiness. It was a timer.

**Fix.** `filelocking.config.php` with `'filelocking.ttl' => 300` in
`apps/nextcloud/kustomization.yaml`. 300s because the TTL is a liveness valve
for a client that died holding a lock, not a correctness knob for live writes:
the lock is taken around the object-store metadata rename, not held across the
PUT, and `max_execution_time` describes the request rather than the lock. Worst
case per stuck path falls from an hour to five minutes.

Deliberately not done: disabling `memcache.locking`, and disabling the
`files_lock` app. The locks work as designed; only their lifetime was wrong for
a client that retries quickly.

**Prevention.** Retry intervals that cluster near a round number are a TTL, not
a flake — measure the gap between attempts before measuring the client. The TTL
now sits in the same file as the `REDIS_HOST` block that creates the lock, so
the two are read together; that block already records what happens when the
memcache wiring is wrong, and its neighbour now records how long a wrong lock
lives.

**Confidence: PROBABLE.** The mechanism explains both intervals and the third
attempt landing, and the part size verifies. The 300 s value is not yet
observed clearing a real stall. Confirmation is two commands after sync:
`occ config:list system` shows `filelocking.ttl => 300`, and the next 423 on a
part clears within five minutes instead of an hour.
## 2026-10-27 — reflinks "did not save space" three times over: `zfs get used` counts cloned blocks as used

**Symptom.** Converting the music library's 17,500 hardlinks-to-torrents into
reflink clones (so Lidarr's tag writes cannot corrupt the seeding copies) was
supposed to be storage-neutral. Afterwards `zfs get used tank/extra` had grown
from **4.38T to 4.79T**, and `zpool list` free had dropped from **1.10T to
998G**. That reads as "the clones copied 410 GiB", which would be an acceptable
price only if the user had agreed to it — they explicitly had not.

**Root cause.** *Four* separate measurement mistakes, each of which produced a
confident wrong answer:

1. `stat -c %b` on a freshly written file returns **1 block**. ZFS delayed
   allocation means nothing is assigned until writeback, so *every* file
   (including plain copies) looks like ~0 bytes for a while.
2. `zfs get used` counts **logically referenced** space. A clone references
   the source's blocks, so the dataset's `used` grows by the file size even
   though no block was allocated. This is the one that caused the false alarm.
3. `zpool get free/allocated` lags writeback, so a delta measured 40 seconds
   apart can show zero for work that did consume (or free) space.
4. `zdb -bb` on a 4.26T pool times out, so the "obvious" ground truth was
   never actually obtained.

**What was actually true.** The feature was working the whole time:

```
$ zpool get bcloneused,bclonesaved,bcloneratio tank
tank  bcloneused    410G
tank  bclonesaved   410G
tank  bcloneratio   2.00x
```

410 GiB **saved**, ratio exactly 2.00x (one shared block, two references), and
`zpool allocated` unchanged at 6.15T across the entire migration. The detach
cost **zero** physical bytes.

**Fix.** None was needed — no rollback, no re-clone. The reclaimable space was
already saved.

**Prevention.** For block cloning, the only trustworthy counters are
`zpool get bclonesaved` (bytes shared) and `zpool get allocated` (physical).
Never `zfs get used` — it is a *logical* figure and will make a working clone
look like a copy. When proving a clone works, measure with a settled baseline
and treat `stat %b` as meaningless until writeback.

The generalisable rule: **when a ZFS number contradicts an expectation, find the
counter whose definition matches the question before concluding the operation
failed.** "Space used" is three different quantities in ZFS.

**Confidence: CONFIRMED.** `bclonesaved` moved by exactly the cloned byte
count in a live 100 MiB test, and pool allocation did not move at all.

## 2026-10-27 — lidarr stopped answering while its process sat there alive, and every caller saw "connection refused"

**Symptom.** Every backup-ish job in the namespace started failing with
`<urlopen error [Errno 111] Connection refused>` against
`http://lidarr.lidarr.svc.cluster.local:8686`: `lidarr-search-sniper` and
`lidarr-maintenance` in `lidarr`, and `octo-artist-on-heart` in
`downloads` ("dependencies unreachable after 60s: waiting for navidrome and
lidarr"). Each retried 30 times and then errored, every schedule, for hours.

The pod was `Running`, had **0 restarts**, and had been up for 21 days. The
Service had **no endpoints**, because the readiness probe (`GET /ping`) was
failing. So from the outside it looked like a storage or NetworkPolicy problem,
which is where the existing index points.

**Root cause.** The lidarr process was **wedged**, not crashed. Its own log
ends on Kestrel warnings:

```
[Warn] Microsoft.AspNetCore.Server.Kestrel: As of "10/26/2026 02:18:14 +00:00",
the heartbeat has been running for "00:00:01.1220564" which is longer than
"00:00:01". This could be caused by thread pool starvation.
```

and then nothing for 20 hours. Measured on the NAS, outside the container:

| Check | Value |
|---|---|
| `utime`/`stime` over 5s | **0 / 0** — completely idle |
| Threads | 25, **all** parked in `futex_do_wait` / parked thread-pool waits |
| D-state threads | 0 (not blocked on NFS) |
| Sockets owned | 8, none listening on a live accept path |

So: alive, holding memory (1.6 GiB), doing nothing, and no longer accepting
connections. The "thread pool starvation" warning is the closest thing to a
cause; what produced it is not recorded. Kestrel's heartbeat thread and every
.NET TP worker were parked together, so the listener never drained its backlog
while the kernel still showed the socket open — hence callers saw *refused*
rather than *timeout*.

**(Correction worth keeping.)** 302 sockets in the pod's `/proc/net/tcp6` were
in CLOSE_WAIT, and they were briefly read as evidence of a leak in lidarr. They
are not: `/proc/net/tcp6` inside a pod shows the whole **pause container's**
network namespace, i.e. every pod on that node. lidarr owned 8 descriptors. Do
not diagnose one container from namespace-wide socket tables.

**(Correction 2.)** While chasing this, `kubectl exec` into the pod reported
`PID 1` as the lidarr process. It is the pause container. The real process has
a high pid and is only visible from the host (`pgrep -f '/app/bin/Lidarr'`).

**Fix.** Delete the pod; `strategy: Recreate` brought it back and it served
immediately (`/ping` OK, endpoints populated, imports resumed). All three
CronJobs recovered on their next schedule without intervention —
`octo-artist-on-heart` completed in 3m32s. The `downloads` Application went
from Degraded back to Healthy on its own once lidarr served, which confirmed
the whole pile was one sick dependency and not four sick apps.

**Prevention.** The general rule: *a container that is Running with 0 restarts
is not evidence that it is working.* Before believing a storage or NetworkPolicy
theory about `connection refused`, prove the process is actually scheduling
work — `utime`/stime over a few seconds from the host, and a thread dump via
`wchan`. Zero CPU ticks plus an all-parked thread list is a wedged runtime, and
a restart is the fix; chasing the network is a day lost.

Second rule: **`.NET` Kestrel heartbeat warnings are a real signal.** They were
in the log for the entire 20 hours the process was unusable and nobody grepped
for them, because the log looked otherwise healthy.

**Confidence: CONFIRMED** for the diagnosis (process wedged, 0 CPU, threads
parked) and for the fix (pod restart restored service). **PROVISIONAL** on *why*
the thread pool starved — the log records the warning but not the trigger, and
lidarr 3.1.3 with two plugins is a plausible suspect rather than a proven one.

## 2026-10-20 — imessage re-registration fails with "Registration Error ... (6004)": the pod has no real device identity

**Symptom.** FaceTime calls and joins failed with `Do not retry Failed to generate resource
Registration Error Please try again (6004); retrying in 600s` and `No identity for payload!`.
The log showed `Reregistering now!` / `registering!` at 20:35 and 20:40 UTC, each followed by
the retry backoff (300 s, 600 s, doubling to a day, unlimited). Plain iMessage sends kept working
on the cached identity, and an occasional send timed out (503 `Send timeout`).

**Root cause.** The number was registered as a real `iPhone10,6` through the owner's registration
relay. The pod has no `REGISTRATION_RELAY_URL`, so it falls back to the synthetic Mac profile
(`hwconfig.plist`), and Apple rejects a Mac profile at `id-register` with status 6004 (the repo's
README records the same rejection at the first registration). FaceTime reads the same stored
identity failure, so it is a symptom, not a separate bug.

**Fix.** Point the server at the relay (owner's laptop container over Tailscale), with the relay
code as a mounted secret file and a one-host egress rule; the identity is cached on the PVC.
The phone must be online during each registration (validation data comes from it).

**Prevention.** Any time the log says `Reregistering now!`, confirm the next line is a success and
not a retry. A deployment that registers a phone number must carry the relay settings, not only the
state. Alert on `Failed to generate resource` repeating more than twice.

**Confidence.** PROBABLE: the cause fits the README and the code (no relay env, no `device identity:`
log line); not yet proven until a re-registration through the relay succeeds. The lapse time of the
current registration is unknown.

## 2026-10-20 — imessage server could not reach Apple: the egress policy omitted TCP 80

**Symptom.** The `server` container was Running and `registered=True`, but looped
`rustpush::aps: failed to connect to socket HTTP error: ... (http://init-p01st.push.apple.com/bag):
... tcp connect error: Network is unreachable (os error 101)`. No push connection, so no
inbound or outbound iMessage.

**Root cause.** The NetworkPolicy allowed Apple on 443/5223/2197, but APNs first fetches its
"bag" over plain HTTP on port 80. A connect test from the pod showed IPv4 `Connection refused`
(kube-router's REJECT for a policy-denied flow) and IPv6 `Network is unreachable` (the pod
network has no IPv6); the client logged only the last error, which hid the real one.

**Fix.** Allow TCP 80 in the egress rule to public addresses.

**Prevention.** When a library reports "Network is unreachable", run a per-address connect test
from inside the pod (`kubectl exec ... python` with `socket.getaddrinfo` + `connect`): the
IPv4 result is the one that matters here, and "connection refused" there means a NetworkPolicy,
not a down service. Derive an app's egress ports from its code (`grep -rn "http://"`), not from
what "should" be needed.

**Confidence.** CONFIRMED for the cause (per-address connect test); the fix is verified once the
server logs an APS connection.

## 2026-10-20 — imessage server CrashLoopBackOff: "no Apple ID" although the number needs none

**Symptom.** After the cutover, pod `imessage` was `1/2 CrashLoopBackOff`. The `server` container
logged only `Error: no Apple ID: expected /data/gsa.plist or the IMESSAGE_APPLE_ID /
IMESSAGE_APPLE_PASSWORD[_SHA256] env vars`; the `bridge` container was healthy (ejabberd logged
`XEP-0114 component handshake accepted`) and retried the API forever.

**Root cause.** `imessage-server`'s config loader (`load_gsa`) requires an Apple ID at start even
when the registration is a phone-only `P:` identity restored from `state.plist`, which never logs
in. On the laptop the systemd unit set `IMESSAGE_APPLE_ID`/`IMESSAGE_APPLE_PASSWORD`, so the
requirement was invisible; the cluster pod had no such variables.

**Fix.** A ConfigMap mounts a placeholder `gsa.plist` (reserved-invalid user, all-zero hash; not a
credential) at `/data/gsa.plist`, and `IMESSAGE_LOGIN_RETRY_SECS=0` stops any login retry.

**Prevention.** When moving a service off a workstation, list the unit's environment *names*
(`systemctl --user show -p Environment`) and account for every one in the manifest before
scaling up; a variable that is "unused" on the workstation may still be required at boot. The
durable fix is making the Apple ID optional in the relay repo's config loader.

**Confidence.** CONFIRMED for the cause (exact error text and the source of `load_gsa`); the fix
is verified once the server container stays up.

## 2026-10-20 — ejabberd certificate stuck Pending: the ACME solver was blocked by the app's own NetworkPolicy

**Symptom.** `Certificate imessage-s2s` stayed `Ready: False`; the Challenge sat in
`pending` with `Waiting for HTTP-01 challenge propagation: wrong status code '502',
expected '200'`. The ejabberd pod waited in `Init` because its TLS Secret did not exist.

**Root cause.** cert-manager runs the HTTP-01 solver as a pod (`cm-acme-http-solver`, port
8089) in the *Certificate's* namespace. The new `ejabberd` namespace has a default-deny
ingress policy that admitted `kube-system` (Traefik) only on 5280, so Traefik could not reach
the solver and answered 502. Other apps never hit this because their policies admit
`kube-system` on all ports.

**Fix.** Allow `kube-system` to port 8089 in `apps/ejabberd/networkpolicy.yaml`.

**Prevention.** Any namespace with a default-deny policy that also owns a Certificate (HTTP-01)
must admit Traefik to the solver port 8089, or issuance and every renewal fail. Check the
Challenge's `status.reason` first; a 502 from the solver URL means the path to the solver pod,
not Let's Encrypt.

**Confidence.** CONFIRMED for the cause (502 on the challenge, solver pod in a default-deny
namespace); the fix is verified once the Certificate turns Ready.

## 2026-10-09 — Atmos albums missing: the spatial sidecar could not read files amdl wrote 0600

**Symptom.** Dolby Atmos albums were absent from the spatial library and the sidecar logged
`probe_failed` for their sources. The files existed in `media/music`, but as `-rw-------`
(uid 1000 `media`, gid 1000 `travis`); the sidecar runs as uid 1001, gid 1000, with the tree mounted
read-only, so it could not open them. About 835 files in `torrents/apple` and about 250 m4a in
`media/music` (ctime 10-08/10-09) were mode 600.

**Root cause.** The decryptor's amdl writes every track and cover through Go `os.CreateTemp` plus a
rename. `CreateTemp` hard-codes 0600, so the process umask never applies. Lidarr then copies the file
into `media/music` with the mode intact (.NET `File.Copy` keeps source permissions).

**Why the earlier one-off chmods failed.** They fixed the files that existed at the time; every new
download arrived 0600 again, so the library regressed on the next grab. Only the writer can fix this.

**Fix.** `share_with_group()` in the decryptor (image 0.3.3, `apps/lidarr/applemusic-decryptor.yaml`)
widens every file to 0664 and every directory to 0775 after the last rename and tag write, and logs
`shared N path(s) with the group`; the process also sets `umask(0o002)`. One-off cleanup chmodded the
existing 600 files, then touched the recent m4a so the sidecar's size+mtime check re-probes them.

**Prevention.** A permissions fix applied to data is not a fix while the writer still produces the
wrong mode; fix the producer, then clean up what it already made. When a file-producing tool uses
`CreateTemp`/`mkstemp`, assume 0600 regardless of umask.

**Confidence:** CONFIRMED for the cause (modes and ownership observed live). Fix verification: PENDING,
see the line below once a new download has been observed.

**Verification (2026-10-09).** Rollout of 0.3.3 reached Ready; `share_with_group` confirmed present in the
running pod and, run on a scratch tree there, turned 0600 files into 0664. One-off cleanup chmodded 1085
files (0600 -> 0664) and 668 directories (+g+rwx) under `torrents/apple` and `media/music`, then touched
250 m4a so the sidecar re-probes them; one of them opened fine as uid 1001 in the sidecar. NOT yet
observed: a real download coming out 0664 with `shared N path(s) with the group` in the decryptor log
(none was in flight), and the sidecar's `probe_failed=236 permission_denied=236` falling to 0 (its next
6-hourly reconcile, ~23:20 EDT tonight). Confirm both before treating this as closed.

## 2026-10-06 — Notesnook 2FA / sign-up emails failed: SMTP TLS handshake could not fetch the CRL

**Symptom.** The Notesnook app showed an error sending the 2FA code at login. identity-server logged
`MailKit.Security.SslHandshakeException ... The server's SSL certificate could not be validated:
unable to get certificate CRL` from `Send2FACodeEmailAsync` (smtp.gmail.com:587).

**Root cause.** MailKit checks certificate revocation before trusting the SMTP server, and Google's
CRL is fetched over plain HTTP (port 80). The namespace NetworkPolicy allowed egress only to 587 and
465 for SMTP, so the fetch was refused (`wget http://c.pki.goog` -> connection refused from the pod)
and the handshake failed. Every email Notesnook sends (2FA, confirmation, reset) was affected; it went
unnoticed because sign-up worked before the email path was ever exercised.

**Fix.** An egress rule for TCP 80 to public addresses (RFC1918 excluded) in
`apps/notesnook/networkpolicy.yaml`.

**Prevention.** When allowing an app's outbound mail, also allow what TLS validation itself needs:
CRL/OCSP over port 80. Test a new egress rule by sending a real message, not by `nc` to the SMTP port
(the port connects fine; the handshake after it is what fails).

**Confidence:** CONFIRMED for the cause (error text plus the refused port-80 connection); the email
itself is verified once the app sends a code.

## 2026-10-06 — Notesnook 2FA login failed: identity-server lost its signing key on restart

**Symptom.** Logging in to Notesnook failed at the 2FA step right after identity-server was restarted
(a rollout to apply `DISABLE_SIGNUPS`). Its log repeated `IDX10501: Signature validation failed.
Unable to match key` / `Number of keys in TokenValidationParameters: '0'`.

**Root cause.** identity-server (IdentityServer4) generates its token-signing key in `/app/keystore`
and its ASP.NET data-protection keys in `/app/.aspnet/DataProtection-Keys` on first start. The pod had
no volumes, so both lived in the container filesystem: every restart minted a new key, and every token
issued before it - including the half-finished login waiting for the 2FA code - stopped validating.
Any restart (image bump, node reboot, config change) silently logged every client out.

**Fix.** A 1Gi local-path PVC `identity-server-keys` mounted at both paths (subPaths), a busybox
initContainer handing it to uid 1000 (`dotnetuser`), and `strategy: Recreate` so one pod owns the
keys. The first start after this change writes the key that then persists; log in once after it.
The first attempt also set `strategy: Recreate`; ArgoCD's server-side diff rejected it
(`spec.strategy.rollingUpdate: Forbidden` - the live object keeps the defaulted rollingUpdate) and
silently stopped syncing the app with a ComparisonError, so the Deployment never got the volume.
Recreate was dropped: local-path pins the volume to `nas`, where old and new pods can share it.

**Prevention.** For any self-hosted auth/token server, find where it keeps signing and
data-protection keys before relying on it, and put them on persistent storage. "Logs out on restart"
is the symptom to test for: restart the pod once after setup and confirm an existing session survives. Dry-run changes with
`kubectl apply --server-side --dry-run=server`, the mode ArgoCD diffs with: client-side apply
accepted this change and server-side apply did not.

**Confidence:** CONFIRMED. The keystore directory's timestamp matched the pod start, the pod had no
volumes, and the IDX10501 errors began with the restart.

## 2026-10-06 — BackupRestoreDrillFailed kept emailing after the drill had passed

**Symptom.** `BackupRestoreDrillFailed` (critical, email) re-sent for days. No drill had failed
since 2026-10-01; a manual re-run on 2026-10-02 passed (`failures: 0`, CronJob
`lastSuccessfulTime` 2026-10-02T19:35Z).

**Root cause.** The rule was `kube_job_status_failed{job_name=~"restore-drill-.*"} > 0`: true while
ANY failed drill Job object exists. The drill runs monthly and the CronJob keeps its last 3 failed
Jobs, so the 2026-10-01 failure (blinko's TABLE ATTACH miscount, fixed in #66) stayed in history and
kept the alert firing, and Alertmanager re-sent it on every repeat interval, for up to a month.
Confirmed with promtool against live data: the only series was `restore-drill-29847080`.

**Fix.** The alert fires only while the newest failed drill started after the newest successful one
(`max(start_time and failed) > (max(start_time and succeeded) or vector(0))`). Against the same live
data it returns nothing; a new failure is newer than every success, so it still fires.

**Prevention.** An alert on a Job outcome must look at the latest run, not at whether any failed Job
object is still retained: Job history outlives the problem, and re-running a job must be able to
resolve its alert. Check new Job alerts against `failedJobsHistoryLimit` and the schedule.

**Confidence:** CONFIRMED. promtool showed the old rule's only series and the new rule's empty result
on the same data.

## 2026-10-05 — immich-extensions failed: Kubernetes ate the `$$` in a DO block

**Symptom.** After #68 moved the Postgres image to `16.15-1.1.1`, the
`immich-extensions` PostSync job logged `ERROR:  syntax error at or near "$"`
and kept retrying. `vector` had updated to 0.8.6, but `vchord` stayed at 0.4.1
while the server now loads the 1.1.1 library. immich-server kept running (it
was not restarted); on its next start it would refuse to boot, because it
cannot run `ALTER EXTENSION vchord UPDATE` itself.

**Root cause.** The job's SQL used a PL/pgSQL `DO $$ ... $$` block inside the
container `command`. Kubernetes expands `$(VAR)` references in command/args,
and `$$` is its escape for a literal `$`, so Postgres received `DO $ ... $`.
The change was rehearsed by feeding the same SQL to psql directly, which never
passes through that expansion.

**Fix.** A named dollar-quote, `DO $vchord$ ... $vchord$`, which Kubernetes
leaves alone.

**Prevention.** Never write `$$` in a container command or args - use a named
dollar-quote (`$tag$`) or mount the SQL from a ConfigMap. Rehearse a Job's
script from the *rendered* manifest (`kubectl kustomize` output, as the pod
receives it), not from the source YAML.

**Confidence:** CONFIRMED. The job log shows the syntax error at `$`, and the
rendered command contains `DO $$` that Kubernetes documents as escaping to `$`.

## 2026-10-04 — a kernel upgrade left the NAS with no bootable kernel that has ZFS

**Symptom.** None visible yet: caught before any reboot. A manual `pacman -Syu`
on the NAS (19:24) upgraded `linux` 7.1.8 -> 7.2.8 and `linux-lts` 6.18.45 ->
6.18.55. Afterwards `/usr/lib/modules/7.2.8-arch1-2` and `6.18.55-1-lts` had
no `zfs.ko`, and the 7.1.8 kernel image was gone from `/boot`. The next reboot
would have come up without `tank`: no MinIO (every backup), no NFS shares.

**Root cause.** ZFS on the NAS was OpenZFS 2.4.99 (git master, because no
release supported kernel 7.1 at the time) built by hand on 2026-08-22 and
installed straight into the two kernels' module directories. It was never
registered with DKMS (`dkms status` empty) and its source tree was deleted
afterwards, so the dkms pacman hook ran during the upgrade and had nothing to
build. The `archzfs` repo still configured on the box is stale (2.3.3, built
for 6.15) and could not have helped. The `lts-zfs` boot entry was no fallback
either: its zfs.ko sat in a `6.18.45` directory that matches no installed
kernel's `uname -r`. ZFS itself does support 7.2 (`Linux-Maximum: 7.2` in
master's META, and in the August build's `zfs_config.h`).

**Fix.**
1. Reinstalled `linux`/`linux-headers` 7.1.8-arch1-3 from the pacman cache
   (signatures verified), which matches the loaded module. Verified the
   kernel image, initramfs and `modules.dep` all name 7.1.8 and include
   `zfs`/`spl`. Held `IgnorePkg = linux linux-headers`.
2. Rebuilt ZFS as the AUR `zfs-dkms-git` + `zfs-utils-git` packages
   (2.4.99.r1185.gf79c81d35b) so pacman owns it and DKMS rebuilds it for every
   kernel; `dkms status` now shows it installed for 7.1.8 and 6.18.55-lts, so
   the LTS boot entry is a real fallback for the first time. It stays on git
   master: the pool has master-only features enabled
   (`draid_failure_domains`, `physical_rewrite`, `dynamic_gang_header`), so a
   release build may refuse to import it. The first DKMS build failed on an
   AUR packaging bug - the PKGBUILD does not ship `scripts/make_gitrev.sh`,
   which master's Makefile now runs - so the module compiled and DKMS still
   reported "Bad return status". Fixed locally; the rebuild recipe with the
   fix is in docs/host-updates.md.
3. `scripts/host/nas-auto-update`: the weekly unattended upgrade checks every
   installed kernel for `zfs.ko` afterwards, retries `dkms autoinstall`, and
   rolls the kernel back from the cache (with an urgent ntfy) if it still has
   none. See docs/host-updates.md.

**Prevention.** An out-of-tree module the machine cannot boot without must be
owned by the package manager and registered with DKMS (or an equivalent hook),
never copied into `/usr/lib/modules` by hand. After any kernel upgrade on a
box whose storage depends on such a module, verify the module exists for the
kernel that will boot *before* rebooting, and keep the previous kernel package
in the cache until that check has passed.

**Confidence:** CONFIRMED. Module presence per kernel, `dkms status`, the
deleted source tree and the pacman log were all read directly; the reboot was
never attempted.

## 2026-10-03 — gluetun looped for two days on its own leftover ip rules

**Symptom.** Octo's YouTube previews stopped playing in Feishin while library tracks
streamed fine. Octo logged `yt-dlp-shim-search ... 502` after 15-20 s; the shim logged
`yt-dlp timed out` and `Unable to connect to proxy ... vpn-proxy.downloads.svc.cluster.local:8888
... Connection refused`. The qbittorrent pod showed gluetun at 466 restarts in 2d8h,
liveness `healthcheck did not run yet`, so qBittorrent and slskd were also without a tunnel.

**Root cause.** gluetun exited uncleanly once (`Shutdown failed: ordered shutdown timed out
... http proxy: goroutine shutdown timed out`) and did not remove its
`101: not from all fwmark 0xca6c lookup 51820` rules. A container restart keeps the pod's
network namespace, so those rules (IPv4 and IPv6, both seen with `ip rule show`) outlived it.
Every later start failed with `adding IPv6 rule: ... file exists`, retried on a growing
backoff, never brought the tunnel up, and was killed by the liveness probe; the HTTP proxy
was down for part of every cycle. `strategy: Recreate` was already set and does not help: it
only governs rollouts, not in-pod container restarts.

**Fix.** 1ccfa2d wraps gluetun's entrypoint in `sh -c` that deletes every `table 51820` rule
(v4 and v6) and then `exec`s `/gluetun-entrypoint`. This is gluetun-wiki's Kubernetes fix,
moved from `postStart` (which races the entrypoint and could delete a live tunnel's rule) to
before the process starts. The push recreated the pod, which also cleared the stale state.

**Prevention.** A sidecar that writes kernel network state (ip rules, routes, iptables) into a
shared pod namespace must clean up its own leftovers *at start*, not only at shutdown:
shutdown cleanup is skipped exactly when it is needed, on a crash or timeout. A restart count
in the hundreds on a VPN sidecar is an outage, not noise; it should alert.

**Confidence:** CONFIRMED. The stale rule was visible in both `ip rule show` and
`ip -6 rule show` before the fix; on the new pod gluetun logged `Wireguard setup is complete`
and exit 23.130.104.134 within seconds, with no `file exists`, and a shim `/search` through
vpn-proxy returned 200 in 4.6 s while live preview streams answered 206.

## 2026-10-01 — the restore drill failed on a partitioned table it miscounted

**Symptom.** `BackupRestoreDrillFailed` fired (email) after the 2026-10-01 03:20 drill:
`checked: 20  fully restored: 19  read-only verified: 1  failures: 1`, the one failure being
`blinko  119KB  30  29  full FAIL`.

**Root cause.** Nothing was missing; the drill miscounted. blinko is the only database with a
partitioned table (pg-boss's `pgboss.job`, partition `pgboss.job_common`). `pg_dump` writes the
partition's attachment as its own TOC entry, `TABLE ATTACH pgboss job_common`, and the drill's
awk (`$4=="TABLE" && $5!="DATA"`) counted it as a table. Checked against the live schema: the
drill-style count is 30, the extra line is that ATTACH entry, and the database has 29 tables
(28 regular, 1 partitioned), exactly what the restore produced.

**Fix.** The awk also excludes `$5=="ATTACH"`. blinko stays fully restored in the drill. (An
earlier draft of this fix skipped blinko's restore instead; that hid the bug and would have let
it fail the drill again on the next database that gains a partition.) Issue #54 stays open for
whether to drop the database.

**Prevention.** When a check counts things in a dump or listing, enumerate every TOC/entry kind
that shares the tag it matches on (`TABLE`, `TABLE DATA`, `TABLE ATTACH`) before trusting the
count, and before excluding a "failing" object, prove the failure is real by diffing the
object lists, not just comparing totals.

**Confidence:** CONFIRMED. The drill-style count on the live blinko schema reproduces 30, and
the one extra entry is the ATTACH line.

## 2026-10-01 — temperature alerts failed to evaluate during a node-exporter rollout

**Symptom.** For about 5 minutes after the kube-prometheus-stack 91.8.2 rollout (#56),
`TempHostCpuHigh` and `TempHostCpuCritical` were unhealthy rules with
`many-to-many matching not allowed: matching labels must be unique on one side`.

**Root cause.** Both rules join `node_hwmon_temp_celsius` to `node_hwmon_sensor_label` with
`on(chip, sensor)`, which leaves `instance` out. When node-exporter rolls, the old and new pods
both have series inside Prometheus's 5-minute lookback, so each `(chip, sensor)` pair appears
twice on the label side and the join is ambiguous. The second node would cause the same
collision if it ever exposed the same chip names.

**Fix.** Join `on(instance, chip, sensor)`, so each exporter's temperatures only match its own
sensor labels.

**Prevention.** A vector-matching `on(...)` must include every label that identifies the source
(`instance`, and `job` where several jobs scrape the same thing), not just the labels the two
metrics happen to share today. Rollouts are now routine (Renovate merges node-exporter bumps
unattended), so a rule that only works while exactly one copy of each exporter exists will
break on every update.

**Confidence:** CONFIRMED for the symptom and the cause (the error text names the many-to-many
join, and it stopped once the old pod's series aged out of the lookback). The fix follows from
the PromQL matching rules; it hasn't been re-tested against a live rollout.

## 2026-10-01 — grafana.sandstorm.chat answered 404 after Grafana was turned off

**Symptom.** `https://grafana.sandstorm.chat` returned Traefik's `404 page not found`. The
`grafana` Ingress in `monitoring` was present and admitted, and its `grafana-tls` certificate was
Ready. `kubectl -n monitoring get svc kps-grafana` returned `NotFound`.

**Root cause.** `grafana.enabled: false` in the kube-prometheus-stack values (set on purpose, to
reclaim memory) removed the chart's Deployment and Service. `ingress.yaml` is a hand-written
resource outside the chart, so it stayed, routing the host to a Service that no longer existed.
Traefik answers a route with no backend with a 404, which looks like a broken app rather than
an app that was turned off. `edge-probes.yaml` had already dropped the URL with a note, so no
probe alerted on it.

**Fix.** Removed `apps/monitoring/ingress.yaml` and its `resources:` entry, leaving a comment on how
to restore it. ArgoCD prunes the Ingress, and cert-manager's owner reference removes the
Certificate with it. Marked the URL as unpublished in `docs/RUNDOWN.md` and
`docs/access-procedures.md`. The `grafana.sandstorm.chat` line in `apps/coredns/coredns-custom.yaml`
is left alone; it only resolves the name.

**Prevention.** Turning a chart component off does not remove the resources written by hand that
point at it: Ingresses, probes, DNS entries, NetworkPolicy rules. Grep the repo for the
component's Service and host name, and disable those in the same commit. They are restored
together when the component is turned back on.

**Confidence:** CONFIRMED. The Ingress backend `kps-grafana` was `NotFound` live, and no other
Ingress or IngressRoute claims the host.

## 2026-09-30 — games-mount-scan never ran for 19 days, after its image had been fixed

**Symptom.** `games-mount-scan` pods in `ImagePullBackOff` on `bitnami/kubectl:1.31.5`,
although the CronJob in the repo (and in the cluster) had used `alpine/k8s` since 4b79b25 /
715b4ba. `kubectl get cronjob` showed `ACTIVE 1` and `LAST SCHEDULE 19d`; the Job
`games-mount-scan-29819520` was 19 days old and still `Running 0/1`.

**Root cause.** That Job was created from the CronJob template *before* the image fix. Fixing a
CronJob's template does not touch Jobs that already exist, and a Job whose pod can never pull
its image never fails: it had no `activeDeadlineSeconds`, `backoffLimit` only counts pod
failures, and a pod in `ImagePullBackOff` has not failed. With `concurrencyPolicy: Forbid`, the
one stuck Job blocked every later tick, so the corrected template never ran once.

**Fix.** Deleted the stale Job (it is CronJob-owned, not declared anywhere). Added
`activeDeadlineSeconds: 600` to the job template, moved the image to `alpine/k8s:1.31.13`
pinned by digest, and the `scratch-perms` initContainer from `busybox:1.36` to
`busybox:1.38.0` pinned by digest.

**Prevention.** Every CronJob with `concurrencyPolicy: Forbid` needs `activeDeadlineSeconds`
in its job template, otherwise one unstartable pod disables the CronJob forever. After fixing a
CronJob's image, delete its existing Jobs and run it once by hand
(`kubectl create job --from=cronjob/…`); a correct template proves nothing until a Job built
from it has completed.

**Confidence:** CONFIRMED. The stuck Job's own spec carried the bitnami image and a creation
time of 2026-09-12, before the fix; the CronJob status showed it as the one active Job.

## 2026-09-30 — k3s restarted itself three times: etcd starved of disk I/O

- **Symptom:** between 19:48 and 19:50 UTC every `kubectl` returned
  `The connection to the server 127.0.0.1:6443 was refused`, then
  `ServiceUnavailable: apiserver not ready`. `systemctl show k3s` on CT 200
  reported `NRestarts=3`; pods across namespaces were recreated afterwards.
  Workloads already running (authentik, mid-upgrade) kept serving throughout.
- **Root cause:** etcd could not get its WAL to disk. The k3s journal shows
  `slow fdatasync took 4.47s` (expected 1s) and `apply request took too long`
  up to 5s, then the embedded controller-manager's lease renewal timed out,
  `"leaderelection lost"`, and k3s exits 1; systemd restarts it. Host
  `/proc/pressure/io` was `full avg60=26` at the time. Several agents were
  working in parallel: two full pg_dumps of every database (one is a 2.3 GB
  bitmagnet dump) plus image pulls for several upgrades at once, with
  containerd writing ~55 MB/s. Each restart recreated pods, which pulled and
  wrote more, so it repeated until the dumps finished; after that IO pressure
  fell to single digits and k3s has not restarted since.
- **Fix:** none applied; it recovered once the concurrent I/O stopped.
- **Prevention:** etcd shares one disk with Postgres, containerd and Loki, so
  the cluster's write budget is shared too. Serialise heavy I/O: one
  `pgdump` Job at a time (check
  `kubectl -n databases get pods | grep pgdump` first), and do not merge
  image-bumping PRs while a dump or another rollout is in progress. Check
  `/proc/pressure/io` on pve before a deploy; above ~10 avg60, wait. Same
  class as the 2026-08-31 swap thrash and 2026-09-03 lease-renewal restarts.
- **Confidence:** PROBABLE. The fdatasync latency and the lease loss are in the
  journal; which writer contributed most was sampled once, not traced.

## 2026-09-30 — every qBittorrent CronJob said "login failed" after the 5.2 bump

**Symptom.** After #28 (qBittorrent 5.1.2 → 5.2.4), `qbit-protected-forcestart`,
`qbit-stalled-reaper` and `seed-reaper` failed on every run with `qbittorrent login failed`,
right after `qbittorrent reachable after 1 attempt(s)`. qBittorrent itself, qui and Lidarr were
fine.

**Root cause.** The scripts treated a login as successful only if the body contained `"Ok"`.
qBittorrent 5.1 answered `200 Ok.` / `200 Fails.`. 5.2 answers a good login with an empty body
and a bad one with `401 Unauthorized`, which urllib raises. So a correct password produced an
empty string, and the scripts exited.

**Fix.** #38: fail only on an explicit `Fails.` (5.1's bad-login body). A 401 still raises, so a
wrong password still fails loudly.

**Prevention.** Judge an API call by its status and the session it produced (the SID cookie), not
by a human-readable body string. Bodies are the first thing a major or minor version reshapes.
When bumping qBittorrent, run each of its CronJobs once by hand (`kubectl create job --from=cronjob/…`)
before calling the bump done.

**Confidence:** CONFIRMED. A bad login returns 401 (probed), and after the fix a hand-run
`qbit-stalled-reaper` logged in, listed 2,328 torrents and completed.
## 2026-09-30 — Immich v3.2.4 crash-looped: its own trigger functions belonged to `postgres`

**Symptom.** After #23 (v3.1.0 → v3.2.4) the new immich-server pod restarted 58 times in 4.5
hours. The Application went `Degraded`, but Immich stayed up because the rolling update never
finished and the v3.1.0 pod kept serving. The log, on every start:

    Migration "1787148183729-ClusterGroups" failed
    PostgresError: must be owner of function person_delete_audit   (code 42501)
    microservices worker exited with code 1

**Root cause.** In the immich database, 22 of Immich's own functions (`*_delete_audit`,
`updated_at`, `immich_uuid_v7`, `f_unaccent`, …) and 6 enum types are owned by `postgres`, not
`immich`. Tables and indexes are correctly owned by `immich`. The most likely origin is the
2026-09-04 library restore, which replayed the dump as the superuser. v3.1.0's migrations never
had to `CREATE OR REPLACE` those functions, so it went unnoticed. `ClusterGroups` does, and only
an owner may replace a function. Kysely runs the batch in one transaction, so it rolled back
(`kysely_migrations` still 88) and the schema is intact.

**Fix.** Held the image at v3.1.0 (#39) to stop the crash loop. Still to do, pending the owner's
OK because it writes to the shared Postgres: reassign the non-extension functions (`pg_depend`
`deptype <> 'e'`) and the enum types in `public` to `immich`, then re-apply v3.2.4. Leave
extension-owned objects (vector, vchord, cube, earthdistance, and the `sphere_*` composites) on
`postgres`.

**Prevention.** A restore has to leave ownership exactly as the app created it: restore with
`--role=<app>` or `--no-owner` as the app user, then check that `pg_proc` / `pg_type` ownership in
`public` matches the app role for everything outside an extension. An app whose own objects are
owned by someone else will run fine until the first migration that rewrites one of them.

**Confidence:** CONFIRMED (the error, the ownership query and the unchanged migration count were
all observed). The restore as the origin is PROBABLE.

## 2026-09-30 — an image wave took k3s down for a minute, and image GC deleted an image nobody can pull again

**Symptom.** Two things happened during an "update everything" pass (PRs #27 and #28). First, at
19:48-19:50 UTC the API server stopped answering (`connection refused` on :6443). The k3s journal
showed etcd `apply request took too long` (2-5 s reads of `/registry/health`), `Failed to update
lock`, then `"leaderelection lost"`, and the k3s process exited and was restarted by systemd. The
node showed load ~15 and 65% iowait, with `unpigz` near the top of `top`. Second, between 19:51 and
19:58 the node went to `DiskPressure` (root at 83-84%), and kubelet image GC removed images
("Removing image to free bytes"). New pods (qBittorrent, qui) sat Pending on the
disk-pressure taint until GC freed enough.

**Root cause.** Eight Deployments were merged together, plus other agents' upgrades running at the
same time. All their image pulls and layer extractions hit k3s-server's single disk, which is also
etcd's disk. Etcd latency rose past leader-election timeouts. The extra layers then pushed the root
filesystem over the kubelet threshold, and GC evicted unused images.

One of the evicted images could not come back: `minio/mc:RELEASE.2025-04-16T18-13-26Z`, used by
`vaultwarden-data-backup`. MinIO stopped publishing images: `minio/mc` and `minio/minio` are 404 on
Docker Hub, and `quay.io/minio/*` refuses anonymous pulls. The pin had been working only from the
node cache. The 00:20 run on 2026-10-01 sat in `ImagePullBackOff`, and with `concurrencyPolicy:
Forbid` that also blocked every later run.

**Fix.** The backup moved to `rclone/rclone` with the same secret, bucket and object keys (PR #33).
Remaining merges were spaced out, one rollout at a time.

**Prevention.**
- An image that can no longer be pulled is a time bomb, whatever the pin says. When bumping images,
  check that the CURRENT pin still resolves (`crane digest <ref>`), not only that a newer one
  exists. Notesnook's `quay.io/minio/minio` and `quay.io/minio/mc` pins are in the same state and
  live only in the NAS node's cache.
- k3s-server's disk is etcd's disk. Do not merge several image-changing PRs back to back: wait for
  each rollout to settle and the load to drop before the next.

**Confidence:** CONFIRMED for the GC eviction (the image is gone from `crictl images` and the
CronJob pod is in ImagePullBackOff) and for MinIO's registries (404/401 from three registries).
PROBABLE for the cause of the leader-election loss (iowait and etcd latency at the same moment;
not reproduced).

## 2026-09-30 — Lidarr 3.1.6 would not start: a plugin links against an assembly the build dropped

**Symptom.** Minutes after the image moved `testing-3.1.3.4987` -> `testing-3.1.6.5078` (PR #29, part of
an "update everything" pass), the new Lidarr pod sat at 0/1 Ready. The log repeated, every few
seconds, without ever getting further:

    [Info] Bootstrap: Starting Lidarr - /app/bin/Lidarr - Version 3.1.6.5078
    [Warn] Bootstrap: Error starting with plugins enabled
    System.IO.FileNotFoundException: Could not load file or assembly
      'System.Security.Cryptography.ProtectedData, Version=8.0.0.0, ...'

The Deployment had already stopped the old pod, so Lidarr was down.

**Root cause.** A plugin loaded from `/config/plugins` (Tubifarry, or the local applemusicarr
plugin) is compiled against `System.Security.Cryptography.ProtectedData` 8.0, which the 3.1.3
build shipped and 3.1.6 no longer does. Lidarr resolves plugin types at bootstrap, before it
touches the database. A `ReflectionTypeLoadException` there aborts the start, and it retries
forever. It never reached the DB, so no schema migration ran.

**Fix.** The Lidarr image went back to `testing-3.1.3.4987` (PR #35). The other changes in #29
stayed: bgutil 2.0.0 (an RCE fix) and the helper images. The image line now carries a comment
saying why 3.1.6 was refused.

**Prevention.** Lidarr on the plugins channel is plugin-bound: a patch bump of the host can break
the plugins. Before bumping it, check that each installed plugin has a release built against the
target Lidarr version, and watch the first boot for `Error starting with plugins enabled`. A Ready
pod is not enough; plugins are why this deployment exists. The general rule: if an app loads
third-party code into its own process, the host version is pinned by the plugins, not by the
host's changelog.

**Confidence:** CONFIRMED for the symptom and for the recovery path (the error comes before any
DB access). PROBABLE for which plugin it was; the stack trace does not name it.
## 2026-09-30 — nothing had updated in months, and both updaters reported success

**Symptom.** The owner noticed Immich, Authentik and the rest were not getting updates. Every
Application was `Synced / Healthy`. Authentik ran 2025.12.4 with 2026.8.3 out, ArgoCD v2.12.3,
Traefik chart 33 against 41, and most plain-manifest images were on the tag they were added with.
The Renovate Dependency Dashboard listed six open PRs, the oldest a month old. The Image Updater
logged `images_considered=8 images_updated=0 errors=0` every ~2 minutes.

**Root cause.** No single fault. Three gaps added up to "nothing moves":

1. Renovate's `kubernetes` manager has no default file patterns, so it never saw the ~60 images in
   plain Deployments and CronJobs. Tags inside Helm `valuesInline` (Immich, Nextcloud) are invisible
   to every manager. It only ever tracked the 12 Helm charts in `kustomization.yaml`.
2. `renovate.json` disabled every major, and Authentik's calendar versioning makes each new year a
   major, so Authentik was frozen at 2025.x. The PRs Renovate did open had no automerge and nobody
   merged them.
3. Image Updater was narrowed, one incident at a time, to 8 images in 6 apps, within their current
   major, excluding every Helm app. It was working correctly and had nothing it was allowed to do.

**Fix.** Renovate is the single updater (ADR-0013): it scans `apps/**/*.yaml`, reads
`# renovate:` comments for tags inside Helm values, allows majors, and automerges overnight after
`validate` passes. It holds back majors only for data-migrating apps (Nextcloud, Immich,
Postgres, Mongo, Redis, MinIO). The ImageUpdater CR is removed. The catch-up to latest was done by
hand the same day, one app per PR.

**Prevention.** An updater that reports success is not evidence that anything is current. Judge an
updater by what it has landed, not by its health: `gh pr list --label renovate --state merged`
should show merges every week. A dashboard full of open PRs means the pipeline is stalled, not
working. Any image whose tag Renovate cannot see (the Dependency Dashboard's "Detected
Dependencies" is the list) is an image that will rot.

**Confidence:** CONFIRMED — the gaps are visible in the old `renovate.json` and the Dependency
Dashboard, and a local `renovate --platform=local --dry-run=lookup` with the new config detects the
plain-manifest images and proposes their updates.

## 2026-09-30 — ArgoCD said Synced a third time, and lidarr had applied nothing for two days

**Symptom.** None. That is the whole point. The `lidarr` Application read `Synced / Healthy` with
automated `selfHeal` on, and commits pushed to `apps/lidarr` during the day had not reached the
cluster. Found sideways while checking something else: a `livenessProbe` added to the
`applemusic-decryptor` Deployment was in the rendered manifest, in the committed file, and absent
from the live object.

**How it was caught** — the audit 2026-09-11 prescribes, and the reason that entry exists:

    .status.sync.revision            bb5c07de   <- what ArgoCD last COMPARED
    .status.operationState.finishedAt 2026-09-28T02:26:25Z   <- what it last APPLIED

Two days apart, on an app whose files had changed several times since. A stale `finishedAt` is
normal on an app nobody touched; it is only a signal when the app's files did change.

**Root cause.** The ServerSideDiff bug class (2026-08-31, 2026-09-11), silent variant. ArgoCD
cannot build the predicted live object for some Deployments, so the diff fails to see an ADDED
probe, concludes the app is in sync, and `selfHeal` therefore never fires. The 2026-09-11 entry
named the fix - add the app to the `ServerSideDiff=false` list in
`apps/argocd/root-applicationset.yaml` - and `prowlarr` was added then. `lidarr` was not, and
nothing makes an app join that list except somebody hitting the bug on it.

This is the third occurrence, so per this file's own rule the prevention has to be read as having
failed rather than as having been forgotten. A per-app opt-out list is not a prevention; it is a
toll booth that each app pays once.

**Fix.** `lidarr` added to the opt-out list, the ApplicationSet applied by hand (that path is not
git-deployed - see 2026-09-27), and because a hard refresh is NOT enough here - it re-compares and
advances `.status.sync.revision` while still applying nothing, which is what made this look
handled - an explicit sync operation:

    kubectl patch app -n argocd lidarr --type merge \\
      -p '{"operation":{"initiatedBy":{"username":"agent"},"sync":{"revision":"HEAD","prune":true}}}'

`finishedAt` moved to 2026-09-30T11:53:09Z, the decryptor picked up its probe and rolled, and both
CronJob annotations landed.

**Prevention, revisited — and a correction to the 2026-09-11 entry.** The 2026-09-11 prevention was
"verify the OBJECT, not the Application status, after pushing". That is correct, and it is what
found this - but it depends on somebody remembering, and it failed for two days because nothing was
watching.

The obvious automation is WRONG, and that is worth writing down before somebody ships it. Comparing
`sync.revision` against `operationState.syncResult.revision` looks like the audit, but `sync.revision` advances
to HEAD on every comparison, so it differs from the applied revision for **every app whose files
were not in the most recent commit**. Checked live: `monitoring` read compared=`b2c2b96` / applied=`7d72ce3` while
being perfectly healthy, because the commit that moved HEAD touched `apps/argocd` and nothing else. A
cluster-wide check on that pair would fire on most of the fleet and be ignored within a day, which
is the failure this file keeps warning about.

The signal that actually means "this app did not apply its own change" needs the app PATH, so it
needs the checkout - compare what was applied against the last commit that touched that path:

    for app in $(kubectl -n argocd get app -o name); do
      path=$(kubectl -n argocd get "$app" -o jsonpath='{.spec.source.path}')
      applied=$(kubectl -n argocd get "$app" -o jsonpath='{.status.operationState.syncResult.revision}')
      want=$(git log -1 --format=%H -- "$path")
      [ "$applied" != "$want" ] && echo "$(basename "$app"): applied=${applied:0:7} expected=${want:0:7}"
    done

An empty `applied` means the app has never synced. Running that across the fleet is the next
check worth automating; the field pair alone does not give it to you.

**Confidence:** CONFIRMED (the live object changed on the explicit sync and not before; the
`compare-options` annotation is now `ServerSideDiff=false` on the app).

## 2026-10-02 — the re-download loop that two correct mechanisms made between them

**Symptom.** Apple Music downloads were deleted and re-downloaded, forever. About 500 grabs
in 7.4 hours, and 293 of the last 300 download failures read the same line:

    Import failed: Item removed by Queue Cleaner.

Individual albums were grabbed 15-17 times in a few hours and never landed - Ice Spice
*Big Guy*, Troye Sivan *Got Me Started*, Juice WRLD *Wandered To LA*, and others. Nothing was
red: Lidarr Healthy, the wrapper serving, and every download genuinely succeeding. The library
simply never changed.

**Root cause.** Two mechanisms that are each individually correct, raced against each other:

1. Tubifarry's Queue Cleaner removes failed downloads from the queue within minutes. That is
   what it is for.
2. The nightly `lidarr-maintenance` CronJob (02:00) is what force-imports borderline album
   matches: `import_if_match_keywords: ["Album match"]` with `match_import_min: 30`.

By 02:00 there was nothing left to import. Measured, not inferred: the 2026-10-02 run logged
**zero** Apple Music records out of a 2007-record queue (`grep -ciE "atmos|AppleMusicarr"` on
the job log -> 0). With the import never happening the album stayed missing, and Lidarr core's
`RedownloadFailedDownloadService` (`autoRedownloadFailed: true`) pushed a fresh
`AlbumSearchCommand` for it. That is the re-grab.

Why those imports fail at all, and why a force-import is the right answer: Lidarr's album-match
bar is 80%, and Apple's metadata for these releases scores 45-79%. Apple credits the single to
"Juice WRLD & Justin Bieber" where the album is by "Juice WRLD", and titles it "Wandered To LA
- Single" where Lidarr has "Wandered to LA". Auto-import will never accept those; a manual
import will.

**Fix.** Excluded AppleMusicarr from the Queue Cleaner's Indexers list (Lidarr database state,
2026-10-02 19:53 UTC) so Apple Music failures stay in the queue.

Verified: the newest "Item removed by Queue Cleaner" in history is 19:52 and there has been
none since; seven Apple Music records now sit in the queue as `completed`/`importFailed`
instead of disappearing. Running the deployed maintenance script's own rules against the 28
Apple Music downloads waiting there imported **22** immediately (album matches 45-79%, including
Dr. Dre *Gospel*, Sofi Tukker *COOK* and Ice Spice *Big Guy* - albums the loop had destroyed
dozens of times) and left **6** refused by the album guard, because those files belong to a
different album than the one grabbed. The six are remix and version singles: "Playa Grande
(Uproot Andy remix)" matched album 64631 while Lidarr had grabbed 64630. The guard refusing them
is correct - without it they would have been written onto the wrong release. They stay queued,
appear in the script's review list, and fire no further searches.

Undo: empty the Queue Cleaner's Indexers list in Lidarr.

**Prevention.** This is a race between two remediations running on different cadences, and it is
worth generalising because *neither* was misconfigured:

- A scheduled repair is silently defeated by anything that consumes its input faster than the
  schedule runs. The failure then surfaces as a **third** symptom - here a re-download loop - so
  neither mechanism looks broken and nothing points at either one. When scheduling a job, ask
  what else touches the same records, and how often.
- The evidence sat in history for two days before anyone looked: 500 failed imports, 293 of them
  the cleaner's own message. A loop is visible in history long before it is visible anywhere else.
- The two thresholds are deliberately different numbers - 30% for the script's force-import, 80%
  for Lidarr's auto-import - and Apple's metadata for collaborations and "- Single" titles sits
  in the band between them. The fix is to keep the cleaner away from a client whose failures need
  that band, not to widen either threshold.

**Still open.** The plugin-side cause is unfixed: `ToReleaseInfos` builds the release *title* from
Apple's artist and album while `AppleMusicarrDownloadClient` builds the download *folder* from
Lidarr's - `/data/torrents/apple/41/Trick/` versus `41 & Kyle Richh - Trick - Single` - so the
title is what drags the match under 80%. Changing it needs care: Apple's search returns unrelated
albums too, and labelling those with the searched album's name is how the wrong album gets grabbed.

**Confidence:** CONFIRMED. The loop stopped at the config change (last cleaner removal 19:52, none
since), 22 of 28 queued failures imported, and Ice Spice *Big Guy* now holds 1/1 files at custom
format score 30 (Dolby Atmos).
## 2026-09-30 — the daemon that died standing up, and the 34 hours nobody noticed

**Symptom.** No Dolby Atmos had arrived in the library for days. Lidarr itself was healthy: pods
Running, ArgoCD `Synced`, the UI serving - nothing broken you would look at on purpose. The queue
told the story instead: every Apple Music grab failed a second after it was made:

    RuntimeError: wrapper-lite at http://applemusic-wrapper.applemusic-wrapper.svc.cluster.local:8080
    is unreachable (URLError: <urlopen error [Errno 111] Connection refused>)

**Root cause.** The `applemusic-wrapper` daemon had wedged at 2026-09-29 00:46 and never
recovered. Its log's last line was `GET /m3u8?adamId=6771578759`; after that it logged nothing at
all - not even the readiness probes - while the container stayed **Running with RESTARTS 0** for 34
hours. The Service therefore had no endpoint, and `Connection refused` is what the sidecar reports
when a Service has no endpoints.

The Deployment had only a `readinessProbe`. That is the whole bug: readiness decides whether a pod
receives traffic, and Kubernetes does **nothing else** when it fails. There was no liveness probe to
restart the process, and no alert to tell anyone.

**Fix.** Two independent things, because either alone leaves a hole:

1. A `livenessProbe` on `/status` (90s initial delay, 30s period, 5 failures = 240s of silence
   before a restart). `/status` was already the right endpoint for this - it is served from the
   daemon's own configuration and never consults Apple, so the only way it can fail is a process
   that has stopped answering. The 240s budget is deliberately longer than the readiness probe's
   own 130s grace, so the two probes can never disagree about a pod that is merely still starting.
2. `apps/monitoring/applemusic-alerts.yaml` - `AppleMusicWrapperNotReady` (0 ready replicas for
   10m) and `AppleMusicWrapperMissing` (`absent()`), routed `AppleMusic.*` -> `smart-email`, which
   already reaches both ntfy and an inbox.

**Second bug, found while checking why the fix changed nothing.** Even with the daemon answering, an
Atmos release was still never grabbed. `/api/v1/release?albumId=597` had the honest candidate ranked
first - `HIT ME HARD AND SOFT [AAC] [VBR] [ATMOS]`, AAC-VBR, format score 30 - marked `rejected: true`:

    263.7 MB is larger than maximum allowed 224.7 MB

The quality definition for **AAC-VBR had `maxSize: 350`**, while **ALAC had `maxSize: null`**. Lidarr
scales that cap by the album's runtime, so the Atmos tier was size-gated on every album under about
45 minutes while ALAC could never fail the same check - which is why 1000 consecutive grabs came
back `[ALAC] [LOSSLESS]` and not one came back `[ATMOS]`. Setting AAC-VBR's `maxSize` to `null`,
matching ALAC, flips that same release to `rejected: false`.

The reported size is inflated for the same class of reason: every Atmos release reports exactly
276,480,000 bytes because the album duration always resolves to 2880s (12 x the 240s per-track
fallback, since Apple's search response carries no track durations). That is a display wart now
rather than a gate, and belongs fixed in the plugin rather than by loosening Lidarr further.

**Prevention.** A daemon that can hang is a daemon that needs a liveness probe, and *readiness is
not a substitute* - it moves traffic, it heals nothing, and a pod that is Running with RESTARTS 0
looks healthy in every dashboard. Ask of each long-running service: if this stops answering without
exiting, what restarts it, and who is told? If the answer to the first is "nothing", the second
never happens either.

There is also a gotcha worth carrying for any alert written here: kube-state-metrics on this cluster
reports the workload's namespace as **`exported_namespace`**, while `namespace` is KSM's own
namespace. A rule written with `{namespace="applemusic-wrapper"}` matches nothing and looks
identical to a metric that does not exist. Verify the exact series with a live Prometheus query
before committing a rule - an alert that can never fire is worse than no alert, because it reads as
coverage.

**Confidence:** CONFIRMED for the wedge and the liveness fix (the Deployment carries the probe and
the wrapper is serving). CONFIRMED for the size gate (the release flipped from rejected to accepted
on that change alone).
## 2026-09-28 — the bulk delete that answered 404, deleted one item, and looked like it worked

**Symptom.** Lidarr's queue held ~880 `importFailed` items (all Soulseek — "Has unmatched tracks",
"Album match is not close enough"), and `DELETE /api/v1/queue/bulk` with 100 ids at a time did not
clear them. The requests returned a mix of `404` and `500`, the queue fell from 2815 to 2516 while
the `importFailed` count fell only 878 → 806, and the log was a wall of:

    at Lidarr.Api.V1.Queue.QueueController.GetTrackedDownload(Int32 queueId) ... line 324
    at Lidarr.Api.V1.Queue.QueueController.RemoveMany(QueueBulkResource resource, ...) ... line 106

**Root cause.** `RemoveMany` resolves **every** id before removing anything, and
`GetTrackedDownload` calls `_queueService.Find(id)`, which throws `NotFoundException` when the id is
gone. One stale id in a batch therefore aborts the entire request — the ids gathered a minute
earlier are stale because the queue mutates under you (`RefreshMonitoredDownloads` runs every
minute and re-creates tracked downloads). Batches 4–12 were 404s taken in full; the three `500`s
were the same class, and a single `200` in the middle removed whatever survived. The result is the
worst shape a cleanup can have: partial success that reports as failure, so the numbers and the
return codes disagree and neither is trustworthy.

**Fix.** Deleted one id per request — `DELETE /api/v1/queue/{id}?removeFromClient=false&blocklist=false`
— re-fetching the id list before every round of 200, and accepting that a `404` on one item means
only that item was already gone.

**What the three flags actually do** (read from `QueueController.Remove`, worth not guessing at,
because the safe combination is not the intuitive one):

- All false → `_ignoredDownloadService.IgnoreDownload(...)`: the download is recorded in the
  **ignored** table and does not come back. Nothing is deleted, no client is touched.
- `removeFromClient=true` (the API **default**) → `downloadClient.RemoveItem(...)` — it asks the
  client to drop the item, and for Soulseek and torrent clients that path can take the data with it.
- `blocklist=true` → writes a permanent failed-download record and stops Lidarr re-grabbing it.

So a pure queue cleanup must pass **both** flags explicitly as false; the defaults are destructive.

**Prevention.** Treat a bulk endpoint as all-or-nothing until its code says otherwise, and prefer
per-item calls with a fresh id list whenever the collection is being written by something else at
the same time. When a batch API returns `404`, do not re-send the same payload — re-derive the ids.
And when clearing a queue, decide the three flags deliberately: "remove" and "remove from client"
are different operations, and only one of them leaves the files alone.

**Confidence:** CONFIRMED (per-item deletes removed the items and they stayed gone across
`RefreshMonitoredDownloads` cycles).

## 2026-09-28 — the plugin image whose payload the initContainer was not allowed to read

**Symptom.** Lidarr went down on a deploy. The Deployment was `Synced` and every other pod in the
namespace was healthy, but the only Lidarr pod sat at `Init:Error` and backed off:

    cp: can't open '/plugin/plugin.json': Permission denied

The pod had been serving traffic minutes earlier; the commit that broke it added the
`install-plugin` initContainer and bumped the plugin image.

**Root cause.** `scripts/build.sh` writes `plugin.json` with mode **0600**, and `COPY` preserves
that mode into the image. The initContainer runs as `runAsUser: 1000` so the files it installs are
owned by the same uid as the Lidarr process (PUID 1000) — and uid 1000 cannot read a root-owned 0600
file. `plugin.json` is not optional: the plugin host reads it to load the assembly, so `cp` failing
is the whole install failing, and the initContainer failing means the pod never starts at all. The
`.dll` beside it was 0644 and copied fine, which is why the error names only one of the two files.

**Second failure, same incident.** The first rebuild of the image *appeared* to fix nothing: the new
tag still contained a 0600 `plugin.json`. The upload had landed as `/var/tmp/pluginbundle.tgz`
while the remote build script untarred `/var/tmp/bundle.tgz` — a **stale bundle from the previous
build**, still on disk. The build reported success because it built the old context.

**Fix.** Added `RUN chmod -R a+rX /plugin` to `deploy/Dockerfile` in the plugin repo, rebuilt as
`applemusicarr-plugin:0.1.2`, and verified with
`docker run --rm applemusicarr-plugin:0.1.2 ls -l /plugin` — `plugin.json` now 0644 — before
bumping the tag in `apps/lidarr/deployment.yaml`. Lidarr returned to `1/1 Running`.

**Prevention.** Two rules, both about checking the artifact rather than the exit code:

- **An initContainer that copies files must be able to read them.** Any image whose payload is built
  from files on disk ships whatever mode those files happen to have. When the consumer is a
  non-root uid, assert the mode in the Dockerfile (`chmod`) *and* prove it by reading the image
  back (`docker run … ls -l`), because a permission bug is invisible in `docker build` output.
- **A remote build proves nothing until you see what it read.** When a script and an upload are
  joined by a filename, a mismatch silently builds the previous context and exits 0. Print the
  build context (file listing plus the `grep` that proves the fix is present) as the first thing
  the remote script does, and make the filename the same on both ends with no default.

**Confidence:** CONFIRMED (the rebuilt image was read back at 0644 and Lidarr reached `1/1 Running`).

## 2026-09-27 — a name the pod could reach, that the daemon could not resolve

**Symptom.** The new wrapper-lite daemon refused to decrypt anything in the cluster. Its log at
startup:

    [WARN ] devtoken: fetch music.apple.com failed
    [WARN ] missing music/dev token, run --login first

and then, for every track:

    [INFO ] request: GET /m3u8?adamId=...
    [INFO ] request: GET /key?adamId=...&uri=skd%3A%2F%2Fitunes.apple.com%2F...
    [ERROR] handler exception: Invalid CKC error.

amdl fetched manifests and lyrics and produced no audio. The identical image, an identical copy of
the state volume and the identical account session decrypted the same album on the NAS without a
warning, so the account, the session and the certificates were all fine.

**Root cause.** Apple’s libraries resolve names from **inside the chroot**, and the staged rootfs
has no `/etc` at all — so there is no `/etc/resolv.conf` and nothing that reads one. They fall back
to their own built-in public resolver, and this namespace’s egress policy opened UDP/TCP 53 **only
to kube-system**, for CoreDNS.

Measured, with a UDP DNS probe run from a pod in `applemusic-wrapper`:

    10.43.0.10   OK       0.0s
    8.8.8.8      TIMEOUT  6.0s
    1.1.1.1      TIMEOUT  6.0s

That is also why it read as anything but a DNS fault: a plain `https://music.apple.com` GET from
the same namespace returned 200 in 0.5 s, because python used CoreDNS. **Two resolvers in one pod,
and only one of them was in the policy.** Each failed lookup costs ~6 s, so the developer-token
fetch failed after ~11 s and every FairPlay content-key request came back invalid.

**Fix.** Opened UDP/TCP 53 to `0.0.0.0/0` with the RFC1918 ranges excluded, in
`apps/applemusic-wrapper/networkpolicy.yaml`. The daemon now logs
`This account supports offline channel` at startup and Lidarr completed real downloads
(24-bit ALAC, verified with `ffprobe` and `volumedetect`).

**Prevention.** A DNS egress rule that names kube-system covers every **glibc** consumer and no
other one. Read the policy as "which resolver will this process actually use", not "does the pod
have DNS", whenever the workload ships its own resolver stack — bionic/Android, a chroot without
`/etc`, a DoH client. And prove name resolution with a **UDP query from inside the pod**, not with
an HTTP fetch: a second client in the same pod can use a different resolver and report success.

**Confidence:** CONFIRMED (the fix was verified by a completed Lidarr download, not by the banner).

## 2026-09-27 — a git-tracked manifest that git does not deliver

**Symptom.** `apps/argocd/root-applicationset.yaml` was edited, pushed, and had no effect: the
ApplicationSet object still carried the previous render, so a `compare-options` change never
reached any Application and one app stayed stuck at sync status `Unknown`.

**Root cause.** `apps/argocd` is excluded from the ApplicationSet’s own git directory generator
(`exclude: true`), and no Application manages that path — the ApplicationSet is applied by hand.
It had also drifted in the other direction: the live template still listed `funkwhale` and
`jellyfin`, both of which have since been removed from the repo.

**Fix.** `kubectl apply -f apps/argocd/root-applicationset.yaml` from the cluster. Server-side
apply first fails with a field-manager conflict; client-side `kubectl apply` is what updates it.

**Prevention.** `apps/argocd` is the one directory where pushing to `main` is not a deploy. Any
change there needs the manual `kubectl apply` in the same sitting, and the live object should be
diffed against the file before trusting either — the drift here ran the opposite way from the
edit and would have silently dropped two apps from the opt-out list.

**Confidence:** CONFIRMED.

## 2026-09-27 — the same binary decrypted on the host and failed in the image

**Symptom.** `applemusic-decryptor:0.3.0` — the wrapper-lite + amdl backend — produced nothing.
Every track failed identically and early:

    temari library error: runv4: load temari library: temari: no bundled cdylib for linux-amd64
    (bundled: android arm64, linux x86_64/arm64, windows x86_64/arm64, macos x86_64/arm64)

The message contradicts itself: linux x86_64 *is* in the bundled list. The identical binary,
copied out of that image and run directly on the NAS, decrypted seventeen tracks. Nothing about
the network, the policy or the Apple session was involved — `/status` answered
`{"code":0,"data":{"regions":["us"]}}` from inside the failing container.

**Root cause.** amdl decrypts through Temari, a Rust cdylib. Temari's Go binding does not embed it:
`BundledLibraryPath()` reads its own **compile-time** source path with `runtime.Caller(0)` and
then stats `<that dir>/lib/<platform>/libtemari.so`. In a normal `go build` that path is inside
the module cache, so a prebuilt binary copied into a different image looks for a module directory
that was never shipped. `LoadDefault()` then falls back to compiling the embedded Rust crate,
which needs `cargo`; the observed error is the bundled-path error returned after that fallback
also failed.

The host run masked it: **the NAS has a Rust toolchain**, so the self-build fallback succeeded
there and the first end-to-end test passed. The failure only existed inside the image.

**Fix.** Build amdl in a Dockerfile stage and reconstruct the path it recorded:

    RUN temari="$(go list -m -f '{{.Dir}}' github.com/WorldObservationLog/Temari/bindings/go)" \
     && echo "$temari" > /out/temari-module-dir && cp -a "$temari/." /out/temari-module
    # ... final stage ...
    COPY --from=amdl /out/temari-module-dir /tmp/temari-module-dir
    RUN temari="$(cat /tmp/temari-module-dir)"; mkdir -p "$temari"; cp -a /tmp/temari-module/. "$temari/"

The image is then self-contained: 638 KB of cdylib, no Rust toolchain, no crates.io access from a
pod whose NetworkPolicy opens 443 and nothing else.

**Prevention.** When a binary works on the machine that built it and fails inside the image, check
what it resolves through `runtime.Caller`, `/proc/self/exe` or its own argv[0] before suspecting
credentials, DNS or the network — a compile-time absolute path is not a runtime dependency any
tool surfaces, and a build host with more tooling than the runtime image will hide the fallback
that covers for it. The general form: **prove the artefact in the image it ships in, not on the
host that produced it.**

**Confidence:** CONFIRMED (the fix was verified by watching the same image decrypt 17/17 tracks).

## 2026-09-27 — the decrypt daemon answered /health in 10ms and never answered /me

**Symptom.** The new Apple ID sign-in page reported "The wrapper daemon is unreachable" while
`applemusic-wrapper` was `1/1 Running` on the nas node and its readiness probe was passing. From
inside the decryptor pod, on the same Service: `/health` answered in **10 ms**, `/me` hung past
**20 s** and never returned. The daemon's own log repeated, once per `/me`:

    http: GET /me
    auth: cached-session restore found Apple session files but token harvest failed

**Root cause.** wrapper-v2 decides a cached Apple session exists by looking for
`mpl_db/kvs.sqlitedb` with a non-zero size (`src/daemon/apple/auth.cpp`, `warm_session_present`).
**Its own first boot creates that file** — a 4096-byte empty SQLite skeleton — so from the second
start onward the daemon believes it has a warm session and enters the token-harvest path, which on
a volume with no real session does not fail: it hangs. `/health` never touches that path, which is
why liveness was clean and the one endpoint that reports account state was not.

This matters beyond the page. gamdl's `WrapperApi.create()` calls `/me` before every album with an
httpx timeout of **600 s**, so the same hang would have stalled downloads for ten minutes per track
rather than failing them.

**Fix.** Two parts, and the second is the one that generalises:

1. Cleared `mpl_db` on the `applemusic-wrapper-state` PVC and restarted the daemon. `/me` then
   returned `{"auth":{"state":"logged_out"}}` in **0.00 s**, and `/health` stayed instant.
2. Stopped using `/me` as the reachability test. The sidecar now takes *reachable* from `/health`
   and treats the account state as best effort: a `/me` that does not answer marks the account as
   unknown, not the daemon as down. `/healthz` additionally serves a background sampler's cache,
   because a readiness probe has a 1 s timeout and the first version blocked on the daemon there —
   which left the pod permanently un-ready and printed a `BrokenPipeError` traceback per probe
   that read like a crash.

**Prevention.** When an upstream exposes a pure liveness endpoint and a second one that does work —
account state, an upstream fetch, a licence check — **reachability must come from the liveness
endpoint, and the stateful one must be bounded and treated as best effort.** Using a stateful
endpoint as the liveness test conflates "the service is down" with "the service is slow", and here
it did that on the one page whose entire job is to say which of the two is true. Corollary for any
probe handler: a probe has a one-second timeout, so a handler on the probe path must make no network
calls at all — sample in the background and serve the cache.

**Confidence.** CONFIRMED. `/health` was 0.01 s and `/me` 20 s+ on the same pod and Service before
the wipe; after it, `/health` 0.01 s and `/me` 0.00 s returning `logged_out`. The sidecar's
`/healthz` now reports `reachable: true, authState: "logged_out", accountRead: true` in 12 ms.

## 2026-09-27 — a Deployment that could never create a pod, and nothing on the Deployment said so

**Symptom.** `applemusic-wrapper` scheduled on the `nas` node, the Service and PVC
appeared, ArgoCD reported the app Synced and Progressing. `kubectl -n lidarr get pods`
was **empty**, and there was no pod to `kubectl logs`, no `kubectl describe` to read,
and no event anywhere on the Deployment. The Deployment just sat at `0/1`.

**Root cause.** The wrapper daemon chroots into a staged Android rootfs, so it declares
`SYS_ADMIN`, `SYS_CHROOT`, `SYS_PTRACE`, `seccompProfile: Unconfined` and an unconfined
AppArmor annotation. The `lidarr` namespace enforces Pod Security Admission `baseline`,
which forbids every one of those, so the **ReplicaSet** could not create a pod:

    FailedCreate: pods "applemusic-wrapper-..." is forbidden: violates PodSecurity
    "baseline:latest": forbidden AppArmor profiles (... "Unconfined"), non-default
    capabilities (container "wrapper" must not include "SYS_ADMIN", "SYS_PTRACE"),
    seccompProfile (pod must not set securityContext.seccompProfile.type to "Unconfined")

The event is on the ReplicaSet and in the namespace event stream, never on the Deployment
— which is why the Deployment looked like a slow rollout rather than a refusal.

**Fix.** Moved the workload into its own `applemusic-wrapper` namespace with
`pod-security.kubernetes.io/enforce: privileged`, and opened the flow in both directions:
egress to that namespace on 8080/10020 in `apps/lidarr/networkpolicy.yaml`, ingress from
`lidarr` on the same ports in `apps/applemusic-wrapper/networkpolicy.yaml`. The alternative
— dropping `lidarr` itself to `privileged` — was rejected because that namespace also runs
Lidarr, Tubifarry and the decryptor, none of which need anything above `baseline`.

**Prevention.** This is the *second* entry for this class (see 2026-09-10, gluetun and
`NET_ADMIN`), so the prose prevention from that entry did not hold. Stated as a rule a
manifest author can apply before deploying: **read the destination namespace's
`pod-security.kubernetes.io/enforce` label before adding a workload that names a capability,
a `seccompProfile` or an AppArmor profile; if it is `baseline`, the workload needs its own
namespace.** A refusal here produces no pod, so the usual debugging reflexes find nothing —
when a Deployment is `0/1` with no pod, read the ReplicaFailure condition and the
ReplicaSet, not the Deployment. Note also that nothing in `kubectl kustomize`, the YAML
linter or the repo's invariant checks can see this: PSA is enforced at admission time by the
API server, so it only appears once the manifest is actually applied.

**Confidence.** CONFIRMED. The ReplicaSet event names the exact three forbidden fields, and
the pod was created on the first attempt after the namespace change; the workload then
moved on to the expected `ImagePullBackOff`, because its image is built locally and does not
exist yet.

## 2026-09-23 — the Apple Music plugin searched forever and grabbed nothing

**Symptom.** The freshly installed `AppleMusicarr` indexer returned results on every
search ("Apple Music search yielded 75 releases"), the log had **zero** Warn/Error lines
under that logger, and the decryptor sidecar was completely idle — not one
`POST /v1/download`. It looked exactly like a plugin that does not work.

**Root cause.** `DelayProfile.IsAllowedProtocol` is
`Items.FirstOrDefault(x => x.Protocol == protocol)?.Allowed ?? false`, and Lidarr creates
the entry for a new download-client protocol with `Allowed = false`.
`AppleMusicarrDownloadProtocol` was sitting in the profile as `allowed: false` while every
other streaming protocol (Youtube, Soulseek, Lucida, Qobuz, SubSonic, AmazonMusic) had been
switched on, so `ProtocolSpecification` rejected every release as
`[Permanent] AppleMusicarrDownloadProtocol is not enabled for this artist`. That line is
Debug-level only; at Info the plugin looks perfectly healthy.

**Fix.** `PUT /api/v1/delayprofile/1` with that item's `allowed` set to true. The first
grab arrived within a minute.

**Prevention.** Adding a download client is not the same as enabling it. After adding any
non-torrent/non-usenet client, check Settings → Profiles → Delay Profiles and confirm its
protocol row is enabled — the default is *off*. Any "the plugin works but nothing ever
downloads and there are no errors" report should start by grepping the debug log for
`is not enabled for this artist`.

**Confidence.** CONFIRMED — the rejection is in `lidarr.debug.txt` and clearing the field
produced a grab.

## 2026-09-23 — Wanted → Cutoff Unmet went blank on a library that plainly was not

**Symptom.** Lidarr reported *"no items are below cutoff"* with a library full of MP3 and
sub-CD-quality FLAC. The page had been populated before the Apple Music quality-profile work.

**Root cause.** `AlbumCutoffService.AlbumsWhereCutoffUnmet` computes
`belowCutoff = profile.Items.Take(cutoffIndex.Index)` and, when that comes out empty, returns
**zero albums without querying the database at all**. The profile's `Cutoff` had been set to
`Unknown` — index 0 — while trying to neutralise the quality cutoff and drive everything from
`cutoffFormatScore`. `Take(0)` is empty, so the page short-circuits. The deeper point: this
page is **quality-driven only** and never consults `cutoffFormatScore`, so a format-score
cutoff cannot be expressed there at all.

**Fix.** Restore `cutoff` to `FLAC (6)`, its original value. 0 albums → 697.
`cutoffFormatScore` stays 200; it is read by `CutoffSpecification` /
`UpgradableSpecification`, not by this page.

**Prevention.** Never move a quality profile's `Cutoff` to the bottom of the ladder to
"disable" it — it silently empties the Wanted page and buys nothing. When a cutoff is meant to
be format-score based, leave the quality cutoff where a sane release would land and treat the
two cutoffs as separate contracts.

**Confidence.** CONFIRMED — the short-circuit is in the source and the count moved 0 → 697 on
that one field.

## 2026-09-23 — every decryptor request answered HTTP 400 while both ends looked fine

**Symptom.** The `applemusic-decryptor` sidecar logged
`"POST /v1/download HTTP/1.1" 400 -` for every request, the plugin logged only
`decryptor returned HTTP 400`, and nothing downloaded. The sidecar's log gave no reason.

**Root cause.** The body was arriving as **zero bytes**. The .NET client used
`PostAsJsonAsync`, which wraps the payload in a `JsonContent` whose `TryComputeLength`
returns false; with no length to advertise, `HttpClient` sends
`Transfer-Encoding: chunked`. The sidecar is stdlib Python and read `Content-Length` only,
so it read nothing, parsed `{}`, and rejected the request for a missing `albumId` — a
message describing the wrong problem entirely.

**Fix.** The sidecar decodes chunked bodies as well as `Content-Length`, and the plugin
serialises to a `ByteArrayContent` so a length is always present. The missing-field 400 now
reports how many body bytes it received, so "zero bytes" is distinguishable from "fields
absent".

**Prevention.** A stdlib HTTP server is not a full HTTP/1.1 server — never assume
`Content-Length`. When a handler rejects a request for a missing field, log how much it
actually read; a framing bug otherwise presents as a validation bug and sends you to the wrong
end of the wire.

**Confidence.** CONFIRMED — chunked and length-delimited POSTs both returned 202, and `{}`
returned 400 with "received 2 body byte(s)".

## 2026-09-21 — the download queue was deadlocked by three stalled torrents

**Symptom.** Lidarr's queue had sat at 2,400-2,600 records for weeks and never
came down, even though its nightly maintenance CronJob was completing every
night and reporting ~400 imports. qBittorrent told the other half of the story:
dl_info_speed was **0 B/s**, with 1,342 torrents in queuedDL and 1,309 of those
having never received a single byte. The oldest were 25 days old.

**Root cause.** Torrent queueing in apps/downloads/qbittorrent.yaml is
deliberate: MaxActiveDownloads=3 with IgnoreSlowTorrentsForQueueing=false
stopped 2,199 torrents consuming the NAS pool's entire IOPS budget. What that
combination also does is count a STALLED download as an active one. Three
torrents in stalledDL, with 0 seeds between them, held all three download slots,
so qBittorrent never promoted anything out of queuedDL. The queue was not
draining, it was frozen - and every one of those 1,342 queued torrents is also a
record in Lidarr's queue, which is the whole of the "why is Lidarr's queue so
big" question.

Two things hid it, both in Lidarr's maintenance script and both fixed the same
day (lidarr-maintenance-script f506892). It reported success while only ever
fetching 500 of 2,587 queue records: one unpaginated call sorted by status
ascending, so page 1 was always the completed block and the other ~2,000 records
- including every stalled download it exists to clear - were never examined. Its
stale-download rule also sat below an early return for records with no status
messages, which is every queued download.

Moving that rule was the dangerous part. Lidarr reports trackedDownloadState
"downloading" for anything the client has not finished, which includes a torrent
merely queued behind the 3-slot limit: measured 2026-09-21, that is 1,289 healthy
records against 40 genuinely stalled, and every delete fires an AlbumSearch. The
fix keys on the CLIENT status instead, so queued and delay are never stale. And
"0 B/s" raises no alert anywhere.

**Verified on a live run, 2026-09-21.** The deployment's CronJob was instantiated
by hand so the fix could be proved before the 02:00 schedule: 2,595 records
fetched across every page (previously 500), 50 deleted and re-searched, 499
imported, 1 deleted after a failed import, 104 flagged for oversight - about 125
minutes, with Lidarr never wedging and the command queue staying clear the whole
time. The caps also report what they DEFERRED (44 deletes, 249 imports), so the
next run's work is stated rather than implied.

Worth keeping, because it reframes the original question: the queue total barely
moved, 2,595 to 2,582. That queue is an equilibrium, not a backlog waiting to
drain. The same two hours took in roughly ten new grabs an hour, and a manual
import puts files in the library without necessarily clearing the client's queue
record. So the maintenance script's job is to keep the pipeline honest, not to
make that number small. The number that actually mattered was download
throughput, and that is what the reaper fixed.

**Fix.** apps/downloads/qbit-stalled-reaper-cronjob.yaml (06fdbdb) pauses a
torrent once it has been observed in a stalled download state for 24h
continuously. A paused torrent is not active, so the slot frees and the next
queued torrent is promoted. The stall clock is a qBittorrent tag
(stalled-since=<epoch>) rather than a file, because qBittorrent has no "time
spent stalled" field and a Job has no persistent disk; a torrent that recovers
clears its tag and starts over. Protected trackers are never paused, matching
qbit-protected-forcestart, and the queue itself stays enabled - this removes the
input that deadlocks it, not the protection.

The three torrents holding the slots were bootstrapped by hand, their tags
seeded 25h old (they were 23-25 days old and demonstrably stalled), rather than
waiting out a first 24h. Verified after the first in-cluster run: those three
went to stoppedDL, dl_info_speed went **0 -> 1.7 MB/s**, and a promoted torrent
was pulling 1.8 MB/s from 6 seeds.

**Prevention.** "Nothing is downloading" is not the same failure as "downloads
are failing": it produces no error anywhere, and a client at 0 B/s looks exactly
like a client that is merely idle. Alert on sustained dl_info_speed == 0 while
queuedDL > 0 - that is the only thing separating a deadlocked queue from a quiet
one. More generally, a bounded resource pool whose accounting counts a stuck
member as an active one has exactly this failure mode, and no amount of
downstream retrying will clear it. So does a job that reads a WINDOW and
reports success: a truncated fetch, or a rule the code can never reach, is
invisible in the output and indistinguishable from "there was nothing to do".
If a script bounds what it looks at, it should say so in what it prints.

**Confidence.** CONFIRMED. The slots were held by stalledDL torrents and freed
when they were paused; throughput went from 0 to 1.7 MB/s within 90 seconds.

## 2026-09-19 — qui "down": a service worker stuck in the Authentik login loop

**Symptom.** qui looked down in the browser. Nothing was: the pod was
Running 1/1 with its endpoint, qui was polling qBittorrent (2,278 torrents),
Authentik's login page answered 200, and the outpost route
`/outpost.goauthentik.io/ping` answered 204.

**Confidence.** PROBABLE. It fits every log line, but nobody has watched the
browser do it.

**Root cause.** The owner's Authentik session had expired. Every request
reached Authentik's authorize endpoint as `"auth_via": "unauthenticated"`, so
Authentik redirected to the login flow. The browser never showed that page:
the next requests were `/index.html` and `/sw.js` again, 1-2 seconds apart,
and `/outpost.goauthentik.io/callback` never appeared in Traefik's log. qui is
a PWA, and its **service worker** made those fetches. A service worker that
receives a cross-origin redirect to a login page cannot navigate to it, so
the app just failed to load.

**Fix.** Log in at `authentik.sandstorm.chat` first, then open qui. Or
hard-reload qui with the service worker bypassed (DevTools > Application >
Service Workers > Unregister). The navigation then reaches Authentik itself.

**Prevention.** Any PWA behind forward auth fails this way when its SSO
session expires. Check for `/sw.js` in the Traefik log before suspecting the
app. The durable fix is to let the app do its own OIDC login instead of
forward auth (qui supports OIDC), or to exclude the service-worker script
from forward auth. Neither is done yet.

## 2026-09-17 — the same song twice on an album, one FLAC and one m4a

**Symptom.** Through Octo, King Von's *Grandson, Vol. 1* listed 16 tracks;
Navidrome listed 13. The three extras were m4a preview copies of songs already
in the album. Separately, radio stations streamed YouTube previews of tracks
whose FLAC was in the library.

**Confidence.** CONFIRMED — reproduced against both servers and fixed by the
patch below, with the album back to 13/13 FLAC afterwards.

**Root cause.** One comparison, used everywhere Octo merges its own results
into Navidrome's: `localSongTitles.Contains(deezerSong.Title)`, an ordinal
case-insensitive match. Navidrome returns what the file's tags say and the
provider returns its own house style, and the two disagree about typography.
Three of the thirteen titles are tagged with U+2019 (`What It’s Like`,
`Hoes Ain’t Shit`, `Mama’s Boy`); every provider writes U+0027. So Octo
concluded the tracks were missing and appended a preview of each.

The same comparison lives in `LastFmRadioTrackResolver`, which decides whether
a station track plays the local file or streams — hence previews of music
already owned. Its library lookup also asked for only the top 3 search hits,
so an owned copy ranked below a remix or a live take was invisible.

**Fix.** `octo/Services/Common/TitleMatch.cs` in the fork: a comparison key
that folds case, Unicode punctuation, diacritics and invisible characters and
drops apostrophes, while deliberately keeping other punctuation so
"Crazy Story", "Crazy Story, Pt. 3" and "Crazy Story (remix)" stay three
songs. Wired into getAlbum, getArtist, the native album injection, the search
dedupe and the radio resolver; the resolver's lookup widened to 10 hits.
25 tests. Deployed as `fork-bf7cf4b6683c`, sent upstream as winters27/octo#46.

**Prevention.** Any "do I already own this?" comparison between two catalogues
is a *matching* problem, not a string-equality problem. When tags come from one
place and metadata from another, compare on a folded key.

## 2026-09-17 — Feishin spamming "Song not found" / "data not found" from Octo previews

**Symptom.** A stream of errors in the client and, in Navidrome's log, hundreds
of lines like

```
level=error msg="Requested MediaFileID not found " id=zclkCP4w51w9bjFM2Yqe80
level=warning msg="API: Failed response" endpoint=/rest/getSong error=70 message="Song not found"
level=error msg="Error in ReportPlayback" error="data not found" mediaId=zclkCP4w51w9bjFM2Yqe80
```

repeating for the same two ids every few seconds. Nothing was broken: Navidrome
was importing, Octo was serving, and every current station track resolved.

**Confidence.** CONFIRMED.

**Root cause.** Octo mints *Navidrome-shaped* 22-char base62 ids for tracks it
does not own (YouTube previews, Soulseek results) — `ExternalIdRegistry`, whose
comment explains why: some Subsonic clients silently drop queue entries whose
ids are long or pipe-delimited. The registry is the only thing that knows an id
is Octo's. Miss it, and `ParseExternalId` calls the id local and relays it to
Navidrome, which has no such media and answers error 70.

The registry is a deterministic sha256 -> base62 map held in memory and, since
the version running now, mirrored to `/app/config/external-ids.json` on the
`octo-config` PVC. It restored 51 entries at 15:15 UTC on the redeploy, so
persistence works — but ids minted *before* the file first appeared are gone
for good. Feishin still had two of them in its queue and retried them on every
poll and every play attempt.

**Ruled out.** Not a rescan renumbering tracks: every selective scan that day
reported `tracksMissing=0`. Not LRU eviction: the registry held 699 of its
10,000 entries. Not the stations: neither id appears in
`lastfm-radio-state.json`, and the first eight tracks of J. Cole Radio all
answered `ok` from `/rest/getSong`. Traefik's log placed the requests on
`octo.sandstorm.chat` with `c=Feishin`, so the client was pointed at Octo
correctly.

**Fix.** Clear the queue in the client. The ids are deterministic, so re-running
the search that produced a track mints the same id again and it works.

**Prevention.** Already upstream: the registry is written to disk, so a restart
no longer orphans a client's queue. The residue is bounded to ids from before
that change. Worth remembering for anything else that mints ids clients keep:
**an id a client can persist must outlive the process that minted it.**

## 2026-09-17 — "not many new releases": three stalled days and a scheduler that never scheduled

**Symptom.** The owner noticed few new releases. Lidarr's History table:

| Day | Grabbed | Imported |
|---|---|---|
| 09-13 | 116 | 0 |
| 09-14 | 37 | 0 |
| 09-15 | 19 | 0 |
| 09-16 | 74 | 1,260 |

**Root causes.**

1. **Zero imports 09-13 to 09-15** lines up with that window's own breakage,
   each already logged: the NAS moves and reboot, qBittorrent's stale `tun0`
   sockets (dead BitTorrent), and Tubifarry missing (no Soulseek, YouTube or
   Lucida). Imports resumed at 1,260 the day those were fixed.
2. **Search Sniper had run zero times on its own** despite being enabled.
   Lidarr's `ScheduledTasks` table had no `SearchSniperCommand`, while
   Tubifarry's `LyricsUpdateCommand` from the same startup did. Plugin bug in
   v2.1.1: `ScheduledTaskService.InitializeTasks()` validates providers by
   reading `IntervalMinutes`, which for Sniper is
   `SearchSniperTaskSettings.Instance!.RefreshInterval` - a static set only by
   the settings constructor. At startup nothing has built one, the read throws,
   the validator swallows it, and Sniper is dropped from the task list for the
   life of the process. A re-save does not recover it (tested), and a
   hand-inserted `ScheduledTasks` row is pruned by the Servarr TaskManager at
   the next start.

**Fix.** `apps/lidarr/search-sniper-cronjob.yaml` (e76e33c) sends
`POST /api/v1/command {"name":"SearchSniper"}` hourly at :17. First run from
the CronJob: "Search Sniper completed. Queued 5 album(s) for search".

**Still limited, found while checking:** 158 `Sign in to confirm you’re not a
bot` errors from Tubifarry's YouTube parser. The cookie path was cleared on
09-15 because the file did not exist; bgutil's PO token alone gets search
results but YouTube is now challenging the session, so YouTube *downloads* are
unreliable until a cookies file is provided.

**Prevention.** "Enabled" in a plugin's settings is not evidence it runs. For
any scheduled plugin feature, check `ScheduledTasks` for its command, or the
log for a run within one interval.

**Confidence:** CONFIRMED for the Sniper scheduling bug (source read, table
checked, re-save tested); PROBABLE for the import gap's attribution.

## 2026-09-15 — Navidrome's Last.fm has been dead for ten days, behind a REJECT

**Symptom.** Setting up scrobbling, the logs showed 38 Last.fm errors in 48
hours, all of the shape:

    Error calling LastFM/album.getInfo ...
    proxyconnect tcp: dial tcp 10.43.127.51:8888: connect: connection refused

The proxy Service had endpoints (`10.42.0.197:8888`), gluetun was listening on
8888, and the qBittorrent pod was healthy. "Connection refused" reads as a dead
listener, so the proxy looks like the suspect.

**Root cause.** Navidrome's egress rule allowed
`namespaceSelector: kubernetes.io/metadata.name: vpn`. That namespace was
deleted on 2026-09-05 by 95397f6, which moved gluetun into the qBittorrent pod
in the `downloads` namespace. A namespaceSelector that matches no namespace
allows nothing, and kube-router REJECTs rather than dropping - so a policy
failure presents as a refused connection, not a timeout. The comment above the
rule still pointed at `apps/vpn/networkpolicy.yaml`, a directory that no longer
exists.

Ten days of silent loss: no scrobbling, no artist bios, no artist images.
Nothing alerted, because Navidrome serves music perfectly well without them.

**Fix (7938bf0).** Point the rule at `downloads`. Verified from the Navidrome
pod afterwards: TCP 8888 open, and a request through the proxy reached Last.fm
and came back with an HTTP status (400 to a deliberately bare request) instead
of a refusal. No new refusals in the log.

**Prevention.** Deleting a namespace means grepping every other app's
NetworkPolicy for its name: `grep -rn "metadata.name: <ns>" apps/`. A selector
pointing at a deleted namespace is not an error anywhere - it silently denies.
And "connection refused" between pods in this cluster means the policy first,
the listener second.

**Confidence:** CONFIRMED (namespace absent; proxy reachable immediately after
the rule changed).

## 2026-09-15 — Lidarr had been running without Tubifarry, and nothing said so

**Symptom.** The owner asked why Search Sniper was not enabled. It was not
merely disabled: `/api/v1/plugin` returned 404, `/config/plugins` did not
exist, `/metadata` listed only the three built-in consumers (Kodi, Roksbox,
WDTV), and the ONLY download client was qBittorrent.

**Root cause.** The plugin directory was lost. `apps/lidarr/deployment.yaml`
documents installing Tubifarry through System -> Plugins, and the repo carries
two services that exist purely for it - `bgutil-provider` for its YouTube
client and `lucida-solver` for its Lucida indexer - so every artifact said it
was installed. The archived NFS copy
`pvc-872aa5df-...pre-restore/plugins/TypNull/Tubifarry` still holds v2.1.0 from
2026-08-25, while the copy that became the live config has no `plugins/` at
all. So it went missing in a restore or in the 2026-09-11 nfs-csi ->
local-path migration, whose commit records deliberately NOT copying
`MediaCover/` and `Backups/`.

What it cost, silently: Soulseek, YouTube, Lucida and DABMusic disappeared as
download clients and indexers, leaving torrents as the only acquisition path,
on a library whose whole design routes around torrents for music. Lidarr never
logs a missing plugin; there is nothing to log.

**Fix.** Installed Tubifarry v2.1.1 (current release) into
`/config/plugins/TypNull/Tubifarry` on the local-path volume and restarted
Lidarr. All four clients and indexers came back, and Search Sniper appeared
under `/metadata` already enabled. Two follow-ups from the same check: its
`cacheDirectory` defaulted to `/cache`, which does not exist in this image
(now `/config/tubifarry-cache`), and `stopWhenQueued` was briefly set to 400
before being returned to 0 - Lidarr's queue holds 2,407 items, so any such cap
would pause Sniper permanently.

**Prevention.** Lidarr plugin state lives in `/config/plugins` and is NOT in
git, like the Authentik objects. Any future config move must copy it, and the
cheap check afterwards is `GET /api/v1/downloadclient`: if it lists only
qBittorrent, the plugin is gone. A doc claiming a plugin is installed is not
evidence that it is.

**Confidence:** CONFIRMED (missing directory, 404, and the clients returning
after the install).

### The same day: no loudness normalisation anywhere

**Symptom.** Tracks play at wildly different volumes.

**Root cause.** Nothing ever wrote ReplayGain. beets shipped the plugin with
`auto: no` and a comment to run it later, which nobody did. Verified on real
files, not just the beets database: `metaflac` shows no REPLAYGAIN_* comments
on a sampled FLAC and `ffprobe` none on a sampled MP3, and `rg_track_gain` is
0.0 across the library. A first pass at counting looked like 20,000 tagged
tracks; that was a quoting artifact, with beets printing the format string
back literally.

**Fix (80ee665).** beets tags on import with the `ffmpeg` backend - the
`command` default only handles MP3/AAC and this library is mostly FLAC - and
`apps/music/replaygain-backfill-job.yaml` does the existing library in one
pass. Navidrome 0.63.2 applies the tags itself, so nothing is re-encoded.

**Prevention.** When a plugin is added "for later", the later needs a Job in
git, not a comment.

**Confidence:** CONFIRMED.

## 2026-09-14 — three silent failures found while clearing the backlog

### CrowdSec LAPI restarted on every push to main

**Symptom.** `crowdsec-lapi` at Deployment revision 459. Four rollouts on
2026-09-14 lined up exactly with four pushes, all docs-only.

**Root cause.** Chart 0.24.0 generates `csLapiSecret` and `registrationToken`
with `randAscii`/`randAlphaNum` when no value is set. Its `lookup` fallback is
empty under ArgoCD's render, so every render produced new values, and
`checksum/lapi-secret` on the pod template changed with them. Each rollout
makes the Traefik bouncer re-fetch its decision stream, the same fetch whose
failure caused the 2026-09-11 lockout.

**Fix (cc08d2a, 8f91db6).** Both values live in Doppler (`CROWDSEC_LAPI_SECRET`,
`CROWDSEC_REGISTRATION_TOKEN`) and sync to `crowdsec-lapi-external`.
`secrets.externalSecret.name` points the chart at it. The checksum is now the
hash of an empty template (`e3b0c442...`), constant.
`CrowdSecBouncerNotPulling` now emails when LAPI sees under one decision-stream
pull in 10 minutes (normal is ~9). 8bf7b69 also auto-deletes agent machines
not seen for 24h: the agent registers under its pod name, so every recreated
pod left a row behind.

**Prevention.** Any Helm chart rendered by ArgoCD that uses `rand*` or `lookup`
for a value feeding a checksum annotation will restart on every sync. Grep
rendered charts for `rand` before trusting them, and pin those values.

**Confidence:** CONFIRMED (revision history vs push timestamps; constant
checksum after).

### qBittorrent looked healthy and moved almost nothing

**Symptom.** `connection_status: firewalled`, `dht_nodes: 0`, every UDP tracker
`No such device`, 0 B/s, 1,305 torrents queued. Port 42399 was refused from
the internet while gluetun's `INPUT` counters rose by exactly the number of
test SYNs. All containers Ready.

**Root cause.** qBittorrent binds to `tun0`. gluetun restarted on 2026-09-13
22:20 (206 restarts over the pod's life), which replaces `tun0`. qBittorrent
kept its sockets on the old interface. Toggling `current_network_interface`
through the WebUI API did not recover it.

**Fix (62b57c8).** `s6-svc -r /run/service/svc-qbittorrent`
restored it within 150s: connected, 578 DHT nodes, 42399 open. A liveness probe
now records `/sys/class/net/tun0/ifindex` and fails when it changes, so the
kubelet restarts only the qBittorrent container after any gluetun reconnect.

**Prevention.** Anything bound to a VPN sidecar's interface needs a probe tied
to that interface's identity, not just to the process being up.

**Confidence:** CONFIRMED for the restart fixing it; PROBABLE that ifindex
change is the exact mechanism (the pre-restart index was not recorded).

### The NAS was never scraped by node-exporter

**Symptom.** `max_over_time(up{job="node-exporter",instance="nas"}[20d]) == 0`.

**Root cause.** Monitoring's egress rule for :9100 named only `192.168.1.172`,
and the catch-all excludes `192.168.0.0/16`. It predates the NAS joining the
cluster.

**Fix (2fff431).** Added `192.168.1.67/32` to the rule.

**Prevention.** When a node joins, grep NetworkPolicies for the existing nodes'
IPs. Every hostNetwork target is listed per address.

**Confidence:** CONFIRMED.

## 2026-09-14 — DNS was plaintext to the ISP for nine days after "the leak" was marked fixed

**Symptom.** Nothing visible. The owner asked what had happened to DNS over
TLS. Task #36 ("Close the DNS leak: tracker lookups still go to the ISP") was
marked completed.

**Root cause.** It never landed. On 2026-09-05, two attempts to send the torrent
pod's DNS through gluetun's DoT resolver broke resolution and egress, and both
were reverted (31b0f78; 3b605c6, then fbfa16a). The last commit message said
"the leak stays open and filed", but the task was closed anyway. Cluster-wide,
k3s's CoreDNS did `forward . /etc/resolv.conf`, which on CT 200 is PVE-managed:
192.168.1.1 and 1.1.1.1, plain UDP/53. CoreDNS's own counters showed ~170k
plaintext forwards since its last restart.

**Fix (2b2f239).** Quad9 over TLS in CoreDNS itself, which covers both nodes and
never touches gluetun. k3s's Corefile already has a `forward`, and
`coredns-custom` cannot replace it (duplicate plugin), so
`/var/lib/rancher/k3s/server/manifests/coredns.yaml.skip` was created and the
Corefile key moved into `apps/coredns/coredns-corefile.yaml`. The NodeHosts key
stays with the k3s supervisor, and server-side apply leaves it alone.
Validated on a throwaway CoreDNS pod before cutover. After cutover the
`to="192.168.1.1:53"` and `to="1.1.1.1:53"` counters stopped moving while the
`:853` ones climbed. Old Corefile: `/root/coredns-Corefile.pre-dot-2026-09-14`
on CT 200.

**Prevention.** A revert that says "still open" must leave its task open:
closing a task is a claim about the cluster, not about the effort spent. For
anything network-shaped, check the counter that would prove it
(`coredns_proxy_request_duration_seconds_count` by `to=`) rather than the
manifest. And the `.skip` file means **k3s upgrades no longer update CoreDNS**;
bump the image by hand when upgrading k3s.

**Not covered.** The pve and NAS host resolvers are still plaintext. So is
Octo, which since 2967d52 calls Deezer, Last.fm and iTunes directly rather
than through gluetun: each Deezer call through the VPN proxy measured
0.92-0.98s against 0.19-0.25s direct, and search3 makes dozens of them. Its
DNS is now DoT, but those services see the home IP.

**Confidence:** CONFIRMED (counters before and after the reload).

## 2026-09-12 — Nextcloud downloads at 300 kB/s: NFS readahead, not Nextcloud

**Confidence: CONFIRMED.** Fix measured on the exact path that was reported,
before and after, at cold offsets of the same file.

**Symptom.** Downloading a 5 GB game file out of Nextcloud ran at ~300 kB/s.

**What it was not.** Three plausible causes were tested and rejected:

1. *Nextcloud's PHP/S3 path.* Believed first, and wrong twice over. `oc_filecache`
   put the file on storage 7, `local::/media/torrents/nextcloud/` — an external
   mount, not the S3 primary. `urn:oid:721` does not exist in the bucket. The
   earlier "Nextcloud PHP → S3 is the bottleneck" conclusion applied to a
   backend this file was never on.
2. *nfsd thread starvation.* `pool_stats` pointed straight at it:
   `sockets-enqueued` 4.6B against `packets-arrived` 2.3B, `threads-timedout` 0.
   Threads raised 16 → 64 on a 12-core NAS. **No change: still 2 MB/s.**
3. *The pool being saturated by seeding torrents.* Not true any more. The
   "~959 seeding" number quoted during this diagnosis was stale — it predates
   the queueing work, and repeating it sent the investigation sideways twice.
   Live: 2,229 torrents, 1,200 `queuedDL` + 931 `queuedUP` = **2,131 idle**;
   only the 51 force-started MAM/IPT ones bypass the queue, by design.
   `zpool iostat` during an 800 MiB read: 80 ops/s idle → **385 read ops/s at
   98 MB/s**. A cold read of an untouched offset returned **81.4 MB/s**. The
   queueing fix worked; the disks have headroom.

**Root cause.** Every NFS bdi is created with `read_ahead_kb=128` while the
mounts negotiate `rsize=1048576`. A 128 kB window cannot keep a 1 MB read
pipelined, so a sequential stream collapses into serialized 128 kB round trips,
each waiting on a pool busy with torrent IO. Local reads escape this because
ZFS prefetch does its own large async readahead — which is the whole 81 MB/s
vs 2 MB/s gap.

**Fix.** `read_ahead_kb=15360` on every NFS bdi:

| path | before | after |
|---|---|---|
| `dd` over NFS in the pod | 2.0 MB/s | 12.0 MB/s |
| Nextcloud download (PHP/WebDAV) | 0.30 MB/s | **10.4 MB/s** |

**What prevents a repeat.** `nfs-readahead.timer` on `pve`, every 2 minutes —
*not* a one-shot at boot. The NFS CSI driver creates a fresh mount, and so a
fresh bdi back at 128 kB, every time a pod claiming an NFS volume starts. A
one-shot would have decayed back to 300 kB/s one pod restart at a time and
looked like a regression with no commit behind it. sysfs is read-only inside
CT 200, so this cannot be a DaemonSet; it is host state, recorded in ADR-0010.

**Still true afterwards.** 10 MB/s is 8x off what the NAS reads locally. NFS did
not become a fast path. For whole-file transfers the workstation now mounts the
NAS at `~/nas` via `rclone-nas.service` (SFTP over Tailscale), reading at
**38-41 MB/s** — 126x the original number, by not touching NFS or Nextcloud.

**Where the ceiling really is.** Not disk, not SSH, not torrents: the
workstation is on **WiFi** at 600.4 Mbit/s PHY (802.11ax, 80 MHz, 1 stream,
-38 dBm). ~40 MB/s is the realistic TCP ceiling for that link, and four parallel
SSH streams aggregate to 41 MB/s — no better than one. `~/nas` is already at
line rate for this machine; only Ethernet moves it.


## 2026-09-12 — Immich: 2,444 ms per thumbnail, and the marker file that blocks the fix

- **Confidence:** CONFIRMED (measured before and after).
- **Symptom:** "Immich was very slow this morning." Browsing the library
  crawled; the database was NOT the problem (it has been on CNPG all along).
- **Root cause:** the 500 GB library PVC is on nfs-csi, and that includes
  `thumbs/`. Browsing loads 50-100 small thumbnails per screen, which is the
  worst possible workload for a two-disk HDD mirror. Measured through the NFS
  client:

      walk:  77 files in 60.9s
      read:  60 thumbnails (7.6 MB) in 146.66s
      =>     0.4 thumbnails/sec, 2444 ms EACH

  Two to four minutes to fill one screenful.
- **Fix:** mount ONLY `thumbs/` from a local-path claim, shadowing that
  subdirectory of the NFS library. Originals stay on NFS - large, sequential,
  rarely read. Measured after, same benchmark:

      walk:  600 files in 0.0s
      read:  60 thumbnails (6.4 MB) in 0.02s
      =>     2448.7 thumbnails/sec, 0.4 ms EACH

  2444 ms to 0.4 ms, roughly 6000x.
- **THE TRAP THAT TOOK IMMICH DOWN, and the reason this entry exists.** Immich
  writes a `.immich` MARKER FILE at the root of every storage folder and
  REFUSES TO START if one is missing:

      Failed to read (/data/thumbs/.immich): ENOENT
      microservices worker exited with code 1 -> CrashLoopBackOff

  That is a deliberate safety feature - it is how Immich detects a volume that
  failed to mount, rather than silently writing into an empty directory. The
  copy had died before reaching the dotfile, so the new volume had 40,097
  thumbnails and no marker. Copying `.immich` across and restarting fixed it
  immediately. **Any Immich storage folder moved to a new volume must carry its
  `.immich` file**, and an ENOENT on that path is a missing marker, not a
  broken mount.
- **Expect gaps after a copy like this.** tar exited non-zero on stale NFS
  locks (the same thing the slskd migration hit), and counting the source tree
  to quantify it timed out twice even server-side. The recovery is built in:
  Administration > Jobs > Generate Thumbnails > MISSING regenerates only what
  is absent. That is also why derivatives are safe on storage that does not
  survive losing the node.
- **Estimate error worth remembering:** sampling 60 files gave an average of
  127 KB and predicted ~2.5 GB. The real figure is 4.6 GB across 40,097 files -
  the sample under-represented the larger preview derivatives. Sample-based
  sizing of a mixed-derivative tree is good to about 2x, no better.

## 2026-09-12 — the NAS was never slow; a thousand seeding torrents owned the disks

- **Confidence:** CONFIRMED (every layer measured independently).
- **Symptom:** everything touching NFS was slow, for weeks, in ways that each
  looked like a different application bug - Lidarr's API over 180s, Navidrome
  search failing while playback worked, remux lookups at 21s, crowdsec's
  bouncer failing closed, a 3.9 GB copy running at 0.79 MB/s, and a `chmod` on
  an empty directory taking five minutes to start.
- **The wrong answer I published first:** "this NFS mount is broken", on the
  strength of 111 MB/s raw TCP against 3 MB/s over NFS. **That test sent a
  memory buffer and never touched a disk.** It measured the network. Reading
  the same data locally on the NAS, cold, gives ~1.7-3 MB/s - so NFS was
  delivering essentially everything the pool could produce, and the 35x loss I
  reported did not exist.
- **Root cause:** the pool is IOPS-saturated. `zpool iostat -v` shows

      tank   211 read ops/s   3.71 MB/s     <- ~18 KB per read

  211 IOPS is the ceiling for a two-disk HDD mirror and it is fully consumed by
  small scattered reads. The consumer is **qBittorrent: 2,234 torrents, ~959
  seeding**, serving ~1.19 MB/s spread across a thousand torrents on a 4.4 TB
  pool, which is nearly pure seek. Everything else queues behind it.

  > **Superseded in part — see "Nextcloud downloads at 300 kB/s" (2026-09-12).**
  > The seeding load was real and the queueing fix resolved it: only 51
  > force-started torrents now bypass the queue and the pool reaches 385 read
  > ops/s at 98 MB/s on demand. But this entry's *ruled out* list never tested
  > **NFS client readahead**, which was the larger cause all along — the 128 kB
  > bdi default against a 1 MB `rsize`. That is why every measurement here tops
  > out near 3 MB/s: they were all taken through a client that could not
  > pipeline. The "~959 seeding" figure outlived its accuracy and was still
  > being quoted a day later; check it live before reusing it.
- **Ruled out, each with a measurement, so nobody re-tests them:**
  - packet loss - `retrans 0` across 1.4 billion RPC calls
  - `nconnect=8` - remounted with it, 3.1 MB/s, unchanged
  - nfs-ganesha - it is kernel `nfsd` with 16 threads
  - a Proxmox rate limit - `pct config 200` has no `rate=`
  - file fragmentation - a file written in ONE pass reads at 2.9 MB/s against
    3.0 MB/s for one grown over months
  - failing disks - `smartctl -H` OK on both, pool ONLINE, resilvered clean
- **Fix:** queueing in qBittorrent (3 down / 8 up / 12 active) to cap the seek
  storm, plus moving every latency-sensitive workload off the pool (ADR-0009).
- **THE TRANSFER TRICK, which is the reusable part.** To move data off this
  pool, do NOT read it over NFS. The NAS reads its own disk at 121 MB/s, so
  stream it:

      ssh NAS 'doas cat /extra/nfs-csi/.../file' \
        | ssh pve "pct exec 200 -- sh -c 'cat > /var/lib/rancher/k3s/storage/<pv>/file'"

  Lidarr's 3.94 GB database: **2m22s at 27.6 MB/s**, against ~80 minutes over
  NFS. qBittorrent's 5,070-file config, as a streamed `tar`: **61 seconds**.
  And use `cp`, never `tar`, for any copy that does go over NFS - tar's 10 KiB
  blocks measured 0.42 MB/s against cp's 3.7 MB/s.
- **Prevention:** the tell is an application whose DATABASE or metadata
  operations are slow while sequential file reads are fine. That asymmetry is
  storage, not the app. Check the PVC's storage class before debugging the
  application.

## 2026-09-12 — MAM "Unrecognized host/PassKey" is an ASN lock, not a bad key

- **Confidence:** CONFIRMED (fixed and verified).
- **Symptom:** MyAnonamouse reporting `Unrecognized host/PassKey
  (23.130.104.134)`, and separately "no torrent clients active".
- **Root cause:** the seedboxapi log says it exactly, and is the only place it
  is said plainly:

      {"Success":false,"msg":"Invalid session - ASN mismatch",
       "ip":"23.130.104.134","ASN":62744,"AS":"Quintex Alliance Consulting"}

  The exit IP had NOT changed - `SERVER_NAMES: Aquila` pins it precisely so it
  will not. A MAM seedbox session is locked to the **ASN of the connection that
  created it**. A session created from a home browser locks to the home ISP's
  ASN, which will never match the VPN exit's ASN 62744, and MAM rejects it
  forever.
- **Fix:** create the session on MAM (Preferences → Security) with **"Switch to
  ASN locked session"** and **"Allow session to set dynamic seedbox IP"**,
  **while browsing through the same AirVPN exit** so MAM sees ASN 62744. Put
  the new value in Doppler as `MAM_ID`, then move the stale cookie aside -
  `/extra/nfs-csi/downloads/seedboxapi-config/MAM.cookies` - because
  seedboxapi prefers an existing cookie over the env var and will keep failing
  with a valid MAM_ID sitting right there. It then logs
  `New session created.`
- **`MAM_ID_PROWLARR` is a SEPARATE session and must stay separate:** Prowlarr
  egresses over the house WAN, a different ASN, so one session cannot satisfy
  both.
- **"No torrent clients active" is downstream, not a second fault.** MAM only
  knows what has announced to it; qBittorrent had been down or stuck in
  start-up across several restarts. It clears when the client announces again.
- **Prevention:** alert on seedboxapi exiting non-zero. It failed, logged the
  exact cause, and retried hourly for as long as nobody read the log.

## 2026-09-11 — locked out of everything, and CrowdSec had been dead since the 10th

- **Confidence:** CONFIRMED for the failure and the recovery. PROBABLE for
  which of the two repair steps was the one that mattered — see the caveat.
- **Symptom:** reported as "I think I'm blocked from octo.sandstorm.chat",
  then navidrome, then "and authentik, so that's its own thing". Being blocked
  from Authentik ITSELF is the tell: not an app problem, but the middleware
  chain in front of every published host. The same hosts answered normally
  from a different IP (302), so the edge, Traefik and the certs were all fine.
- **What was actually broken:** `crowdsec-lapi` had been crashlooping on a
  5-minute cycle since **2026-09-10 00:14**, killed each time by its startup
  probe (failureThreshold 30 x 10s). It never reached the API: it hung inside
  the entrypoint on

      cscli -c /etc/crowdsec/config.yaml machines list -o json

  which feeds a `yq` that checks whether this pod's machine is registered.
  Sampled every 15s, the SAME pid sat there past 2m22s and never returned —
  hung, not slow, on a 24-row table.
- **The dead ends, recorded because they were expensive:**
  - *"The SQLite database is corrupt."* It is not. Copied off, it reports
    `integrity_check: ok` with 5135 decisions, and opens in milliseconds even
    with its stale `-journal` present.
  - *"SQLite on NFS is too slow, move it to local-path"* — the conclusion
    every other app this week earned. Measured instead of assumed: a copy of
    the same database, opened read-write on the SAME NFS export, connected in
    1.77s and committed a write in 7.52s. Slow, but nowhere near a hang. The
    planned local-path migration was dropped on that evidence.
- **Root cause:** stale NFSv4 state on the client. `/proc/locks` on the NAS
  showed an ACTIVE WRITE **delegation** pinned to the database's inode:

      5253: DELEG  ACTIVE    WRITE 2398 00:2f:40268    <- inode of crowdsec.db

  Every new opener blocked waiting on a delegation recall that never
  completed. Two things confirm it was the delegation and not the data: a
  server-side `cp` of that 7 MB file, on local ZFS, took **2m17s** (the local
  read triggers the same recall), and the hung process's fd read
  `/var/lib/crowdsec/data/crowdsec.db (deleted)` — the client still resolving
  the cached name to the old filehandle. All three NFS clients were confirmed
  and renewing, so this was not an expired client record.
- **Fix, in the order it was done:**
  1. Server-side on the NAS: copied the database to a fresh inode, verified
     it (`integrity_check: ok`), then atomically swapped it in, keeping the
     originals as `crowdsec.db.stale-20260911` and
     `crowdsec.db-journal.stale-20260911`. **This alone did NOT fix it** — the
     next pod hung in exactly the same place.
  2. Dropped dentry/inode caches on BOTH the k3s CT and the Proxmox host
     (`sync; echo 2 > /proc/sys/vm/drop_caches`), then deleted the pod.
     It came Ready in 89s: `CrowdSec Local API listening on 0.0.0.0:8080`,
     health 200, community-blocklist update running. `cscli` answers
     instantly again.
- **CAVEAT, stated rather than glossed:** because step 2 followed step 1,
  this does not prove step 1 was necessary. The cache drop is what immediately
  preceded recovery, and the "(deleted)" fd points at client-side caching
  rather than at the file. If this recurs, **try the cache drop first** and
  leave the database alone.
- **Who was actually blocked:** nobody, by decision. Every one of the 5135
  decisions had `origin = CAPI`, the community blocklist; there were ZERO
  locally-issued bans. What blocked people was the Traefik bouncer, which
  caches the decision list and — with LAPI dead since the 10th — could never
  refresh it. Its last successful pull was `2026-09-10T00:09`, minutes before
  LAPI died. The list was frozen, so nothing expired and nothing could be
  deleted. After the fix the list drains to **0 active decisions**.
- **Latent issue found alongside:** `machines` had grown to 24 rows and
  `bouncers` to 19, for one agent and one bouncer. The entrypoint registers by
  POD NAME, which changes on every restart, so each restart leaves another
  dead registration behind.
- **Prevention:** a security component that fails by FREEZING its own
  allow/deny list needs an alert on the COMPONENT, not on its decisions. This
  ran dead for a day and a half and the only signal was a Degraded dot in
  ArgoCD that nothing was watching. A bouncer whose `last_pull` is hours stale
  is the specific thing to alert on.

### The part that actually restored access: restart Traefik

Fixing LAPI did NOT unblock anyone, and the entry above would have left the
next reader believing it did. The report came back: "still blocked from
authentik".

- **What was really rejecting people:** the Traefik CrowdSec bouncer plugin,
  failing CLOSED. Traefik's access log shows `403` in **0ms with no backend**
  (`"-"` where the upstream URL goes) - a middleware verdict, reached before
  routing. One IP took 403 on authentik, immich and ghost in the same second,
  which is the signature of a global middleware rather than any one app.
- **Why it did not heal itself:** the plugin runs `crowdsecMode: stream`. It
  lost its stream when LAPI died on the 10th and stayed in that state. The
  Traefik pod was 3d4h old, so a healthy LAPI underneath changed nothing -
  `cscli decisions list --ip <addr>` returned `[]` for every blocked address,
  proving CrowdSec had decided nothing about them.
- **Fix:** `kubectl rollout restart deploy/traefik -n kube-system`. Access was
  restored immediately, and no 403 has appeared since.
- **THE METHODOLOGICAL TRAP, which cost most of the time here.** The middleware
  carries an allowlist:

      clientTrustedIPs: [10.42.0.0/16, 10.43.0.0/16, 192.168.1.0/24,
                         74.101.53.75/32, 144.62.224.77/32]

  The workstation used for testing is **74.101.53.75** - on that list. So every
  "I verified the edge, it returns 302" check was run from an address exempt
  from the middleware doing the blocking. It could never have reproduced the
  bug, and it was used as evidence the edge was fine. **A reachability test
  from a trusted IP proves nothing about untrusted clients.** When a report is
  "it's broken for me, fine for you", check the allowlist BEFORE trusting any
  of your own probes, and read the access log for the reporter's address
  instead - that is what finally identified both the IP and the verdict.

## 2026-09-11 — ArgoCD said Synced, twice, and had applied nothing

- **Confidence:** CONFIRMED (two different causes, each reproduced).
- **Symptom:** a commit was pushed, ArgoCD reported `Synced / Healthy`
  against the NEW revision, and the change was simply not live. No
  ComparisonError, no Degraded, nothing red anywhere. For prowlarr the
  Deployment ran without the initContainer the commit added; for remux a
  PostSync hook never ran.
- **How it was caught:** `.status.sync.revision` and
  `.status.operationState.finishedAt` disagree. The first is the revision
  ArgoCD last COMPARED; the second is when it last APPLIED. prowlarr
  reported revision `0159339` while its last sync operation had finished
  at 11:57 that morning, hours and several commits earlier. The audit is:

      kubectl get app -n argocd -o json | ... .status.operationState.finishedAt

  A long `finishedAt` age is normal for an app nobody has changed — that is
  GitOps working. It is only a signal when the app's files DID change.
- **Root cause — two of them, which is why it looked so confusing:**
  1. **prowlarr: the ServerSideDiff bug class** (see 2026-08-31, "the
     ServerSideDiff bug is a class, not an app"). The earlier entries all
     describe it surfacing as a loud `omits key field name`
     ComparisonError. This time it was SILENT: the diff simply failed to
     see an added initContainer and concluded the app was in sync. The
     appset carries a documented opt-out list for exactly this, and
     prowlarr was not in it.
  2. **remux: not a bug at all.** The only thing that commit added was a
     PostSync hook Job. Hooks are not tracked resources and are not part
     of desired state, so adding one creates NO DIFF. No diff means no
     sync operation, and a PostSync hook only runs as part of a sync
     operation. A hook added on its own therefore never runs until
     something else changes — the manifest is correct and inert.
- **Fix:** added `prowlarr` to the `ServerSideDiff=false` list in
  apps/argocd/root-applicationset.yaml. For both apps, an explicit sync
  operation applied everything correctly:

      kubectl patch app -n argocd <app> --type merge \
        -p '{"operation":{"initiatedBy":{"username":"you"},
             "sync":{"revision":"HEAD","prune":true}}}'

  Note `argocd.argoproj.io/refresh=hard` is NOT enough. It re-compares and
  advances `.status.sync.revision`, which makes the app look freshly
  handled while still applying nothing. It was tried first and wasted
  several minutes for exactly that reason.
- **Prevention:** after pushing a change, verify the OBJECT, not the
  Application status. `Synced/Healthy` is not evidence that a specific
  commit was applied. When a commit only adds a hook, trigger a sync
  explicitly or expect it to fire on the next unrelated change.

## 2026-09-11 — remux 401s on a request that had already authenticated

- **Confidence:** CONFIRMED (measured all three header combinations).
- **Symptom:** the addon-bootstrap hook failed every attempt with
  `HTTPError: 401 Unauthorized`, which reads as a wrong admin password.
  It was not: the traceback pointed at `GET /Addons`, one call AFTER
  `POST /Users/AuthenticateByName` had returned a valid AccessToken.
- **Root cause:** remux treats the two Jellyfin auth headers as mutually
  exclusive, and sending both is worse than sending either. Measured:

      X-Emby-Token + X-Emby-Authorization -> HTTP 401
      X-Emby-Token alone                  -> 200, 7 addons
      X-Emby-Authorization with Token=""  -> 200, 7 addons

  It reads `X-Emby-Authorization` first; present but carrying no `Token=`
  field means unauthenticated, whatever `X-Emby-Token` says. The job built
  ONE header dict for every request and always included the login header,
  so every authenticated call sabotaged itself.
- **Fix:** send `X-Emby-Authorization` only on the login call.
  apps/remux/user-sync-cronjob.yaml had always been correct here by
  accident — it happens to build a fresh header dict for its authenticated
  calls instead of reusing the login one.
- **Prevention:** when a 401 appears, check WHICH call raised it before
  suspecting the credential. A 401 after a successful authentication is
  almost never the password.

## 2026-09-11 — a reconciler that failed four times an hour over a slow upstream

- **Confidence:** CONFIRMED (reproduced, and the fix verified by a manual run).
- **Symptom:** "still getting octo errors" — octo-artist-on-heart failing
  every 15 minutes, with a notification each time.
- **Root cause:** `GET /api/v1/artist` against Lidarr exceeded its 180s
  timeout. Lidarr was saturated by the two mass-search jobs (node load
  28.7, memory 88%) and does not answer a full artist listing under that
  load. Nothing was wrong with Octo, the shim, or the credentials — the
  job got as far as `starred artists: 96` every time.
- **The actual defect** was not the timeout value. Every network call in a
  RECONCILER was treated as fatal. This job re-derives its work from
  scratch each run and adds at most one artist, so a timeout means "ask
  again later", not "something is broken".
- **Fix:** transient transport errors (timeouts, refused, resets, 429,
  5xx) now end the run at exit 0 with a line saying why; real errors — a
  401, a bad profile id, a malformed response — still fail loudly.
  `HTTPError` must be tested BEFORE `URLError` since it is a subclass;
  without that ordering a 401 is silently swallowed as transient.
  Verified by a manual run: `lidarr did not answer in time (TimeoutError);
  nothing added this run, retrying on the next schedule`, Job Complete.
- **Prevention:** any job on a short schedule that reconciles from scratch
  should treat upstream slowness as a skip, not a failure. Alert on a
  condition persisting, not on one tick of it.

## 2026-09-10 — Remux: one slow disk, and everything that fell out of fixing it

This is one causal chain, recorded together because each step was caused by the
previous one and two of the steps were self-inflicted.

**1. The UI took tens of seconds per action.** Not CPU: measured during a page
load, remux never exceeded 2m CPU and aiostreams never moved off 1m. Its own
log named it — single-row primary-key lookups against SQLite taking **17-21
seconds**, `PRAGMA wal_checkpoint` taking 12.9s, and a connection pool
exhausted behind them. The database was a 324 MB SQLite file on **nfs-csi**.
SQLite on NFS is the worst case, not merely suboptimal: it coordinates through
POSIX byte-range locks that become network round trips, every commit fsyncs,
and in WAL mode the `-shm` file is a shared mmap NFS cannot properly provide.
Moved to local-path. Postgres was never an option — remux compiles only the
SQLite driver (`sqlx` features `sqlite`, no `postgres`).

**2. I corrupted the copy.** The migration used `kubectl scale` to stop remux.
ArgoCD selfHeal put the replica back part-way through, so remux wrote to
`db.sqlite` while `cp` was still reading it, and SQLite rejected the result:
`database disk image is malformed`. **`kubectl scale` is not a lock on a
selfHeal cluster; it is a suggestion.** Stopping a workload for a data
migration has to be done in git, or not at all.

**3. Wiping and rebuilding lost more than expected.** With the owner's
agreement the database was rebuilt from empty, on the basis that this repo is
built to reconstruct it — `admin-job.yaml` seeds the admin account
idempotently and says so, and `user-sync-cronjob.yaml` recreates an account per
authentik user. Both worked. What nobody had written down is that **addon
registrations live only in that database**: the rebuilt instance came up with
the 5 built-in defaults and without AIOStreams (`stremio`) or Prowlarr
(`torznab`), which are the two that supply streams. TMDB survived, so titles
and artwork looked correct and the loss was invisible until playback produced
`streams synced streams=0 sources=[]` and a black screen. Recovered by reading
the addon rows out of the pre-wipe database — which passes
`PRAGMA integrity_check` — and POSTing them back through `/Addons`.
**Before wiping any app's state, enumerate what is ONLY there.**

**4. Then it still took a minute to start a stream, and that was a third,
separate cause.** remux ran as a single container reaching the internet through
the shared gateway's SOCKS5 proxy. SOCKS5 is TCP-only, so DHT (UDP) could never
work — the log said `no successful lookups` every ~30 seconds, permanently —
and nothing could connect in. Fixed by giving remux its own gluetun sidecar:
containers in a pod share a network namespace, so its traffic now leaves on
tun0 with UDP and an AirVPN forwarded port. Afterwards: **0 DHT errors**.

- **The trap that nearly took the download stack down with it.** The remux
  DopplerSecret synced the *same* AIRVPN_* values the downloads pod uses, and
  said so: "credentials are reused". AirVPN WireGuard is one session per key
  pair, so a second gluetun on that key would have made both tunnels flap,
  taking qBittorrent, slskd and the seedbox API with them. **Hash the keys and
  compare before wiring a second consumer.** The first `.conf` supplied was a
  config for the *existing* device on a different server — same private key,
  different filename and endpoint. A new .conf is not a new device.
- **Two comments were actively wrong and cost real time.** `qbittorrent.yaml`
  said "the gluetun sidecar has been removed" — untrue since commit 95397f6,
  and read as current during this diagnosis. `remux/deployment.yaml` said
  librqbit's raw TCP "egresses from the node's WAN, not the VPN tunnel" — it
  did not; the NetworkPolicy dropped it. Wrong in the reassuring direction.
- **PodSecurity failure has no pod to debug.** gluetun needs NET_ADMIN *and* a
  hostPath `/dev/net/tun`; `baseline` forbids both, and the ReplicaSet then
  cannot create a pod at all. `get pods` is empty and there is nothing to
  `logs`. The reason is on the Deployment's **ReplicaFailure** condition and in
  namespace events, nowhere else.
- **A stuck sync deadlocked the fix.** The operation sat at
  `waiting for healthy state of apps/Deployment/remux` while the Deployment
  waited on the namespace label in that same blocked sync. Broken by applying
  the label directly with `kubectl label` — identical to git, so no drift.
- **Confidence:** CONFIRMED throughout. Each step was verified by the number it
  was supposed to move: 21s queries → 394µs; `streams=0` → `streams=16`;
  constant DHT failures → zero; and qBittorrent's tunnel unchanged on its own
  exit IP the whole time.

## 2026-09-10 — The heartbeat receiver was emailing every five minutes

- **Symptom:** owner reported email "every 10 minutes", indefinitely.
- **Root cause:** the `heartbeat-ntfy` Alertmanager receiver carried an
  `email_configs` block alongside its webhook, and the route that feeds it
  matches `Watchdog` with `repeat_interval: 5m`. Both are correct alone.
  Watchdog is the dead-man's switch — it fires permanently by design, and the
  short repeat is the point, because it is the ABSENCE of beats that carries
  information. Aimed at an inbox that is a message every five minutes saying
  nothing is wrong.
- **Fix:** webhook only. The comment above the receiver already said "nothing
  reads the body - only the arrival time matters", so a human recipient was
  never intended. Verified after: 0 of 18 firing alerts route to email, and the
  beat still lands on pve.
- **The generalisable lesson:** a heartbeat is consumed by a machine. If a
  person should hear about it, the watcher says so when beats STOP.

## 2026-09-10 — A log line was failing the Vaultwarden backup

- **Symptom:** `vaultwarden-data-backup` failed three consecutive runs, firing
  KubeJobFailed each time, while the backup itself was fine.
- **Root cause:** `mc mirror` succeeded every run (0 B — already in sync), then
  the `mc du` on the next line exited 1 with "is not a folder", and `set -eu`
  failed the whole Job.
- **Why the shape was confusing, and what settled it:** the pods died in ~20
  seconds, far short of the 60s sleep in the retry loop above, so `mc mirror`
  had never returned non-zero and that loop had never engaged — which ruled out
  the connection-refused theory the file documented. **The fault was after the
  loop, in the reporting.** The size report is now best-effort.
- **How it was found at all:** the previous day's change to
  `restartPolicy: Never` was made specifically so a failed attempt would leave
  a pod behind to read, because every earlier attempt returned "You must
  provide one or more resources by argument". The next failure was legible in
  about a minute. **Diagnosability is worth committing before the diagnosis.**
- **Confidence:** CONFIRMED. Verified the bucket independently: 78 objects
  including `rsa_key.pem`.

## 2026-09-10 — Load 47 overnight with the disk 4.6% busy: counting processes instead of threads

- **Symptom:** everything degraded overnight and the phone filled with alerts.
  Load average **47** against a baseline of ~7, 50% iowait, sustained for twelve
  hours and still climbing when looked at.
- **The measurement that was wrong for an hour.** `ps -eo stat` showed only
  **6** tasks in R+D. Load 47 with 6 blocked tasks is a contradiction, and I
  spent real time chasing NFS server health, dmesg, mountstats and disk
  utilisation because of it. The NVMe was **4.6% utilised** at ~3 MB/s and the
  NAS was 97% idle at load 1.3, so nothing looked saturated anywhere.
  **`ps -eo stat` prints one line per PROCESS. Load average counts THREADS.**
  `ps -eLo stat` gave 44 blocked threads against a load of 44.13 - an exact
  match, and the whole picture resolved at once.
- **A second measurement that lied in the same hour:** `/proc/<pid>/io`
  `read_bytes` counts block-device I/O only and **excludes NFS entirely**, so
  the per-process totals came back at fractions of a MB/s while the machine was
  50% in iowait. On a node whose working set is NFS, that counter is close to
  meaningless.
- **Root cause: three library walkers over NFS at once**, none of them
  individually alarming, cumulatively fatal to latency -
  Lidarr ~12 blocked threads, Immich ~12, qBittorrent ~10.
  - **Lidarr had 216 commands stuck in "started"**, `ProcessMonitoredDownloads`
    wedged for 13.5 hours, fed by two `lidarr-mass-search` Jobs that have been
    running for six days. Restarting it took load **47 -> 26** on its own.
  - **Immich was running its nightly integrity check permanently.** 31
    consecutive batches of 10,000 files over 31 hours, every one reporting **0
    missing**. `missingFiles` and `untrackedFiles` default to `0 03 * * *` with
    no time limit; a pass over this library on NFS cannot finish inside a day,
    so each night's run starts while the last is still going and it never stops.
    Now weekly. (`checksumFiles` was left daily - it self-limits to one hour and
    1% per run, which is exactly the property the other two lack.)
  - qBittorrent is the largest remaining contributor and is untouched.
- **Immich also had no resource limits at all** - `BestEffort`, `resources: {}`,
  no nodeSelector - because the chart values were written as bare `resources:`
  and `nodeSelector:` keys under `server:`. immich 0.12.0 wraps bjw-s common,
  which reads `controllers.<n>.containers.<n>.resources` and
  `controllers.<n>.pod.nodeSelector`; a bare key at the top level is silently
  discarded. **This is the third instance of the same class in three days**
  (monitoring metricRelabelings, then this, plus the ML `tag:` indented as a
  sibling of `image:`), and the lesson has to stop being restated and start
  being checked: **after any Helm values change, read the running object, not
  the manifest.** Helm never errors on a key it does not recognise.
- **Confidence:** CONFIRMED. Thread counts match load exactly, and each
  intervention moved the number in the predicted direction.
- **The generalisable lesson:** when load average and your task count disagree
  by an order of magnitude, the counter is wrong before the kernel is. Check
  whether you are counting the same things the kernel counts.

## 2026-09-09 — beets-import sat in ContainerCreating for 9 hours: fsGroup was chowning a 2 TB NFS tree

- **Symptom:** the import pod never started. Nine hours in `ContainerCreating`,
  and because the CronJob is `concurrencyPolicy: Forbid`, every later run was
  blocked behind it — music imports were dead the whole time, reported only as
  one `KubeJobFailed` among eleven other alerts nobody could act on.
- **Root cause:** `fsGroup: 1000` with the policy left at its default of
  `Always`. That makes the kubelet **recursively chown every mounted volume
  before the container starts**, and this pod mounts `/extra/nfs-csi/data` — the
  entire music library plus the torrent trees, over NFS. The walk is O(files)
  and does not finish.
- **Fix:** `fsGroupChangePolicy: OnRootMismatch`. The volume root is already
  `gid 1000, mode 2775`, exactly what fsGroup wants, so the walk is skipped
  entirely. **Verified: 9 hours of ContainerCreating became Running in 20
  seconds.**
- **Why it was so hard to see, which is the transferable part.** Every signal
  pointed at storage and every one of them was a red herring:
  - The pod has **no events at all**. Not one.
  - kubelet says only `unmounted volumes=[data] ... context deadline exceeded`.
  - `/proc/mounts` shows the volume **mounted and responsive** — `stat -f`
    returns instantly.
  - The CSI driver logs the mount as **succeeded**, in milliseconds.
  All true simultaneously, because the mount *does* succeed immediately; it is
  the ownership pass afterwards that never returns, and kubelet reports a volume
  whose SetUp has not returned as "unmounted".
- **The evidence that settled it was not in Kubernetes.** On the NAS,
  `find /extra/nfs-csi/data/media/music -cmin -30 | wc -l` returned **12,448** —
  files marching alphabetically through the library having their ownership
  rewritten. Nothing in `kubectl` shows this. **When a pod is stuck on a volume
  and the cluster says nothing, go look at the filesystem.**
- **This repo already knew the rule and this file broke it.** navidrome, octo,
  lidarr and qbittorrent each carry `fsGroupChangePolicy: OnRootMismatch` with a
  comment describing this exact failure. beets-import was the only place that
  set `fsGroup` and left the policy default. Every other `fsGroup` in `apps/` was
  checked afterwards; all have a policy.
- **The clue I had from the first minute and misread for hours:** the beets
  *Deployment* sets no `fsGroup` at all. Same image, same two PVCs, same node —
  the web UI runs fine while the importer never starts. That difference was
  visible immediately and pointed straight at the pod spec. I read it as
  evidence about storage instead.
- **Wrong turns, and what they cost.** Two published conclusions before the right
  one: that the failure needed a *combination* of two PVCs, and that Navidrome's
  restart loop was starving the shared NFS export. Both were inferred from
  correlation between tests run minutes apart in a system I was changing
  underneath myself — my own force-deletes were creating and clearing orphaned
  mounts between measurements, so results flipped and each flip looked like a
  new signal. A `nas`-vs-`k3s-server` comparison seemed decisive and was not: the
  busybox probe I ran there had no `fsGroup`, so it was never running the same
  experiment. **A comparison only isolates a variable if the two sides differ in
  exactly that variable — mine differed in the one that mattered.**
- **A real, separate defect found on the way:** force-deleting a pod stuck on a
  CSI volume leaves an **orphaned kubelet pod directory still holding the NFS
  mount**. kubelet cleans up only orphans with no mounts; a mounted one blocks
  later pods wanting that volume. Remedy: `umount -l` the paths, then remove
  `/var/lib/kubelet/pods/<uid>`. So do not force-delete a pod stuck on a CSI
  volume without clearing up after it — and note that this defect is what made
  the headline symptom *look* intermittent.
- **Prevention:** the invariant is checkable and worth adding to
  `scripts/ci/check-invariants.py` — **any pod spec setting `fsGroup` must also
  set `fsGroupChangePolicy`**. Every manifest in this repo already satisfies it,
  so it would land green and stay that way. Not yet written.
- **Confidence:** CONFIRMED. The chown walk was observed directly on the NAS, the
  repo's own prior art describes the same mechanism, and the fix took the pod
  from nine hours to twenty seconds.

## 2026-09-09 — Navidrome restarted every 2m15s for 61 revisions: the image tag disagreed in two files

- **Symptom:** Navidrome pods were seconds old whenever looked at, Deployment
  revision **61**, replicasets alternating `0.58.0` / `0.63.2`. Nothing alerted;
  the app answered normally between restarts.
- **Root cause:** the tag in `imageName` in `apps/image-updater/imageupdaters.yaml`
  is a semver **constraint**, not a note about the current version. It pinned
  `deluan/navidrome:0.58.0` while `apps/navidrome/deployment.yaml` deployed
  `0.63.2` — commit `99e4fb0` bumped the Deployment and not the updater policy.
  Every 2m15s image-updater set the live Application back to 0.58.0 and ArgoCD
  selfHeal returned it to 0.63.2. Neither could win.
- **This is the gluetun bug again** (task #37): two controllers with opposite
  opinions about one image and selfHeal on. There it was a digest, here a tag
  changed in one file of two — which is why the prevention from last time did
  not catch it.
- **Fix:** one line, `0.58.0` → `0.63.2`. Verified over 6 minutes: revision
  stable at 61, zero `Setting new image` log lines, pod age growing past 11
  minutes. The other seven managed images were checked at the same time and all
  agree with what git deploys.
- **Collateral worth noting:** the loop had the CSI node driver publishing and
  force-unmounting Navidrome's NFS media mount continuously. That is *not* what
  broke `beets-import` above — fixing this changed nothing there — but it is the
  noise the other diagnosis had to be separated from.
- **Confidence:** CONFIRMED, from image-updater's own log lines and a stable
  revision after the change.

## 2026-09-09 — Prometheus had no size ceiling at all, and 36% of the TSDB was control-plane histograms

- **Symptom:** none yet. Found by checking a change I had made earlier the same
  day rather than by anything failing.
- **Root cause:** `retention: 180d` was set on the assumption the 20Gi PVC bounded
  it. It does not — nfs-csi is a plain directory on an NFS export with no quota,
  and `df` inside the pod reports the whole 5.4T pool. Prometheus was free to
  grow for six months on the pool that also holds the music library. This is the
  disk-full outage of 2026-09-08 waiting to happen again, one pool over.
- **Fix:** `retentionSize: 45GB` — the only ceiling that exists here — sized from
  measurement (4.5G held ~14 days at 152k series). Plus `metricRelabelings`
  dropping eight control-plane histogram families, **55,228 series, 36% of the
  TSDB**, every one checked against `/api/v1/rules` first for zero dependants.
  `apiserver_request_sli_duration_seconds` was deliberately kept despite being
  the third largest: 23 rules depend on it.
- **Also, alerts that could never clear.** `KubeSchedulerDown`,
  `KubeControllerManagerDown` and `KubeProxyDown` had been firing continuously
  for 30+ hours because the chart assumes kubeadm and k3s exposes none of those
  ports — all four ServiceMonitors had `endpoints: NONE`. Four edge blackbox
  probes were the same story: grafana (deliberately disabled), forgejo,
  invidious and obsidian (apps deleted from this repo, probes left behind).
  Firing alerts went **28 → 15**.
- **The generalisable lesson, and it is the one this log keeps relearning:**
  a permanently-red alert is worse than no alert, because it teaches you to stop
  reading the list. The Vaultwarden backup that failed three consecutive runs the
  same day did fire `KubeJobFailed` — into a list that already had eleven rows
  nobody could act on.
- **Confidence:** CONFIRMED for the cardinality and the empty endpoints, both
  read from Prometheus and the API server. The retention projection is arithmetic
  from a 14-day sample, so treat the 45GB as sized, not measured to exhaustion.

## 2026-09-03 — csi-nfs-controller's 135 restarts are a symptom, plus a sidecar that never worked

- **Symptom:** `scripts/doctor.sh` surfaced `csi-nfs-controller` with **135
  restarts** — the largest unexplained number in the cluster. Also
  image-updater 39, doppler-operator 37, cnpg 36. Nobody had noticed any of them.
- **Root cause, part 1 — the restarts are not a CSI bug.** Only three of the five
  containers restart: `csi-provisioner` (48), `csi-resizer` (44),
  `csi-snapshotter` (43). The `nfs` driver itself and the liveness probe have
  **zero**. All three die the same way:
  `Failed to renew lease ... Put .../leases/...: context deadline exceeded` →
  `Stopped leading` → exit 255. CSI sidecars exit **by design** when they lose
  leader election, and the kubelet restarts them.
  So 135 restarts means 135 moments the API server was too slow to service a
  lease renewal. This is the resource-exhaustion class wearing a different hat,
  and the same count pattern across image-updater, doppler-operator and cnpg —
  all leader-electing controllers — is the corroboration. The 16:03–16:06Z
  terminations line up exactly with the restore drill that restarted the
  apiserver twice earlier the same day.
- **Root cause, part 2 — a sidecar that has never worked.** `csi-snapshotter`
  additionally logs, continuously:
  `failed to list *v1.VolumeSnapshotContent: the server could not find the
  requested resource`. The VolumeSnapshot CRDs are not installed —
  `kubectl get volumesnapshot` reports the resource type does not exist. The
  sidecar has therefore been erroring since the day it was deployed.
- **Fix:** `controller.enableSnapshotter: false`. Nothing here uses volume
  snapshots and nothing is planned to — point-in-time recovery comes from CNPG
  WAL archiving, file history from sanoid, off-site from restic and borgmatic.
  Installing the CRDs plus a snapshot-controller to satisfy a sidecar nobody
  uses would add moving parts to a cluster ADR-0007 froze.
- **Prevention:** none needed for part 2 — it is a one-time configuration
  correction. For part 1 the prevention is headroom, which is already ADR-0007's
  decision #1 and its stated tripwire.
- **Confidence:** CONFIRMED for both. The lease-renewal failures and the missing
  CRDs are both read directly from the containers' own logs and the API server.
- **The generalisable lesson:** a restart count is a *symptom*, and the useful
  question is which container and with what exit reason.
  `lastState.terminated` answered this in one field — the same field that
  contained the whole Ghost diagnosis. A high restart count on a multi-container
  pod says almost nothing until it is broken down per container.

## 2026-09-03 — Immich had no machine learning: the namespace denied its own pods

- **Symptom:** owner reported "immich machine learning isn't working". Smart
  search, face detection and CLIP jobs silently did nothing.
- **Root cause:** `apps/immich/networkpolicy.yaml` is a default-deny ingress
  policy (`podSelector: {}`, `policyTypes: [Ingress]`) whose only rules admit
  `kube-system` on 8089 and 2283. **Nothing allowed immich → immich.** A
  default-deny ingress policy denies POD-TO-POD traffic inside its own namespace
  too, which is easy to miss when every other rule in the file is about letting
  traffic in from outside. `immich-server` could not reach
  `immich-machine-learning:3003`.
- **How it was found:** `curl` from inside `immich-server` returned
  **`000` in 0.0058s to the Service and 0.0002s to the pod IP.** The *speed* is
  the diagnosis: a dead pod or missing route times out, an instant refusal is a
  policy REJECT. The ML pod was listening the whole time — `/proc/net/tcp6`
  showed `0BBB` (3003) in state `0A` — and its only established connections came
  from `10.42.0.1`, the node's kubelet. **Probes therefore passed**, so both pods
  were Running with 0 restarts, ArgoCD was Synced/Healthy, the edge probe
  returned 200, and no alert fired. Invisible from every direction that is
  normally checked.
- **Fix:** an ingress rule admitting the `immich` namespace to itself.
- **Prevention:** intended to be a check, and **the check was written and then
  deliberately dropped** — see below.
- **Confidence:** CONFIRMED for the diagnosis (reproduced twice, both by Service
  name and pod IP). See the open question before treating the general rule as
  settled.
- **RESOLVED, same day — the check was right and I was wrong to withdraw it.**
  The check was first withdrawn because it flagged **remux**, where
  `remux → aiostreams:3000` returns 200, which looked like a false positive.
  Testing the *other* direction settled it: `aiostreams → remux:3000` is
  REJECTed, and the live policy admits only `kube-system` and `authentik`. So
  remux genuinely was missing the rule; one direction happening to work does not
  make a missing rule correct, and "it works" is not the same claim as "it is
  allowed".
  Two measurement traps were burned through on the way, both worth remembering:
  the first remux test used `curl` inside a container with `HTTP_PROXY` set, so
  it silently traversed the VPN gateway instead of the direct path; and the pod
  that appeared to prove the point had an explicit `NO_PROXY` entry the other
  did not. **When testing a NetworkPolicy from inside a pod, pass
  `--noproxy '*'` or the measurement is not testing what you think.**
  The intra-namespace rule is now added to remux as well, and the check is
  shipped in `scripts/ci/check-invariants.py` (331 checks).

## 2026-09-03 — A duplicate YAML key parked lidarr at ComparisonError; the local check could not see it

- **Symptom:** `lidarr` showed sync status `Unknown`, health `Progressing`, and
  `Failed to load target state: ... kustomize build ... failed exit status 1:
  line 61: mapping key "protocol" already defined at line 60`. The app stopped
  picking up new commits and sat on the previous revision.
- **Root cause:** the fix for the hermes ingress appended
  `ports: [- port: 8686, protocol: TCP]` immediately before an existing
  `protocol: TCP`, producing the key twice in one mapping.
  It was pushed because the pre-push check could not detect it:
  **PyYAML's `safe_load_all` accepts duplicate keys silently and keeps the last
  value**, so `python3 -c "yaml.safe_load_all(...)"` returned clean. Go's yaml —
  which kustomize, ArgoCD and the API server all use — refuses outright.
  `.yamllint.yaml` has `key-duplicates: enable` and would have caught it, but
  yamllint was not installed locally and only runs in CI.
- **Fix:** removed the duplicate line. Verified with `kubectl kustomize
  apps/lidarr`, which is the parser that actually matters.
- **Prevention:** added a third check to `scripts/ci/check-invariants.py` that
  loads every tracked YAML file with a `SafeLoader` subclass whose mapping
  constructor raises on a repeated key — i.e. validating with the same
  strictness as the consumer rather than the most permissive parser to hand.
  It reproduces the failure when the duplicate is reintroduced and is clean
  otherwise. This closes the gap where a local check passes and CI is the first
  thing to notice.
- **Confidence:** CONFIRMED — reproduced both the ComparisonError and the
  check's detection of it.
- **The general lesson**, which is worth more than this bug: *validate with the
  same parser as the consumer.* A permissive local check that disagrees with
  the strict remote one is worse than no local check, because it grants
  confidence it has not earned. ComparisonError is especially unforgiving here
  because it fails the ENTIRE Application and does so quietly — auto-sync keeps
  reporting the last good state, so a broken push looks exactly like a
  successful one.

## 2026-09-03 — Hermes could never reach Lidarr; the NetworkPolicy was declared on one side only

- **Symptom:** none visible. `hermes` reported Running 1/1 for seven days,
  ArgoCD showed Synced/Healthy, and nothing alerted. It simply never did the
  job it exists for.
- **Root cause:** `apps/hermes/networkpolicy.yaml` declares egress to
  `lidarr:8686`, with the comment "Lidarr's API - the whole point of running
  this." `apps/lidarr/networkpolicy.yaml` allowed ingress from `kube-system`,
  `lidarr` and `prowlarr` — never from `hermes`. A cross-namespace flow needs
  the rule in BOTH namespaces; one side alone reads correct in review and drops
  the traffic. Confirmed from inside the pod rather than inferred: a Python
  `connect()` to `lidarr.lidarr.svc.cluster.local:8686` returned
  `ConnectionRefusedError [Errno 111]` — the REJECT signature this log already
  documents, not the timeout a missing route would give.
- **Fix:** added a `hermes` namespaceSelector on port 8686 to lidarr's ingress.
- **Prevention:** **written as a check this time.**
  `scripts/ci/check-invariants.py` builds a graph of every NetworkPolicy's
  cross-namespace peers and fails when an egress rule naming a namespace has no
  matching ingress rule at the other end. This bug is what it found on its
  first run — the trap's fourth occurrence, after the remux outpost, octo's
  egress to `vpn:8888`, and the monitoring namespace's probes. The three
  previous preventions were all written as prose in this file, and prose
  protects only whoever happens to read it at the right moment.
- **Confidence:** CONFIRMED — reproduced the block from the hermes pod and the
  checker reports the pairing clean after the fix.
- **Worth noting:** this is the failure mode with no symptom at all. Every
  health signal was green for a week because nothing was crashing; the app was
  simply inert. That is the same class as the sync server that had never
  synced, and it is why the data-plane assertions in Tier 3 matter more than
  another uptime check.

## 2026-09-03 — The new restore drill restarted the apiserver twice, then failed 13 good backups

- **Symptom:** two separate faults from one new job. (1) While the first run of
  `restore-drill` was materialising the bitmagnet dump, the k3s apiserver
  refused connections on :6443 twice, ~20 s each time. (2) Once it completed,
  it reported 13 of 17 databases as FAILED.
- **Root cause:** two unrelated mistakes, both mine, both in the checker rather
  than in anything it was checking.
  (1) `bitmagnet.dump` is **1.31 GB** and expands to **~5.5 GB** restored. The
  node idles at **92 % of 13.8 GB**, so restoring it pushed memory hard enough
  to knock over the apiserver. Applications never went down — containerd keeps
  pods running across an apiserver restart, and `authentik` served 302 in
  0.46 s throughout — and k3s recovered unaided both times, but the drill was
  the trigger.
  (2) The FAILures were an artefact of counting. `pg_restore --list` emits a
  `TABLE` entry **and** a `TABLE DATA` entry per table, and the string
  `TABLE DATA` contains the substring `TABLE `, so `grep -cE "TABLE "` counted
  every table exactly twice. The tell was in the output and unmissable once
  looked at: TOCTBL was **exactly 2× TABLES on all 13 rows** — 414/207,
  260/130, 58/29. Nothing was wrong with any backup.
- **Fix:** the drill is now two-staged. Stage 1 streams every archive through
  `pg_restore -f -` and discards the output, which walks every data block and
  so proves the bytes are readable end to end while touching neither Postgres
  nor the disk. Stage 2 materialises into a scratch database only when the dump
  is under `MAX_RESTORE_BYTES` (300 MB) and the data volume has more than
  `MIN_FREE_MB` (12 GB) free. Counting is now by TOC *field* — `awk '$4=="TABLE"
  && $5!="DATA"'` — compared against `table_type='BASE TABLE'` so views cannot
  inflate the other side. Re-run clean: 17 checked, 16 fully restored, bitmagnet
  integrity-verified, **0 failures**, every TOCTBL equal to its TABLES.
- **Prevention:** a diagnostic that destabilises what it diagnoses is a net
  negative, and this log already carries three outages caused by probes and
  none prevented by them — this job came within one run of being the fourth.
  Any new unattended job that touches the database must state its worst-case
  disk and memory cost *before* it is scheduled, and cap it. Raise the 300 MB
  cap only after the headroom work in ADR-0005, not before.
  On counting: never `grep -c` a substring that is a prefix of a longer tag in
  the same output. This is the second double-count in two days — the artist
  census read 1752 instead of 879 by grepping `"artistName"` across nested
  objects. Both were caught by the ratio being suspiciously round; when a count
  is exactly 2× or 3× what it should be, suspect the counter before the data.
  A drill killed mid-run leaks its scratch database (`drill_bitmagnet`, 5.5 GB,
  dropped by hand) — the `drill_` prefix guard is what made that safe to clean
  up, and the leftover check now fails the run if any survive.

## 2026-09-03 — Authentik's My Applications page: duplicate tiles, dead entry, 9 missing icons

- **Symptom:** the application library read as a "battle zone" — the same
  service appearing twice, an entry for a decommissioned app, and blank tiles.
- **Root cause:** three separate things. (1) The apps that carry a *native*
  OIDC provider alongside an existing forward-auth app — `bookdl` beside
  `book-downloader`, `qui-oidc` beside `qui` — each had an `https://` launch
  URL, and Authentik shows every app whose launch URL starts with http(s). Both
  pairs point at one host, so each rendered two tiles for one service. The
  pairing itself is deliberate (forward-auth gates the edge, native OIDC gives
  the app an identity); only the second *tile* was wrong. (2) `jellyfin` still
  had an Application and OAuth2Provider after the app was decommissioned in
  eb910dc, with redirect URIs at a host that no longer resolves. (3) Nine apps
  had `meta_icon` empty.
- **Fix:** deleted the orphaned jellyfin Application and OAuth2Provider; set
  the two native-OIDC twins' launch URL to `blank://blank`, the documented way
  to keep an app usable while hiding its tile; filled icons from the
  `cdn.jsdelivr.net/gh/selfhst/icons` set already used by the other apps, after
  confirming each URL returns 200 rather than assuming the name.
- **Prevention:** whenever a service gets a native OIDC provider *in addition
  to* forward-auth, set the new Application's launch URL to `blank://blank` at
  creation — the tile is otherwise duplicated. Decommissioning an app means
  deleting its Authentik Application and provider too; the git manifests going
  away does not touch cluster state. Check an icon URL resolves before saving
  it: a 404 icon renders as a blank tile and looks identical to no icon.
  `remux` is still iconless — the selfhst set has no Remux icon and inventing
  one (Jellyfin's, say) would misrepresent a different product.

## 2026-09-03 — Ghost restarted every 6 minutes for 523 restarts; the probe followed a redirect into TLS

- **Symptom:** `ghost` reported Running 1/1 and served the edge fine, but had
  accumulated **523 restarts**, the newest minutes old. Events showed
  `Liveness probe failed: Get "https://10.42.0.176:2368/": http: server gave
  HTTP response to HTTPS client`. The container exited 0/`Completed` every
  ~360s — exactly `initialDelaySeconds 60 + periodSeconds 60 × failureThreshold
  5` — i.e. liveness SIGTERMed it and Ghost shut down cleanly.
- **Root cause:** *not* the kubelet, which is what the manifest's own comment
  had concluded. `url` is `https://blog.sandstorm.chat`, so Ghost 301s any
  request it believes arrived over plaintext, and it builds that redirect from
  the request's own host — `Location: https://127.0.0.1:2368/`, verified
  in-pod. The kubelet follows probe redirects, so the second hop TLS-handshakes
  against the plaintext port and fails. The first GET does leave as http, so
  **`scheme: HTTP` cannot fix this** — the live pod already carried
  `scheme: HTTP` (the API server defaults it) while failing every cycle.
- **Fix:** send `X-Forwarded-Proto: https` as a probe header
  (`apps/ghost/deployment.yaml`). Ghost then treats the request as already
  secure and returns 200 with no redirect. Verified in-pod: bare `GET /` → 301;
  same GET with the header → `200 OK`.
- **Prevention:** when a probe error names a scheme the spec did not ask for,
  check for a redirect before blaming the kubelet — `wget -S --spider` from
  inside the pod shows it in one command. Any app configured with an external
  https `url` (Ghost, and anything else that force-redirects) needs either this
  header or a probe path that does not redirect. The stale readiness-probe
  story in that manifest came from the same misdiagnosis; a readiness probe of
  this shape is safe to reinstate now that the redirect is understood.

## 2026-09-03 — pg_dump backups failed 3 runs running; the dump lost the kube-router race

- **Symptom:** `pgdump-backup` showed `FailureTarget/BackoffLimitExceeded` for
  its last three scheduled runs. The newest good restic snapshot was
  **27h stale** — the job that protects the Vaultwarden vault.
- **Root cause:** the same kube-router NetworkPolicy programming race already
  documented for Lidarr's maintenance CronJob (2026-08-29 entry below). The
  `dump` initContainer opens its `psql` connection on its first line of real
  work; until kube-router has programmed the per-pod policy chains (~1–2s),
  allowed egress is **REJECTed**, surfacing as `connection refused` rather than
  a timeout. Captured verbatim from a manual run's previous attempt:
  `psql: error: connection to server at "app-databases-rw..." (10.43.96.131),
  port 5432 failed: Connection refused`. With `backoffLimit: 2`, three lost
  races in a row fail the whole run.
- **Fix:** a `wait-for-postgres` initContainer that polls `pg_isready` (30
  attempts, 2s apart) ahead of `dump`, mirroring lidarr's `wait-for-lidarr`.
  Same image as the dump, so no extra pull. A manual run reproduced both the
  failure and the recovery and landed a fresh **1.17 GiB** snapshot.
- **Prevention:** any Job or CronJob whose first action is a network call needs
  a wait-init. This race has now bitten two of them; treat "connection refused
  from a just-started pod, where the NetworkPolicy clearly allows it" as this
  cause until proven otherwise. Worth auditing new CronJobs for it.
- **Confirmed unattended 2026-09-03:** the manual run only proved the fix under
  supervision. Two scheduled runs have now completed on their own — 06:40Z in
  4m37s and 12:40Z in 4m39s — writing all 18 dumps plus `globals.sql`. The
  three failed job records from before the fix were deleted, so the namespace
  no longer carries a permanently-firing `KubeJobFailed`. The prevention was
  applied a third time in `restore-drill-cronjob.yaml`, which is the audit this
  entry asked for.

## 2026-09-03 — Obsidian LiveSync was never actually initialised

- **Symptom:** the endpoint answered 401 (CouchDB auth working) and ArgoCD
  called it Healthy, so it looked deployed — but no vault had ever synced.
  `_all_dbs` returned only `["obsidiannotes"]`, and that database held
  `doc_count: 0`.
- **Root cause:** two directives missing from `livesync.ini`. (1) No
  `[couchdb] single_node = true`, which is what makes CouchDB 3.x create
  `_users`, `_replicator` and `_global_changes` on startup — without `_users`
  the server cannot authenticate a non-admin. (2) No `enable_cors`, so the
  `[cors]` block (origins, credentials) was **inert**: CouchDB 3.x reads
  `enable_cors` from `[chttpd]` — default.ini says these options "moved from
  [httpd]" — and the file's `[httpd]` section only governs the legacy
  127.0.0.1:**5986** interface, not the 5984 port Obsidian talks to. The
  effective config confirmed it: `[chttpd]` had no `enable_cors` key at all.
- **Fix:** added `single_node = true`, `[chttpd] enable_cors = true`, and
  explicit CORS `headers`/`methods` (CouchDB's default method list stops at
  GET/HEAD/POST; replication also issues PUT and DELETE).
- **Prevention:** "Ingress answers 401" only proves a listener is up. For a
  sync backend, check the data plane — `_all_dbs` for the system databases and
  the effective `_node/_local/_config` — before calling it deployed. Verify a
  section's keys landed where the running version reads them, not where an
  older docs page put them.
- **Second trap, worth its own line:** ArgoCD synced the corrected ConfigMap
  and reported Synced/Healthy while CouchDB carried on with the old settings —
  it only reads `local.d/*.ini` at startup, and nothing rolls the pod when a
  mounted ConfigMap changes. The fix needed an explicit
  `kubectl rollout restart deploy/obsidian`. After any change to
  `livesync-config`, restart the deployment or the change is live in git,
  live in the API, and inert in the process.
- **Verified after the fix:** `_all_dbs` → `["_replicator","_users",
  "obsidiannotes"]`; `[chttpd] enable_cors: "true"`; and a preflight
  `OPTIONS /obsidiannotes` with `Origin: app://obsidian.md` returns 204 with
  `Access-Control-Allow-Origin: app://obsidian.md` and
  `Allow-Methods: GET, PUT, POST, HEAD, DELETE`.

## 2026-08-29 — Wings image pulls tripped kubelet DiskPressure; CNPG primary evicted

- **Symptom:** while pre-pulling game-server Docker images on the node
  (Wings deploy, ADR-0006), `app-databases-1` went Pending and the Pelican
  panel's DB connections were refused. The node carried the
  `node.kubernetes.io/disk-pressure` taint; the kubelet log showed a full
  ephemeral-storage eviction pass (funkwhale, invidious, metallb-speaker and
  others evicted or denied admission).
- **Root cause:** the node rootfs hit 93% during the pulls. k3s's kubelet
  eviction-hard is nodefs/imagefs < 5% free (verified via configz), and at
  93% used the threshold crossed. The DiskPressure taint evicted the CNPG
  primary; with the taint set, the pod could not reschedule.
- **Fix:** freed space on the node — journal vacuum, `k3s crictl rmi --prune`
  (old funkwhale/loki layers), `apt-get clean`, `fstrim` (returned ~12 GB to
  the thin pool). At 12 GB free (19%) the taint cleared after kubelet's
  5-minute `EvictionPressureTransitionPeriod`, and the pod rescheduled on its
  own. No data lost; CNPG re-joined as primary.
- **Prevention:** the node disk governor (ADR-0006): keep the rootfs above
  10% free, check `df -h /` before any large pull, and keep the panel's node
  disk allocation capped (10240 MiB, 0% overallocate). The kubelet's real
  threshold is 5%, not the 10%/15% upstream defaults — k3s overrides it.

## 2026-08-29 — One-off pods mounting NFS exports vanish; do host-side surgery instead

- **Symptom:** four standalone diagnostic pods (restoring the Jellyfin admin
  password) each vanished within ~2 minutes of becoming Ready — across two
  namespaces, with and without resource guarantees, while a control canary
  with no volume mounts in the same namespace survived indefinitely. The
  slskd-rotation agent's temp pod in lidarr (no NFS mount) also survived a
  full session. Deleter unidentified: no events, no controller claims, no
  eviction records.
- **Pattern:** every vanished pod mounted an NFS-backed volume (the
  jellyfin-config PVC or a raw NFS export).
- **Fix:** one-off DB surgery runs on the NAS itself — the NFS exports are
  mounted locally (`/extra/nfs-csi/...`), and `doas python3` + sqlite3 edits
  the same files the pods were trying to reach. Worked first try once `doas`
  was used (unprivileged writes fail: the files are owned by uid 1000 and
  travis is not).
- **Prevention:** for maintenance on NFS-backed data, prefer host-side
  execution over diagnostic pods. The vanishing-pod anomaly stays open —
  the next sighting should capture `kubectl get pod -w` output plus events
  and a `ps` of the kubelet.

## 2026-08-29 — Manual CronJob run deleted itself in 2 seconds

- **Symptom:** `kubectl create job --from=cronjob/pgdump-backup` for a
  post-recovery backup check — the pod was created, started, and killed
  within 2 s, followed by `BackoffLimitExceeded` with no container error.
- **Root cause:** `--from=` jobs get an `ownerReference` to the CronJob.
  Under `concurrencyPolicy: Forbid` the CronJob controller treats such a
  job as unexpected (`Saw a job that the controller did not create or
  forgot`) and garbage-collects it.
- **Fix:** strip the ownerReference right after creating:
  `kubectl -n databases patch job <name> --type=json -p '[{"op":"remove","path":"/metadata/ownerReferences"}]'`.
- **Prevention:** the strip step is part of the manual-run procedure
  (documented on issue #1).

## 2026-08-29 — MinIO saw zero drives; every backup failed silently for ~20 h

- **Symptom:** CNPG WAL archiving refused (`SlowDownWrite`), pgdump CronJob
  failed 3× (restic → MinIO), `/minio/health/cluster` returned 503 while
  `live` and `ready` returned 200. Discovered indirectly while taking a
  pre-upgrade backup for Immich.
- **Root cause:** two defects stacked. (1) MinIO's data lived on the boot
  disk at `/tank/minio`, not on the pool — the tank datasets mount inside
  `/tank` and shadowed it after import. (2) The pool did not auto-import
  after the unclean reboot, MinIO started 39 s in, and when the pool was
  manually imported ~40 min later the mount shadowed MinIO's drive path:
  `drives-online: 0`, write and read quorum gone, no restart, no alert.
- **Fix:** data copied to the pool (`cp -a` of the shadowed dir, 1.9 G →
  912 M on-disk under zstd), MinIO restarted — health 200, WAL shipped
  within minutes. `minio.service` drop-in `RequiresMountsFor=/tank/minio`
  so it can never start before its volume; `zfs-load-key.service` (see the
  closet-move entry) so the pool self-imports.
- **Prevention:** boot-order drop-in + auto-key-load; backup-pipeline
  alerts and a Backups dashboard are tracked in the healing issue. The
  shadowed 1.9 G original on the boot disk stays until the post-reboot
  test passes, then gets deleted.

## 2026-08-29 — Lidarr maintenance CronJob died with `connection refused` every night

- **Symptom:** nightly job Failed; manual rerun died on its first API call:
  `ERROR fetching queue: [Errno 111] Connection refused`. Service, DNS,
  IPv6, auth, and the NetworkPolicy rules themselves all ruled out.
- **Root cause:** kube-router programs a new pod's egress iptables chains
  ~1–2 s after sandbox start. Until then, egress the policy *does* allow
  is REJECTed (RST → refused, not dropped). The script connected on its
  first line of work and lost the race every night.
- **Fix:** `wait-for-lidarr` initContainer that retries `/ping` (urllib,
  same image as the main container) before the script runs. Verified live:
  attempt 1 timed out in the window, attempt 2 connected.
- **Prevention:** any Job that connects immediately needs the same
  treatment. The mass-search Job already carried its own 60×5 s wait loop —
  copy that pattern or the initContainer one.

## 2026-08-29 — Navidrome showed `[Unknown Album]` / `[Unknown Artist]`

- **Symptom:** placeholder entries in the UI.
- **Root cause:** one untagged test file (`_probe/Album/track.mp3`) entered
  the library on 2026-08-26 and was later deleted; Navidrome's default
  `Scanner.PurgeMissing=never` keeps records for deleted files — and their
  placeholder album/artist rows render — forever. Incremental scans never
  revisit deleted folders, so even a schedule of 1 h did not clean it.
- **Fix:** `ND_SCANNER_PURGEMISSING=full` + one `navidrome scan --full`;
  scanner purged 31 missing rows, placeholders gone.
- **Prevention:** the env setting; full scans now self-clean. (The 8
  remaining files matching "probe" are Sun Ra — a real album.)

## 2026-08-29 — Rotating Prowlarr's API key broke every downstream *arr

- **Symptom:** Lidarr health: most indexers "unavailable due to failures",
  HTTP 401 against the Prowlarr URL.
- **Root cause:** Prowlarr stamps its own API key into every synced torznab
  indexer (Lidarr, Readarr). Rotating the upstream key orphaned all synced
  copies until a re-sync.
- **Fix:** forced `POST /api/v1/command {"name":"ApplicationIndexerSync",
  "forceSync":true}`. Applies to ANY new or re-keyed indexer: adding
  bitmagnet needed the same forced sync before Lidarr saw it.
- **Prevention:** the sync is the checklist item, not an afterthought.

## 2026-08-28 — Closet move: pool not imported, NFS stale, 19 pods stuck

- **Symptom:** after an unclean shutdown everything behind NFS hung in
  ContainerCreating with `mount.nfs: No such file or directory`; MinIO and
  the backup pipeline broke (see the top entry).
- **Root cause:** the tank pool's datasets are encrypted and nothing
  auto-imported, auto-key-loaded, or auto-mounted on boot; NFS needed
  `exportfs -ra` after the mounts came back.
- **Fix (manual, now automated):** `zpool import tank`, `zfs load-key tank`,
  `zfs mount -a`, `exportfs -ra`. `zfs-load-key.service` now runs
  `load-key -a` + `mount -a` between import and mount at every boot, and
  nfs-server orders after it.
- **Prevention:** still needs one controlled reboot to prove the chain
  end-to-end — tracked in the healing issue. Also found late: child
  dataset `tank/appdata/personal` stayed unmounted because `load-key tank`
  loads only the parent's key; `load-key -a` covers children.

## 2026-08-26 — Services "randomly" unreachable: duplicate ARP claim on .240

- **Symptom:** all twelve published services flapping; failing requests
  never reached the cluster's Traefik log; TLS fingerprint sometimes wrong.
- **Root cause:** a Raspberry Pi answered ARP for 192.168.1.240 (the
  MetalLB address) about 1 ms behind the cluster. `ip neigh` showed one
  clean MAC because it displays only the cached winner.
- **Fix:** powered the Pi off; verified one ARP responder across repeated
  probes.
- **Prevention:** MetalLB's pool (.240–.250) is reserved — nothing else may
  hold those addresses. To diagnose a repeat: capture the wire
  (`tcpdump`), never trust the neighbor cache.

## Recurring class — bare short hostnames in *arr and plugin configs

- **Symptom:** indexer/download-client failures that look like auth or
  network problems (`http://gluetun:50393`, `http://prowlarr:9696`,
  `http://flaresolverr:8191` — three separate instances in one day).
- **Root cause:** short names do not resolve across namespaces; only
  full `service.namespace.svc.cluster.local` names do.
- **Fix:** repoint to FQDNs; Lidarr validates on save.
- **Prevention:** any new cross-namespace URL gets the FQDN, always.

## Recurring class — over-tight readiness probes empty a Service

- **Symptom:** an endpoint that takes ~5 s (`/ping` on a 3.6 GB SQLite
  Lidarr) behind `timeoutSeconds: 1` marked the pod NotReady 119 times in
  53 minutes, emptied endpoints, and looked exactly like a networking
  fault for hours.
- **Fix:** generous timings, verified against the real endpoint with
  `kubectl exec` + curl before commit.
- **Prevention:** repo convention — new probes get measured, not guessed.

## 2026-08-29 — "Duplicate" Authentik providers that were not there

- **Symptom:** analysis reported six forward-auth providers existing twice;
  a handoff note claimed qui had a duplicate OIDC entry to remove.
- **Root cause:** a query bug, not reality: `ProxyProvider` subclasses
  `OAuth2Provider`, so unioning both querysets double-counts every proxy
  provider (25 rows, 17 distinct). qui's two entries are two different,
  live providers (forward-auth + native OIDC) exactly as its manifest
  documents.
- **Fix:** none needed — deleting the "duplicates" would have broken live
  SSO. The evidence gate (identical pks) stopped it.
- **Prevention:** when a parent/child ORM hierarchy exists, dedupe by pk
  before believing a count.

## 2026-08-31 — kubelet probes ghost's readiness with https despite an HTTP spec

- **Symptom:** ghost sat 0/1 Ready=False for 25h+; every readiness event read
  `Get "https://10.42.x.x:2368/": http: server gave HTTP response to HTTPS
  client` — while the pod spec said `scheme: HTTP` (the default), the
  kustomization has no patches, the live deployment matched git, and the
  liveness probe of the exact same shape succeeded as http every 60s
  (0 restarts in 25h). Reproduced on a brand-new pod (fresh IP, same event)
  to rule out stale state.
- **Root cause:** not fully pinned — the kubelet constructs an https probe
  for readiness only. Node runs k3s v1.31.5 on Debian 13; no manifest-level
  explanation exists.
- **Fix:** dropped the readiness probe, kept liveness (same call as the
  funkwhale worker/beat and the seedboxapi lesson: a probe that empties the
  Service for nothing is worse than no probe). Ghost either serves or the
  container dies and liveness restarts it.
- **Prevention:** when a probe misbehaves at the kubelet level, verify the
  pod spec, the rendered manifest, AND a fresh pod before trusting the
  event's story — then bias toward removing the probe over keeping it.

## 2026-08-31 — k8s `command:` replaces the image ENTRYPOINT (funkwhale api)

- **Symptom:** funkwhale api CrashLoopBackOff with gunicorn's
  `Error: No application module specified.` while worker and beat (same
  image) ran fine. The manifest comment claimed the image entrypoint
  dispatches on `command: ["gunicorn"]`.
- **Root cause:** Docker mental-model trap. In Kubernetes, `command` IS the
  new ENTRYPOINT — it is not an argument handed to the image's entrypoint.
  `command: ["gunicorn"]` therefore ran bare gunicorn with no WSGI module.
  worker/beat only worked because their `command` replaced the entrypoint
  with celery directly, which needs no dispatch.
- **Fix:** `command: ["/entrypoint.sh", "gunicorn"]` — invoke the image's
  own entrypoint explicitly; its gunicorn case execs
  `gunicorn config.asgi:application --worker-class
  uvicorn.workers.UvicornWorker --bind 0.0.0.0:${FUNKWHALE_API_PORT}`
  (verified by cat-ing the script out of the live worker container, same
  image digest). Same incident window: gluetun's resolv.conf rewrite broke
  cluster DNS for the pod (worker/beat could not resolve
  redis-master.redis.svc.cluster.local) — fixed with DNS_KEEP_NAMESERVER=on,
  same as remux.
- **Prevention:** `command` replaces ENTRYPOINT, `args` replaces CMD —
  always. To pass a subcommand THROUGH an image entrypoint, include the
  entrypoint path in `command`.

## 2026-08-31 — disk-pressure churn loop: prune-then-repull feeds itself

- **Symptom:** the fourth ephemeral-storage eviction loop of the day. Each
  loop evicted authentik (SSO down cluster-wide), argocd-repo-server (no
  app could sync) and whatever else was running, and piled hundreds of
  Evicted pod records.
- **Root cause:** the CT 200 disk (63G) sits permanently at the kubelet's
  15% imagefs threshold (9.45G free); containerd holds 41.7G (27G
  snapshots + 9G content) and k3s local-path PVCs another 6.3G. Made
  worse by an operator error: `crictl rmi --prune` deletes images that
  PENDING pods still need, so each scheduling retry re-pulled ~1.5G and
  re-crossed the threshold. Prune only when nothing is Pending.
- **Fix (immediate):** sweep Failed pods, remove Exited containers
  (`crictl ps -aq --state Exited | xargs crictl rm`) before pruning,
  pause funkwhale at replicas: 0 until the capacity decision lands.
- **Prevention / decision:** tracked in issue #4 - the host thin pool is
  also at 92.78%, so this is a storage architecture decision, not a
  cleanup job.

## 2026-08-31 — node memory exhaustion: swap thrash → API 503s cluster-wide

- **Symptom:** kubectl returned ServiceUnavailable (503) on every read; etcd
  transactions took up to 77 seconds (warn logs: "apply request took too
  long"); kubelet proxy calls 502'd; probe timeouts across the cluster.
- **Root cause:** the 13.8GB node at 13GB used with an Immich video
  transcode (435% CPU, 1GB RSS) on top of the post-restart task backlog -
  and a **512MB swap limit** (the Proxmox LXC default) that hit 99.9%.
  Swap thrash turned memory pressure into a control-plane lockup.
- **Fix:** dropped the page cache (`echo 3 > /proc/sys/vm/drop_caches`,
  +1.6GB), reniced the ffmpeg transcode to 19 (Immich re-runs the job
  cleanly later), and raised the CT swap limit to 4G
  (`pct set 200 --swap 4096` - the host had 6.6G of its 8G swap unused).
  The API recovered within a minute.
- **Prevention:** the swap limit persists in the CT config; the
  image-prune timer guards disk. Memory remains the node's tightest
  resource (ADR-0005) - adding RAM or moving workloads is the structural
  fix.

## 2026-08-31 — the ServerSideDiff bug is a class, not an app

- **Symptom:** after the ghost fix, nfs-csi hit the identical
  ComparisonError ('element 0 omits key field name') the moment its helm
  bump synced, pinning the app at Unknown and nfsplugin at v4.9.0.
- **Root cause:** the same ArgoCD server-side-diff implementation bug; the
  appset's compare-options list is the mitigation point.
- **Fix:** added nfs-csi to the list and re-applied the ApplicationSet
  directly. For future fixers: the bootstrap script's app-project.yaml
  openapi-validation failure is cosmetic (tunnel flap) - the
  ApplicationSet applies first and that is the file that matters.
- **Prevention:** any app that hits 'omits key field name' gets added to
  the list; the list is the documented workaround, not a one-off.

## 2026-08-31 — metallb 0.16.1: edge down, rolled back to 0.14.9

- **Symptom:** the moment PR #13 (chart 0.14.9 → 0.16.1) synced, the
  controller AND speaker entered CrashLoopBackOff, the speaker stopped
  announcing 192.168.1.240, and every published service went dark
  (all edge curls → 000, the LB IP unpingable).
- **Root cause:** two stacked errors. (1) the known server-side-diff
  ComparisonError (fixed by adding metallb to the appset's
  ServerSideDiff=false list). (2) beneath it, the sync's rbacReconcile
  failed with `namespaces "metallb" not found` - the 0.16.1 chart renders
  ClusterRoleBinding subjects referencing a namespace `metallb` (release
  name) that does not exist in this cluster (only `metallb-system`).
  A k3s restart did not clear either state; the kubelet's CSI registration
  loss for nfs.csi.k8s.io and csi.juicefs.com in the same window is
  likely related to the same restart-time degradation.
- **Fix:** `kubectl -n metallb-system rollout undo` both controller and
  speaker (instant restore from the previous 0.14.9 ReplicaSets), then
  the git rollback commit so ArgoCD converges to the same state. The
  `frrk8s.enabled: false` values fix stays in git for the eventual retry.
- **Prevention:** a 0.16.x retry requires solving the rbacReconcile
  namespace propagation first (namespaceOverride in values, or render the
  chart locally with kustomize build --enable-helm and diff the subjects
  before ArgoCD touches it). The edge MUST be verified within 3 minutes
  of any metallb change - the rollback trigger that was set up for this
  merge is the template for future ones.

## 2026-08-31 — ganesha.log 26GB + containerd store 64.5GB: disk 100%, recovered by cache reset

- **Symptom:** the API refused connections (the edge dark, every curl 000);
  k3s in an activation loop dying with `mkdir etcd-tmp: read-only file
  system`; the root fs in ext4 emergency_ro.
- **Root cause:** TWO unbounded consumers filled the 84G disk: (1)
  /var/log/ganesha/ganesha.log grew to 26GB (nfs-ganesha runs IN the CT
  serving the cluster's NFS PVCs and logs every operation; logrotate had
  no ganesha config), and (2) the containerd store bloated to 64.5GB
  (the day's eviction/pull-storm churn - every prune was offset by
  rescheduling pods re-pulling). Beneath both: the thin pool hit 100%,
  which force-remounted the CT root read-only.
- **Fix:** truncated ganesha.log (+26GB instantly), then the decisive
  reset: CT stop → e2fsck -f → host-side rm -rf of
  /var/lib/rancher/k3s/agent/containerd (etcd, PVC data and configs
  untouched) → CT start → k3s re-initialized containerd empty and
  re-pulled everything onto a disk with 45-64G free.
- **Prevention:** /etc/logrotate.d/ganesha installed (500M cap, 3
  rotations, copytruncate); the image-prune timer guards the fs floor.
  The structural issue stands: the thin pool hosts this CT AND vm-2120
  (100G disk, ~66G written) - vm-2120 is the largest reclaimable block
  if abandoned (owner decision).

## 2026-08-31 — metallb 0.16.1 retry SUCCEEDED (the namespace fix)

- The retry after the rollback: created the `metallb` namespace
  out-of-band (kustomize's namespace transformer ID-conflicts an in-git
  Namespace resource with the real metallb-system one - the namespace
  is a hand-applied object, documented here), kept
  `frrk8s.enabled: false`, bumped to 0.16.1 - rbacReconcile passed,
  controller and speaker came up 1/1 on 0.16.1, the edge verified
  (302 through traefik). The metallb-ns.yaml file was removed from
  git; the namespace must be recreated manually after any cluster
  rebuild (noted in docs/SESSION-HANDOFF.md).

## 2026-09-01 — removing a sidecar silently emptied a Service's endpoints (named-port contract)

- **Symptom:** qui could not reach qbittorrent (connection refused via the
  Service IP); the qbittorrent pod was 3/3 Running+Ready with a matching
  Service selector, yet the Endpoints object was empty - and stayed empty
  through a k3s restart and an Endpoints deletion.
- **Root cause:** the Service's targetPort was the NAMED port `qbit-http`,
  which only the removed gluetun sidecar had declared. The qbittorrent
  container (which actually serves 8080) declared NO ports. The endpoints
  controller silently produces empty endpoints when a named targetPort
  matches no container port - no error, no event, nothing.
- **Fix:** declared `ports: [{name: qbit-http, containerPort: 8080}]` on
  the qbittorrent container (commit e36c66a). Endpoints populated
  (10.42.0.198:8080), qui connected, HTTP 200 from the WebUI.
- **Prevention:** when removing a sidecar, audit every Service whose
  targetPort is a NAMED port - the port name may live on the sidecar,
  not the main container. A named targetPort with empty endpoints and a
  Ready, label-matched pod = check the container port declarations first.
  Side note: the slskd-config-render init takes ~45 min per restart
  (chown -R over NFS on an already-owned tree) - an ownership check
  before recursing would cut pod-start time dramatically.

---

## 2026-09-05 — Four things that were configured, healthy, and doing nothing

Grouped because they are the same failure, four times: a component present and
reporting fine while delivering nothing. That shape is now most of this file.

### Alertmanager's `smart-email` receiver had no configs
**Symptom:** none. That is the entry.
**Found by:** reading the live generated config rather than the source, while
adding an ntfy path to it.
```
receivers: [ null -> nothing, smart-email -> nothing, heartbeat-ntfy -> ok ]
```
All seven "smart" routes — failing disks, disk temperature, degraded array,
node unreachable, filesystem filling, backup chain, MinIO — resolved to a
receiver declared as `- name: "smart-email"` with nothing under it.
Alertmanager accepts that and delivers nowhere.
**Lesson:** the routing inversion was verified by reading the routes. Nobody
checked that the receiver they pointed at could send. *A route is only as real
as its receiver.*

### slskd's proxy env vars were ignored, so Soulseek never once connected
**Symptom:** `Failed to connect to 208.76.170.59:2271: Connection refused`,
124 consecutive times, and every Octo search returning "currently:
Disconnected".
**Cause:** `SLSKD_SLSK_PROXY` / `_ADDRESS` / `_PORT` are silently ignored —
the same nested-path env-mapping trap already documented in this repo for
slskd's API key. So slskd dialled the Soulseek server *directly*, and the
namespace policy rejected it. kube-router REJECTs rather than drops, so a
policy denial reads as `Connection refused` **against the destination
address**, which is indistinguishable from the far end being down.
**Compounding:** the port was 8388 (Shadowsocks), which cannot answer a SOCKS5
greeting, so it would not have worked even had the env vars been read.
**Fix:** `soulseek.connection.proxy` in `slskd.yml`, port 1080.
**Lesson:** when an error names the *final* destination rather than the proxy,
the client is not using the proxy. That one line distinguishes "proxy broken"
from "proxy not configured" and is worth reading for every time.

### AIOStreams had proxy variables it structurally could not use
**Symptom:** `Failed to fetch manifest for Torrentio p2p: fetch failed`, and
a long-running `ECONNREFUSED 140.82.114.3:443 (github.com)` loop.
**Cause:** `HTTP_PROXY`/`HTTPS_PROXY` were set, but AIOStreams is Node and
its calls go through undici's `fetch()`, which does not read them — Node has
no implicit proxy support. Every request went direct; the killswitch denied it.
The previous comment in the manifest blamed "the app bypassing its own proxy
configuration". It had never been given one it could use.
**Fix:** `ADDON_PROXY` + `ADDON_PROXY_CONFIG`, which install an undici
ProxyAgent. Also `BASE_URL`, which was `http://localhost:3000` — not cosmetic,
since every URL it generated for remux resolved to remux's own pod.
**Lesson:** `HTTP_PROXY` is a convention, not a guarantee. Per-runtime: Go
honours it, .NET honours it, Node does not.

### ntfy died on a package upgrade and stayed dead for three hours
**Symptom:** `FATAL unable to open database file: permission denied`, five
restarts, then systemd's start limit — and silence, which is what a healthy
day also looks like.
**Cause:** the upgrade changed the packaged service user from `ntfy` (987) to
`_ntfy` (986). `/var/cache/ntfy` was still owned by the old account at 0700.
**Fix:** chown, plus a `CacheDirectory=` drop-in so systemd re-chowns to
whatever `User=` currently is on every start.
**Lesson:** the notification path needs its own liveness check. It failed in
the same window it was being extended, and only got noticed because it was
being extended.

### Also, not a silent failure but the same family
ArgoCD waits for a sync wave to report healthy, and a running Job never does.
The two lidarr mass-search Jobs run for days, so the whole `lidarr` Application
parked at `waiting for healthy state of batch/Job/lidarr-mass-search-a` and a
NetworkPolicy change would not apply. Moved to a later sync wave.

---

## 2026-09-04 — "Immich ML still isn't connected" — it is; the backlog is not

Reported as a broken connection. It is not one, and the distinction changes
what to do about it.

**Evidence, from the database rather than from a health check:**

```
asset                        9676
smart_search (CLIP)            72
asset_face                     13
person                          0

oldest asset WITH embedding      2026-09-04 18:02
newest asset WITHOUT embedding   2026-09-02 01:25
assets created since 2026-09-03    72
  of those, with an embedding      72     <-- 100%
```

Every asset added since the NetworkPolicy fix has an embedding. Not one added
before it does. So machine learning is wired correctly and is processing new
uploads; what is missing is the 9,604 photos imported while the namespace was
denying its own pods. **Immich never re-queues past assets** - Smart Search and
Face Detection have to be run for "Missing" from the Jobs page.

`machineLearning: {}` in the config file is fine, verified empirically rather
than assumed: the empty object inherits the defaults, whose URL
(`http://immich-machine-learning:3003`) happens to be exactly this Service's
name in this namespace.

**Do not run that backlog yet.** See below.

### The apiserver died in the middle of investigating it

Every `kubectl exec` and `kubectl logs` started failing mid-session, first as
`proxy error ... dialing 192.168.1.172:10250, code 502`, then as
`pod does not exist` for a pod `get pods` was still listing, then finally
`connection refused` on 6443. That last one is the honest signal: k3s had
restarted. It came back on its own in about 30 seconds.

```
NRestarts=9        ActiveEnterTimestamp=Fri 2026-09-04 18:09:25 UTC
Mem: 13824 total   12536 used   108 free   1322 swap used
```

**90.7% with 108 MB free and swapping.** ADR-0007's tripwire is 85%. The
biggest single consumer is Lidarr at 1.58 GB - the mass search, with ~100 hours
still to run - followed by the Immich ML model at ~1.0 GB resident even while
idle, Prometheus at 659 MB, and the two Immich processes at ~1.0 GB combined.

So the Immich backlog is 9,600 CLIP embeddings and face passes on a node that
is already restarting its control plane under the load it has. It would be one
of the heaviest things this cluster can be asked to do, and it should wait for
the mass search to finish - or for headroom, which is still decision #1.

**The lesson worth keeping:** "is it connected" and "has it done the work" are
different questions, and only the second one is answerable from the data. A
health check would have said Immich ML was fine, and it would have been right.

---

## 2026-09-04 (evening) — the Immich migration, and three things it exposed

### The migration itself
262 GB of originals plus 71 GB of encoded video, checksum-verified with **0
mismatches**, and a 2026-08-21 database restored with **0 errors**. Recovered
691 assets, 28 locked, 6 hidden, 5 albums and 273 people that a previous
"restore" had silently dropped.

**The finding that mattered most was one I nearly missed.** The restored
database already contained 10,318 CLIP embeddings, 47,082 OCR rows and 10,273
face-recognised assets. The "9,604-photo ML backlog" diagnosed earlier that day
was never a backlog in the library - it was an artefact of the broken restore.
Running it would have been hours of CLIP inference on a node that cannot afford
minutes of it, to recompute work that already existed. *Check whether the work
has already been done before scheduling it again.*

### A 1-second probe timeout is a load test, not a health check
The new Immich pod logged "Immich Server is listening on 2283" and "Machine
learning server became healthy", answered `/api/server/ping` with 200 over a
port-forward, and sat **0/1 for fifteen minutes**. The chart's probes use
`timeoutSeconds: 1`; under memory pressure three consecutive scheduling delays
marked it NotReady, so the rolling update never completed - which kept BOTH
ReplicaSets running, cost another ~500 MB, and worsened the pressure that
caused it. A probe that fails under load on the app it protects is a feedback
loop. Now 5s.

### Streaming a 500 MB restore through the apiserver is not a plan
The first restore attempt piped `zcat | kubectl exec psql` and died partway with
`websocket: close 1006`. The fix was to copy the 67 MB *compressed* dump into
the pod (checksum-verified, six attempts before one survived), then run the
restore **detached inside the pod** with `setsid nohup`. It finished in 70
seconds with zero errors. On an unstable control plane, move the small file and
run the big job locally - never stream the big job through the control plane.

### And on the NAS, two stacks nobody was watching
`immich_postgres` at **8,197 restarts** and `immich_server` at 7,952, pointed at
a path that stopped being a mountpoint on 2026-08-28 - and dangerous, because
they aimed at the exact data being migrated. Blinko was worse: its Postgres
container had been deleted, its healthcheck only fetched `/` so it reported
"healthy" for weeks, and **71 notes** sat in an orphaned data directory nothing
read, backed up or alerted on. Both are why ADR-0008 now exists.

### The cluster was down for 3h37m and every watcher was inside it

**Symptom:** owner opened a laptop at 22:05 to a dead cluster and said "the
whole cluster is down for whatever reason, THIS CANNOT HAPPEN AGAIN."

**Diagnosis.** pve (the Proxmox host, `192.168.1.153`) powered off at
**18:39:30**. From `awesomemediaserver`, which is on the cluster's own L2
segment, `.153` resolves `INCOMPLETE` — no ARP reply — so the NIC is dead and
the box is off or hung, not merely unroutable. LXC 200 and therefore k3s,
ArgoCD, all ~35 apps and the Wings game daemon went with it.

Probing from the laptop was worthless and nearly misleading: it sits on
travisbackupserver's **separate** `192.168.1.0/24`, where `.153` is a different
machine whose MAC (`60:69:44:...`) is not pve's (`b0:7b:25:...`, a Dell OUI).
Only a host on the cluster's segment can answer this question.

**Why nobody was told — three faults, compounding:**

1. **Every in-band watcher shares a fate with pve.** Prometheus and Alertmanager
   run in LXC 200; the ntfy relay `:9098` and beat receiver `:9099` run on pve.
   The dead man's switch is the worst offender because it looks like the control
   that covers exactly this — but `homelab-beat-check.timer` runs *on pve*, so
   pve's own death is the one failure it structurally cannot report. The normal
   alert path is `cluster → relay on pve → tailscale → ntfy`: **every alert
   about pve had to be forwarded by pve.**
2. **The one watcher that did see it spoke once.** `homelab-edge-probe` on
   travisbackupserver notified on `state != prev`, so it sent a single urgent
   push at 18:39 and then went quiet for 3h37m while faithfully logging
   `edge: FAIL` every 5 minutes to a journal nobody reads.
3. **That push was the fifth identical-looking message of the day.** The same
   `HOMELAB EDGE UNREACHABLE` title had fired and self-recovered at 14:53,
   15:13, 15:33 and 17:14, alongside ~14 flapping `TempNasDiskHigh` alerts,
   several delivered in triplicate. The real alert was indistinguishable from
   the noise that preceded it.

This is the same shape as the `smart-email` receiver and slskd's ignored env
vars: **a control that is present, configured, and reporting healthy while
delivering nothing.** SESSION-HANDOFF had already named "pve itself dying,
power cut" as the uncovered case. It was documented and not closed.

**Fix.**
- New `homelab-external-watchdog` on **awesomemediaserver** — different machine,
  different PSU, on the cluster's segment, and reaching ntfy over Tailscale
  *without* pve relaying. Probes pve by ICMP and k3s `:6443` by TCP every 60s,
  3 strikes before alerting, re-nags every 30 min, fires WoL while down, one
  quiet daily heartbeat so its own silence is noticeable.
- `homelab-edge-probe` re-nags every 30 min instead of once, using `edge.state`'s
  mtime as the outage start.

**Verified live against the real outage:** `DOWN: Proxmox host` and
`DOWN: k3s API` at 22:16, then `STILL DOWN: homelab edge (223m)` — 223 minutes
matching the 18:39 start exactly.

**Not fixed, needs hands on the machine:** the host is a Dell Vostro, so there
is **no IPMI**, it ignored ~25 WoL packets from its own segment, and a full LAN
sweep found no smart plug. Recovery required a physical power button press.
See `docs/recovery/cluster-down.md` for the BIOS settings and the one purchase
that would make this remotely recoverable.

### Signing in with Authentik silently created a second, empty Immich account

Immich's OAuth is `autoRegister: true`, and it matches an incoming login to an
existing account by **email**. The Authentik identity is `travis@sandstorm.chat`;
the Immich account holding the library was created with `travis.fiorito@tuta.com`.
No match, so the first Authentik sign-in did the only other thing it could —
provisioned a brand-new account.

| account | OAuth bound | admin | assets |
|---|---|---|---|
| `travis.fiorito@tuta.com` | no | yes | **10,367** |
| `travis@sandstorm.chat` (created 2026-09-05 17:58 UTC) | **yes** | no | **0** |

The library was never damaged or lost — the login just landed somewhere else.
Fixed by moving the OAuth binding onto the account that owns the photos, rather
than reassigning 10,367 rows: on-disk paths are keyed `upload/<ownerId>/…`, so
changing `ownerId` would have orphaned every file.

This is the same shape as the outage two entries up: **a control that is
present, configured, and reporting healthy while delivering nothing.** SSO was
"working" the whole time. It authenticated correctly, issued a valid session,
and showed an empty library — and an empty library is indistinguishable from
data loss at a glance. The failure wasn't in the auth path; it was in the
assumption that one person's two email addresses describe one identity.

Worth doing: set `autoRegister: false` in Immich's OAuth settings. With it off,
an unmatched login fails loudly instead of quietly inventing an account.

### `kubectl rollout restart` took the Pelican panel down under ArgoCD

Restarting an ArgoCD-managed Deployment with `selfHeal: true` is not a safe
no-op. `rollout restart` works by stamping a
`kubectl.kubernetes.io/restartedAt` annotation on the pod template, which
creates a new ReplicaSet. ArgoCD sees that annotation as drift from git and
strips it — orphaning the ReplicaSet it just caused.

The Deployment was then left in a state neither side would resolve:

```
spec.replicas = 1
pelican-54f9bcc485   0 desired
pelican-5c75cdd6     0 desired
pelican-68d4bc8fbc   0 desired
Available=False  MinimumReplicasUnavailable
```

Desired one pod, every ReplicaSet scaled to zero, nothing scheduling. The panel
served **503** until an explicit ArgoCD sync recreated a pod.

Restart such a Deployment by **deleting the pod** or syncing the app — never by
annotating the template that git owns.

The same session's Pelican work is the reason this matters twice over: plugins
install into `/var/www/html/plugins`, which is image filesystem. The PVC already
carried a `plugins/` directory, but it was never mounted where the panel reads
from. Every install would have disappeared on the next restart *while the panel
went on listing the plugins as enabled* — the same shape as the qBittorrent
category, the empty Immich library, and the watchers that were configured,
healthy, and reporting nothing. **Verify a thing survives the restart, not just
that it works once.**

### Two controllers fought over one image digest, and a torrent client paid for it

qBittorrent could not stay up. Every ~2.5 minutes the pod was replaced, and
because it takes about three minutes to load 2,228 torrents before it binds
`:8080`, it was killed before it ever finished starting. qui could never
connect, and Baldur's Gate re-checked from scratch on every cycle.

Nothing looked wrong. `restarts=0` on every pod, so no container was crashing.
No probes at all. No `activeDeadlineSeconds`. No evictions, no
Memory/Disk/PIDPressure. ArgoCD reported `Synced` with zero OutOfSync resources
and logged `Skipping auto-sync: application status is Synced`. Disabling
auto-sync on the app entirely did not stop it.

The only signal was the Deployment's `generation`: **59 in the afternoon, over
300 by night** — roughly one change a minute, while the ReplicaSet hash stayed
the same and a before/after diff showed *no* net change.

That last part was the tell. Generation only moves on a spec change, so a bump
with no net difference means something changed a field and something else
changed it back. Sampling the object every two seconds caught it:

```
gen 310 -> 311  image: qmcgaw/gluetun:v3.41.3@sha256:fa19cc...  ->  qmcgaw/gluetun:v3.41.3
gen 311 -> 312  image: qmcgaw/gluetun:v3.41.3                   ->  qmcgaw/gluetun:v3.41.3@sha256:fa19cc...
gen 312 -> 313  (strips it again)
gen 313 -> 314  (restores it again)
```

`argocd-image-updater` was rewriting gluetun's digest-pinned reference down to a
bare tag; ArgoCD restored the pin from git; repeat forever. Each flip changed
the pod template, and a changed pod template means a new pod.

Neither controller was misbehaving. Both were doing their job. The bug was that
they had been given contradictory instructions about the same field, and
**neither one reports a conflict** — image-updater logs a cheerful "Successfully
updated image", ArgoCD reports `Synced`. Both were telling the truth about
themselves and nothing was telling the truth about the system.

It had been latent for as long as the `gluetun` entry existed under the
`downloads` application. It only began firing when gluetun moved out of
`apps/vpn` and into the qBittorrent pod, so an unrelated change lit a fuse that
had been sitting there.

**The lesson, and it is the same one as the rest of this log:** when everything
reports healthy and something is still broken, stop reading status and start
watching a number change over time. `generation` climbing with no diff is a
fingerprint for two controllers fighting, and nothing else produces it.

Fixed by removing gluetun from `apps/image-updater/imageupdaters.yaml` — it is
pinned by digest deliberately, because v3.40.0 aborts at startup on this LXC's
IPv6 link-local address. An image it must never auto-update should not be listed
for auto-update. Pod then survived eight minutes with `generation` frozen.

### One log file took the cluster's storage down, and logrotate was working fine

Pods were being evicted every few minutes. The kubelet said so plainly once
someone read a *failed* pod rather than a running one:

```
phase=Failed reason=Evicted
msg=Pod was rejected: The node had condition: [DiskPressure]
```

The node's root filesystem was full. `/var/log` was **44 GB**, and effectively
all of it was one file: `/var/log/ganesha/ganesha.log`, at **43.6 GB**. Every
line was identical:

```
svc_dg_rendezvous: Bad message sa_family is 0xffff
```

nfs-ganesha's **UDP** RPC listener had received a malformed datagram and was
spinning on it. Measured growth: **~13 MB/s** — 854 MB to 986 MB in ten
seconds. That is 46 GB an hour, so the disk went from healthy to full inside a
single evening.

The trap: a logrotate rule for this exact file already existed (`size 500M`,
`rotate 3`, `copytruncate`), logrotate **was** enabled, and it **had** run that
morning at 00:04. None of that helps. `size` is only evaluated when logrotate
runs, and it runs daily. A daily job cannot contain a 13 MB/s writer — by the
time it next looked, 40+ GB had already landed.

Fixed with `Enable_UDP = false` in `/etc/ganesha/ganesha.conf`. Every export
there is already `Transports = TCP` and NFSv4 is TCP-only, so nothing needed the
datagram listener at all — and this ganesha has zero connected clients, because
the cluster's actual NFS comes from the NAS. Growth went from 13 MB/s to **0
bytes in 15 seconds**.

**The lesson:** "log rotation is configured" is not the same as "logs are
bounded". Rotation is a scheduled job; a runaway writer is a rate. When the rate
beats the schedule, the config is decoration. If a service can log unbounded,
either cap it at the source or rotate on a timer that matches how fast it can
write — and treat a service that logs the *same line* forever as a fault to fix,
not a volume to manage.

### Port forwarding was correct at every layer and still did nothing

qBittorrent reported connection status `firewalled` — no incoming peers, ever.
Every layer checked out:

- AirVPN forwards port 6877 for the account
- gluetun opens it: `-A INPUT -i tun0 -p tcp --dport 6877 -j ACCEPT`
- qBittorrent is configured for it: `Session\Port=6877`
- `Connection\UPnP=false`, correctly, since the forward comes from the VPN

Four layers agreeing, and inbound was still impossible. The listener sockets
showed why:

```
tcp ::1:6877                       LISTEN
tcp fe80::7c41:5ff:fe21:ddfd:6877  LISTEN
```

IPv6 loopback and link-local. With no `Session\Interface` set, qBittorrent had
chosen its own bind addresses, and neither is reachable from anywhere. AirVPN
was faithfully forwarding a port to a socket that could not be dialled.

Outbound was unaffected, which is exactly why it looked fine — downloads ran at
3.2 MB/s while inbound was structurally impossible. Binding to `tun0` moved the
listeners onto the tunnel address and the status flipped to `connected`, with
throughput going 24 KB/s -> 3.2 MB/s -> **18.7 MB/s**.

Bound by interface **name**, not address: `tun0`'s address changes on every
reconnect, so a pinned address is a slow-motion version of the same bug.

**The lesson:** checking that each layer is configured correctly is not the same
as checking that the path works. Every hop here was right in isolation. The only
question that would have found it in one step is "what address is the process
actually listening on" — `netstat -lntu` beat four correct config files.

---

## A hook that had never once run, and therefore had never once been tested

**2026-09-07.** Torrents in the `nextcloud` category were downloading to
`/data/torrents/nextcloud` and going no further. 188 GB sat there. The upload
path had been built days earlier and every visible part of it was right:

- `[AutoRun] Enabled=true` and a `Program=` line in `qBittorrent.conf`
- `qbit-upload.sh` mounted at `/scripts`, readable, executable
- the `nextcloud` category seeded, with the correct save path
- `NEXTCLOUD_WEBDAV_URL/USER/PASSWORD` all populated from the secret
- NetworkPolicies on both sides naming each other's namespace
- both ArgoCD apps `Synced`

Four independent faults, stacked. Any one of them alone would have produced the
identical symptom: nothing happens, silently.

**1. The hook was never invoked.** qBittorrent reads these through QSettings,
whose IniFormat keys are case-sensitive, and the keys it asks for are
`AutoRun/enabled` and `AutoRun/program` — lowercase. `Enabled=true` parsed
perfectly and answered a question nobody asks. The real key was absent, so it
defaulted to false. There is no warning for an ini key nobody reads.

The keys were not guessed. The binary stores its settings names as UTF-16
string literals, so `grep` finds nothing; `tr -d '\0' < qbittorrent-nox | grep
-i autorun` prints the table, and `AutoRun/OnTorrentAdded/Enabled` sits right
beside them, capitalised, which is why the wrong casing looked plausible.

**2. The path was blocked anyway.** Both NetworkPolicies named port **8080** —
the *Service* port. NetworkPolicy is evaluated after kube-proxy's DNAT, so the
number that has to appear is the destination **pod's** containerPort, which is
80. `curl` from the qBittorrent pod was REJECTed in 5 ms to the ClusterIP and
to the pod IP alike. The kube-system rule three lines above the broken one
already carried both numbers, with a comment explaining exactly this.

**3. The script had three bugs, because it had never run.** It never created
its own `/qbittorrent` base collection (first PUT: 409). It computed paths
relative to the torrent folder instead of its parent, so every torrent
flattened into one directory and two repacks shipping a `setup.exe` would
overwrite each other. And it issued `MKCOL` for a whole nested path at once,
which fails unless every parent already exists.

**4. And then a 413 after 0 bytes sent.** Apache in the Nextcloud image caps a
request at `APACHE_BODY_LIMIT=1073741824`. Raising it does not help: PHP's
`post_max_size` is 16G and the largest file here is **95 GB**. A single PUT
cannot carry it at any setting, so chunked upload
(`/remote.php/dav/uploads/...`, 256 MiB chunks, `MOVE .file` with
`OC-Total-Length`) is not an optimisation, it is the only implementation that
exists.

Then a fifth, found only by running it: `curl -T "Red Dead Redemption [DODI
Repack]/Setup.exe"` fails with `bad range in URL` before a byte moves. curl
applies its own `{a,b}` / `[1-3]` glob expansion to the **upload file name**,
not just the URL. Percent-encoding the destination protects the URL argument;
nothing was protecting `-T`. Scene names contain brackets constantly, so this
is the common case. `-g`.

**The lesson:** *code that has never executed is not working code, it is
unwritten code.* Every one of bugs 3, 4 and 5 was latent behind bug 1 — the
hook was disabled, so nothing downstream had ever been exercised, and the whole
chain read as "configured" while being untested end to end. A config file, a
mounted script and a green sync status describe intent, not behaviour.

The corollary is about evidence. The hook wrote to stdout, and qBittorrent
spawns it detached, so its output never reached `kubectl logs` — a component
that fails silently *and* logs nowhere cannot be debugged, only rediscovered.
It now writes one line per invocation to `/config/qbit-upload.log`, **before**
the category check, so the question "did it fire at all?" is answerable with a
`tail` instead of a five-hour excavation.

---

## Three layers of green over one short read

**2026-09-07, continued.** With the hook finally firing and the path finally
open, the backfill uploaded Red Dead Redemption's 7.2 GB `data1.doi` and
logged:

```
22:20:26  ok (7377 MiB chunked) .../Red Dead Redemption [DODI Repack]/data1.doi
```

Three minutes later a `HEAD` on that URL answered **404**, while the two files
uploaded immediately after it sat in the same directory perfectly happily.

Every layer had reported success. All 29 chunk PUTs returned 2xx. The final
`MOVE` returned 2xx and curl exited 0. The hook wrote `ok`. Nextcloud's own log
had the truth and had kept it to itself:

```
Stream from assembly node shorter than expected,
got 213364620 bytes, expected 268435456
```

One chunk was short. `dd` without `iflag=fullblock` counts a **short read as a
whole block** — a `read()` that returns less than `bs` still consumes one of
`count` — so `bs=1M count=256` produced 213 MB instead of 256 MB. Over NFS
under concurrent load that is routine. It does not reproduce on an idle
filesystem: three back-to-back runs of the exact same `dd` returned the full
268435456 bytes every time. The chunk that broke was the one written while
qBittorrent was saturating the same mount.

Nextcloud rejected the assembly and answered the client as if nothing had
happened, so the only place the truth existed was a log nobody was reading.

Two fixes, deliberately redundant: `iflag=fullblock`, and an explicit size
check on every chunk before it is uploaded. Those are different claims —
"dd's short-read behaviour is the known cause" and "a truncated chunk must
never be uploaded" — and only the second one is worth enforcing.

And separately, the hook now **asks the server** after every upload instead of
trusting its own exit code. An upload that reports success and delivers
nothing is worse than one that fails, because the retry never happens and the
log actively argues against looking.

**The lesson:** *a success report is a claim about a process, not about a
result.* Every exit code in that chain was honest about its own step and the
file still was not there. Where a component can confirm the outcome — a HEAD,
a size, a checksum — believing it over your own return value costs one round
trip and is the difference between "it worked" and "it says it worked".

The corollary, again: the failing component logged the exact answer, in
detail, immediately, to a file nobody had thought to read. Checking the
*destination's* logs, not just the sender's, would have turned five hours into
five minutes.

### Correction to the entry above

The `dd` short read was real and worth fixing, but it was **not** the cause of
the false success. With `iflag=fullblock` in place and every chunk verified
byte-correct before upload, the failure reproduced exactly.

The actual cause is Nextcloud's chunked upload against S3 primary storage. A
clean single-run probe (the two before it were contaminated by my own orphaned
processes — see below):

- 29 chunks uploaded, **0** local or PUT problems
- server-side sizes: 28 x 268435456 + 1 x 219640692, `.file` = 7735833460 — exact
- `MOVE` -> **201**, after 100s
- `HEAD` on the destination -> **404**

Nextcloud logged `Stream from assembly node shorter than expected` and answered
the client 201 regardless. Re-run at 64 MiB chunks: 116 chunks, all correct,
MOVE 201 in 105s, still 404 — so it is not chunk size, and the byte counts at
which it died (212574486, 213364620, 213978412, then 12980658 of a 64 MiB
chunk) were not a fixed quantity but wherever the read happened to be when the
assembly gave up.

The fix was to stop chunking. Apache's `LimitRequestBody` (1 GiB by default in
that image) was the only reason chunking was introduced; with
`APACHE_BODY_LIMIT=0` and PHP at 64G, files go up in a single PUT that streams
straight into the object store and never performs the server-side reassembly.
**The same 7.7 GB file that failed three times as chunks uploaded first try as
one PUT** — 201, 636s at 12.1 MB/s, HEAD confirming 7735833460 bytes.

**The lesson:** the workaround was the bug. Chunking was added to get around a
1 GiB request cap, and it introduced a failure mode far worse than the cap it
solved — a silent one. Removing the constraint was cheaper and safer than
engineering around it, and that option was available from the first 413.

**And a lesson about the debugging, not the system:** two of the three probes
that produced my early conclusions were contaminated by my own leftover
processes. A `kubectl exec` killed at the ssh layer leaves its script running
inside the pod as an orphan; two runs then shared `/tmp/ct`, and one's cleanup
deleted the other's working directory mid-run. Both runs looked like system
failures and neither was. Use a unique temp dir per run, and confirm the
previous run is actually dead — `ps` in the pod, not an assumption — before
believing anything a second run tells you.

---

## The same log file took the cluster down again, with the fix already in place

**2026-09-08.** `/var/log/ganesha/ganesha.log` reached **72.8 GB**, filled the
LXC root disk to 100%, and took the k3s API server down with it. Every service
went with it.

This is the *same file*, the *same message*, and the *same failure* as
"One log file took the cluster's storage down" above — written up a day
earlier, with a fix applied and a lesson recorded. Both defences were in place.
Both did nothing.

**The config fix parsed cleanly and was never read.** `Enable_UDP = false` had
been added as a **second** `NFS_CORE_PARAM` block at the end of
`ganesha.conf`. Ganesha keeps the first block of a given name and ignores
later duplicates. The setting was syntactically valid, visible in the file,
committed to git, and described in this log — and the UDP listener kept
running the whole time.

That is the identical shape as the qBittorrent AutoRun key from the same week:
`Enabled=true` where the program reads `enabled`. Both were *config that
parsed and nothing consumed*. Neither produced a warning, because there is no
warning to produce: a key nobody reads and a block nobody reaches both look
exactly like a key that works.

**The rotation fix was correct and ran on the wrong clock.** The logrotate rule
said `maxsize 200M` — and logrotate itself runs **daily**. The previous entry
here even records the lesson, "rotation is a scheduled job; a runaway writer is
a rate," and the remedy applied at the time was to fix the *writer* while
leaving the schedule alone. When the writer came back, the schedule was still
daily: at 13 MB/s, a daily check permits about a terabyte.

**What is different now:**

- `Enable_UDP = false` lives in the first `NFS_CORE_PARAM` block, and was
  verified by `ss -lunp` showing no UDP listener plus the log being
  byte-identical across repeated samples — not by reading the config back.
- `ganesha-logrotate.timer` runs the existing rule **every minute** against its
  own state file. Worst case goes from ~1 TB to ~800 MB.

Both live in `scripts/host/ganesha/` now, because nothing in this repo deployed
them and that is why the first fix could quietly rot.

**The lesson:** *a fix you have not observed working is a hypothesis.* Every
step of the first repair was reasonable — right diagnosis, right setting, right
file, committed, documented — and it never once ran. What was missing was the
five-second check that the thing had actually changed: `ss -lunp` for the
listener, two `stat` calls for the growth rate. Verifying the config is not
verifying the behaviour; the only evidence that counts comes from the running
system, not the file you edited.

The corollary, which cost the most time: **when a failure recurs, suspect your
own fix before you suspect a new cause.** Several hours went into Nextcloud
upload paths on the assumption that the uploads had filled the disk. They had
not. The disk was filled by the thing that had filled it before, whose fix I
had already written and never confirmed.

### Two other things this outage exposed

**CT 200 was on DHCP.** During the outage its lease moved from `.172` to
`.198`, and k3s then refused to start: `this server is a not a member of the
etcd cluster. Found [...192.168.1.172:2380], expect: [...192.168.1.198:2380]`.
etcd pins members by URL, so a DHCP lease change is a cluster-destroying event
for a single-node control plane. Now a static `192.168.1.172`. Note the
follow-on: switching off DHCP also dropped the DHCP-supplied nameserver, and
the container inherited the Proxmox host's Tailscale resolver
(`100.100.100.100`), which is unreachable from inside the CT — every image pull
failed with `lookup quay.io: Try again` until an explicit nameserver was set.

**Two services came back up but stayed broken, in ways nothing reported.**
Redis crashlooped on a truncated AOF (`Bad file format reading the append only
file`) — the disk filled mid-append; `redis-check-aof --fix` truncated 1.18 MB
of corrupt tail and kept the other 49.4 MB. And Traefik came up *healthy*
while serving **404 for all 35 Ingresses**, because it started before the API
server was available and never rebuilt its routes. A running, ready Traefik
answering 404 for the entire homelab is the same genre as everything else in
this log: green status, no function. Deleting the pod fixed it.

## 2026-10-31 — Minecraft minigames: a ConfigMap `/config` mount cannot be synced by itzg

**Symptom.** The first wake after the minigames merge crashlooped in the main
container: `Failed to sync and interpolate /config into /data:
DirectoryNotEmptyException: /data/plugins`. All three init containers had
completed, so the plugins and the spawn pin were fine.

**Cause.** A ConfigMap volume makes each top-level key a symlink, so
`/config/plugins` is a symlink to a directory. itzg copies it onto the real,
non-empty `/data/plugins` and the copy refuses. The throwaway-container test
mounted `/config` as a plain directory, which is why it passed there; the
Kubernetes mount was the one thing listed as untested.

**Fix.** A `copy-plugin-configs` init container runs
`cp -rL /config/plugins/. /data/plugins/` (overwrite on every start, so git
stays the source of truth) and the main container no longer mounts `/config`,
so itzg's sync does not run. Verified only by the next wake, not by the file.

## 2026-10-31 — Music pipeline: Navidrome and octo CPU limits were throttling bursts

**Measured** (cgroup `cpu.stat`, cumulative since pod start): Navidrome 11.4%
throttled (1,075 s) at a 500m limit while idling at 1m, octo 6.5% (382 s) at a
1 CPU limit. Navidrome scans ran 1-9 min and octo's Navidrome calls had a p99 of
38 s (max 99 s), which fits bursts hitting the limit while the filesystem watcher
fires a scan about every 15 s during an import. The shim, after #167, is at 1.1%
(was 19.8%), so that change worked.

**Fix.** Navidrome limit 500m to 1 CPU (the NAS sits at 24% CPU), octo limit 1 to
2 CPU. Limits only, requests unchanged. Not yet confirmed: re-read `cpu.stat`
after a day, because the numbers above are cumulative and the cause of the scan
stalls is inferred, not proven.

**Not fixed, found in the same pass.** YouTube blocks yt-dlp for 83% of shim
`resolve` calls (572 of 689 in 24h; needs cookies or a PO-token path). Lidarr
retries one queue item whose path no longer exists about every 2 minutes
(836 errors in 24h; runtime state, remove it in Lidarr).

## 2026-10-31 — qBittorrent queue limits lowered for the HDD mirror

**Symptom.** A 90 GB Nextcloud backup stalled: the NAS pool was 97% full and
67% fragmented, Nextcloud's liveness probe timed out about 195 times in 24 h, and
the k3s host load average reached 57. The pool is a single mirror of two spinning
disks shared by qBittorrent, Lidarr, Navidrome and Nextcloud (roughly 150-250
random IOPS in total), and qBittorrent allowed 15 downloads, 40 uploads and 60
active torrents on it.

**Measured.** The forcestart job reports 8 protected-tracker torrents (the 51
quoted in older notes is stale) and the stalled-reaper reports 0 stalledDL, so
the dead-swarm backlog that justified 15 downloads is gone. Live counts by state
were not available: the WebUI API needs credentials.

**Change.** 8 downloads, 16 uploads, 32 active (8 protected + 8 + 16).
`IgnoreSlowTorrentsForQueueing` stays false (see the comment block). No global
share-limit stop was added because it would also stop the protected torrents.

**Not confirmed.** Whether this lowers pool IO is not measured: re-read
`zpool iostat` and Nextcloud request latency after a day. Incomplete downloads
still land on the pool (TempPathEnabled is off and /downloads does not exist);
moving them to the NAS NVMe is the larger fix and is not in this change.
