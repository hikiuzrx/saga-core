<p align="center">
  <img src="assets/logo.svg" width="76" alt="" />
</p>

<h1 align="center">saga</h1>

<p align="center">
  <b>A distributed, local-first hospital network.</b> No center, no single point of failure.
  <br />
  <a href="#chaos-engineering"><b>Watch it survive the chaos →</b></a>
</p>

<br />

<p align="center">
  <img src="assets/screens.png" alt="saga's screens dealt out like a hand of cards: patients, workflows, the network map and backups" width="100%" />
</p>

<br />

What happens to a hospital when the internet goes down? In most systems, it stops. In saga, every hospital runs its own complete node: it keeps treating patients offline and syncs with the other hospitals over mutual TLS when the links come back. Hospitals talk to each other directly. No node stores another node's records.

## Take the tour

<p align="center">
  <img src="assets/tour-intro.gif" alt="The saga mark assembles from four tiles, then the question: what happens to a hospital when the internet goes down?" width="100%" />
  <br />
  <sub><b>The idea</b> · local-first, distributed, no central server, no single point of failure</sub>
</p>

<br />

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

<p align="center">
  <img src="assets/tour-design.gif" alt="The system design building up: one hospital node, mutual TLS between nodes, a new hospital joining, then the full network with no center" width="100%" />
  <br />
  <sub><b>From one node to the network</b> · one hospital, mutual TLS, a new member joining, many hospitals with no center</sub>
</p>

### One hospital, one complete node

<p align="center">
  <img src="assets/design-node.png" alt="One hospital node: web app, Go node, NATS JetStream, backup agent, PostgreSQL and PD with Raft, all behind the node's own intermediate CA" width="100%" />
</p>

Each hospital runs on its own LAN and works offline:

| Piece | Does |
| --- | --- |
| **Web app** | React, Vite, TanStack Router and Query. Talks to its own node over HTTP. |
| **Node** (Go) | HTTP API, outbox relay, NATS consumers, gRPC, mTLS. |
| **PostgreSQL** | The source of truth. A business change and its event are written in one transaction. |
| **NATS JetStream** | This hospital's `OUT_<node>` stream of targeted events. |
| **PD** | The Placement Driver, on etcd/raft. It holds network metadata only, never patient data. |
| **Backup agent** | WAL archiving, `age` encryption, ECDSA signatures, sent over gRPC. |
| **PKI** | The node's intermediate CA issues the gRPC, NATS, PD and backup certificates. Everything uses TLS 1.3 with mutual auth. |

### The whole network

<table>
  <tr>
    <td width="50%"><img src="assets/design-mtls.png" alt="Mutual TLS handshake between hospitals" /><br /><sub><b>Before any byte, both sides prove who they are.</b> Each side sends its chain and verifies the other's up to the offline root. The intermediate must not be revoked.</sub></td>
    <td width="50%"><img src="assets/design-join.png" alt="A new hospital joining through any member" /><br /><sub><b>A new hospital joins through any member.</b> The Raft members agree, and the newcomer starts as a learner.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/design-outbox.png" alt="Outbox, relay, NATS stream and inbox" /><br /><sub><b>Sent once, applied once, even through an outage.</b> Outbox, then relay, then <code>OUT_NODE-A</code>, then the peer's inbox. Duplicates are dropped by event id. Poison messages go to dead letters.</sub></td>
    <td><img src="assets/design-pd.png" alt="PD Raft cluster with voters and learners" /><br /><sub><b>Who is in the network? Raft decides.</b> Modeled on TiDB's Placement Driver: 3 or 5 voters, everyone else a learner. Without a majority, PD rejects writes, but every hospital keeps running on its cached member list.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/design-pki.png" alt="Offline root CA, per-hospital intermediate CA, short-lived service certificates" /><br /><sub><b>A stolen hospital can only impersonate itself.</b> An offline root signs one name-constrained intermediate per hospital. Service certificates last 30 days, and one intermediate can be revoked without affecting the others.</sub></td>
    <td><img src="assets/design-backups.png" alt="Backups captured, sealed, placed on two peers and confirmed by quorum" /><br /><sub><b>Backups on your neighbours, that your neighbours can't read.</b> Capture, seal, place, quorum. Rendezvous hashing picks two peers in different cities when possible.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="assets/design-workflows.png" alt="Workflows inside one hospital, across the network, and both" /><br /><sub><b>Hospitals work together through workflows.</b> Define a workflow, publish it to peers, launch it with a deadline, then accept or fulfil it. Every run leaves a log and receipts. Requests go to the nearest hospitals first, and nobody waits forever.</sub></td>
  </tr>
</table>

Deeper reading: [architecture](docs/architecture.md) · [NATS](docs/nats-architecture.md) · [events](docs/events.md) · [PKI and mTLS](docs/pki-and-mtls.md) · [service discovery](docs/service-discovery.md) · [backups](docs/backups.md) · [recovery](docs/recovery.md) · [federated learning](docs/federated-learning.md) · [ADRs](docs/adr)

### Infrastructure

<p align="center">
  <img src="assets/design-vps.png" alt="Four hospitals on one VPS, each in its own Incus container and bridge, linked only through a self-hosted ngrok relay" width="100%" />
  <br />
  <sub><b>Four hospitals on one VPS, isolated like four cities</b> · Incus system containers, one bridge each, nftables between them, one self-hosted relay</sub>
</p>

- **Each hospital** is a Docker Compose stack (postgres, migrate, nats, pd, node, backup, web) inside its own Incus system container on its own bridge. nftables blocks all direct traffic between bridges.
- **The relay** is a self-hosted ngrok in its own container. Each hospital dials out through its own uplink tunnel. The relay only forwards bytes, so mTLS stays end to end.
- **Browsers** reach `node-<h>.<ip>.sslip.io` over HTTPS with a Let's Encrypt certificate, so no domain is needed. Staff on site use the local door (`:300N`), which works without an uplink.
- **GitHub Actions** builds the images, pushes them to GHCR and rolls them out one hospital at a time. Each hospital must be healthy before the next starts.

<p align="center">
  <img src="assets/design-operations.png" alt="What runs itself and what still works when the network, PD majority, relay or offline root is gone" width="100%" />
  <br />
  <sub><b>Nobody reconfigures it when the network changes</b> · membership, leases, links, NATS permissions and backup placement all follow PD</sub>
</p>

## Chaos engineering

<p align="center">
  <img src="assets/design-chaos.png" alt="Design claims are cheap, so we injected real faults: seven acts" width="100%" />
</p>

Design claims are cheap, so we injected real faults. Pumba runs inside each hospital's container and causes netem packet loss and delay, container kills and pauses. Every act shows the network before, during and after the fault, then runs automated checks.

1. A hospital loses its internet
2. The PD leader crashes
3. PD loses its majority
4. A slow, unreliable network (800 ms delay, 300 ms jitter)
5. A database freezes
6. A backup replica goes away
7. A new hospital joins the running network

<p align="center">
  <img src="assets/tour-chaos.gif" alt="Act 7: CHU Tlemcen is created on the VPS, admitted by PD as a learner, every hospital links to it, and the scorecard shows 31 of 31 checks passed" width="100%" />
  <br />
  <sub><b>Act 7, a new hospital joins the network</b> · created on the VPS, signed on the admin's laptop, admitted as a learner. <b>31 of 31 checks passed.</b></sub>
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
