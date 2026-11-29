# Web Server Hacking

web server - stores, processes and serves web content over HTTP/HTTPS

functions (6) - store content, handle requests, process protocols, provide security, execute scripts, virtual hosting

Apache (modules), Nginx (concurrent connections), IIS (Windows/ASP.NET), LiteSpeed (performance-oriented hosting)

single-tier - one server processes requests and delivers content, single point of failure

multi-tier / load-balanced - distributes requests across servers, routes traffic to healthy servers if one fails

DNS lookup (cache or DNS server) → browser request → server response (resource or error) → browser displays result

HTTP - plaintext request/response. HTTPS - HTTP over TLS (confidentiality, integrity, server authentication).

attack lifecycle (6) - reconnaissance, scanning & enumeration, vulnerability assessment, exploitation, maintaining access, covering tracks

directory traversal (files outside web root), brute force (repeated credential guesses), RCE (remote code execution), DoS (service disruption), DDoS (distributed sources), misconfiguration (insecure defaults/permissions), defacement (unauthorized content changes)

server security (5) - hardening, patch management, firewalls, least privilege, logging & monitoring

# Web Application Vulnerabilities

weaknesses in code, design, configuration or dependencies

causes - unsafe input handling, weak authentication or authorization, missing encryption, outdated dependencies, insecure defaults, limited security testing

impact - data breach, financial loss, reputation damage, downtime, legal consequences

## OWASP Vulnerabilities Covered

- broken access control / IDOR - missing permission checks on a requested object or action → check authorization on every request, deny by default
- injection - untrusted data interpreted as code → parameterized queries, input validation
- security misconfiguration - defaults, unused features, verbose errors → harden settings, disable unused features
- authentication failures - weak login or session controls → MFA, rate limits, secure sessions
- vulnerable components - outdated libraries, frameworks or plugins → inventory, patch, remove unused dependencies

## SQL Injection (SQLi)

untrusted input is combined with SQL query text and interpreted as part of the query

impact - authentication bypass, data disclosure, record changes or deletion, privilege escalation

prevention - prepared statements / parameterized queries, input validation, least-privilege database accounts, generic error messages

## Cross-Site Scripting (XSS)

untrusted content runs as script in a user's browser under the site's origin

types (3) - reflected (current request → immediate response), stored (saved content → later responses), DOM-based (client-side source → unsafe sink)

impact - session theft, unauthorized actions, page manipulation

prevention - context-aware output encoding, safe DOM APIs such as `textContent` for plain text, sanitization for allowed HTML, Content Security Policy (CSP) as an extra layer

## Cross-Site Request Forgery (CSRF)

an authenticated browser sends an unintended request with eligible session cookies, and the server accepts it as a user action

impact - unauthorized transactions, changes to profile or permissions, account takeover

prevention - unpredictable CSRF tokens checked server-side, SameSite cookies, Origin/Referer checks, re-authentication for sensitive actions, keep GET read-only

XSS → script runs in user's browser  
CSRF → authenticated browser submits unintended action

## Session Hijacking

HTTP is stateless. A session ID, usually carried in a cookie, ties requests to an authenticated session.

weak points (4) - creation (predictable IDs), transmission (plaintext), storage (exposed cookies), expiration (sessions stay valid too long)

cookie theft - existing session ID is exposed (XSS, unencrypted traffic, malware, IDs in URLs)

session fixation - a session ID known before login stays valid after login

prevention - rotate ID after login, use HTTPS, keep session IDs out of URLs, enforce idle/absolute timeouts, invalidate sessions on logout, monitor anomalies

cookie flags (3) - HttpOnly (blocks script access to cookie), Secure (HTTPS only), SameSite (limits cross-site sending)

# Buffer Overflow

buffer - temporary memory used while data is transferred or processed

stack - automatic storage for local variables and function calls, LIFO  
heap - dynamic storage allocated at runtime, e.g. `malloc`, `calloc`, `new`

buffer overflow - a write exceeds the allocated capacity and corrupts adjacent memory. C/C++ code needs explicit care with bounds.

types (2) - stack-based (can corrupt local variables or control data), heap-based (can corrupt adjacent objects or allocator data)

NOP - no-operation instruction. NOP sled - sequence of NOP instructions discussed in the stack overflow slides.

impact - crash, data corruption, unintended program behavior, possible code execution

prevention (4) - validate lengths against destination capacity, avoid unchecked copies like `strcpy`, enable compiler protections and runtime checks, use non-executable memory

# Wireless Hacking

WLAN - wireless local area network. IEEE 802.11 defines Wi-Fi communication standards.

AP (access point) - connects wireless clients to a network  
hotspot - location offering Wi-Fi Internet access  
SSID - wireless network name  
MAC address - link-layer identifier for a network interface

WEP (Wired Equivalent Privacy) → WPA (Wi-Fi Protected Access, TKIP) → WPA2 (AES-based CCMP)

threats (5) - sniffing (traffic exposure), spoofing (fake AP or device identity), DoS (loss of availability), MITM (intercepted or altered communication), encryption cracking (traffic exposed if keys are compromised)

wireless security - use WPA2 with AES/CCMP over legacy WEP or WPA/TKIP, change default admin credentials, update router firmware, disable unused features and remote administration, avoid auto-joining unknown networks, enable firewalls and monitor regularly

hidden SSID, MAC filtering and static IPs provide limited protection. Wi-Fi encryption and authentication are the main controls.

# Physical Security

protects people, hardware, facilities and physical media from unauthorized access, theft, tampering and environmental damage

importance - protect critical assets & sensitive information, restrict access, maintain business continuity, support compliance

physical security → protects hardware & facilities → protects IT infrastructure → supports cybersecurity (defense in depth)

## Physical Threats

- unauthorized access - entry into restricted areas → badges, biometrics, guards, visitor logs
- tailgating - follows an authorized person through a secured entrance → turnstiles, mantraps, staff awareness
- device theft - loss of equipment and stored data → full-disk encryption, locks, tracking, remote wipe
- hardware tampering - unauthorized changes to devices or connections → tamper-evident seals, inspections, restricted equipment access
- environmental threats - fire, flood, power failure, temperature/humidity → fire suppression, UPS, generators, HVAC, offsite backups

## Physical Controls

CCTV (deter, monitor, investigate), guards (verify, respond), access control (restrict, log), smart cards (chip-based credentials), biometrics (fingerprint, face, iris)

server rooms / data centers (4) - restricted entry, visitor sign-in & escorts, environmental controls, locked racks & asset tracking

best practices (4) - staff training, asset inventory, tested backups & recovery, documented incident response

# Detailed Revision Notes

## Web Server Architecture, Attacks & Controls (pp. 2–14)

- A web server can refer to the server software or the machine running it. It serves static files such as pages, images and video and can call backend applications and databases for dynamic content. Virtual hosting lets one server serve several domains. Authentication and authorization govern access to restricted resources.
- DNS resolves the domain to an IP address. The browser connects, sends an HTTP request for a resource and renders the response. HTTPS adds TLS to encrypt traffic, detect modification and authenticate the server through its certificate.
- A single server offers a simple deployment for low traffic. Capacity and uptime depend on that server. A load balancer distributes requests to several servers and can route around unhealthy ones. Separating web, application and database roles also allows independent scaling and access restrictions.
- Reconnaissance establishes what is exposed. Scanning and enumeration identify reachable hosts, services and ports. Assessment identifies weaknesses. A successful compromise may lead to unauthorized access, privilege escalation, data theft, defacement, disruption or persistent access. Protect centralized logs so incident responders retain evidence.
- Directory traversal indicates a missing file-path boundary. Brute force targets logins. RCE affects what the server can execute. DoS and DDoS affect availability. Misconfiguration includes exposed services, default credentials and overly broad permissions. Defacement affects integrity and reputation.
- Hardening removes unused services and applies secure settings. Patch management covers the OS, web server and apps. Firewalls limit reachable services. Least privilege limits damage from a compromised account. Monitoring supports detection and investigation.

## Web Application Weaknesses (pp. 15–50)

Causes include hardcoded secrets, unsafe error handling, rushed development, inadequate developer training, insecure session management, unvetted plugins and missing access checks. Use code review, static analysis (SAST) and dynamic analysis (DAST) to catch different categories of defects. Sensitive data exposure can involve missing encryption in transit or at rest. Consequences include breach notification, recovery cost, downtime, loss of trust and regulatory exposure.

### SQL Injection

- The application constructs a query that mixes SQL syntax and user-provided data. The database executes the resulting statement and the application may display results or errors. Forms, search inputs and URL parameters all cross a trust boundary.
- SQLi may expose confidential rows, bypass login checks, modify records or cause data loss. Its reach depends on the database account's permissions and enabled features. In severe cases it can affect the database host.
- Prepared statements bind user values separately from query syntax. Allowlist inputs for dynamic query elements where parameters cannot be used. Restrict database privileges, keep detailed errors in protected logs and test data access paths during review.

### XSS

- Reflected XSS is tied to the current request and immediate response. Stored XSS persists in application data and may affect many users. DOM-based XSS occurs when client-side JavaScript puts untrusted data into an execution-capable sink.
- Review all places the application renders external data, including search results, account fields, headers, cached pages and user-generated content. A cache can extend the reach of unsafe content. Server-side sanitization alone can miss client-side rendering paths.
- Match output encoding to the context (HTML, attribute, URL or JavaScript). Prefer safe DOM APIs for text. Sanitize rich HTML with an appropriate library and use CSP as an additional control.

### CSRF

- An existing session gives the browser credentials it may attach automatically. A cross-site request reaches a state-changing endpoint. The application accepts it when it lacks proof that the user intended the action.
- A forged action can affect orders, payments, profile details and administrative permissions. The impact follows the privileges of the signed-in user.
- Use server-verified anti-CSRF tokens. SameSite limits when browsers send cookies cross-site. Origin checks support validation. API requests can use a required custom header with restrictive CORS. Keep read-only operations on GET and re-authenticate for sensitive changes.

### Session Management

- Creation needs unpredictable IDs and rotation at login or privilege change. Transmission needs HTTPS. Storage needs protected cookies. Expiry needs server-side idle and absolute limits plus revocation at logout.
- Cookie theft targets an existing session. Exposure can come from scripts, unencrypted connections, compromised browser extensions or malware. IDs in URLs can leak through history, logs and referrers. Fixation relies on the application preserving the same ID through authentication.
- HttpOnly restricts script access to cookies. Secure limits sending to HTTPS. SameSite limits cross-site sending. Monitor anomalous session use. IP and user-agent change can be signals, though legitimate users also change networks or devices.

## Buffer Overflow (pp. 51–62)

- A buffer coordinates data transfer by holding data temporarily. A stack frame typically holds function-local state and is released in last-in, first-out order. Heap objects have runtime lifetimes and may be allocated and freed independently.
- An unchecked write can corrupt neighboring data. In stack memory it can damage a function's return information. In heap memory it can damage nearby objects and allocator structures. Symptoms range from intermittent crashes to control-flow corruption. A NOP is a machine instruction with no operational effect.
- Calls such as `strcpy`, `strcat`, `sprintf` and unbounded string conversions in the `scanf` family need special care. Check lengths and termination before copying, use size-aware APIs, and enable compiler diagnostics, stack protection and runtime memory checks. Non-executable stack memory adds defense in depth. StackGuard, ProPolice and LibSafe are historical examples named in the slides.

## Wireless Networks & Threats (pp. 63–73)

- WLANs send data over radio. The access point bridges clients onto the network and can be a standalone device or part of a wireless router. Hotspots provide Internet access and may be free or commercial. The slides cite 2.4, 5 and 60 GHz as examples of bands used across 802.11 variants.
- SSIDs identify networks by name. MAC addresses identify interfaces at the link layer. A visible network name or device address gives little assurance of identity because either can be imitated.
- Sniffing means observing traffic and metadata. Spoofing means impersonating an AP or device. MITM involves relaying or modifying communication. DoS disrupts availability. Weak encryption risks disclosure of communications.
- WEP was designed to approximate wired privacy. WPA introduced TKIP. WPA2 superseded it with AES-based CCMP. Maintain firmware, change defaults, disable unnecessary access and features, use secure networks, enable firewalls and monitor for unauthorized devices. The slides also list changing the default SSID, hiding it, static IPs and MAC filtering.

## Physical Security & Continuity (pp. 74–85)

- Physical protections safeguard staff, equipment, software, network facilities and printed or removable media. Direct access to infrastructure can expose data, allow unauthorized configuration changes and undermine logical controls. Combine physical access controls with encryption, access logs, monitoring and secure media disposal.
- Unauthorized entry can result from weak locks, shared or unrevoked badges and poor visitor handling. Log entry, revoke former staff credentials and escort visitors. Tailgating takes advantage of a valid door opening. Staff awareness and one-person entry controls reduce this risk.
- Device theft affects laptops, drives, servers and backups. Use locked racks or cable locks, asset tags, full-disk encryption and remote wipe where applicable. Tampering risks include unauthorized peripherals and hardware changes. Use regular inspections, tamper seals and disabled unused ports.
- Environmental threats include fire, flood, power loss, surges, extreme heat, humidity and natural disasters. Use fire detection and suppression, HVAC, UPS and generators. Offsite backups and tested recovery plans address extended disruption.
- CCTV provides monitoring and incident evidence. Guards verify identities and respond. PINs, cards and biometrics govern entry and support auditing. Maintain an asset inventory and practice incident response and recovery.
