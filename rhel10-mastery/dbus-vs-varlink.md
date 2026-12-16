# D-Bus vs Varlink - The IPC Change Nobody Told You About

How systemd services talk to each other, and why systemd is moving from the D-Bus broker to Varlink direct sockets. Real output from RHEL 10.2, Alma 10.3, and Ubuntu 26.04.

📺 Playlist: [RHEL 10 Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Two IPC Layers

| Layer | Mechanism | Broker | Available |
|---|---|---|---|
| D-Bus | Binary protocol | `dbus-broker` daemon | Late boot |
| Varlink | JSON over Unix socket | None | Early boot, initrd, containers |

**Rule:** D-Bus is not removed. Varlink is being added alongside it for new work.

---

## 2. D-Bus, the Incumbent

```bash
busctl list | head -15

Shows dbus-broker-launch, systemd, NetworkManager, firewalld, polkitd, systemd-logind, tuned.

The Broker Problem:

The D-Bus broker starts late in boot.

Services that run earlier cannot use it.

Large data streams are treated as flooding and may be cut off.

3. Varlink, the Replacement
JSON over a Unix socket.

No broker, no daemon to wait for.

Works in early boot, initrd, and containers.

Supports streaming replies for large data.

which varlinkctl
# /usr/bin/varlinkctl

varlinkctl --version
# systemd 257 on RHEL and Alma, systemd 259 on Ubuntu

4. The RHEL / Alma Varlink Service

varlinkctl info /run/systemd/userdb/io.systemd.Multiplexer

Output includes:

Product: systemd (systemd-userwork)

Version: 257.3

Interfaces: io.systemd, io.systemd.UserDatabase, org.varlink.service

Rule: On RHEL and Alma, the working Varlink service is the user database multiplexer.

5. The Ubuntu Varlink Service

varlinkctl info /run/systemd/resolve/io.systemd.Resolve

Output includes:

Product: systemd (systemd-resolved)

Version: 259.9

Interfaces: io.systemd, io.systemd.Resolve, io.systemd.service, org.varlink.service

Rule: On Ubuntu, the working Varlink service is the resolver.

6. The Cross-Platform Trap
Platform	Path	Result
RHEL / Alma	/run/systemd/userdb/io.systemd.Multiplexer	Works
RHEL / Alma	/run/systemd/resolve/io.systemd.Resolve	No such file or directory
Ubuntu	/run/systemd/resolve/io.systemd.Resolve	Works
Ubuntu	/run/systemd/userdb/io.systemd.Multiplexer	No such file or directory
Rule: Each platform's path fails on the other. Never hard-code the path in scripts.

7. List the Socket Directory First

# RHEL / Alma
ls -la /run/systemd/userdb/
# io.systemd.DropIn -> io.systemd.Multiplexer
# io.systemd.DynamicUser
# io.systemd.Multiplexer
# io.systemd.NameServiceSwitch -> io.systemd.Multiplexer

# Ubuntu
ls -la /run/systemd/resolve/
# io.systemd.Resolve
# io.systemd.Resolve.Monitor
# resolv.conf
# stub-resolv.conf

Rule: Different platforms expose different Varlink sockets. List the directory before you call.

8. The D-Bus Comparison

busctl list | grep -E 'systemd|resolve' | head -10

Shows org.freedesktop.DBus, org.freedesktop.login1, org.freedesktop.systemd1, org.freedesktop.NetworkManager.

Rule: The same services also expose D-Bus interfaces. Both layers coexist.

9. The Migration Reality
systemd 257: 11 D-Bus API services, 19 Varlink interfaces.

New subsystems (userdb, metrics, machine management) are Varlink-first.

D-Bus is not removed; it is being overtaken for new work.

10. Reference Card
Section	Entries
D-Bus	busctl list · dbus-broker daemon · starts late in boot · binary protocol
Varlink	varlinkctl · JSON over Unix socket · no broker · works in early boot
The Paths	RHEL/Alma: /run/systemd/userdb/io.systemd.Multiplexer · Ubuntu: /run/systemd/resolve/io.systemd.Resolve · each fails on the other
The Commands	varlinkctl info PATH · varlinkctl list-interfaces PATH · varlinkctl call PATH INTERFACE.METHOD '{}' · busctl list
The Rule	List the socket directory first · never hard-code the path · D-Bus is not removed
Disclaimer
Verified on RHEL 10.2, Alma 10.3, and Ubuntu 26.04.1. Always list the socket directory before you call it.
