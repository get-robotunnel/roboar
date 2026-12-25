# RoboAR | Robot Agent Registry

RoboAR is a registry for agent identities, capabilities and discovery metadata. A listing can tell a client that a camera supports panning and where to reach it. It cannot tell the client whether it may move the camera.

[ReinLatch](https://reinlatch.link) focuses on **delegation and revocation of robot control authority**. A future grant could refer to a capability described here. The registry does not enforce grants on the robot or confirm revocation.

**Self-hosted examples.** The former registry host is retired. Replace the example addresses with services you control. Set `ROBOAR_REGISTRY_URL` before importing the SDK to avoid its historical fallback. Start the local registry using the self-hosting steps below. For a remote deployment, use your verified HTTPS REST base including `/v1` for both `REGISTRY_BASE_URL` (server) and `ROBOAR_REGISTRY_URL` (client). The project website is separate.

```bash
# From the repository root, in the client shell
pip install ./sdk/python
export ROBOAR_REGISTRY_URL=http://localhost:8090/v1
```

```python
from roboar import Agent, Capability
import asyncio

agent = Agent(
    name="lidar-agent",
    mcp_host="127.0.0.1",
    capabilities=[
        Capability("get_scan", "Get a LiDAR point-cloud frame", permission="public"),
        Capability("stream_scan", "Stream continuous scans", permission="paid",
                   pricing={"model": "per_minute", "amount": 0.005, "token": "USDC"}),
    ]
)

@agent.capability("get_scan")
async def get_scan(params):
    return {"pcd_data": "<base64 encoded PCD>"}

asyncio.run(agent.start())
# The local MCP listener uses port 11412. Only get_scan has a handler here.
```

---

## What the Robot Agent Registry (RAR) does

RAR stores **identity + discovery metadata + capability definitions + payment terms**. It deliberately does nothing else:

| What RAR does | What RAR doesn't do |
|---|---|
| Store who agents are (Ed25519 identity) | Relay traffic — that's a separate tunnel service |
| Store what they can do (capabilities) | Custody funds — that's x402 on-chain |
| Store how to reach them (tunnel endpoint) | Execute capabilities — that's the agent itself |
| Let anyone discover online agents | Provide network reachability to a listed agent |

RAR is infrastructure, not a product UI. Its primary interface is a REST API; its AI-agent interface is an MCP server.

---

## Three paths to registration

### 1. Robot agent

The `Agent` class handles everything: keypair generation, registration, MCP server, heartbeat.

```python
from roboar import Agent, Capability
import asyncio

agent = Agent(name="my-robot", mcp_host="127.0.0.1", capabilities=[Capability("ping", "Returns pong")])

@agent.capability("ping")
async def ping(params): return {"result": "pong"}

asyncio.run(agent.start())
```

After registration, query the configured registry to check discovery. The loopback listener keeps this example local. Remote callers need a reachable endpoint.

### 2. Human / CLI identity (1 command)

```bash
roboar identity create --name "Russell's Laptop"
# Generates Ed25519 keypair, registers a principal identity
# → agent_id + owner_id, stored locally
```

Human-side agents (laptops, phones, CLI tools) register as `principal` identities — they have agent IDs and can be authorized to call robot capabilities, but don't appear in public discovery by default.

### 3. AI agent (MCP)

Add the registry MCP server to any MCP client (Claude, etc.):

```
https://registry.example.org/mcp
```

Available tools: `search_robot_agents`, `get_agent_details`, `get_connection_info`, `check_capability_price`, `register_identity`.

```
User: "Find an online robot with a LiDAR sensor"
Claude: [calls search_robot_agents(query="LiDAR", online_only=true)]
       → agt_B — lidar-agent — online — get_scan (public), stream_scan ($0.005/min)
```

---

## Payment terms and permissions

A capability marked `paid` can advertise a price. The example Python agent returns HTTP 402 with payment terms if the payment header is absent. It does not verify settlement. Treat `authenticated` and `owner_only` as labels until your deployment enforces the corresponding checks. Keep these examples isolated from live actuators and funds.

---

## Discovery

Public — no authentication required.

```bash
# Full-text search
curl "https://registry.example.org/v1/discover/agents?q=lidar&online=true"

# Get one agent's full details and connection info
curl "https://registry.example.org/v1/discover/agents/agt_xxx"
```

```json
{
  "agent_id": "agt_xxx",
  "name": "lidar-agent",
  "status": "online",
  "wallet_address": "0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed",
  "connection": {
    "tunnel_endpoint": "rt://tunnel.example.org/agt_xxx",
    "mcp_endpoint": "https://tunnel.example.org/mcp/agt_xxx"
  },
  "capabilities": [
    { "name": "get_scan", "permission": "public" },
    { "name": "stream_scan", "permission": "paid", "pricing": { "amount": 0.005 } }
  ]
}
```

---

## Calling a remote agent

```python
from roboar import AgentClient
import asyncio

async def main():
    client = AgentClient("https://tunnel.example.org/mcp/agt_xxx")
    result = await client.call("get_scan", {})
    print(result)  # {"pcd_data": "..."}

asyncio.run(main())
```

Use the reachable MCP endpoint from your deployment. A tunnel or proxy must be configured separately if the caller cannot reach the agent directly.

---

## Owner claim

A self-registered agent starts out unclaimed. Use `POST /v1/agents/:agent_id/claim` with the owner’s public key (`owner_public_key`) and signature over the agent ID (`signature_over_agent_id`). The claim associates the agent with an owner in the registry. Control delegation and fund management are separate concerns.

---

## Protocol boundaries

Three protocols, each at its own layer:

| Protocol | Layer | Who uses it | What it does |
|---|---|---|---|
| **REST** | Management | Agent → Registry | Register, heartbeat, config sync |
| **MCP** | Work interface | Caller → Agent | Invoke capabilities |
| **Tunnel** | Transport | Transparent | Move bytes from A to B |

Registration is always REST. MCP is the work interface, not the registration interface.

---

## Self-hosting

RAR needs only one binary and one Postgres database.

```bash
# 1. Database
createdb roboar
export REGISTRY_BASE_URL=http://localhost:8090/v1
export DATABASE_URL="postgres://localhost:5432/roboar?sslmode=disable"
export JWT_SIGNING_KEY="$(openssl rand -hex 32)"

# 2. Run (migrations apply automatically on boot)
go run ./cmd/registry
# → listening on :8090

# 3. Verify from a second terminal
curl http://localhost:8090/v1/discover/agents
```

Point the SDK at your instance:

```python
from roboar import Agent
agent = Agent(name="my-robot", capabilities=[], registry_url="http://localhost:8090/v1", mcp_host="127.0.0.1")
```

Or the CLI:

```bash
roboar identity create --name "My Laptop" --registry-url http://localhost:8090/v1
```

---

## Repository layout

```
cmd/registry/           Server entry point (Gin, :8090, auto-migrations)
internal/
  server/               Router + middleware
  auth/                 Ed25519 verify · JWT · bcrypt · Agent-Signature · EVM wallet
  store/                pgxpool data access
  model/                Entity types
  ids/                  Prefixed nanoid helpers (usr_/plt_/agt_/cap_)
db/migrations/          SQL schema (embedded, applied in order on boot)
sdk/python/roboar/
  robot_agent.py        Agent, Capability — self-register, MCP server, heartbeat
  agent_client.py       AgentClient — call remote agents
  agent.py              PlatformAgent — managed platform SDK (owner-provisioned)
  keys.py               Ed25519 keypair management (~/.roboar/)
  cli.py                roboar CLI (unified: auth, platform, identity, discover, agent)
```

## API reference

REST base URL: `https://registry.example.org/v1`. The registry MCP endpoint is at the host root (`https://registry.example.org/mcp`).

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/agents` | none | Self-register by Ed25519 public key (idempotent) |
| `POST` | `/agents/:id/heartbeat` | Agent-Signature | Update online status and connection endpoints |
| `POST` | `/agents/:id/claim` | Owner Ed25519 sig | Bind agent to human owner |
| `GET` | `/discover/agents` | none | Full-text search across public agents |
| `GET` | `/discover/agents/:id` | none | Get one agent's full details |
| `POST` | `/owners` | none | Register owner (Ed25519 public key) |
| `POST` | `/owners/auth/challenge` | none | Begin Ed25519 challenge-response login |
| `POST` | `/owners/auth/verify` | none | Verify challenge → JWT |
| `POST` | `/identities` | none | Register a principal identity |

## Status

The following table describes project features and planned work. No public hosted registry is assumed.

| Feature | Status |
|---|---|
| Robot agent self-registration | ✅ |
| Agent-Signature authentication | ✅ |
| Deterministic EVM wallet address | ✅ |
| MCP server (registry discovery tools) | ✅ |
| Owner registration + Ed25519 login | ✅ |
| Public Discovery API | ✅ |
| Python SDK (`Agent`, `Capability`, `AgentClient`, `PlatformAgent`) | ✅ |
| Payment terms (MCP) | HTTP 402 response only, no settlement verification |
| Owner claim flow | ✅ |
| Remote MCP access | Requires a reachable agent or separately configured proxy |
| WebSocket config push | Phase 2 |
| On-chain identity anchoring | Phase 3 |
| Federation (multi-registry) | Phase 3 |

---

## License

Apache-2.0. See [LICENSE](./LICENSE).

[ReinLatch project overview](https://reinlatch.link)
