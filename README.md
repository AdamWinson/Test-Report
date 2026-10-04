# Home server security report

This report documents a security assessment of a personally-owned home server, configured to host a Jellyfin media server and a public-facing webpage for a custom domain. Remote access to the server is managed through Tailscale, a WireGuard-based VPN, which was implemented to restrict administrative access to trusted devices rather than exposing management interfaces directly to the internet.

The objective of this assessment was to evaluate the server's security posture from an external attacker's perspective, using industry-standard reconnaissance and vulnerability-scanning tools.

### Scanning

The first step was to scan the server for open ports and running services. I used **Nmap**, an industry-standard network scanning tool, with the following base command:

nmap -sV -sC -p- -T4 <server-ip>


- `-sV` performs service and version detection on any open ports
- `-sC` runs Nmap's default set of safe reconnaissance scripts
- `-p-` scans the full range of 65,535 TCP ports, rather than only the top 1,000 commonly scanned ports, to ensure no unusual or non-standard services were missed
- `-T4` increases scan speed by sending probes more aggressively; this trades some stealth for speed, which is an acceptable trade-off when scanning infrastructure I own and control

The server operates on a **dual-stack** network, meaning it is addressable via both IPv4 and IPv6 simultaneously. These two protocols route to the server through fundamentally different mechanisms: IPv4 access relies on the home router's Network Address Translation and explicit port-forwarding rules, while IPv6 provides the server with its own globally-routable address and is instead governed purely by firewall rules, with no NAT layer involved. Because these represent two independent attack surfaces, both were tested separately to ensure neither was overlooked.

#### IPv6
To test IPv6 specifically, I added the `-6` flag and targeted the server's IPv6 address directly:

nmap -sV -sC -p- -6 -Pn <server-ipv6-address>


(The `-Pn` flag was required to skip Nmap's host-discovery ping, which was being silently dropped by the router, causing Nmap to incorrectly report the host as down.)

The result showed all 65,535 ports in a **filtered** state, with the reason given as `net-unreach` — indicating the router's firewall is actively rejecting all unsolicited inbound IPv6 traffic, rather than any port simply failing to respond. This is a positive finding: it confirms the server's IPv6 interface is fully unreachable from the public internet, meaning none of the hosted services (Jellyfin, the webpage) could be accessed via IPv6 even if an attacker obtained the address directly.

**Finding: IPv6 address leaks hardware identifier via EUI-64**

Despite the IPv6 ports being closed, the scan's host script output still returned additional information: a MAC address (`ec:b1:d7:5c:93:65`) and its associated hardware vendor, correctly identified as Hewlett Packard — matching the physical machine the server runs on.

This is possible because the server's IPv6 address is generated using a scheme called **EUI-64**, which embeds the network interface's MAC address directly into the address itself in a reversible format. Nmap extracted the MAC address from the address structure and cross-referenced the first half (the manufacturer-registered **OUI**, Organizationally Unique Identifier) against its vendor database to identify the hardware as HP.

Notably, this occurred even though the server has IPv6 privacy extensions partially enabled (`net.ipv6.conf.all.use_tempaddr = 2`), which generates temporary, randomised addresses for *outbound* connections. However, privacy extensions do not remove the original EUI-64 address — they simply add rotating addresses alongside it for outbound use. Any address used for *inbound* purposes (such as one published via DNS, or used directly, as in this scan) remains the stable, MAC-derived address, meaning the hardware-identifying weakness persists regardless of the privacy extension setting.

**Risk and remediation:** While the practical risk is low given that all IPv6 ports are filtered, this is a defence-in-depth gap worth addressing: the stable address allows the server's physical network hardware to be fingerprinted, and would also allow the device to be tracked by a persistent identifier if the router's prefix ever changed. This can be remediated by forcing fully randomised address generation for all addresses — including inbound-facing ones — via:

'net.ipv6.conf.all.addr_gen_mode = 1'

#### IPv4

The command used to test the IPv4 address was:

'nmap -sV -sC -p- -T4 <server-ipv4-address>'


This scan identified 4 ports in a non-filtered state out of the full 65,535 range tested.

**Ports 80 & 443 (HTTP/HTTPS)**: Both open, as expected. These handle standard web traffic for the hosted website and need to remain open for the site to stay publicly accessible.

**Port 25565 (Minecraft)**: Listed as **closed** rather than filtered, indicating the router has an active port-forwarding rule directing this port to the server, but no service is currently listening behind it (the game server is not presently running). While not an active vulnerability, this represents unnecessary standing attack surface — a forwarding rule left live for a service that isn't in use. **Recommendation:** disable this port forward via the router's admin interface when the game server is not actively in use, re-enabling it only when needed.

**Port 17000 (unidentified)**: This was the most significant finding of the assessment. The port was unrecognised, not officially registered with the Internet Assigned Numbers Authority (IANA), and had not been intentionally configured by me, immediately warranting further investigation.

To determine the source, I conducted a follow-up local network scan to check whether any device on the LAN rather than the server itself was responsible:

'nmap -p 17000 192.168.1.0/24'

This confirmed that port 17000 was open not on the server, but on **the router itself** (192.168.1.1), identifying it as the router's **remote administration/management interface**, exposed to the public internet. This reframed the issue from "unidentified service on the assessed server" to a separate, router-level finding: an administrative interface accessible from outside the network, which could allow an attacker to attempt authentication against the router's management panel directly.

**Remediation:** I disabled remote administration via the router's settings page. A follow-up scan confirmed port 17000 no longer appeared in the results, verifying the fix.

**Positive finding:** Port 8096 (Jellyfin) did not appear in the IPv4 scan results at all, confirming that the media server — which hosts personal media — is correctly inaccessible from the public internet and reachable only via the Tailscale VPN, as intended.
