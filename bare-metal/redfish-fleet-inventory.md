# Redfish API Inventory Across Multi-Vendor Fleets

Out-of-band server management over HTTPS and JSON — read hardware, control power, and inventory a fleet without ever logging in.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. Why the BMC Answers When the OS Is Dead

- The BMC (baseboard management controller) is a small chip on the board.
- It has its own network port and its own power.
- It answers even when the server is powered off or the OS is hung.
- A **refused** connection means something answered and rejected you (OS up, sshd stopped).
- A **timeout** means nothing answered (OS down or machine off).

---

## 2. What Redfish Is

- A DMTF standard. HTTPS requests, JSON responses.
- No SSH, no IPMI tool, no vendor client.
- `RedfishVersion` in the service root is the **protocol** version.
- Schema versions (e.g. `Chassis.v1_15_0`) are separate, even when the numbers look alike.
- The service root is readable without credentials. A real BMC asks for them on everything else.

**Service root:**

```bash
curl -s http://BMC_IP/redfish/v1/ | jq '{RedfishVersion, Systems, Managers, Chassis}'

3. The URL Map
Endpoint	What it is
/redfish/v1/Systems	The computer itself
/redfish/v1/Managers	The BMC
/redfish/v1/Chassis	The physical enclosure
/redfish/v1/Systems/SYSTEM_ID/Processors	Nested under a System. Can include non-CPU members (e.g. FPGA)
Rule: Start at /redfish/v1/ and follow the links. Never guess a path.

4. The Two-Step Navigation Pattern
Step 1 — list the collection:

curl -s http://BMC_IP/redfish/v1/Systems | jq '{"Members@odata.count", Members}'

Step 2 — follow the link:

curl -s http://BMC_IP/redfish/v1/Systems/SYSTEM_ID | jq '{HostName, PowerState}'

This pattern works on any Redfish server, any vendor.

5. Reading the System Object

curl -s http://BMC_IP/redfish/v1/Systems/SYSTEM_ID | jq '{HostName, PowerState, BiosVersion, SerialNumber, MemorySummary, Actions}'

Field	Meaning
HostName	Server hostname
PowerState	On / Off
BiosVersion	BIOS version (may include a date)
SerialNumber	Matches server to warranty and asset record
MemorySummary.TotalSystemMemoryGiB	Installed RAM
Note: The system ID equals the serial number only in some mockups. On real BMCs the ID usually differs.

6. Power and Reset Targets

curl -s http://BMC_IP/redfish/v1/Systems/SYSTEM_ID | jq '.Actions'

Read the allowed values from the server. Never hard-code one. The list varies by server — one may not include PowerCycle, another might.

Syntax-only reset call (test on a lab node you own):

curl -sk -u USER:PASS -X POST -H 'Content-Type: application/json' \
  -d '{"ResetType":"GracefulRestart"}' \
  https://BMC_IP/redfish/v1/Systems/SYSTEM_ID/Actions/ComputerSystem.Reset

Warning: The Oem block holds vendor extensions (e.g. #Contoso.Reset). They are not portable across vendors.

7. The Manager Is the BMC

curl -s http://BMC_IP/redfish/v1/Managers/MANAGER_ID | jq '{ManagerType, FirmwareVersion, SerialConsole, CommandShell, GraphicalConsole}'

Field	Meaning
ManagerType	BMC
FirmwareVersion	BMC firmware version
SerialConsole	Telnet, SSH, IPMI
CommandShell	Telnet, SSH
GraphicalConsole	KVMIP
Warning: Telnet and IPMI over the network are unencrypted. Disable console services you do not use.

8. Chassis and Physical Location

curl -s http://BMC_IP/redfish/v1/Chassis/CHASSIS_ID | jq '.Location'

Field	Meaning
Placement.Rack	Rack name
Placement.RackOffset	U position in the rack
Placement.Row	Row
PostalAddress	Building, street, city (often empty on real BMCs)
Rule: A script answers which rack, row, and slot without a human walking the floor.

9. The Deprecation Trap
Old (Deprecated)	Replacement
/redfish/v1/Chassis/ID/Power	/redfish/v1/Chassis/ID/PowerSubsystem
/redfish/v1/Chassis/ID/Thermal	/redfish/v1/Chassis/ID/ThermalSubsystem
Deprecated in Redfish release 2020.4 (December 2020), in Chassis 1.15.0.

Deprecated does not mean removed — it may stop appearing.

Read both paths. Prefer the new one.

10. Multi-Vendor Reality
Vendor	System path	Manager path
DMTF mockup	/redfish/v1/Systems/437XR1138R2	/redfish/v1/Managers/BMC
Dell iDRAC (typical)	/redfish/v1/Systems/System.Embedded.1	/redfish/v1/Managers/iDRAC.Embedded.1
HPE iLO (typical)	/redfish/v1/Systems/1	/redfish/v1/Managers/1
Rule: The navigation is identical. The member names are not. List the collection to find the ID on your own hardware.

11. Fleet Inventory Loop
for h in HOST1 HOST2 HOST3; do
  curl -s http://$h/redfish/v1/Systems/SYSTEM_ID \
    | jq -r '[.HostName, .BiosVersion, .PowerState] | @tsv'
done | column -t -s $'\t'

Output:

web483  P79 v1.45 (12/06/2017)  On

Production caution: Use HTTPS with credentials and a trusted certificate. Use curl -k only in a lab. For hosts whose System IDs differ, list the Systems collection first.

12. Reference Card
Section	Entries
Core endpoints	/redfish/v1/ · /redfish/v1/Systems · /redfish/v1/Managers · /redfish/v1/Chassis
Navigation	List the collection · follow @odata.id · filter with jq · never guess a path · Processors live under a System and can include non-CPU members
Inventory fields	HostName · PowerState · BiosVersion · SerialNumber · MemorySummary.TotalSystemMemoryGiB · ManagerType · FirmwareVersion · Location.Placement
Careful	Power and Thermal deprecated in favor of the subsystems (2020.4) · Read ResetType values from the server · OEM actions are not portable
Verify	curl -s http://BMC_IP/redfish/v1/ | jq ... · list collection · follow member link
Disclaimer
All values in this cheatsheet come from the DMTF Redfish Mockup Server — static sample data served over real HTTP, not a live BMC. The paths and navigation are identical to real hardware. Dell and HPE paths are typical examples, not verified. List the collection on your own BMC to find the real member names. The mockup serves plain HTTP; a real BMC uses HTTPS with credentials.


