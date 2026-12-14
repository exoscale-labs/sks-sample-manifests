# exegress

> ⚠️ **EXPERIMENTAL / PROOF-OF-CONCEPT.** This is a sample, not a supported
> product. It has had limited real-world testing, no security review, and its
> API (`EgressGateway` CRD) may change without notice. Use at your own risk and
> validate thoroughly before relying on it. Not covered by Exoscale support.

A Kubernetes controller that gives Exoscale SKS a **stable, highly-available
egress source IP** for traffic to specific external destinations — without a
standalone NAT VM.

It is the controller-managed evolution of the NAT-gateway pattern (see the
sibling `sks-gateway-example`): one cluster node acts as the active **egress
gateway** holding a pinned Elastic IP; traffic to configured destination CIDRs is
routed through it and SNAT'd to that EIP. If the gateway node fails, the
controller re-attaches the EIP to a healthy node and rewires routing
(**active/passive failover**).

## How it works

- **CRD `EgressGateway`** (cluster-scoped) — pinned EIP + destination CIDRs +
  node eligibility selector.
- **Controller** — selects the active gateway node, attaches the EIP via the
  Exoscale API (egoscale v3), resolves the node's private-network IP, and
  publishes resolved state into the `exegress-state` ConfigMap.
- **Node agent** (DaemonSet) — file-driven from that ConfigMap: redirect routes
  on every node, EIP alias + destination-scoped SNAT on the active gateway.

```
                          Internet
                 (destination CIDR, e.g. mail relay)
                              ^
                              |   src = Elastic IP
                              |
          +-------------------+--------------------+
          |  GATEWAY NODE  (holds the Elastic IP)  |
          |    eth0 : <EIP>/32 aliased             |
          |    nat  : POSTROUTING -d <dest>        |
          |           -o eth0 -j SNAT --to <EIP>   |
          +-------------------+--------------------+
                              ^
                              |   private network (eth1)
                              |   src = worker node private IP
          +-------------------+--------------------+
          |  WORKER NODE                           |
          |    route: <dest> via <gw-priv-ip> eth1 |
          |    CNI natOutgoing:                    |
          |       SNAT pod IP -> node private IP    |
          +-------------------+--------------------+
                              ^
                              |
                          +---+----+
                          |  Pod   |   curl <dest>
                          +--------+

Reply traffic retraces the path: it arrives on the gateway's Elastic IP,
conntrack reverses both SNATs, and it lands back in the pod.
```

## Prerequisites

- SKS nodepool attached to a **managed private network**, or to a **VPC**
  (see [VPC mode](#vpc-mode)).
- CNI does pod→node masquerade by default. **Validated on both Calico
  (`natOutgoing`) and Cilium** on managed SKS — egress and failover work the
  same on each.
- A pre-created, `manual`-type Elastic IP (the controller never creates/deletes
  EIPs). Its address goes on the partner's allowlist.

## Quick start (in-cluster)

The controller image is built by CI to
`ghcr.io/exoscale-labs/exegress-controller`.

No manifest editing required — all config is supplied via a Secret and a
ConfigMap you create on the command line.

```bash
# 1. CRD + RBAC + node agent
kubectl apply -f deploy/exegress.io_egressgateways.yaml
kubectl apply -f deploy/rbac.yaml
kubectl -n kube-system create configmap exegress-agent-script \
  --from-file=agent.sh=hack/agent.sh
kubectl apply -f deploy/agent-daemonset.yaml

# 2. Controller config — paste your values, no YAML to edit:
kubectl -n kube-system create secret generic exegress-exoscale-creds \
  --from-literal=EXOSCALE_API_KEY=EXOxxxxxxxxxxxxxxxxxxxx \
  --from-literal=EXOSCALE_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

kubectl -n kube-system create configmap exegress-config \
  --from-literal=EXOSCALE_ZONE=de-fra-1 \
  --from-literal=EXEGRESS_PN_ID=<private-network-uuid> \
  --from-literal=EXEGRESS_LEADER_ELECT=true
# VPC instead of a private network: replace EXEGRESS_PN_ID with
#   --from-literal=EXEGRESS_VPC_ID=<vpc-uuid> \
#   --from-literal=EXEGRESS_VPC_SUBNETS=<subnet>[,<subnet>...]   # names or IDs

kubectl apply -f deploy/controller-deployment.yaml

# 3. Mark eligible gateway nodes
kubectl label node <node> exegress.io/eligible=true

# 4. Create an EgressGateway — paste your EIP + destinations, no file to edit:
kubectl apply -f - <<'EOF'
apiVersion: exegress.io/v1alpha1
kind: EgressGateway
metadata:
  name: mail-relay
spec:
  elasticIP:
    id: "<elastic-ip-uuid>"
    address: "<elastic-ip-address>"
  destinations:                # list any number of CIDRs (single IPs and subnets)
    - "192.0.2.25/32"          # a single host, e.g. the partner mail relay
    - "198.51.100.0/24"        # a whole subnet
  gatewayNodeSelector:
    matchLabels:
      exegress.io/eligible: "true"
EOF
```

To update config later, re-create the Secret/ConfigMap (e.g. with
`kubectl create ... --dry-run=client -o yaml | kubectl apply -f -`) and restart
the controller: `kubectl -n kube-system rollout restart deploy/exegress-controller`.

### Local run (development)

The controller also runs out-of-cluster against a kubeconfig — handy for
iterating without building an image:

```bash
EXOSCALE_API_KEY=… EXOSCALE_API_SECRET=… EXOSCALE_ZONE=de-fra-1 \
  EXEGRESS_PN_ID=<private-network-uuid> go run ./cmd/controller
# VPC mode: EXEGRESS_VPC_ID=<vpc-uuid> EXEGRESS_VPC_SUBNETS=<subnet>[,<subnet>...]
```

## VPC mode

Exoscale Private Networks are being replaced by VPCs. A VPC is routed (L3):
the virtual router answers ARP, so the on-node route `<dest> via <gateway-ip>`
that Private Network mode uses is ignored. The platform only delivers a packet
to an instance if its destination is in a subnet block or covered by a **VPC
subnet route**. VPC mode therefore works like this:

- The controller looks up the gateway node's VPC address and keeps one subnet
  route `<dest> -> ip=<gateway VPC address>` per destination in **every
  configured subnet** (description `exegress:<EgressGateway name>`). On
  failover it moves the routes together with the EIP (delete + create, a route
  cannot be updated); when the EgressGateway is deleted it deletes them.
- The node agent routes each destination via the router of the node's own
  subnet (the subnet's `.1`) on `eth1`, and adds routes for the other
  configured subnets via that `.1` (cross-subnet traffic in a VPC needs an OS
  route, see the community docs, "Cross Subnet Communication").
- The gateway node SNATs to the EIP exactly as in Private Network mode.

Configure it with `EXEGRESS_VPC_ID` and `EXEGRESS_VPC_SUBNETS` (comma-separated
subnet names or IDs: all subnets whose nodes send egress traffic) instead of
`EXEGRESS_PN_ID`. Setting both is an error.

Requirements:

- **Gateway-eligible nodes must be in a nodepool created with
  `--ip-forwarding`.** The gateway delivers replies back into the VPC with the
  external destination as source address, and the platform drops packets
  whose source is not the instance's own address unless IP forwarding is
  enabled on the instance. The flag only applies to nodes created after it is
  set, so use a dedicated nodepool for the eligible nodes, for example:

  ```bash
  exo compute sks nodepool add <cluster> egress -z <zone> --size 2 \
    --vpc <vpc> --vpc-subnet <subnet> --ip-forwarding \
    --label exegress.io/eligible=true --security-group <sks-sg>
  ```

- The nodes' security group must allow traffic from the VPC range (the
  gateway receives packets from the workers' VPC addresses).
- The API key additionally needs VPC read (instances, subnets) and subnet
  route list/create/delete.

**Failover is slower in VPC mode: plan for 1 to 2 minutes.** A route change
takes 15 to 80 s to apply in the VPC, so traffic reaches the new gateway only
after that, on top of the time Kubernetes needs to mark the old node NotReady
(~50 s). In Private Network mode the agent switches routes on the nodes
directly. See the test results below.

### Validated end-to-end (VPC mode, SKS starter, ch-gva-2, Calico)

Setup: VPC with two subnets; nodepool `gw` (2 nodes, `--ip-forwarding`,
gateway-eligible) in subnet `gw`, nodepool `work` (1 node, no IP forwarding)
in subnet `work`; `EXEGRESS_VPC_SUBNETS=gw,work`; controller run
out-of-cluster; a test VM echoing the client address as the destination.

| Test | Result |
|---|---|
| SKS VPC node networking | `eth1` gets a `/32` and `<subnet> via <.1>` from DHCP; the agent finds its subnet from that route |
| Pod on the worker in the **other subnet** → destination | returned the EIP; first switch ~42 s after the routes were created |
| Pod on the non-active eligible node (same subnet as the gateway) | returned the EIP |
| Routes | one route `<dest>/32 -> ip=<gateway VPC IP>` per subnet, description `exegress:<name>` |
| Failover 1 (`exo compute instance stop` active node) | outage 69 s: node NotReady after 47 s, controller moved EIP + routes 9 s later, traffic back 16 s after that |
| Failover 2 | outage 132 s: NotReady after 48 s, EIP + routes moved 9 s later, traffic back 77 s after that |
| Stickiness | restarted node did not take the gateway back |
| Delete the `EgressGateway` | its routes removed from both subnets |

## Dynamic destinations: FQDN & Exoscale DBaaS

A static CIDR breaks when the destination IP moves. For destinations reachable
by name (and especially **Exoscale DBaaS**, whose endpoint IP can change on
failover/maintenance with a short DNS TTL), use the dynamic sources — they're
additive; plain `destinations:` CIDRs keep the simple static path.

```yaml
spec:
  destinationDNS: ["partner-api.example.com"]   # resolved + refreshed (A records)
  dbaasServices: ["my-pg"]                       # Exoscale DBaaS service by name
  manageDBaaSIPFilter: true                      # ensure the EIP is in the service ip-filter (add-only)
  resolveIntervalSeconds: 10                     # poll cadence — match short DBaaS TTLs
  dnsGraceSeconds: 300                           # keep departed IPs routed while connections drain
```

How it handles short TTLs (see `deploy/example-egressgateway-dbaas.yaml`):
- The controller re-resolves every `resolveIntervalSeconds` and routes the
  **full A-record set**.
- A **rolling window** (`dnsGraceSeconds`) keeps recently-seen IPs routed after
  they leave DNS, so connections drain instead of breaking on every rotation.
- Supported DBaaS types: `pg`, `mysql`, `valkey`, `opensearch`, `kafka`,
  `grafana`.
- `manageDBaaSIPFilter` is **add-only**: it adds the EIP and never removes
  existing entries, so enabling it cannot take access away from anything that
  has it. An empty DBaaS `ip-filter` accepts nothing, so on a service that has
  no filter yet this grants access to the EIP and to nothing else. Conversely,
  if the service is reachable through an explicit `0.0.0.0/0` entry, that entry
  stays and the service stays open: **this will not lock it down for you.** To
  get "DB reachable only via the EIP", remove `0.0.0.0/0` yourself once the EIP
  is in the list. The controller never adds `0.0.0.0/0`.
- Residual race: a brand-new IP that a pod resolves in the seconds before the
  controller's next poll isn't yet routed. For zero-race needs, route a broad
  CIDR instead.

**IAM scope:** with DBaaS features the controller's API key additionally needs
DBaaS read + update (for the ip-filter). Without `dbaasServices`, only
compute-instance read + private-network read + elastic-IP attach/detach
(VPC mode: VPC read + subnet route list/create/delete instead of
private-network read).

## High availability & node eviction

- Run **2 controller replicas** (default) with leader election; they spread
  across nodes (anti-affinity), so a node eviction lets the standby take over.
- Node selection is **cordon-aware**: when a node is cordoned/drained (e.g.
  during an SKS upgrade) the controller proactively moves the EIP to a healthy
  *schedulable* node **before** the old one is deleted, rather than waiting for
  it to disappear. If every eligible node is cordoned, it keeps serving on a
  Ready node.
- The node agent re-applies its datapath on a timer, so it self-heals after pod
  restarts, DHCP renewals, or netplan reloads.

## Validated end-to-end (Private Network mode, SKS, de-fra-1, on both Calico and Cilium)

| Test | Result |
|---|---|
| Pod on **non-gateway** node → `curl` pinned dest | returned the EIP (full cross-node path) |
| Gateway datapath | EIP aliased on `eth0`; `nat POSTROUTING -d <dest> -j SNAT --to-source <EIP>` present |
| Failover (`stop` active node) | controller moved the EIP to the other node in seconds; egress still returned the same EIP |
| Stickiness | recovered node did not trigger fail-back (no flapping) |
| Controller **in-cluster** (GHCR image + leader election) | acquired the lease, reconciled, and performed the same node-stop failover while running as a Deployment |
| **DBaaS (B) + ip-filter** | controller resolved a real Exoscale Postgres endpoint, locked its ip-filter to the EIP, and a pod then connected to PG — proving egress via the EIP |
| **FQDN (A) rolling window** | DBaaS/FQDN IPs resolved + refreshed into the routed set; departed IPs drain over `dnsGraceSeconds` |
| **Cordon-aware eviction** | cordoning the active gateway moved the EIP to a schedulable node within ~20s, before any deletion |

## Status / roadmap

v1 selects egress by **destination CIDR** on stock managed SKS. Per-pod /
per-namespace selection (true OpenShift-EgressIP parity) is a possible second
datapath backend, on self-managed-CNI clusters via Cilium Egress Gateway.

## Limitations

- Active/passive: in-flight TCP connections to the destination break on failover
  and reconnect (acceptable for SMTP-style traffic).
- The controller resolves node private IPs via the Exoscale API (SKS reports the
  node's *public* IP as the Kubernetes `InternalIP`).
- VPC mode: failover takes 1 to 2 min (VPC route propagation); IPv4 only.
- Experimental: see the banner at the top.
