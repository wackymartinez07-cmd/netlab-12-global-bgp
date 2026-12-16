# Global WAN: New York to London via Tokyo

Three regional networks need interoffice services to remain reachable after one edge link fails. Each edge originates just its two local /24s, backed by exact static routes via the regional router. The regional routers default to their respective edges.

**Observed outcome.** Every edge installed all four remote LANs. PC1 reached SRV2, PC2 reached SRV3 and PC3 reached SRV1. With R1 G0/0 down, R1 selected London’s 10.12.40.0/24 via 10.12.250.9, path `65003 65002`. The London page was reachable. Restoration and reopening returned the direct path `65002` via 10.12.250.2.

[Cisco’s global WAN example](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/Cisco_SDWAN_Case_Study_Large_Global_WAN.html) supplies the regional design context. [BGP-4](https://www.rfc-editor.org/rfc/rfc4271.html) carries the paths between [private ASNs](https://www.rfc-editor.org/rfc/rfc6996.html).

## Reading the topology

![Left to right: New York (R1/R4, AS 65001), London (R2/R5, AS 65002), Tokyo (R3/R6, AS 65003). The upper triangle carries eBGP. Each lower router serves a client LAN on the left and a server LAN on the right. The export also reports two off-canvas, unlinked Power Distribution Device objects; neither is a network node.](evidence/topology.png)

Left to right: New York (R1/R4, AS 65001), London (R2/R5, AS 65002), Tokyo (R3/R6, AS 65003). The upper triangle carries eBGP. Each lower router serves a client LAN on the left and a server LAN on the right. The export also reports two off-canvas, unlinked Power Distribution Device objects; neither is a network node.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.12.250.1/30; G0/1 10.12.250.10/30; G0/2 10.12.250.13/30 | — |
| R2 | G0/0 10.12.250.2/30; G0/1 10.12.250.5/30; G0/2 10.12.250.17/30 | — |
| R3 | G0/0 10.12.250.6/30; G0/1 10.12.250.9/30; G0/2 10.12.250.21/30 | — |
| R4 | G0/0 10.12.250.14/30; G0/1 10.12.10.1/24; G0/2 10.12.20.1/24 | — |
| PC1 | F0 10.12.10.11/24 | 10.12.10.1 |
| SRV1 | F0 10.12.20.10/24 | 10.12.20.1 |
| R5 | G0/0 10.12.250.18/30; G0/1 10.12.30.1/24; G0/2 10.12.40.1/24 | — |
| PC2 | F0 10.12.30.11/24 | 10.12.30.1 |
| SRV2 | F0 10.12.40.10/24 | 10.12.40.1 |
| R6 | G0/0 10.12.250.22/30; G0/1 10.12.50.1/24; G0/2 10.12.60.1/24 | — |
| PC3 | F0 10.12.50.11/24 | 10.12.50.1 |
| SRV3 | F0 10.12.60.10/24 | 10.12.60.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | R2 G0/0 | cross |
| R2 G0/1 | R3 G0/0 | cross |
| R3 G0/1 | R1 G0/1 | cross |
| R1 G0/2 | R4 G0/0 | cross |
| R4 G0/1 | SW1 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| R4 G0/2 | SW2 G0/1 | straight |
| SW2 F0/1 | SRV1 F0 | straight |
| R2 G0/2 | R5 G0/0 | cross |
| R5 G0/1 | SW3 G0/1 | straight |
| SW3 F0/1 | PC2 F0 | straight |
| R5 G0/2 | SW4 G0/1 | straight |
| SW4 F0/1 | SRV2 F0 | straight |
| R3 G0/2 | R6 G0/0 | cross |
| R6 G0/1 | SW5 G0/1 | straight |
| SW5 F0/1 | PC3 F0 | straight |
| R6 G0/2 | SW6 G0/1 | straight |
| SW6 F0/1 | SRV3 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/) with Terraform 1.13.5 on PATH. Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. The provider-free IPAM module reads the same intent and calculates prefixes with [cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet); the builder reads them through Terraform console. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (18 devices, 18 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-12-SRV1</body></html>"}}
pt_server_http {"device":"SRV2","enable":true,"pages":{"index.html":"<html><body>netlab-12-SRV2</body></html>"}}
pt_server_http {"device":"SRV3","enable":true,"pages":{"index.html":"<html><body>netlab-12-SRV3</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_cli {"device":"R1","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R1","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R1"}
pt_cli {"device":"R2","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R2","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R2"}
pt_cli {"device":"R3","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R3","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R3"}
pt_read_routes {"device":"R4"}
pt_read_routes {"device":"R5"}
pt_read_routes {"device":"R6"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.12.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.12.40.10","timeout":10}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.12.60.10"}
pt_web_browser {"device":"PC2","url":"http://10.12.60.10","timeout":10}
pt_verify_connectivity {"from_device":"PC3","to_ip":"10.12.20.10"}
pt_web_browser {"device":"PC3","url":"http://10.12.20.10","timeout":10}
```

Compare the selected `*>` row with the installed route and an independent PC1 ping plus HTTP marker. The simulator continued to display received-prefix counts for the failed peer in `show ip bgp summary`. Those counts alone do **not** establish a working adjacency. The shutdown state, selected paths on both sides, forwarding table and service are the failover evidence.

### Fail and recover

Run the fault commands below, advancing simulated time with `pt_fast_forward {}` after shutdown until the indicated state is visible. Use the recovery block even if a probe fails. Do not save during the outage.

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/0","shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"R1","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R1","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R1"}
pt_cli {"device":"R2","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R2","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R2"}
pt_cli {"device":"R3","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R3","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R3"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.12.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.12.40.10","timeout":4}
```

Restore in a finally block, advance time again and repeat the normal checks:

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/0","no shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"R1","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R1","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R1"}
pt_cli {"device":"R2","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R2","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R2"}
pt_cli {"device":"R3","commands":["enable","show ip bgp summary"]}
pt_cli {"device":"R3","commands":["enable","show ip bgp"]}
pt_read_routes {"device":"R3"}
pt_read_routes {"device":"R4"}
pt_read_routes {"device":"R5"}
pt_read_routes {"device":"R6"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.12.40.10"}
pt_web_browser {"device":"PC1","url":"http://10.12.40.10","timeout":4}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.12.60.10"}
pt_web_browser {"device":"PC2","url":"http://10.12.60.10","timeout":4}
pt_verify_connectivity {"from_device":"PC3","to_ip":"10.12.20.10"}
pt_web_browser {"device":"PC3","url":"http://10.12.20.10","timeout":4}
```

### Rebuild the editable diagram

The saved project already has a handover story, three regional columns and a direct-versus-transit AS-path diagram. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. The diagram labels the supplied ASNs and networks; update it together with the probes if you change them.

Layout inspiration: [routing domains in Packet Tracer](https://github.com/rohaan2802/CiscoPacket_Topology/blob/HEAD/assets/diagrams/reference-topology.png) and [traffic-path diagrams](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/nat-routing-flow.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, R2, R3, R4, R5, R6, SW1, SW2, SW3, SW4, SW5, SW6. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-12-global-bgp")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. Region names are labels. This is not public peering, a latency measurement, an SD-WAN deployment or proof of production convergence times.
