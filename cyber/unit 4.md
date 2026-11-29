# Wireless Networks (pp. 2–13)

wireless network - devices send frames over radio waves. A station can be a laptop, phone, printer or IoT device. IEEE 802.11 specifies WLAN communication. Wi-Fi 4/5/6/7 correspond to 802.11n/ac/ax/be.

instead of cables, use electromagnetic waves to transmit data

- Radio performance depends on distance, obstacles, interference, frequency and competing clients. AP placement, channel planning and coverage checks affect reliability.
- Access point (AP) connects stations to the network. A wireless router combines an AP with packet routing and often switching, DHCP, NAT and firewall functions.
- Infrastructure mode uses a central AP. It supports shared network resources and centralized security. Ad-hoc mode lets peers communicate directly and suits small temporary connections.
- Typical path → wireless client → AP → wired switch/router → internal services or Internet. The SSID is the network name. The client interface has a link-layer MAC address.

![[Pasted image 20261129190352.png]]
![[Pasted image 20261129190610.png]]


# Wireless Security Fundamentals (pp. 14–26)

Radio coverage can extend beyond building walls. Threats include unauthorized connections, eavesdropping, impersonation, data alteration and denial of service. Weak credentials, interference and unapproved APs complicate management.

authentication → verifies identity  
authorization → grants access to particular resources  
encryption → converts plaintext to ciphertext with a key

CIA (3) - confidentiality keeps information private, integrity protects against unauthorized change, availability keeps the network usable. Example → college Wi-Fi checks student credentials, applies a student access policy and encrypts radio traffic. Guest isolation, monitoring and coverage redundancy help maintain service.

![[Pasted image 20261129191336.png]]
![[Pasted image 20261129192821.png]]
![[Pasted image 20261129192826.png]]
# WEP (pp. 27–41)

Wired Equivalent Privacy - historical 802.11 protocol designed for confidentiality, access control and integrity. AP and stations share a configured secret.

- Open System authentication offers no meaningful identity check at association. WEP encryption can still protect frames afterward. Shared Key authentication historically used a challenge-response based on the shared secret.
- WEP encryption uses RC4. Calculate a CRC-32 integrity check value (ICV) over the data. Append the ICV, then XOR the result with the keystream. The 24-bit IV travels in the clear. The receiver uses the shared key and IV to recover the frame and checks the ICV.
- IV + shared secret form the RC4 input. Example from the slides uses a 24-bit IV with a 40-bit secret, for a 64-bit combined input. A 104-bit secret plus the IV was marketed as 128-bit WEP.
- RC4 has key scheduling (KSA) followed by keystream generation (PRGA). XOR is reversible. For example, `0x35 XOR 0x0F = 0x3A` and `0x3A XOR 0x0F = 0x35`.
- WEP fails because the small IV space allows reuse, RC4 key scheduling has weaknesses in this setting, and CRC-32 cannot authenticate messages. Static shared secrets also complicate revocation and rotation. Retire WEP equipment or isolate it until replacement.
![[Pasted image 20261129193339.png]]
![[Pasted image 20261129193351.png]]
![[Pasted image 20261129193611.png]]
![[Pasted image 20261129194418.png]]
![[Pasted image 20261129194428.png]]
![[Pasted image 20261129194521.png]]

# WPA & Wireless Authentication (pp. 42–65)

Wi-Fi Protected Access - interim replacement for WEP designed to work with older hardware. TKIP retained RC4 but added per-packet key mixing, a larger sequence counter, replay protection and a Message Integrity Code (MIC). A MIC is checked by the receiver to detect modification. The legacy WPA MIC is called Michael. TKIP is obsolete.

![[Pasted image 20261129195054.png]]
![[Pasted image 20261129195239.png]]
![[Pasted image 20261129195453.png]]
![[Pasted image 20261129195636.png]]
![[Pasted image 20261129195737.png]]


| Feature | Personal | Enterprise |
|---|---|---|
| Authentication | Network-wide pre-shared key (PSK) | IEEE 802.1X with EAP |
| Typical use | Home or small office | Campus or organization |
| Administration | Shared secret is simple to deploy and difficult to revoke per user | Individual credentials or certificates allow central policy and revocation |
| Components | Client + AP | Supplicant (client), authenticator (AP), authentication server (often RADIUS) |
![[Pasted image 20261129195907.png]]
![[Pasted image 20261129200250.png]]
RADIUS - Remote Authentication Dial-In User Service. Centralizes authentication and can return authorization policy and support accounting. EAP is a framework for authentication methods. Enterprise clients should validate the authentication server identity.

## Four-Way Handshake

After the client and AP have a Pairwise Master Key (PMK), the handshake confirms shared key material and establishes fresh traffic keys. PMK comes from the configured PSK or from the enterprise authentication exchange. The PMK itself remains secret.

1. AP sends its fresh nonce, ANonce.
2. Client generates SNonce, derives the Pairwise Transient Key (PTK) using the PMK, both nonces and both MAC addresses, and sends SNonce with a MIC.
3. AP derives the same PTK, verifies the MIC and sends authenticated key-installation information including protected group key material.
4. Client acknowledges. The parties can then use the negotiated keys for protected data.

PTK → session-specific key material for unicast and handshake protection. GTK (Group Temporal Key) → shared group key for broadcast and multicast. Nonces provide freshness and help distinguish sessions.

# WPA2 & WPA3 (pp. 66–72)

- WPA2 builds on IEEE 802.11i and uses AES-based CCMP. AES is a symmetric block cipher. CCMP combines confidentiality with message authentication and integrity. Personal uses a PSK. Enterprise uses 802.1X/EAP.
- WPA3-Personal uses SAE (Simultaneous Authentication of Equals), a password-authenticated exchange. It strengthens resistance to offline password guessing and establishes fresh shared key material. WPA3 requires protected management frames.
- Recall order → WEP (RC4 + small IV) → WPA (TKIP/RC4) → WPA2 (AES/CCMP) → WPA3 (SAE in Personal mode).

# Wireless Sniffing & Hacking (pp. 73–94)

Packet sniffing means capturing and analyzing frames. Administrators use captures for troubleshooting, protocol analysis and detecting suspicious activity. The slides name Wireshark as an example. Limit captures to authorized traffic and protect capture files.

- Normal client mode handles traffic for the associated network. Monitor mode supports passive observation of compatible radio frames within range. Capture visibility depends on the adapter, channel, range and encryption. Encrypted traffic still exposes some metadata.
- Frame types (3) → management (beacons, authentication, association), control (ACK, RTS/CTS), data (payload).
- Attack lifecycle vocabulary → reconnaissance, network discovery, weakness identification, validation, access impact, detection and response. For defenders, inventory approved APs, review authentication and encryption settings, and monitor abnormal events.
- Rogue AP - unauthorized access point. Evil twin - AP impersonating a legitimate network. Both can expose traffic or credentials. Detect unexpected APs and validate enterprise server certificates.
- MAC spoofing - imitation of a device's link-layer address. Use strong device/user authentication because an address is weak identity evidence.
- Eavesdropping - passive observation. MITM - an intermediary can relay or alter communications. Use link protection and end-to-end TLS.
- Password attacks exploit weak or reused Wi-Fi secrets. Use long unique credentials or enterprise authentication. Rotate exposed secrets, patch APs, segment guest access and disable obsolete protocols. Use monitoring for rogue equipment and service disruption.

# Physical Security (pp. 95–119)

protect people, premises, equipment and information → prevent entry, theft and damage → maintain availability and continuity. Physical access can undermine software controls. Apply the CIA triad to locked media (confidentiality), tamper controls (integrity) and power/cooling (availability).

| Threat | Meaning and control |
|---|---|
| Unauthorized access | Restricted area entered without permission. Use controlled doors and review access logs. |
| Theft / hardware theft | Equipment, media or documents removed. Lock equipment and tag inventory. Encrypt sensitive storage. |
| Tampering / vandalism | Unauthorized changes or intentional damage. Inspect equipment and use tamper evidence and surveillance. |
| Tailgating | An unauthorized person follows someone through a controlled door. Train staff and use one-person entry controls where appropriate. |
| Shoulder surfing | Someone observes sensitive information or credential entry. Use screen positioning and privacy filters. |
| Social engineering | A person is manipulated into granting access or disclosing data. Verify identities and requests. |
| Environment | Fire, water, heat and power failure disrupt systems. Use suppression, leak detection, HVAC, UPS and backups. |

Factors - site location, surroundings, flood exposure, building design, entrances/exits, lighting, guards, surveillance coverage, power, staff awareness and visitor handling.

Controls - locks and security doors prevent entry, cameras and alarms detect activity, guards verify and respond. Access cards identify credentials, smart cards embed a chip, biometrics use physical or behavioral features. An access control system combines credential readers, policy and logs. Visitor management uses sign-in, temporary badges and escorts.

layered defense → perimeter & lighting → controlled entrance → restricted rooms → locked racks → monitoring, response & recovery

# Honeypots (pp. 120–131)

honeypot - monitored decoy service, host or resource. It draws suspicious activity away from real assets and collects telemetry about unauthorized behavior.

interaction model → decoy receives traffic → monitoring records and alerts → administrator analyzes evidence, updates detections and responds

- Architecture includes an isolated decoy, segmentation, logging/alerting and an administrator console. Restrict the decoy's ability to reach production systems. Store logs separately.
- Low interaction emulates selected services. Easier to deploy and contain, with less behavioral detail. High interaction provides a real or realistic environment. It yields richer telemetry but increases maintenance and containment needs.
- Benefits include early warning, analysis of behavior and improved detection. A honeypot only observes activity that reaches it, may be fingerprinted and needs monitoring and maintenance.
- Honeypot attracts and observes. Firewall permits or blocks traffic. IDS monitors for suspicious activity and alerts.

# Firewalls (pp. 132–151)

firewall - enforces network traffic policy between trust zones or on an endpoint. Typical path → Internet → firewall → internal network, with publicly reachable services sometimes in a DMZ.

- Rules may match source/destination address, port, protocol, direction, connection state or application. Order and default action matter. Default-deny permits explicitly approved flows.
- Inbound rules restrict service exposure. Outbound rules control connections initiated from inside and support containment. Logging helps diagnose blocked traffic, audit policy and investigate incidents. Useful fields include timestamp, action, protocol, addresses and ports.
- Limitations - allowed traffic can still contain malicious activity, encrypted content may be opaque, internal traffic can bypass a perimeter device, and misconfigured rules weaken protection. Combine firewalls with endpoint security, patching, strong authentication and monitoring.

| Type | Exam cue | Trade-off |
|---|---|---|
| Packet filtering | Individual packet headers and rules | Fast, limited context |
| Stateful inspection | Tracks connection state | More context, state-table overhead |
| Circuit-level gateway | Mediates transport sessions | Limited application content visibility |
| Application-level gateway | Understands a specific application protocol | Finer policy, more processing |
| Proxy firewall | Intermediary terminates and forwards connections | Isolation and inspection, added latency or compatibility cost |
| Host-based | Runs on one endpoint | Per-host protection and policy |
| Network-based | Located between networks or zones | Centralized protection for traffic crossing it |

Recall diagrams → packet headers → policy → permit/drop. Stateful inspection adds connection-table lookup. Proxy uses client → proxy → server. A host firewall wraps an individual device while a network firewall sits at a zone boundary.
