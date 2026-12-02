# BagelShop VLAN, DHCP, and Guest Wi-Fi Lab

## Lab context

Build a small shop network in Cisco Packet Tracer. A router-on-a-stick router provides the default gateway and DHCP service for three user VLANs. The switch separates office, point-of-sale (POS), and guest wireless traffic. Guest clients may reach their local VLAN and destinations outside the shop LAN, but must not reach the office, POS, or switch management networks.

The topology image suggests a router connected to a central access switch, an office PC and printer, a POS terminal and receipt printer, an access point, and two wireless laptops. The example port assignments below follow the labels visible in the image. Adjust the interface numbers if the Packet Tracer switch model differs.

## Important design corrections

Two requested settings conflict with the intended design and must be reconciled:

1. VLAN 99 has a router subinterface and a switch management SVI, so VLAN 99 must cross the router-switch trunk. The trunk allowed list therefore needs VLANs **10, 20, 30, and 99**, not only 10, 20, and 30. If VLAN 99 is omitted, the switch management SVI cannot reach its gateway.
2. Apply the guest ACL **inbound on router subinterface Gi0/1.30**, where guest packets enter the router. Applying it to the physical Gi0/1 interface is not the correct placement for this router-on-a-stick setup.

The sample uses the AP as an access device in VLAN 30, with its management address at `192.168.30.10`. This assumes the Packet Tracer AP bridges wireless clients onto its wired access VLAN. To manage the AP on VLAN 99 instead, use an AP and switch-port setup that supports a management VLAN plus a tagged guest SSID; that requires a trunk and AP-specific configuration.

The ISP side is shown but has no addressing, routing, or ISP configuration in the supplied topology. The lab verifies internal VLAN routing and guest isolation; it does not promise Internet access. Add ISP details and a default route only if your Packet Tracer ISP object has a known addressing plan.

## Addressing plan

| VLAN | Name | Subnet | Default gateway | Static endpoints |
|---:|---|---|---|---|
| 10 | OFFICE | `192.168.10.0/24` | `192.168.10.1` | Office printer `192.168.10.10`; DHCP starts at `.21` |
| 20 | POS | `192.168.20.0/24` | `192.168.20.1` | Receipt printer `192.168.20.10`; DHCP starts at `.21` |
| 30 | GUEST_WIFI | `192.168.30.0/24` | `192.168.30.1` | AP `192.168.30.10`; DHCP starts at `.21` |
| 99 | NET_MGMT | `192.168.99.0/24` | `192.168.99.1` | Switch SVI `192.168.99.2` |

All static endpoints use mask `255.255.255.0` and DNS `8.8.8.8`. DHCP excludes `.1` through `.20` in each client subnet. The requested DNS setting is handed out to clients, but DNS/Internet resolution only works if the simulated upstream is configured to provide it.

## Port map

| Switch port | Connected device | VLAN / mode | Description |
|---|---|---|---|
| Gi0/1 | Router Gi0/1 | 802.1Q trunk: 10, 20, 30, 99 | `TRUNK_TO_ROUTER` |
| Fa0/1 | Office PC | Access 10 | `OFFICE_PC` |
| Fa0/2 | Office printer | Access 10 | `OFFICE_PRINTER` |
| Fa0/10 | POS terminal | Access 20 | `POS_TERMINAL` |
| Fa0/11 | Receipt printer | Access 20 | `RECEIPT_PRINTER` |
| Fa0/20 | BagelShop AP | Access 30 | `GUEST_WIFI_AP` |
| Other unused access ports | None | Shutdown | `UNUSED` |

If your switch uses different numbering, map ports by connected device, update descriptions, and keep the VLAN assignment consistent.

## Build sequence

1. Recreate or open the topology and connect router Gi0/1 to switch Gi0/1. Connect endpoints to the mapped ports. Use copper straight-through connections (or Packet Tracer automatic cable selection).
2. Configure the switch using the configuration below. Verify VLANs and trunk before configuring clients.
3. Configure the router. Router Gi0/1 must be enabled; its VLAN subinterfaces provide all four gateways.
4. Set the printer and AP static addresses from the addressing plan. Configure the AP SSID and WPA2-PSK. Connect the laptops using their wireless adapter and join that SSID.
5. Set wired PCs/terminal to DHCP. Confirm the clients receive addresses at or above `.21` and the correct gateway.
6. Run the checks at the end and record results in the lab submission.

## Switch configuration

Assumes a Catalyst-style Packet Tracer switch with `Gi0/1` and `Fa0/1` through `Fa0/24`. If `switchport trunk encapsulation dot1q` is rejected, the switch model supports only 802.1Q and the command can be omitted.

```text
enable
configure terminal
hostname BS-SW1
no ip domain-lookup
enable secret Cisco123!
service password-encryption
banner motd ^CAuthorized access only. Disconnect immediately if you are not an authorized user.^C

line console 0
 password Cisco123!
 login
 logging synchronous
 exec-timeout 10 0
exit

vlan 10
 name OFFICE
vlan 20
 name POS
vlan 30
 name GUEST_WIFI
vlan 99
 name NET_MGMT

interface fa0/1
 description OFFICE_PC
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface fa0/2
 description OFFICE_PRINTER
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface fa0/10
 description POS_TERMINAL
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
interface fa0/11
 description RECEIPT_PRINTER
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
interface fa0/20
 description GUEST_WIFI_AP
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown

interface gi0/1
 description TRUNK_TO_ROUTER
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
 no shutdown

interface vlan 99
 description SWITCH_MANAGEMENT
 ip address 192.168.99.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1

username netadmin privilege 15 secret bagelshop
ip domain-name bagelshop.local
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
 exec-timeout 10 0
exit

! Shut down every unused physical port. Example for a 24-port model:
interface range fa0/3-9, fa0/12-19, fa0/21-24
 description UNUSED
 shutdown
exit
end
copy running-config startup-config
```

If the switch does not accept `interface range` with the comma syntax shown, configure unused ports in separate ranges. Do not shut down the router trunk or the five endpoint ports.

## Router configuration

The ACL blocks guest access to the office, POS, and management subnets, then permits other IPv4 destinations. This allows guest-to-guest traffic within VLAN 30 because same-subnet traffic is switched locally and does not pass through the router. It also permits traffic beyond these three protected subnets; there is no Internet connection unless the ISP side is separately configured.

```text
enable
configure terminal
hostname BS-R1
no ip domain-lookup
enable secret Cisco123!
service password-encryption
banner motd ^CAuthorized access only. Disconnect immediately if you are not an authorized user.^C

line console 0
 password Cisco123!
 login
 logging synchronous
 exec-timeout 10 0
exit

interface gi0/0
 description TO_ISP
 no shutdown
interface gi0/1
 description TO_SWITCH
 no shutdown

interface gi0/1.10
 description OFFICE_GATEWAY
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gi0/1.20
 description POS_GATEWAY
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gi0/1.30
 description GUEST_WIFI_GATEWAY
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip access-group GUEST_IN in
interface gi0/1.99
 description MANAGEMENT_GATEWAY
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0

ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp pool OFFICE
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool POS
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
ip dhcp pool GUEST_WIFI
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8

ip access-list extended GUEST_IN
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 any
exit
end
copy running-config startup-config
```

No `encapsulation dot1Q 99 native` is configured, so VLAN 99 is tagged. This must match the switch trunk, which has no native VLAN override.

## End-device and access point setup

- **Office printer:** static `192.168.10.10`, mask `255.255.255.0`, gateway `192.168.10.1`, DNS `8.8.8.8`.
- **Receipt printer:** static `192.168.20.10`, mask `255.255.255.0`, gateway `192.168.20.1`, DNS `8.8.8.8`.
- **AP:** static `192.168.30.10`, mask `255.255.255.0`, gateway `192.168.30.1`, DNS `8.8.8.8`. Configure an SSID such as `BagelShop-Guest`, select WPA2-PSK/AES, and set a lab passphrase. A practical example is `BagelGuest2026!`; change it before sharing the lab publicly.
- **Office PC and POS terminal:** select DHCP/automatic IPv4 configuration.
- **Laptops:** in Packet Tracer's Physical tab, power off each laptop, remove the wired Ethernet module if needed, install a compatible wireless module (commonly WPC300N), and power on. In Desktop > PC Wireless, select `BagelShop-Guest`, enter the PSK, then use IP Configuration to select DHCP.

Packet Tracer AP models differ. Configure the SSID and security in the AP's Config or GUI tabs as exposed by the selected model. Ensure its wired interface connects to the switch access port in VLAN 30.

## Verification checklist

Run on the switch:

```text
show vlan brief
show interfaces trunk
show ip interface brief
show running-config
show ip ssh
```

Confirm the endpoint ports appear in their intended VLANs, the router trunk allows VLANs 10/20/30/99, and VLAN99 SVI is up/up after the trunk is active.

Run on the router:

```text
show ip interface brief
show ip route
show ip dhcp binding
show access-lists GUEST_IN
show running-config interface gi0/1.30
```

From each wired client and laptop:

1. Confirm the assigned address is in its VLAN subnet, not in `.1`–`.20`, and verify mask, gateway, and DNS.
2. Ping its default gateway. Ping same-VLAN endpoints (for example, office PC to office printer and POS terminal to receipt printer).
3. From a laptop, ping `192.168.10.10`, `192.168.20.10`, and `192.168.99.2`; all must fail. Check ACL counters with `show access-lists GUEST_IN`.
4. From a laptop, ping another guest laptop. This should work when both laptops are on the same subnet and wireless client isolation is disabled on the AP.
5. From an office or POS endpoint, test the intended inter-VLAN reachability. The guest ACL is directional and should not block traffic initiated from those VLANs.
6. Test SSH to `192.168.99.2` from a reachable management-side host if one is added to VLAN 99. The current pictured topology has no VLAN 99 end host, so SSH can be checked after temporarily configuring a test host or by adding one.

## Troubleshooting notes

- A down VLAN 99 SVI often means VLAN 99 has no active member/trunk path. Verify VLAN 99 exists and is allowed on the trunk.
- No DHCP lease: check the PC/laptop VLAN, router subinterface state, trunk allowed list, and DHCP pool network/default-router.
- Guest reaches a protected subnet: ensure `GUEST_IN` is applied inbound to `Gi0/1.30` and inspect its counters.
- Guest cannot ping a same-VLAN laptop: check both wireless associations, IP leases, and AP client isolation.
- SSH fails: confirm RSA keys, domain name, local username, VTY settings, VLAN 99 reachability, and that the switch model supports SSH.
- The `service password-encryption` command provides reversible obfuscation for line passwords; `enable secret` and `username ... secret` use stronger secret storage. These are lab credentials, not production secrets.

## Completion criteria

- Device names, banners, console protection, local switch administrator, and SSH settings are configured.
- VLANs and access-port assignments match the port map; unused ports are shut down.
- Router-on-a-stick gateways, DHCP pools, and the VLAN 99 switch management path work.
- AP and printer static addresses are outside the DHCP ranges.
- Wireless laptops receive guest DHCP leases, reach their gateway and each other, and cannot reach VLANs 10, 20, or 99.
- The startup configurations are saved on both devices.
