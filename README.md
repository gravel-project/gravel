# gravel

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="internal/web/static/brand/github/readme-banner-dark.svg">
  <img alt="gravel: track every game server your community runs, with cross-game stats and one control plane" src="internal/web/static/brand/github/readme-banner-light.svg" width="1280">
</picture>

> Open-source, Kubernetes-native framework for hosting many game servers across many games, with one control interface and cross-game statistics. Each server is a grain; the fleet is the gravel.

**Status:** design complete (2026-09-25); build order revised by [ADR-0001](docs/adr/0001-hub-first-kubernetes-later.md) on 2026-10-08: **hub first, Kubernetes later.** [ADR-0003](docs/adr/0003-cloud-vm-driver-behind-a-cloud-provider-interface.md) (2026-10-08) adds the **cloud-VM driver**: a VM gravel owns through a cloud provider interface, DigitalOcean first. The hub skeleton is in (#12): Connect API, Postgres with migrations, the owner claim, health, metrics, podman compose and quadlets; so is login (#13, [ADR-0004](docs/adr/0004-sessions-login-and-the-owner-claim.md)): Discord sign-in, Steam linking, server-side sessions, the account page and rate limits; the UI skeleton (#14, [ADR-0005](docs/adr/0005-the-web-ui-is-an-api-client.md)): templ pages over the API, htmx from the binary, a theme seam and an accessibility gate; backups (#28, [ADR-0006](docs/adr/0006-backups-with-wal-g-beside-postgres.md)): WAL-G beside Postgres, a nightly base backup, a scripted point-in-time restore and a drill CI runs; the Organization settings (#7, [ADR-0007](docs/adr/0007-organization-settings-one-resource-applied-from-a-manifest.md)): the theme and navigation as one document the pages render; and the Discord bot (#15, [ADR-0008](docs/adr/0008-a-separate-bot-with-service-credentials.md)): service credentials for first-party apps, the bot runtime, role sync from the settings' Discord mapping, and Linked Roles; operator dashboards (#61, [ADR-0009](docs/adr/0009-operator-dashboards-ship-with-gravel.md)): Prometheus and Grafana with a generated dashboard for the hub and one for the bot, checked against the metrics in CI; and the cloud-VM driver (#36): a Counter-Strike 2 server on a VM the hub makes, parks and resizes through `cloud.Provider` on DigitalOcean, its secrets pushed over SSH, its players known from the log it pushes to the hub. `make up` runs it; [docs/hub.md](docs/hub.md) is the operator reference. **H1, hub as a product** ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md), 2026-10-13): gravel owns the truth and stands with no Discord, Steam or cloud configured; the **unplug test** is H1's gate, and [docs/tiers.md](docs/tiers.md) names the three personas and four deployment tiers it is built for (#182).
**Design doc (full, block-level detail):** https://claude.ai/code/artifact/e559420c-d087-4f74-8829-853cafbb5eb8 (private Claude Docs; this README is the distilled version)
**License:** [Apache 2.0](LICENSE) · **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md) · **Security:** [SECURITY.md](SECURITY.md)

---

## Why this exists

Hidden Token Gaming (hiddentoken.com) is the proving ground — a real community with a real Discord, real players, real donations. It launches with five games in three shapes, and War Dogs goes first:

- **War Dogs** — externally hosted under a closed licence (QONZER), reachable only over a plain-HTTP bearer RCON API plus a push kill feed (`[WDServerFeed]`). We don't run it; we link it, read stats and push moderation over RCON. The *external-reachable* path, and the first thing gravel does for real.
- **Counter-Strike 2** — fully managed, containerized in-cluster via Agones. Where all the operational concerns (SteamCMD, a 60 GB shared install, patch-day lockstep, GSLTs, backups) actually apply. The managed path, second.
- **Sea of Thieves, Star Citizen, PUBG** — no community-hostable server at all. gravel still owns identity, participation stats and, for PUBG, official-API stats for them: *server-less games* (#2).

**Build closed first, open-source v1 later.** Frameworks built in the abstract get the abstractions wrong; this one gets battle-tested on a live community before extraction. Pragmatic shortcuts are fine as long as the provider-behind-an-interface seams stay clean.

## Guiding principle: don't reinvent the wheel

Wherever a solid open-source project already solves a layer, build on it. Our value is the layers above — identity, stats, community, external-server drivers — not the plumbing.

Applied: Goth (auth) · TimescaleDB (stats) · Agones (in-cluster servers) · SPIFFE/SPIRE (machine identity) · Open Cluster Management (first spoke) · CloudNativePG (Postgres ops + backup/PITR) · Connect/buf (API) · LinuxGSM (game knowledge) · goreleaser + sigstore/cosign (releases) · the clouds' own SDKs, godo first (VMs, behind the cloud provider interface)

The principle applies to itself: nothing above is hard-wired. Each sits behind a Go interface as the *first* implementation.

## Product goals

- User accounts linked to in-game identity on the server
- Cross-game stat tracking with per-game customization
- Aggregate stats across games under one identity
- Donations / membership (Patreon first)
- Discord-based community with role sync
- Default layout per game, customizable by the host
- Members can contribute servers they run into the community listing

## Load-bearing principles

These recur across the whole design. When in doubt, these decide.

1. **Every seam is a provider behind a Go interface.** Stats stores, payments, identity providers, lifecycle drivers, spoke implementations, game-knowledge providers, pseudonym generators — all pluggable, all with a boring-but-solid default.
2. **The declarative resource is the source of truth, and it lives in the hub's database behind the API; every client is API-only.** CLI and web UI never touch Kubernetes or Postgres directly. Validation and business rules live in exactly one place. Kubernetes is a driver target, never the datastore ([ADR-0001](docs/adr/0001-hub-first-kubernetes-later.md)).
3. **Stats are keyed by provider identity (Steam ID), never internal user ID, and resolved to a user at read time.** Unlinked players accumulate history; late linking inherits it; merges never move events; erasure re-keys instead of deleting.
4. **Game-server logs are authoritative where logs exist.** Our pipeline is reliable delivery on top, never the sole record. Where a game has no logs to read (a pushed feed from a server we don't run, a publisher's API), the hub reconciles against what it polls and records every gap as a gap, never a silent under-count ([ADR-0011](docs/adr/0011-inbound-ingestion-raw-first-with-provenance-on-every-event.md)).
5. **Spokes keep working when the hub is unreachable.** Servers keep running; stats buffer locally and sync on reconnect.
6. **Agent updates are always manual, and the agent only ever does what the member-approved spec allows.** Never silently change software on someone's personal rig; never let the hub widen the agent's powers.
7. **The hub owns the truth, and its own web UI is the authoritative admin surface. Discord is the golden path, not a requirement.** Most hosts will use Discord, so it gets the smoothest onboarding and the richest integration, and it sits behind the same seam as everything else: it mirrors the hub's events and actions and never holds the control plane ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md)).
8. **Anonymize, don't delete.** GDPR erasure scrubs the person and keeps the record.
9. **Trust is not retroactive.** Promotion to Official counts from the promotion timestamp forward.
10. **The glue, not an add-on.** gravel ties community (Discord and its alternatives), cloud and game resources together. If it hard-required any one of them it would be a Discord add-on, not a hub. The **unplug test** says it: with no Discord, Steam or cloud configured, gravel still stands up, gets an owner, shows what is wrong and lets them act, with a plainer face ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md), [docs/tiers.md](docs/tiers.md)).
11. **Native spine first, plugins second.** Identity, the notify-and-respond loop and permissions each have a gravel-native spine; Discord maps onto them. Building the Discord shape first means retrofitting the spine later.
12. **An old-school floor.** A solo operator with no Discord, Steam or Xbox runs gravel with local accounts to track a few internet-connected servers for an old game. The single-machine tier always stays viable.
13. **Lightweight open source everywhere.** Each mechanism uses the lightest open-source tool that does the job: the guiding principle above, applied to weight as well as to reuse.

## Architecture

### Hub and spoke

- **Hub** runs the core: API, identity, stats databases, web UI, as one Go service beside Postgres. It is the product: it owns the truth, stands with no integration configured, and runs at four tiers, from one machine to a cluster ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md), [docs/tiers.md](docs/tiers.md)). Deployment target one is podman quadlets (ADR-0001); a production Compose file for a cloud box is H1's (#210); Kubernetes is the fourth tier and follows H1 (K1). It is the single point of no return — backed up with base backups + continuous WAL archiving to object storage (PITR) from day one.
- **Integrations are consumers of the hub, never dependencies.** The Discord bot is a separate process that reaches the hub as an app (ADR-0008); the cloud sits behind `cloud.Provider` (ADR-0003); the operator projects hub resources into a cluster (ADR-0001). Each can be absent, and the hub says so instead of failing.
- **Spoke** = any location that runs servers: a Kubernetes cluster (our operator + Agones + a small agent), a Podman box, a cloud VM gravel creates and sizes itself (a DigitalOcean Droplet first, ADR-0003), or a member's personal Windows gaming rig running the standalone agent as a native `.exe`.
- **Agents dial outbound** to the hub over a persistent gRPC stream. A Kind cluster behind a home router joins with no inbound firewall holes.
- **`location`** is the unifying field on every server resource. Multi-cluster, member-contributed servers, and the transient "spin one up for my buddies" case are all the same design.
- Enrollment: SPIRE join-token attestation. One-time token, 15-minute default lifetime, burned on use.
- Open Cluster Management is the first spoke implementation, behind our own interface. A thin standalone Go agent covers non-Kubernetes locations.

### Custom resources (operator: Go, controller-runtime / kubebuilder)

Under ADR-0001 these are hub resources first (rows behind the API). The operator, which arrives with Counter-Strike 2 (#21), projects the ones a managed driver needs into the cluster; names and fields are unchanged.

- **`ManagedServer`** — the source of truth for one server. Named to avoid colliding with Agones' `GameServer` and because the framework *manages* servers it doesn't necessarily *run*. Carries `location`, `organization`, driver, adapter, trust level, curation state, ownership.
- **`Game`** — per-game spec: distribution (Steam app ID), persistence, updates, backups, hard/soft stat sanity bounds, default UI layout, and the operational concerns that must never leak into the core.
- Every top-level object carries an **`organization`** field defaulting to the built-in org. Single-tenant by design; the field is the seam for later. Do NOT build quotas or isolation until a real second tenant exists.

### Representation vs execution — lifecycle drivers

A `ManagedServer` records a server that exists somewhere; a **driver** controls it. Each driver declares a **capabilities flag** and the UI only shows what the driver supports.

- **Fully managed** — Agones underneath (port assignment, health, safe node drain). Agones is a hard dependency of the in-cluster path *only*; the framework must run without it for external-only hosts.
- **Cloud-VM** (in: DigitalOcean, Counter-Strike 2) — a single-tenant VM gravel creates, sizes, parks and destroys through the `cloud.Provider` interface (DigitalOcean first; AWS, Azure and Google Cloud behind the same interface later), the game under systemd from cloud-init, controlled over RCON and log push. The install lives on a detachable volume and a resize never touches disk; a vertical scaling policy walks a tier ladder (10 players → 20) only at a map change or match end ([ADR-0003](docs/adr/0003-cloud-vm-driver-behind-a-cloud-provider-interface.md)). The hub's **own** host is not a server: the `gravel` CLI makes it through the same interface, from outside, so it also works when there is no hub to recover ([ADR-0020](docs/adr/0020-the-hubs-own-host-made-by-the-cli-through-the-cloud-provider.md)).
- **External but reachable** — RCON / SSH for stats and commands, no lifecycle control.
- **Externally referenced** — registered so it shows in the UI; we can barely touch it.
- The local-execution driver has **two flavors**: container-based (Linux) and native-process-based (Windows / bare). War Dogs, if ever brought in-cluster, rides the native flavor.
- Transient servers: on-demand start, **auto-tear-down after N minutes empty**, join info in the web UI, Community trust by default. Built as **server leases** ([ADR-0023](docs/adr/0023-server-leases-a-server-for-a-match-on-request.md); in: a standing cloud-VM server or a pool of them, with the lease's own password, settings, a pinned plugin set with a vanilla fallback and a match config; a fresh VM per lease and Agones later).

### API — Connect (buf)

One protobuf definition serves gRPC, gRPC-Web, and plain HTTP-JSON. No separate gateway.

- gRPC/protobuf earns its place on three paths only: heavy service-to-service traffic, a schema-first contract for **third-party-written stats adapters**, and native **streaming** (stats events, hub↔spoke link).
- **The CLI consumes the HTTP-JSON API, not gRPC.** Smaller binary, and it proves the public surface is complete. Live log tailing is one-way server-streaming, which Connect covers over HTTP — no gRPC needed.
- Versioning rides the protobuf package; OpenAPI is emitted for the JSON side.
- Rate limits: per-user on authenticated calls, per-IP on the public surface (in since #13, with a trusted-proxy header for the client address); public leaderboard pages are cached and scraping is bounded, not blocked.

### Identity & accounts

- Internal user ID is the primary key. External providers (Steam, Xbox, Apple, Google, Discord, Patreon) are rows in a **linked-identities** table; the `(provider, subject)` pair is unique across the hub, and an append-only log records every registration, login, link and unlink.
- **Goth** (markbates/goth) for provider login. Ory Kratos/Hydra rejected as too heavy. Discord is the primary login (scope `identify` only; its Linked Roles verification adds `role_connections.write` and keeps no token) and Steam links by default; a provider's `login` flag is configuration. Sessions are server-side rows behind an opaque cookie, with no signing key; an attempt in progress is a row too, bound to the browser and consumed once ([ADR-0004](docs/adr/0004-sessions-login-and-the-owner-claim.md)).
- Two verification layers: provider login (Steam OpenID) and **proof of control**: a one-time code the player types in a game server's chat, which the server's log ties to their account ([ADR-0022](docs/adr/0022-proof-of-control-a-one-time-code-shown-on-a-channel.md); in: Counter-Strike 2's chat; RSI's bio and PUBG's custom matches as checked channels later).
- Proof hardening: CSPRNG code, ten-minute expiry, single-use, two-layer rate limits (codes asked for + codes presented), bound to the member, the server and, when proving again, the account.
- Account linking: one rule — a credential is only ever linked from inside an authenticated gravel session (the account page and then the provider's flow, or proof of control in game). A `(provider, subject)` already linked elsewhere is refused, never merged: no automatic email matching and no silent merges, because both are account takeovers waiting to happen. Unlinking a provider never loses the account, its history or its stats ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md); the rules land with local accounts in ADR-0026, #186).
- Human roles: five, as bundles of capabilities — member (the registered base, not a grant), moderator (people and disputes), operator (existing servers at their size), admin (everything that can cause spend: create, resize, spin up) and owner (exactly one; holds the keys, and hands them over in two steps, landing as admin). A grant may be scoped to one game. Owner and admin are gravel-native only: a synced Discord role or an app may grant moderator at most ([ADR-0027](docs/adr/0027-capabilities-five-roles-game-scope-and-ownership-transfer.md), #185). Every procedure checks one capability (`area:verb`, the same names as app scopes) since #184. In since #185; ownership transfer is #197.
- Machine identity: **SPIFFE/SPIRE all the way** — mTLS on internal gRPC, short-lived CLI tokens, behind a pluggable identity-provider interface. Deferred until the first second process (the first spoke); in-process drivers need no machine identity (ADR-0001).
- Account recovery: a **local account** (a username and a password; email optional, and only for recovery) is a provider like any other, so a hub needs no OAuth provider to have an owner, and losing a provider no longer loses the account: link a second one, or have the owner issue a set-password link. Registration is closed by default and staff create accounts (H1, ADR-0026, #186, #187). This replaces the v1 tradeoff that losing your only provider lost the account.
- Day-zero bootstrap: the hub mints a one-time owner-claim token at start while it is unowned and prints it to its own log; the owner logs in and claims it on the account page, or `gravel claim <token>` (the CLI, step 5) does over the API with a session. Single-use, expiring, bound to the logged-in user, and never minted again once the hub is owned ([ADR-0002](docs/adr/0002-hub-mints-the-owner-claim-token.md), ADR-0004).

### Data layer

- **Identity → Postgres** (CloudNativePG). Relational, uniqueness enforced at the DB level.
- **Stats → Postgres** first (TimescaleDB is an extension adopted on a measured signal, ADR-0001), **ClickHouse** later, behind a Go stats-store interface written in domain terms (write event, query aggregates over a time range). Never leak DB-specific features into the interface.
- Stats schema: fixed common fields (kills, deaths, playtime, score, match count) + an extensions map for game-specific fields, declared by each game's Game spec (`stats.extensions`, ADR-0033). **Version the core schema from day one.**
- Retention: TimescaleDB continuous aggregates + compression + retention policies. **Raw identity-linked events roll off at 13 months** (placeholder pending legal review); aggregates persist indefinitely.
- Hub backup/restore: the hub owns it (ADR-0001). WAL-G beside Postgres in the hub's own Postgres image: every WAL segment archived to object storage as it is written, a nightly base backup, a scripted restore to a wall-clock point, metrics the hub exposes for both, and a restore drill CI runs on every change ([ADR-0006](docs/adr/0006-backups-with-wal-g-beside-postgres.md)). The 2026-09-25 design gave this to the operator via CloudNativePG, which returns as an option when the operator exists.
- Configuration: one **Organization settings** resource, managed through the API, holds every host-configurable knob (Discord role mapping, token lifetimes, layout overrides, pseudonym provider, trust floors). No scattered ConfigMaps. In since #7 with the theme and navigation, and the Discord role mapping since #15: one JSON document on the organization, public to read, the owner writes it, and `gravel-hub settings apply` stores a committed manifest on the host, and `gravel settings apply` the same over the API (#201) ([ADR-0007](docs/adr/0007-organization-settings-one-resource-applied-from-a-manifest.md)).

### Stats adapters

- Each game's adapter implements the protobuf `StatsAdapter` contract: fetch stats, stream live events, describe schema. During primary development adapters are Go packages in this repo running in the hub process (ADR-0001); each becomes its own gRPC service in its own repo at the open-source cut, by `git subtree split`. The conformance suite is the contract either way.
- Adapters **self-register** with the hub on startup over SPIFFE-attested mTLS, advertising game, schema version, and capabilities; health-checked so dead adapters drop out.
- Ingestion reliability: event IDs + dedup (at-least-once), **on-disk durable local queues in v1**, backfill from logs as the backstop.
- **At-source signing in v1**: adapters sign each event batch with their SPIFFE-issued key so the hub verifies provenance.
- An adapter conformance test suite lets third parties prove they honor the contract.

### Trust, leaderboards & moderation

- Two trust tiers: **Official** (org-run, authoritative, feeds global leaderboards, player-visible badge) vs **Community** (local stats/leaderboards only). Admin promotion is the same switch as member-server curation (submitted → approved → featured → revoked).
- Leaderboard scopes are first-class: per-server, per-game, per-organization, global-across-Official — plus **time windows** (weekly, monthly, named seasons). Same engine, different filter. A season reset is a display boundary, never a deletion.
- Sanity bounds from the Game spec: hard bounds reject the impossible at ingestion; soft bounds flag the improbable for review. Applies to Official servers too.
- Fraud → an explicit, logged **purge** (bounded delete by server + time range). Normal demotion leaves history standing.
- Bans are keyed to Steam ID with scope (org-wide vs server-local), reason, expiry, issuer. Proactive push over RCON + startup pull; reactive re-push if a banned identity shows up in the stats stream. Immutable audit log. Alt evasion is an ongoing arms race, not solved in v1.
- **Unified admin review queue**: soft-bound flags, curation submissions, moderation reports, and promotion requests all land in one inbox with approve/reject + audit trail. Discord bot delivers notifications and optional quick actions; the web UI is authoritative.

### Player privacy

- Unlinked players appear on public boards as a **stable, per-identity pseudonym** (not reversible to the Steam ID), never their real Steam name, with a hover icon: "anonymized until claimed." Boards feel alive from day one without naming anyone who doesn't know they're there.
- Linking + opting in swaps the pseudonym for a chosen display name at render time; going private reverts it. Events never move.
- **Pluggable pseudonym provider**: default is a deterministic funny-name generator from a curated word list; an AI-backed provider can sit behind the same interface. Contract: deterministic, stable, unique per identity, safe for public, generated once and persisted.
- GDPR erasure: scrub email / Steam ID / display name, tombstone the user ID, re-key events to an irreversible anonymized token. Aggregates stay intact ("a deleted player"). Retention-for-ban-enforcement is a lawyer question.

### Donations & Discord

- **Patreon first** (OAuth link + webhooks + polling reconciliation). Membership state is tied to the user ID; benefit logic is separated from provider sync; pluggable payments interface for PayPal etc. later. We never process payments ourselves.
- Discord is an OAuth provider (linked identity) plus a bot that syncs roles from internal status (tier, achievements) using host-configurable mapping rules. In since #15 ([ADR-0008](docs/adr/0008-a-separate-bot-with-service-credentials.md)): the mapping is the Organization settings' `discord` section (a linked role, a role per provider, first-members recognition roles that are never taken back), the bot's role sync reconciles it on a schedule and on every link, and Discord's Linked Roles get their metadata from the hub's own verification flow, which keeps no token.

### Game specs & catalog

- A Game spec is a declarative **YAML manifest** — the same object the `Game` CRD describes. Adding a game needs no Go.
- **Game-spec-provider interface**: "given a game, produce a Game spec." **LinuxGSM** (Linux Game Server Manager — install/config/update/backup knowledge for ~200 dedicated servers) is the first provider. We reuse its per-game knowledge; we keep our own orchestration.
- Import produces a **draft** the admin edits freely. Edits are stored as an **overlay** on the imported base so upstream refreshes re-apply cleanly; conflicts are surfaced, never silently resolved.
- War Dogs and Counter-Strike specs are hand-authored reference examples. Community catalog lives in its own repo; games are added by pull request.
- A spec says where its game's stats may come from (`sources`: its servers, its publisher's API, first-party apps' participation, players' claims), and the hub refuses any other. A spec with no driver is a **server-less game** (#2): enabled like any game, with no servers, its page showing its participation.

### Web UI

- **templ + htmx** to start: server-rendered Go, no JS build pipeline, one deploy artifact (htmx is vendored into the binary; the CSP allows nothing inline or third-party). The pages consume the same Connect HTTP-JSON API, called in process, so a page can do only what the API allows and a later SPA is a front-end-only change ([ADR-0005](docs/adr/0005-the-web-ui-is-an-api-client.md)). A host's theme (tokens, logo, navigation links) is data behind a `ThemeSource`, rendered as `/theme.css`; axe runs over the pages in CI. The **admin dashboard** at `/admin` is the one exception to "no JS build": a React client of the same API, built with Vite and embedded in the binary, under the same CSP ([ADR-0029](docs/adr/0029-the-admin-dashboard-is-a-static-client-in-the-binary.md)).
- Per-game layout is **declarative data in the Game spec** (which stat cards, which leaderboard columns), rendered by the front end, host-overridable. The core stays game-agnostic.
- Grafana is optional and operator-facing only (ops/health dashboards). Player-facing pages are native and branded.

## Run the hub

Go 1.26, Node.js (the version in `web/admin/.nvmrc`) and podman (with podman-compose) are the prerequisites; `make tools` installs the pinned CLIs into `.bin/`.

```sh
make up          # build the image with ko, create dev secrets, start hub + Postgres 17, wait for /readyz
curl http://127.0.0.1:8080/healthz
make check       # what CI runs: gofmt, vet, buf lint, golangci-lint, govulncheck, generate drift, the dashboard's checks and build, tests, quadlet dry-run
make down
```

The hub logs a one-time owner-claim token on first start; log in and paste it on the account page, or call `ClaimOwnership` with the session cookie ([docs/hub.md](docs/hub.md)). Login needs a Discord application; the stack runs without one ([deploy/README.md](deploy/README.md)). Production runs the same image as rootless quadlet units. On a cloud VM, `gravel hub create` makes the host and, with `--profile stock`, installs those units on it ([docs/cli.md](docs/cli.md), [ADR-0020](docs/adr/0020-the-hubs-own-host-made-by-the-cli-through-the-cloud-provider.md)).

## Local dev & runnability

- "Clone, one command, it's running" is a first-class requirement. Never assume a managed cloud cluster: no hard dependency on cloud load balancers, storage classes, or external DNS.
- Four tiers, one hub: a single machine, Compose on a cloud box, a cloud VM the CLI makes, a Kubernetes cluster ([docs/tiers.md](docs/tiers.md)). The single-machine case always stays viable, and telemetry is optional at every tier ([ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md)).
- **`podman compose up` is the documented default** for the hub (rootless, on Fedora; ADR-0001). **Kind** is the CI target for the operator path (Podman-backed); a minimal DOKS cluster is where the operator is proven, with no game servers on it until it scales (ADR-0003). **OpenShift is also supported**, with OpenShift-specific features where available (CRC for a local OpenShift).
- Packaging: Helm chart + OLM bundle so it's a first-class OpenShift operator.

## Ops & release engineering

- Secrets: Kubernetes Secrets at minimum; External Secrets Operator / Vault later.
- Observability: structured logs + Prometheus metrics across operator, adapters, agents.
- Migrations: Postgres schema migration tool from day one; CRD versioning early.
- Releases: semver + cadence; signed images + SBOM via goreleaser and sigstore/cosign; CI stands the operator up against Kind on every change; CONTRIBUTING, code of conduct, DCO.
- Hub availability: **v1 is single hub + restore-from-backup.** HA (multi-replica API, CNPG replicas) is a supported future config, not a v1 requirement — the spokes-survive rule keeps the blast radius small.
- Version skew: core/operator/adapters upgrade as a coordinated rollout. The agent↔hub protocol is versioned and negotiated on connect; the hub supports agents a couple of minor versions back, and too-old agents are refused politely with a pointer to the new version.

## Scale target

- v1 reality: tens of servers, hundreds of concurrent players, single-to-low-tens of events/sec. **v1 is a correctness problem, not a scaling one.**
- Comfortable: ≤ ~100 servers, a few thousand concurrent, tens of events/sec → TimescaleDB, don't think about ClickHouse.
- Watch-it: several hundred servers, tens of thousands concurrent, hundreds of events/sec → instrument and pay attention.
- Trigger: sustained ~1,000+ events/sec **or** analytical queries missing their latency budget → ClickHouse. Migrate on a measured signal, never on a feeling.

## Explicit non-goals

- **Matchmaking** — belongs to the game or a dedicated service.
- **Player-facing allocation** — no "give me a match" queue in v1; the on-demand transient lifecycle stays.
- **Billing** — we integrate with donation platforms; we never process payments or hold payment state.
- **Anti-cheat** — lean on the game's own (VAC etc.); our sanity bounds protect leaderboard integrity, not the game.
- **Mod hosting** — a Game spec may say "run these mods" as config; we never store or serve mod files.
- **Mobile app** — deferred, not foreclosed; the HTTP-JSON API + OpenAPI make it a front-end project later.
- **Hub HA in v1** — see above.

## Test harness

A DigitalOcean droplet running Counter-Strike, deliberately cast as a **fake untrusted community member**. Double duty: first remote-spoke validation (outbound agent, stats over gRPC, `location` outside the hub cluster) and the untrusted-source path end to end (Community trust level, at-source signing verification, curation/moderation reach). Under ADR-0003 the harness VM is one the cloud-VM driver makes; the Counter-Strike 2 test server Hidden Token Gaming runs on a Droplet is that driver's first real server, not the harness.

## Repo layout (planned)

- **This repo (`gravel`) is the monorepo for the core:** operator, core API, CLI, web UI, agent — everything that versions and releases together. Today: `cmd/gravel-hub` and `internal/` (the hub), `cmd/gravel-bot` and the public `discord/` tree (the bot runtime, the hub client and the stock modules a host's bot imports; ADR-0008), `cmd/gravel` (the operator's CLI) with the public `hubvm/` (the hub host's cloud-init document and steps, the package a control plane provisions hubs through; ADR-0020, #211), `cloud/` (the cloud provider interface, its fake and conformance suite, and DigitalOcean; ADR-0003), `proto/` with `gen/`, `deploy/`, `docs/`.
- **Separate repos across the plugin seams:** stats adapters (one per game) and the community game catalog. The repo boundary is the plugin boundary. **Until the open-source cut, adapters and drivers live here** as packages behind the same interfaces (ADR-0001). Each game's client library (its RCON, feed or log protocol) lives under `games/<game>/` with no gravel imports, enforced by a lint rule, so it becomes a standalone Go module at the cut; `drivers/<game>/` and `adapters/<game>/` are the gravel-side packages that use it.
- Name rationale: `gsf` rejected (one letter off LinuxGSM's `GSM`), `grain` taken (grain-lang ships a `grain` binary), `grit` crowded, `gman` is Half-Life's. `gravel` is meaningful and effectively free; the only namesake is a small, low-activity Go build tool. "Gravel Server Manager = GSM" is a docs wink only, never the official expansion.

## Build order

Revised by [ADR-0001](docs/adr/0001-hub-first-kubernetes-later.md) (2026-10-08) and [ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md) (2026-10-13). Issues are grouped by Hidden Token Gaming's milestones: P1 Hub, P2 War Dogs, P4 Counter-Strike 2, H1 Hub as a product, P5 the server-less games, K1 the Kubernetes path.

1. Hub: Connect API, Postgres with migrations, config, health, metrics, UI skeleton, quadlets (#12, #14)
2. Identity: Discord and Steam login, `(provider, subject)` identities, sessions (#13, #5)
3. External-reachable driver and the War Dogs adapter, the stats store, boards and moderation (#16, #4, #3, #17, #18)
4. Composable Discord modules and OIDC for first-party apps (#15, #6), the participation API (#19)
5. `gravel` CLI: first `gravel hub`, the hub's own host through the cloud provider interface and its DigitalOcean implementation (#150, #35; ADR-0020); the thin HTTP-JSON client (`gravel login`, `claim` (ADR-0002), `whoami`, `fleet`, `servers`, `events`; #194, ADR-0031) came with step 6
6. **Hub as a product (H1, [ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md); #182):** local accounts on the identity spine (ADR-0026), capabilities with five roles, game scope and ownership transfer (ADR-0027), an events log with notifiers (ADR-0028), the CLI as an API client (ADR-0031), the admin dashboard as a static client in the binary (ADR-0029) with operator dashboards through the hub (ADR-0030), the Compose tier (#210), and the unplug test as the gate (#198); the telemetry store measured first (ADR-0032)
7. Operator + Agones as the fully managed driver, proven on a minimal DOKS cluster, after P5 (#21, #9; K1). In already: the cloud-VM driver with Counter-Strike 2 and vertical scaling at a map change, the Counter-Strike 2 adapter and the transient-server API as server leases (#36, #37, #20; ADR-0003, ADR-0023)
8. Standalone agent for machines gravel does not own, and the untrusted-member test harness

## Open threads that need the outside world

- **Design deltas from HTG (filed 2026-10-01, sequenced 2026-10-08):** #2 server-less games · #3 stats provenance · #4 inbound push ingestion · #5 identity pairs and proof-of-control · #6 OIDC for first-party apps · #7 branding and navigation · #8 publisher guardrails · #9 managed-path realities. The plan behind them is `hidden-token-gaming/handbook` `docs/plan.md` (private).
- **DigitalOcean (ADR-0003, 2026-10-08; ADR-0020, 2026-10-11):** #35 cloud provider interface and the DigitalOcean implementation and #150 `gravel hub` (the hub's own host; Hidden Token Gaming's hub moves onto it, hidden-token-gaming/deploy#93) · #36 cloud-VM driver (in: the manual resize and auto-park are #37's primitives) · #37 vertical scaling policy. HTG's side: deploy#108 the stack and the measured region, deploy#109 the minimal DOKS cluster, deploy#110 the Counter-Strike 2 test Droplet.
- **H1, hub as a product (2026-10-12):** #182 tracks the gravel side of hidden-token-gaming/.github#59; [ADR-0025](docs/adr/0025-hub-as-a-product-the-unplug-test-tiers-and-personas.md) is the frame, and ADR-0026 to 0036 land with their issues.

- **Lawyer:** raw-event retention (13-month placeholder), retention-for-ban-enforcement under GDPR, ToS + privacy policy for the public site.
- **War Dogs:** stats confirmed to exist — pin down the exact format before building its adapter.
- ~~**Stake the name:** GitHub org + domain for gravel.~~ **GitHub org staked 2026-10-02:** [`gravel-project`](https://github.com/gravel-project), home of this repo and, later, `gravel-catalog` and the `gravel-adapter-*` repos. The domain is still open.
