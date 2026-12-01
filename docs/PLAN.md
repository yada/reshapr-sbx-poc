# Design notes: reShapr ⇄ Docker Sandboxes (sbx)

Why this POC exists, what was verified, and what is left. Findings 1-11 describe the 0.2.0 kit (sbx 0.47.0 and 0.48.0); findings 12-16 cover v0.3.0 (sbx 0.49.2 and 0.50.0); findings 17-19 are later revalidations. reShapr 1.0.0 (1.2.1 since finding 19). Paths such as `reshapr/reshapr.yaml` and `scripts/bind.sh` in the older findings no longer exist; see the README for the current layout.

## 1. Why they fit

| | sbx | reShapr |
|---|---|---|
| Question answered | "What can the agent reach / see?" | "What can the agent *do* with an API, and how much comes back?" |
| Boundary | microVM, egress allow-list, host-side credential injection | reShapr server: operation include/exclude, output filters, secrets, API-key/OAuth2, audit |
| Weak spot | Each API needs its own MCP server and allow-list entry | Needs a trustworthy client environment and a way to hold the client credential |

Combined: the agent talks to **one allow-listed host:port**. Backend credentials and hostnames stay on the
reShapr server (host side), and the sbx proxy injects the single reShapr key, so the sandbox never holds it.

## 2. What the kit relies on

**reShapr**
- The reShapr server (:7777) serves MCP over HTTP at `/mcp/<org>/<exposition-name>` (also `/mcp/<expositionId>`).
- Per Configuration Plan, auth is an API key (header `x-reshapr-key`), OAuth2 bearer, or none.
- `reshapr run -r <release> [--ui]` starts the official local stack (Postgres, control plane, MCP server, optional UI).
- `reshapr import … --apiKey --audit` publishes an OpenAPI as an MCP server and prints the key once.

**sbx**
- `credentials[].apiKey{proxyManaged, inject[]}`: the container holds a placeholder, the proxy swaps in the real value.
- Kit capabilities used: `network-policy@1`, `credential@1`, `lifecycle@1` (install hooks) and `agent-context@1`, plus `args` with `env:`.
- `sbx secret set <service>` stores the value on the host.

## 3. Findings (verified)

1. **Host-local services go through the sbx proxy**, so key injection works. `host.docker.internal` is not in the
   default `NO_PROXY`; the proxy rewrites the target to **`localhost:<port>`**. Do not copy the grafana kit's
   `NO_PROXY` override: it bypasses the proxy and the injection.
2. **Use `localhost` everywhere on the sbx side.** The allow rule is `localhost:7777` and `inject.domain` is
   `localhost`. `host.docker.internal` in either place is blocked or not injected. The client config still uses
   `http://host.docker.internal:<port>/mcp/…`.
3. **A user-side binding is required.** sbx injects only into domains the user allows
   (`~/.config/sbx/credentials.yaml`, `reshapr` → `localhost`, empty `discovery`). Without it:
   `credential not sent: no binding authorizes this service`. `scripts/bind.sh` creates it only if absent.
4. **Store the secret before creating the sandbox.** `SBX_CRED_RESHAPR_MODE` is fixed at creation. Set it with
   `sbx secret set reshapr` (global); rotating applies live to running sandboxes.
5. **Agents.** Claude Code (`claude mcp add --transport http --header`): Connected. Codex (`http_headers` in
   `config.toml`) and Copilot CLI (`~/.copilot/mcp-config.json`, jq merge): registered and listed. For all three,
   the MCP round trip (`initialize`, `tools/list`, `tools/call`) works from inside the sandbox. A live Copilot
   prompt also works (credential: `sbx secret set copilot`, with `gh auth token` pasted or via `--command`).
   The first `tools/call` can hit reShapr's 3 s backend timeout, so `verify` retries it.
   Live Copilot prompt, 14 Oct 2026, sbx 0.48.0: with the published kit `docker.io/yadayac/reshapr-kit:0.2.0` on `sbx-kit-copilot:1.0.86`, "give the forecast in SFO" made Copilot find `reshapr-get_v1_forecast` by tool search, call it, and answer from the reShapr server data (key injected by the proxy, never in the sandbox).
6. **Negative tests.** No or wrong key gives 401. Direct access from the sandbox to the backend is blocked (403 under
   deny-all) while the same API works through the reShapr server.
7. **Checks done:** `make verify` for the three agents on the v3 kit (sbx 0.48.0). TCK on the v3 kit: `kit-tck` 3.0.0-m.8
   (contrib `scripts/test-kit.sh`) conforms, 19/19, on the local kit and on the published `docker.io/yadayac/reshapr-kit:0.2.0`
   (republished multi-platform amd64+arm64 with provenance). On the v2 kit: `sbx kit validate`, `TestKitTCK` and the e2e suite.
8. **v3 migration** (done on branch `v3`, merged into `main`; v2 is tagged `v0.1.0-v2`). Answers to the open questions:
   - `localhost:7777` (with the port) is accepted in the allow rule; hooks see `${{ kit.args.* }}`; the credential works as `optional: true`.
   - No image recipe is needed: `agent-context` uses inline `content`, and args are exported with `env:` (`RESHAPR_PORT`, `RESHAPR_EXPOSITION`). The v2 `RESHAPR_MCP_URL` variable is gone.
   - Hook environments are deny-by-default: each hook declares `env: [RESHAPR_API_KEY]`. The credential spans `[install, runtime]`, so the allow rule is in both phases.
   - `sbx kit validate` rejects v3 source kits, and the host build fails on Docker Desktop's classic image store. `SBX_KIT_BUILDER=sandbox sbx kit inspect ./reshapr` works.
   - A v3 mixin needs a v3 *workload*. The built-in `claude` and `codex` names failed with "no workload kit in the set" (cause not confirmed). The published `docker.io/docker/sbx-kit-{claude,codex,copilot}:<version>` workloads compose fine and are pinned in `scripts/common.sh`.
   - Building the contrib `claude` workload from source in the builder hung on `claude.ai/install.sh`; not needed, since the published image works.
   - Related upstream issues (all closed): `docker/sbx-releases#671`, `#682` (fixed in 0.48.0), `#677` (Windows, fixed on `main` for 0.49.0).
9. **Publishing a v3 kit** (first tested with a throwaway tag, since deleted; now published as `docker.io/yadayac/reshapr-kit:0.2.0`):
   - `sbx kit push` is v1/v2 only on 0.48.0 (it requires `spec.yaml`).
   - `docker buildx build ./reshapr -f ./reshapr/reshapr.yaml -t <ref> --push` with Docker Desktop's default `docker` driver pushes a plain image; `sbx kit inspect` rejects it ("no artifactType").
   - The same command with a `docker-container` builder (`--builder kitpub`) pushes a valid kit artifact. `sbx create <workload> --kit <ref>` then pulls it, runs the hooks, and Claude shows the reshapr server `Connected`.
   - The kit directory is named `reshapr`, so a local build shows the kit as `reshapr`. With the older `kit/` name it showed as `kit`.
   - Releases: `v0.2.0` (spec v3, latest) and `v0.1.0-v2` (legacy pre-release). The published image was checked by creating a sandbox from it for Claude, Codex and Copilot (MCP registration, key `proxy-managed`).
10. **Sandbox name and "Bad credentials"** (observed on sbx 0.47.0 and 0.48.0). A Copilot sandbox named `reshapr-poc` kept failing with `GitHub returned: Bad credentials` even with the `github` and `copilot` secrets set before creation. The same `sbx create` command under any other name (`reshapr-cop`, `other-poc`, `reshapr-sbx`) worked, with the published workload `sbx-kit-copilot:1.0.86` and with the built-in `copilot`.
   - The daemon log shows `secrets: credential revoked` for that `vm_id` (service `github`, and `copilot` earlier), about 3,000 times since 12 Oct. For working names it shows `proxy: overriding client-supplied credential with host credential` instead, which is the proxy swapping the placeholder `GH_TOKEN` for the real token.
   - The revoked state survives `sbx rm`, recreating the sandbox and `sbx daemon restart`. The cause and the place where it is stored are unknown. `sbx reset` might clear it (untested, destructive).
   - Update 28 Oct 2026: on sbx 0.50.0 the same name `reshapr-poc` works (Copilot answered), so this no longer reproduces; no upstream issue was filed.
   - An earlier theory, that the published v3 Copilot workload does not inject the `github` token, was wrong: it injects fine under a fresh name. The default sandbox name is now `reshapr-sbx`; set `SANDBOX=<name>` to use another one.
11. **sbx MCP gateway as an alternative** (spike, sbx 0.48.0, no kit). `sbx secret set mcp:reshapr:api-key`, then `sbx mcp add reshapr --url http://localhost:7777/mcp/... --header 'x-reshapr-key: ${api-key}' --skip-ssrf-check`, then `sbx create <workload> --static-mcp reshapr`.
   - `sbx mcp ls` shows `ready`. Claude shows `mcp-gateway` Connected; Copilot and Codex also register it (Copilot is not on the docs' supported list).
   - A `get_v1_forecast` call over MCP from inside the sandbox returned real Open-Meteo data through reShapr. The tool list is `get_v1_forecast`, `code-mode`, `mcp-exec`.
   - The API key is absent from the sandbox filesystem. No allow rule was needed, and a direct request to `host.docker.internal:7777` returned 403.
   - If the secret is not stored before `sbx mcp add`, the add fails with an OAuth discovery error. Rotating the secret needs a sandbox restart.
   - Live Claude run (15 Oct 2026): works. Downside: the agent sees one `mcp-gateway` and an unprefixed tool, so it cannot address `reshapr` by name. The kit's agent-context note avoids this; with the gateway, add a line to the project instructions or the prompt.
   - Live Copilot run (15 Oct 2026, `sbx-kit-copilot:1.0.86`, `gh auth token`): works on both paths. Kit: Copilot found `reshapr-get_v1_forecast` by tool search and answered for SFO (no timeout). Gateway: `get_v1_forecast (MCP: mcp-gateway)` was called directly, and an hourly follow-up ("tomorrow, hour by hour") worked too, although Copilot is not on the docs' supported-agent list.
   - Live Codex run (15 Oct 2026, `sbx-kit-codex:0.162.1`, OpenAI API key): works on both paths, but only when the prompt says "using the reshapr tool". Kit: Codex read `kits-agent-context/reshapr-kit.md` and called `reshapr.get_v1_forecast` (8 s). Gateway: `mcp-gateway.get_v1_forecast` (6 s). Without the hint, on both paths, Codex used its built-in web search and returned different numbers; the agent-context note did not change that.
   - Not verified: non-macOS hosts.
12. **v0.3.0: slim outside kit** (28 Oct 2026, sbx 0.49.2 and 0.50.0). With the gateway doing the registration, the kit shrinks to `agent-context@1` only (no hooks, credential or network rule). `sbx create <workload> --static-mcp reshapr --kit <outside kit>` composes. Claude and Copilot use reShapr unprompted; Codex still web-searches unless the prompt says "using the reshapr tool", whatever the wording of the note. This replaces the 0.2.0 hooks kit (breaking; `v0.2.0` stays published).
13. **v0.3.0: reShapr inside the sandbox.** The sandbox has its own Docker (29.8, Compose 5.6). `registry.reshapr.io` returns 403 until `registry.reshapr.io`, `quay.io` and `cdn01.quay.io` (blob CDN) are allowed. The stack starts in about 30 s and uses about 1 GB RAM; `npm i -g @reshapr/reshapr-cli --prefix ~/.npm-g` works. The kit keeps per-agent registration hooks pointing at `localhost:7777` (the sbx gateway is host-side and cannot reach the sandbox's localhost) and needs no key.
    - Without `long-running@1` the sandbox auto-stops with no client, and after a reboot the server starts before the control plane and never recovers. The startup hook therefore restarts `reshapr-gateway-01` when `:7777` is unhealthy.
    - Postgres is not persisted across stop/start, so each boot re-imports the API (skipped if the exposition exists). Startup takes about a minute.
    - Live runs: Claude, Codex and Copilot all called the in-sandbox server; Claude also after `sbx stop` and restart.
14. **v0.3.0: validation.** `make verify` passes 6/6 (3 agents × outside/inside) on sbx 0.49.2 and 0.50.0. kit-tck 3.0.0-m.8: 19/19 on both kits, local and on the published refs.
15. **v0.3.0: publish and sign.** Both kits are published with buildx on a `docker-container` builder (`linux/amd64,linux/arm64`, provenance) as `docker.io/yadayac/reshapr-outside-sbx:0.3.0` and `docker.io/yadayac/reshapr-inside-sbx:0.3.0`, and signed keyless with `sbx kit sign` (identity `yacine@microcks.io`, issuer `https://github.com/login/oauth`). `sbx kit verify` passes for both.
16. **e2e on v3 source kits is blocked on sbx 0.48.0 and 0.50.0.** The scoped daemon (`--app-name sbx-kits-contrib-tck`) cannot see the `sbx-kit-src:*` images built in the builder sandbox (`403 pull failed` or `image is not cached locally`). Not a kit problem; reported as [docker/sbx-kits-contrib#446](https://github.com/docker/sbx-kits-contrib/issues/446).

17. **Revalidation on sbx 0.51.0** (7 Nov 2026). `make verify` passes in both modes for Claude 2.1.314 and Codex 0.166.0 (also on the older pins 2.1.296 and 0.162.1), and for the built-in `copilot` (CLI 1.0.86). `docker.io/docker/sbx-kit-copilot` no longer exists on Docker Hub (401 on pull, "object not found" in the Hub API), so `scripts/common.sh` uses `BASE=copilot`. The built-in `claude` and `codex` do not work as a base for the inside kit: `docker.io/sbx/claude` and `docker.io/sbx/codex` have no npm (`Install the reShapr CLI` exits 127). `kit-tck` 3.0.0-m.11: 19/19 on both published kits.
18. **Revalidation on sbx 0.53.0 and the Copilot inside fix** (14 Nov 2026). With sbx 0.53.0, `kit-tck` 3.0.0-m.12, reShapr 1.1.1 and Claude 2.1.316: TCK 19/19 on both published kits; outside passes for Claude, Codex and Copilot. Inside, the built-in `copilot` now fails: its image (`docker.io/sbx/copilot`) has no node, npm or python3 (curl, wget, gh and docker are present), so `Install the reShapr CLI` exits 127 (it worked on 0.51.0). Fix: the install hook downloads Node v22.23.5 (arm64 or x64, SHA256 checked) into `$HOME/.npm-g` when `npm` is missing, and `nodejs.org` joins the install allow list. After it, all 6 combinations (3 agents × 2 modes) pass with the built-in `claude`, `codex` and `copilot` names, so the workload pins are dropped from `scripts/common.sh`; the reShapr default is now 1.1.1. The published `0.3.0` kit has no fallback; the inside kit is released as `0.3.1` (digest `sha256:fd0fb8c27f95fecc1ab8787f52105deea5631be7d8bf6279a2e3329734a3792e`, multi-arch, provenance, signed keyless as `yacine@microcks.io`; `sbx kit verify` passes, `kit-tck` 3.0.0-m.12 19/19). Inside mode was verified on the published image for Claude, Codex and Copilot with the built-in names. The outside kit stays at `0.3.0`. README now uses the built-in names.
19. **Revalidation on reShapr 1.2.1 and sbx 0.54.1** (26 Nov 2026). `make verify` passes in both modes for Claude, Codex and Copilot, **6 of 6**, with the host stack and the sandbox both on reShapr 1.2.1 (images `reshapr-ctrl:1.2.1` and `reshapr-proxy:1.2.1`). `scripts/verify.sh` now passes `--kit-arg release=$RELEASE` in inside mode; without it the published inside kit runs its default release (1.1.1), so the inside mode would not test the release set in `RESHAPR_RELEASE`. The reShapr default is now 1.2.1. The published kits are unchanged (outside `0.3.0`, inside `0.3.1`, whose own `release` default stays `1.1.1` until the next kit release). `kit-tck` 3.0.0-m.14 (downloaded from the `docker/sandbox-kit-spec` release, checksum verified) passes 19/19 on both published images (`kit-tck validate docker.io/yadayac/reshapr-outside-sbx:0.3.0`, `…inside-sbx:0.3.1`; linux/amd64 and linux/arm64), and `sbx kit verify` passes for both signatures.
20. **Revalidation on sbx 0.55.0** (1 Dec 2026). With reShapr 1.2.1 and `kit-tck` 3.0.0-m.14: TCK 19/19 on both published kits, and `make verify` passes 6 of 6 (inside and outside, Claude, Codex and Copilot). The published kits are unchanged (outside `0.3.0`, inside `0.3.1`). The first outside run failed because Postgres `initdb` crashed with the host disk full (2.4 GiB free); it passed after freeing space. sbx 0.55.0 replaces the kit-security environment variables with `sbx settings` keys (for example `kit.requireSignature`) and requires custom secrets of at least 8 characters; neither affected these kits.

## 4. Design decisions and limits

- Mixin kit, minimal egress (only the reShapr server port); the install hooks only write agent config, nothing is downloaded.
- Registration is guarded per agent binary and idempotent (`|| true` for `claude mcp add`, grep guard for Codex, jq merge for Copilot).
- One exposition per kit instance: the key belongs to a Configuration Plan and the credential service name is fixed.
- Allowing `localhost:7777` also matches any other local service on that port: the port is the trust boundary.
- The kit is kept next to the gateway path (finding 11): it gives one `--kit` command and the agent-context text, which the gateway does not.
- API-key auth only. OAuth2 would need a host-side token refresher (JWTs expire) and an IdP; deferred.

## 5. Risks

| Risk | Mitigation |
|---|---|
| Key leaks into agent context or config | Placeholder only; configs reference `$RESHAPR_API_KEY`; the real key never enters the sandbox |
| Agent reaches the control plane (:5555) | The kit allows only the reShapr server port |
| The reShapr endpoint on the host is not isolated | reShapr include/exclude operations, `--audit`, per-sandbox keys via key renewal |
| Dev-only defaults (`admin/password`, sample keys) | Local use only; never reuse |

## 6. TODO

- [x] **e2e suite on the v2 kit, sbx 0.47.0** (`TestE2EKit`, `scripts/test-kit-e2e.sh <kit-dir>` in sbx-kits-contrib): passed on macOS (arm64) with the
  kit's default args (no `testdata/tck.yaml` needed, no `/dev/kvm` needed). Subtests `env`, `tmpfs` and `agentContext` pass.
  It needs a one-time `sbx --app-name sbx-kits-contrib-tck login`, which can be rate-limited by Docker's auth service.
  The log notes that no binding authorizes `reshapr`, which is expected: the user-side binding is created by `scripts/bind.sh`.
- [x] Live prompt for Claude (15 Oct 2026, sbx 0.48.0, Claude Code 2.1.300, API key, published kit `0.2.0` on `sbx-kit-claude`): Claude called `reshapr` and answered with the Paris forecast. The first call hit the 3 s backend timeout and Claude retried with fewer fields.
- [x] Live prompt for Codex (15 Oct 2026, `sbx secret set openai`, kit and gateway): passes with "using the reshapr tool"; unprompted it uses web search. Possible follow-up: stronger agent-context wording (needs a new kit version).
- [x] Live prompt through the sbx MCP gateway with Claude (15 Oct 2026): `mcp-gateway - get_v1_forecast` returned the Paris forecast on the first call. Asking Claude to "use the reshapr tool" failed (`Tool "reshapr" not found in gateway`), because the gateway hides the server name (finding 11).
- [x] Keep both paths? Decided in v0.3.0: the outside kit is the gateway plus agent-context (finding 12), and inside is a separate kit (finding 13).
- [x] Kit and gateway together in one sandbox, custom `--kit-arg` values and a Claude subscription login: tested in v0.3.0 (`--static-mcp reshapr` with the outside kit; inside with the Petstore API; inside with a Claude `/login` and no API-key secret, 28 Oct 2026: Claude called `reshapr` and answered). The first session, opened 4 minutes after creation, web-searched because the import had not finished; a new session worked. Still untested: non-macOS hosts.
- [x] **TCK on the v3 kit:** passed (see finding 7).
- [ ] **e2e suite on the v3 kits: blocked on sbx 0.48.0 and 0.50.0, see finding 16 and #446.** Original notes (contrib `v3` `scripts/test-kit-e2e.sh`). Not a kit failure; the policy log under
  `deny-all` was empty. Three attempts:
  - default `./claude` base: the built-in `claude` agent already holds the name, and the renamed copy fails to build on the default builder;
  - with `SBX_KIT_BUILDER=sandbox`: the build works, but the scoped daemon fails with `403 pull failed for image "sbx-kit-src:claude-e2e-…"`;
  - `E2E_HOST=claude` (built-in): `no workload kit in the set`.
  Retried on sbx v0.50.0: same failure (and `image is not cached locally` with a published workload as `E2E_HOST`).
- [x] `make down` and `make up` were run repeatedly during v0.3.0 validation; a truly clean machine is still untested.
- [x] Upstream issue about a revoked credential tied to a sandbox name (finding 10): not filed. On sbx 0.50.0 (28 Oct 2026) a Copilot sandbox named `reshapr-poc` works with `github` and `copilot` set, so it no longer reproduces.
- [x] Isolated sbx daemon mode (`SBX_APP`): dropped from the README. It needs an interactive login and e2e stays blocked (finding 16).
- [ ] Deferred: OAuth2, several expositions, remote reShapr server, a "builder" kit (reShapr CLI + the `reshapr-builder`
  skill, no Docker in the sandbox, low-privilege control-plane credential), Code Mode (reShapr 1.1 roadmap),
  registering reShapr behind sbx's own MCP gateway.
- [ ] Deferred, watch [docker/sandbox-kit-spec#118](https://github.com/docker/sandbox-kit-spec/pull/118) (open): the `mcp-server@1`
  capability declares an MCP server that runs **inside** a sandbox and lets sbx serve it to other sandboxes' MCP gateways.
  It doesn't help this POC (reShapr runs on the host and the kit only registers it). It could help a "reShapr in a sandbox"
  kit, which could drop the per-agent registration hooks. Revisit once it merges and ships in an sbx release.
- [ ] Upstream: propose the kit to sbx-kits-contrib; a "Use with Docker Sandboxes" page in the reShapr docs.
