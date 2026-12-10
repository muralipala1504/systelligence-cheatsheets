# Redfish Virtual Media - Remote OS Install

How to mount a remote ISO and reinstall an OS on a Bare Metal server without driving to the datacenter.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Three Ways to Reinstall

| Method | Requirement | Catch |
|---|---|---|
| USB Stick | Physical presence | Does not scale. |
| PXE | DHCP and TFTP on the network | Needs infrastructure on every segment. |
| Virtual Media | Reachable BMC and an ISO URL | Needs network access to the BMC. |

**Rule:** Virtual media scales through an API. Manual intervention is the enemy of uptime.

---

## 2. The Virtual Media Concept

1. Host the ISO on an internal web server.
2. The BMC fetches the ISO over the management network.
3. The BMC presents the ISO as an emulated USB optical drive.
4. The server firmware boots from it.

**Warning:** The BMC must be able to reach the ISO server. Check your firewall and VLANs.

---

## 3. Find the Device

Virtual media usually hangs off the Manager, not the System.

```bash
# Query the Manager
curl -s http://BMC_IP/redfish/v1/Managers/BMC | jq '.VirtualMedia'

# List the collection
curl -s http://BMC_IP/redfish/v1/Managers/BMC/VirtualMedia | jq '{"Members@odata.count", Members}'

Pick the member whose MediaTypes include CD or DVD (e.g., CD1).

4. Mount the ISO

curl -sk -u USER:PASS -X POST -H 'Content-Type: application/json' \
  -d '{"Image": "http://ISO_SERVER/rhel-10.iso", "Inserted": true}' \
  https://BMC_IP/redfish/v1/Managers/MANAGER_ID/VirtualMedia/CD_ID/Actions/VirtualMedia.InsertMedia

Verify:

curl -s https://BMC_IP/redfish/v1/Managers/BMC/VirtualMedia/CD1 | jq '{Image, Inserted}'

5. The Boot Override
Set the server to boot from the CD one time.

curl -sk -u USER:PASS -X PATCH -H 'Content-Type: application/json' \
  -d '{"Boot": {"BootSourceOverrideTarget": "Cd", "BootSourceOverrideEnabled": "Once"}}' \
  https://BMC_IP/redfish/v1/Systems/SYSTEM_ID

Warning: If you set BootSourceOverrideEnabled to Continuous, the server will boot from the ISO forever.

6. The Reboot

curl -sk -u USER:PASS -X POST -H 'Content-Type: application/json' \
  -d '{"ResetType": "GracefulRestart"}' \
  https://BMC_IP/redfish/v1/Systems/SYSTEM_ID/Actions/ComputerSystem.Reset

Note: Use ForceRestart only for a machine you are about to wipe. Use GracefulRestart for running hosts.

7. Eject the Media

curl -sk -u USER:PASS -X POST -H 'Content-Type: application/json' \
  -d '{}' \
  https://BMC_IP/redfish/v1/Managers/MANAGER_ID/VirtualMedia/CD_ID/Actions/VirtualMedia.EjectMedia

Rule: Eject the media when the install is done. Confirm Inserted is false.

8. The Audit
Do not reset until all three checks pass:

Media: Inserted is true.

Boot Override: BootSourceOverrideEnabled is Once and target is Cd.

Power: Current power state is correct.

9. Reference Card
Section	Command / Action
Find the device	curl -s .../Managers/BMC/VirtualMedia | jq (Pick CD1)
Mount	POST .../VirtualMedia/CD1/Actions/VirtualMedia.InsertMedia with Image and Inserted: true
Boot Once	PATCH .../Systems/437XR1138R2 with BootSourceOverrideEnabled: Once
Reboot	POST .../Actions/ComputerSystem.Reset with ResetType
Eject	POST .../VirtualMedia/CD1/Actions/VirtualMedia.EjectMedia with {}
Disclaimer
Verified against the DMTF Redfish Mockup Server on Alma Linux 10.3. The mockup is static and does not actually reinstall an OS. The API paths and JSON responses are identical to real hardware. Always test on a lab node before you wipe a production server.


