# Mastodon v4.7.6 — ReadyStack release `v4.7.6-CE-ubuntu24.04-r4`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/mastodon:v4.7.6-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:a92d0b91822e5a70b57c15c304aa1ae0bbb9af6e8bb9dbf3f28dec59c97ef718` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:8ca497a5784bac71b4b662409c49ad73c6fad10976da68de04b04537a3871db1` [`TARGET_DIGEST.txt`].
- **Upstream:** Mastodon v4.7.6 built from source at `v4.7.6` of https://github.com/mastodon/mastodon — upstream notes: https://github.com/mastodon/mastodon/releases/tag/v4.7.6 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `mastodon`.
- **Build:** `source-rebuild-ruby`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v4.7.6-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (v4.7.6); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `websocket-driver` at least `0.9.1` (shipped: `0.9.2`)
  - `websocket-extensions` at least `0.2.0` (shipped: `0.3.0`)
- Mastodon v4.7.6 is unchanged from the release this supersedes (v4.7.6-CE-ubuntu24.04-r3); this release rebuilds it. Changes: websocket-driver moves from 0.8.2 to 0.9.2, above the enforced minimum 0.9.1 (GHSA-5qm2-87xf-x3ff, GHSA-7c6x-34q5-4g2j, GHSA-pf93-24xc-xgxc); websocket-extensions moves from 0.1.5 to 0.3.0, above the enforced minimum 0.2.0 (GHSA-5qm2-87xf-x3ff); ws moves from 8.21.3 to 8.23.0 (GHSA-37g9-w4hg-h9qr). Settings, ports and data volumes are those of v4.7.6-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `mastodon` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mastodon:v4.7.6-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Mastodon expects a TLS reverse proxy: it redirects plain http to https, sets secure cookies and HSTS, and answers only for LOCAL_DOMAIN. Ports 3000 and 4000 serve plain http: publish them only to that proxy. Keep SECRET_KEY_BASE and the ACTIVE_RECORD_ENCRYPTION_* keys secret and backed up: losing them makes encrypted data unreadable.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:8ca497a5784bac71b4b662409c49ad73c6fad10976da68de04b04537a3871db1`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-02).

## Defects fixed

- 6 problems found before release and fixed before it shipped (6 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mastodon:v4.7.6-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

