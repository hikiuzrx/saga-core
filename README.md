<p align="center">
  <img src="assets/banner.gif" alt="saga: the four tiles of the logo assemble, the wordmark slides in, then the tagline: a distributed, local-first hospital network" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/local--first-00D084?style=flat-square" alt="local-first" />
  <img src="https://img.shields.io/badge/no%20central%20server-00D084?style=flat-square" alt="no central server" />
  <img src="https://img.shields.io/badge/mTLS-everywhere-16181F?style=flat-square&labelColor=00D084" alt="mTLS everywhere" />
  <img src="https://img.shields.io/badge/chaos%20checks-31%2F31-16181F?style=flat-square&labelColor=00D084" alt="chaos checks: 31 of 31 passed" />
  <br />
  <img src="https://img.shields.io/badge/Go-16181F?style=flat-square&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/NATS%20JetStream-16181F?style=flat-square&logo=natsdotio&logoColor=27AAE1" alt="NATS JetStream" />
  <img src="https://img.shields.io/badge/PostgreSQL-16181F?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/etcd%2Fraft-16181F?style=flat-square&logo=etcd&logoColor=419EDA" alt="etcd/raft" />
  <img src="https://img.shields.io/badge/gRPC-16181F?style=flat-square&logo=grpc&logoColor=4285F4" alt="gRPC" />
  <img src="https://img.shields.io/badge/React-16181F?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Incus-16181F?style=flat-square&logo=linuxcontainers&logoColor=F47C20" alt="Incus" />
</p>

<p align="center">
  <b>No center, no single point of failure.</b> Every hospital runs on its own and keeps working offline.
  <br />
  <a href="#system-design"><b>System design</b></a> · <a href="#chaos-engineering"><b>Chaos demo</b></a> · <a href="#run-it"><b>Run it</b></a>
</p>

<br />

<p align="center">
  <img src="assets/screens.png" alt="saga's screens dealt out like a hand of cards: patients, workflows, the network map and backups" width="100%" />
</p>

<br />

What happens to a hospital when the internet goes down? In most systems, it stops. In saga, every hospital runs its own complete node: it keeps treating patients offline and syncs with the other hospitals over mutual TLS when the links come back. Hospitals talk to each other directly. No node stores another node's records.

## Take the tour

<p align="center">
  <img src="assets/tour-app.gif" alt="The app: the network map of four hospitals, the patients list, workflows between hospitals and the backups and recovery panel" width="100%" />
  <br />
  <sub><b>The app</b> · the network map, patients, workflows between hospitals, and backups held by the neighbours</sub>
</p>

## What's inside

- **Patient records and sharing.** Each record has one home hospital that orders its changes. Sharing is read-only, with a purpose and an expiry.
- **Workflows between hospitals.** Blood transfers, ICU transfers, ventilator loans, second opinions. Danger levels set the deadline, and unanswered requests escalate.
- **Beds and resources.** See what nearby hospitals have free, and borrow it.
- **Departments, roles and permissions.** Every page is scoped to your department and role.
- **Outbreak surveillance and federated learning.** Models train across hospitals. Patient data never leaves its home node.
- **Backups on your neighbours.** Each hospital's database is encrypted and copied to two others. A lost hospital is rebuilt from those copies.
- **A tamper-evident audit trail,** and three languages: French, English and Arabic (RTL).

## System design

### One hospital, one complete node

<p align="center">
  <img src="assets/design-node.gif" alt="One hospital node assembling: web app, Go node, NATS JetStream, backup agent, PostgreSQL and PD with Raft, all behind the node's own intermediate CA" width="100%" />
</p>

Each hospital runs the whole stack on its own LAN and works offline:

| | Piece | Does |
| :---: | --- | --- |
| 🖥️ | **Web app** | React, Vite, TanStack Router and Query. Talks to its own node over HTTP. |
| ⚙️ | **Node** (Go) | HTTP API, outbox relay, NATS consumers, gRPC, mTLS. |
| 🐘 | **PostgreSQL** | The source of truth. A business change and its event are written in one transaction. |
| 📨 | **NATS JetStream** | This hospital's `OUT_<node>` stream of targeted events. |
| 🧠 | **PD** | The Placement Driver, on etcd/raft. It holds network metadata only, never patient data. |
| 💾 | **Backup agent** | WAL archiving, `age` encryption, ECDSA signatures, sent over gRPC. |
| 🔐 | **PKI** | The node's own intermediate CA issues every service certificate. TLS 1.3 with mutual auth everywhere. |

### The whole network

Hospitals connect directly. There is no hub, and no node stores another node's records.

<p align="center">
  <img src="assets/design-mtls.gif" alt="Three hospitals linking up; a mutual TLS handshake checklist completes before they start talking" width="100%" />
</p>

<h4 align="center">01 · Before any byte, both sides prove who they are</h4>
<p align="center"><sub>Both sides send their certificate chain and check the other's up to the offline root, then TLS 1.3 starts.</sub></p>

<br />

<p align="center">
  <img src="assets/design-join.gif" alt="A fourth hospital joins through any member; the Raft members agree and the network becomes a mesh with no center" width="100%" />
</p>

<h4 align="center">02 · A new hospital joins through any member</h4>
<p align="center"><sub>The Raft members agree, the newcomer starts as a learner, and every hospital links to it. Many hospitals, one network, no center.</sub></p>

<br />

<p align="center">
  <img src="assets/design-outbox.gif" alt="An event moves from the outbox through the relay and the OUT_NODE-A stream into the peer's inbox" width="100%" />
</p>

<h4 align="center">03 · Sent once, applied once, even through an outage</h4>
<p align="center"><sub>Outbox → relay → <code>OUT_NODE-A</code> → the peer's inbox. If Oran is offline, the event waits in Alger's stream. Duplicates are dropped by event id.</sub></p>

<br />

<p align="center">
  <img src="assets/design-pd.gif" alt="The PD Raft cluster: one leader, two voters and learners, with what it stores and what happens when the majority is lost" width="100%" />
</p>

<h4 align="center">04 · Who is in the network? Raft decides</h4>
<p align="center"><sub>Modeled on TiDB's Placement Driver. Without a majority PD rejects writes, but every hospital keeps running on its cached member list.</sub></p>

<br />

<p align="center">
  <img src="assets/design-pki.gif" alt="The chain of trust: an offline root CA, one intermediate CA per hospital, short-lived service certificates" width="100%" />
</p>

<h4 align="center">05 · A stolen hospital can only impersonate itself</h4>
<p align="center"><sub>An offline root signs one name-constrained intermediate per hospital. Service certificates last 30 days, and one hospital can be revoked without touching the rest.</sub></p>

<br />

<p align="center">
  <img src="assets/design-backups.gif" alt="Backups are captured, sealed, placed on two peers and confirmed by a quorum" width="100%" />
</p>

<h4 align="center">06 · Backups on your neighbours, that your neighbours can't read</h4>
<p align="center"><sub>Capture → seal → place → quorum. Each backup goes to two peers, in different cities when possible. A hospital that burns down is rebuilt from them.</sub></p>

<br />

<p align="center">
  <img src="assets/design-workflows.gif" alt="Workflows inside one hospital, across the network, or both, with steps and deadlines" width="100%" />
</p>

<h4 align="center">07 · Hospitals work together through workflows</h4>
<p align="center"><sub>Define → publish to peers → launch with a deadline → accept or fulfil → log and receipts. The nearest hospitals are asked first, and nobody waits forever.</sub></p>

<br />

<p align="center">
  <sub>Deeper reading: <a href="docs/architecture.md">architecture</a> · <a href="docs/nats-architecture.md">NATS</a> · <a href="docs/events.md">events</a> · <a href="docs/pki-and-mtls.md">PKI and mTLS</a> · <a href="docs/service-discovery.md">service discovery</a> · <a href="docs/backups.md">backups</a> · <a href="docs/recovery.md">recovery</a> · <a href="docs/federated-learning.md">federated learning</a> · <a href="docs/adr">ADRs</a></sub>
</p>

### Infrastructure

<p align="center">
  <img src="assets/design-vps.gif" alt="Four hospitals on one VPS, each in its own Incus container and bridge, linked only through a self-hosted ngrok relay" width="100%" />
</p>

<h4 align="center">Four hospitals on one VPS, isolated like four cities</h4>

- **Each hospital** is a Docker Compose stack (postgres, migrate, nats, pd, node, backup, web) inside its own Incus system container on its own bridge. nftables blocks all direct traffic between bridges.
- **The relay** is a self-hosted ngrok in its own container. Each hospital dials out through its own uplink tunnel. The relay only forwards bytes, so mTLS stays end to end.
- **Browsers** reach `node-<h>.<ip>.sslip.io` over HTTPS with a Let's Encrypt certificate, so no domain is needed. Staff on site use the local door (`:300N`), which works without an uplink.
- **GitHub Actions** builds the images, pushes them to GHCR and rolls them out one hospital at a time. Each hospital must be healthy before the next starts.

<p align="center">
  <img src="assets/design-operations.gif" alt="What runs itself, and what still works when the network, the PD majority, the relay or the offline root is gone" width="100%" />
</p>

<h4 align="center">Nobody reconfigures it when the network changes</h4>
<p align="center"><sub>Membership, leases, links, NATS permissions and backup placement all follow PD. New certificates are hot-reloaded without a restart.</sub></p>


## Chaos engineering

<p align="center">
  <img src="assets/chaos-intro.gif" alt="Let's break it: the saga chaos demo, four hospitals each in its own container, linked only through a self-hosted relay, with seven acts" width="100%" />
</p>

<p align="center">
  <b>Design claims are cheap, so we injected real faults.</b>
  <br />
  <sub>A real recording: four hospitals on one VPS, each in its own container, linked only through a self-hosted relay. Pumba injects the faults: netem packet loss and delay, container kills and pauses. Every act shows the network before, during and after the fault, then runs automated checks.</sub>
</p>

<br />

<p align="center">
  <img src="assets/chaos-act1.gif" alt="Act 1: Oran's uplink is cut; the network map shows it offline while it keeps working inside the hospital" width="100%" />
</p>

<h4 align="center">Act 1 · A hospital loses its internet</h4>
<p align="center"><sub>Oran's uplink is cut for 60 seconds (100% packet loss). Oran keeps working inside the hospital, Alger and Constantine see it go offline, and a message sent to Oran waits and arrives exactly once.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act2.gif" alt="Act 2: the PD leader is stopped, a new leader is elected and the consoles keep working" width="100%" />
</p>

<h4 align="center">Act 2 · The PD leader crashes</h4>
<p align="center"><sub>The PD leader's process is stopped. The two others elect a new leader within seconds, and the crashed PD comes back as a follower and catches up. Consoles are not affected.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act3.gif" alt="Act 3: two of three PD voters stop; hospitals keep exchanging messages from their cached member list" width="100%" />
</p>

<h4 align="center">Act 3 · PD loses its majority</h4>
<p align="center"><sub>Two of the three PD voters stop. PD cannot decide anything any more, but hospitals never block on it: they keep exchanging messages from their cached member list, and PD heals when the voters return.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act4.gif" alt="Act 4: Alger's and Oran's links get 800 ms of delay and 300 ms of jitter; everything keeps working" width="100%" />
</p>

<h4 align="center">Act 4 · A slow, unreliable network</h4>
<p align="center"><sub>Alger's and Oran's links get 800 ms of delay and 300 ms of jitter. Everything gets slower, nothing breaks, and PD keeps its leader.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act5.gif" alt="Act 5: Constantine's PostgreSQL is frozen; the other hospitals are unaffected" width="100%" />
</p>

<h4 align="center">Act 5 · A database freezes</h4>
<p align="center"><sub>Constantine's PostgreSQL is frozen for 45 seconds. Its console errors while frozen, the other hospitals are unaffected, and its outbox drains and WAL archiving resumes when it thaws.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act6.gif" alt="Act 6: one of Alger's backup replicas stops; Alger queues for it and it catches up on return" width="100%" />
</p>

<h4 align="center">Act 6 · A backup replica goes away</h4>
<p align="center"><sub>One of Alger's backup replicas is stopped. Alger keeps archiving and queues for the missing replica, which catches up in order when it returns. The replica's files are encrypted, so it cannot read Alger's data.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-act7.gif" alt="Act 7: CHU Tlemcen is created on the VPS, admitted by PD as a learner, and every hospital links to it" width="100%" />
</p>

<h4 align="center">Act 7 · A new hospital joins the network</h4>
<p align="center"><sub>Tlemcen is created on the VPS, signed on the admin's laptop (the root key never leaves it), then started. PD admits it as a learner, every hospital links to it, and its backups are placed on two peers.</sub></p>

<br />

<p align="center">
  <img src="assets/chaos-scorecard.png" alt="Scorecard: all seven acts passed, 31 of 31 checks" width="100%" />
  <br />
  <sub><b>31 of 31 checks passed</b> · faults injected with Pumba on 4 hospitals behind a self-hosted ngrok relay</sub>
</p>

```bash
deploy/chaos/demo.sh            # the narrated 7-act demo (Enter between steps), or --auto 8
make test-chaos                 # mesh tests against the local stack
make partition H=a / heal H=a   # cut a hospital off by hand, then reconnect it
```


## Run it

You need Docker with Compose v2, Go 1.27+, `openssl` and `make`. Node.js 22+ and pnpm are only needed to work on `web/` outside Docker. The full stack is 22 containers, so give the VM at least 4 CPUs and 8 GB (`colima start --cpu 4 --memory 8`).

```bash
make certs    # dev-only PKI: root, an intermediate per node, service certs
make gen      # sqlc + protobuf code generation (pinned Docker images, nothing to install)
make up       # start hospitals a, b and c and wait until healthy
make status   # each node's /healthz
```

Then open http://localhost:3001, :3002 and :3003, one web console per hospital.

Membership comes from PD, not from a static peer list. pd-a bootstraps, and pd-b and pd-c join through seeds. Each node caches the member list on disk, and `/healthz` shows where it came from (`cluster.source`: `pd` or `cache`).

<details>
<summary><b>Make targets</b></summary>

| Target | Does |
| --- | --- |
| `make check` | The one gate: AI environment, architecture, gofmt, Go tests, web typecheck and build |
| `make gen` | sqlc and protobuf/gRPC code |
| `make gen-openapi` / `make gen-openapi-ts` | Go models / web types from `backend/api/openapi.yaml` |
| `make certs` | Dev-only per-node PKI |
| `make certs-node NODE=node-d` | Admit one more node and issue its certs |
| `make certs-renew` / `certs-list` / `certs-clean` | Reissue service certs / show expiries / delete `deploy/pki/out` |
| `make build` | Compile Go and build every Docker image, the trainer included |
| `make up` / `make down` | Start and wait until healthy / stop, keeping volumes |
| `make clean` | Stop and **delete all volumes** |
| `make logs [S=node-a]` / `make status` | Follow logs / each node's `/healthz` |
| `make test` / `make test-chaos` | `go vet` and unit tests / mesh tests against the running stack |
| `make seed H=a` | Reset hospital `a` to the demo data |
| `make partition H=a` / `make heal H=a` | Cut node `a` off every other node / reconnect it |
| `make cut A=a B=b` / `make link A=a B=b` | Cut / restore the link between two nodes |
| `make recover NODE=node-b` | Recover a destroyed node after revoke and re-admit |
| `make drill-restore` / `drill-decommission` / `drill-pd-quorum` | Recovery drills |
| `make trainer-build` / `trainer-test` / `trainer-sim` | Federated-learning trainer image, tests and simulation |
| `make migrate-new NAME=create_x` | New goose migration |
| `make new-feature NAME=x` | New web feature module |
| `make hooks` | Enable the git hooks for this clone |

The `certs*` targets are a dev shortcut that runs both the node and offline sides on one machine. For real nodes, follow the [production admission runbook](docs/pki-and-mtls.md#production-admission-runbook).

</details>

<details>
<summary><b>Ports (host)</b></summary>

| Service | hospital a | hospital b | hospital c |
| --- | ---: | ---: | ---: |
| web | 3001 | 3002 | 3003 |
| node HTTP | 8081 | 8082 | 8083 |
| pd HTTP | 7081 | 7082 | 7083 |
| pd gRPC (mTLS) | 7001 | 7002 | 7003 |
| postgres | 5441 | 5442 | 5443 |
| nats client | 4231 | 4232 | 4233 |
| nats monitoring | 8231 | 8232 | 8233 |

NATS client ports require TLS 1.3 and a client certificate from the dev PKI. Postgres credentials (dev only): `saga` / `saga`, database `saga`.

</details>

## Deploy

```bash
deploy/vps/vps.sh bootstrap                                                  # on a fresh Ubuntu VPS, once
VPS_IP=<ip> deploy/vps/admit.sh a "CHU Mustapha" Algiers 36.7538 3.0588      # admit each hospital from the laptop
deploy/vps/vps.sh status
```

The root key never leaves the laptop: only the CSR and the signed bundle travel. CD rolls out one hospital at a time. See [deploy/vps](deploy/vps/README.md).

## Stack

Go · gRPC · NATS JetStream · PostgreSQL with sqlc and goose · etcd/raft · React, Vite and TanStack Router and Query · Docker · Incus · a self-hosted ngrok relay · Let's Encrypt · GitHub Actions · Pumba for chaos.

```
backend/   Go module: cmd/{node,pd}, internal/{node,pd,platform}, db/migrations, proto, api/openapi.yaml
web/       Vite + React app, one folder per feature in src/features
trainer/   federated-learning trainer image
deploy/    compose, Dockerfiles, NATS configs, dev PKI, backups, chaos, VPS kit
docs/      architecture and ADRs
guides/    the engineering rules (index: AGENTS.md)
```

Claude Code works here under guardrails: rules in [guides/](guides/README.md), hooks, architecture checkers, git hooks and one gate, `make check`. See [ai-workflow](guides/general/ai-workflow.md).

<br />

<p align="center"><sub>Built for DevFest Algiers 2026 by hikiuzrx, BenAbdou1001, YacineMK and khiro45</sub></p>
