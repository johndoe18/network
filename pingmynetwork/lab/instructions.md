# CCNP Routing Protocols Lab

## Scenario

You are bringing up a routed enterprise lab with three routing domains:

- **EIGRP:** R13–R16, connected toward R1 and R2
- **BGP:** AS 100 (R1–R2) peering with AS 200 (R3–R4)
- **OSPF:** Area 0 (R9–R12), Area 1 (R5–R6 and R18), and Area 2 (R7–R8 and R17)

SRV1 and SRV2 are test endpoints. The topology shows physical links and addressing; it does not by itself prove that routing adjacencies or route exchange are configured.

## Learning goals

By the end of the lab, you should be able to:

1. Bring up and verify EIGRP, OSPF, and eBGP separately.
2. Explain why a routing neighbor is or is not forming.
3. Read the routing table and identify the route source and next hop.
4. Trace a packet across more than one routing domain.
5. Diagnose a fault from evidence rather than changing configuration at random.
6. Explain where routes need to cross between EIGRP, BGP, and OSPF.

## Ground rules

- Work from the addressing shown in the topology and router configurations.
- Before changing a router, record its current interfaces and routes.
- Make one change at a time. After each change, verify the expected result.
- Do not redistribute routes between protocols until the isolated protocol sections pass.
- Save a checkpoint after each section so you can return to a known-good state.
- Keep a short change log: command or change, reason, and verification result.

## Part 1 — Baseline and link validation

1. On every router, check interface status and interface addresses.
2. Confirm that both ends of each directly connected subnet have addresses in the same subnet.
3. Ping the directly connected neighbor address across each router-to-router link.
4. Record any link that fails before configuring routing.

**Useful checks**

```text
show ip interface brief
show running-config
show ip route connected
ping <neighbor-address>
```

**Pass condition:** all intended router-to-router links are up, addressed consistently, and can ping across the directly connected link.

## Part 2 — EIGRP

Use the left side of the topology. Treat the links from R14 to R1 and R16 to R2 as the EIGRP-to-AS 100 boundary links.

1. Configure EIGRP on the routers that should participate in the left-side domain, including the interface-facing boundary routers where EIGRP adjacencies are intended.
2. Advertise only the lab subnets that belong in EIGRP.
3. Confirm that expected neighbors form.
4. Inspect the EIGRP topology table and routing table.
5. From an EIGRP router, trace the route toward R1 or R2 and identify the next hop.

**Useful checks**

```text
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
show ip protocols
```

**Pass condition:** expected EIGRP neighbors are present, and each participating router learns the intended EIGRP routes.

**Troubleshooting prompt:** If a neighbor is missing, check the link and subnet first. Then check whether both routers have EIGRP enabled on that interface and whether the interface is excluded or passive.

## Part 3 — OSPF

Build the OSPF domain on the right side.

1. Configure Area 0 on the R9–R12 backbone links.
2. Configure Area 1 on the links leading to R5 and R6.
3. Configure Area 2 on the links leading to R7 and R8.
4. Include R18 in Area 1 and R17 in Area 2 according to the topology.
5. Verify that the area 0 routers have the expected adjacencies and that the area routers learn routes through their area boundary routers.
6. Inspect the OSPF database and routing table.

**Useful checks**

```text
show ip ospf neighbor
show ip ospf database
show ip ospf interface brief
show ip route ospf
show ip protocols
```

**Pass condition:** the expected neighbors reach the FULL state, and routers learn routes from the other configured OSPF areas.

**Troubleshooting prompt:** Given a missing adjacency, compare area ID, subnet and mask, timers, authentication, network type, and interface state. Identify the mismatch before correcting it.

## Part 4 — BGP

Build BGP between the two autonomous systems.

1. Configure AS 100 on R1 and R2, and AS 200 on R3 and R4.
2. Establish the directly connected external peerings shown in the topology: R1–R3 and R2–R4.
3. Configure the internal AS relationships needed for your chosen design.
4. Advertise only the intended BGP prefixes.
5. Verify peer state, received prefixes, selected paths, and next hops.

**Useful checks**

```text
show ip bgp summary
show ip bgp
show ip route bgp
show ip protocols
```

**Pass condition:** intended BGP peers are established and the expected prefixes appear in the BGP table and, where selected, the routing table.

**Troubleshooting prompt:** A BGP session can fail even when the link is up. Check neighbor address, remote AS, reachability to the peer, and whether the peering is intended to be directly connected.

## Part 5 — Route exchange between domains (extension)

The topology connects EIGRP to AS 100 and AS 200 to OSPF. Decide where route exchange should happen before configuring it.

1. Mark the routers that will act as routing boundaries.
2. State which prefixes each boundary should learn and advertise.
3. Configure route exchange only for those prefixes.
4. Verify the route at the source, boundary, and destination.
5. Check that the chosen path is the one you intended.
6. Check for duplicate routes, unexpected default routes, and routing loops.

**Discussion questions**

- Which routers must run more than one routing protocol for your design to work?
- Which routes should cross each boundary, and which should remain local?
- What would happen if every route were redistributed in both directions?
- How would you prevent a route from being sent back to the protocol it came from?

Do this section after the three protocol sections pass. Route redistribution is an advanced extension; treat it as ENARSI-style practice rather than a prerequisite for the ENCOR-focused tasks.

## Part 6 — Troubleshooting challenge

Have a partner introduce one fault without telling you which one. Examples:

- Shut down one routed interface.
- Change an OSPF area on one side of a link.
- Remove an EIGRP network statement.
- Configure the wrong BGP remote AS.
- Stop advertising one intended prefix.
- Make one boundary stop exchanging a required route.

For each fault:

1. Describe the symptom.
2. Gather evidence using show commands and targeted pings or traceroutes.
3. Identify the most likely cause before making a change.
4. Correct the fault.
5. Prove that the expected neighbor, route, and end-to-end reachability returned.

## Turn-in

Submit:

- A labeled topology showing protocol boundaries and area or AS membership.
- Neighbor tables for EIGRP, OSPF, and BGP.
- Routing-table excerpts from one router in each domain.
- One successful end-to-end trace, with each routing-domain transition explained.
- A short fault report with the symptom, evidence, cause, fix, and verification.
- For the extension, a route-exchange plan and an explanation of how you avoided unintended redistribution.