# Redfish Firmware Automation — No GUI Required

How to inventory, update, and audit server firmware across a fleet using the Redfish API and the task monitor.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Firmware Nightmare

- Manual updates via the web GUI do not scale.
- One bad update can brick a server board.
- **Rule:** Automate the trigger, but strictly monitor the task to prevent corruption.

---

## 2. The API Map

| Endpoint | Purpose |
|---|---|
| `/redfish/v1/UpdateService` | Root for all firmware actions |
| `/redfish/v1/UpdateService/FirmwareInventory` | Read current versions |
| `/redfish/v1/UpdateService/SimpleUpdate` | Trigger the update |
| `/redfish/v1/TaskService` | Monitor the asynchronous task |

---

## 3. The Inventory Check

Always check what is currently installed before updating.

```bash
curl -s http://BMC_IP/redfish/v1/UpdateService/FirmwareInventory | jq

Look for members like BMC, BIOS, and SS.

4. The Simple Update

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"ImageURI": "http://repo.example.com/bios.bin", "TransferProtocol": "HTTP"}' \
  http://BMC_IP/redfish/v1/UpdateService/SimpleUpdate

Rule: This endpoint returns a 202 Accepted and a Location header. You must grab that task ID.

5. Polling the Task (The Task Monitor)

curl -s http://BMC_IP/redfish/v1/TaskService/Tasks/TASK_ID | jq

Check TaskState. It will start as Running.

Keep polling until it changes.

Warning: Do not reboot the server while the state is Running.

6. The Bricked Server Trap
A firmware update writes directly to the board flash memory.

If you pull the power or reboot while it is writing, the firmware corrupts.

The server will not boot. Physical replacement may be required.

Rule: Wait for the task to say Completed before you touch the power.

7. The OEM Trap
Vendors (Dell, HPE) add their own extensions to the standard.

A PATCH request that works on one vendor might fail on another.

Real error example: Property 'BootOrder' is read only.

Rule: Always read the Messages array. Test on the exact hardware model.

8. The Audit Check
Verify the new version applied.

curl -s http://BMC_IP/redfish/v1/Managers/BMC | jq '.FirmwareVersion'

Compare this output to the inventory you took before the update.

9. The Post-Mortem (Messages)

curl -s http://BMC_IP/redfish/v1/TaskService/Tasks/TASK_ID | jq '.Messages'

The task might "complete" but still contain a warning.

Real example: The property SKU is a read only property.

Rule: The messages are your audit trail. Ignoring them is worse than no script.

10. The Fleet Script

for ip in $(cat servers.txt); do
  curl -X POST -H "Content-Type: application/json" \
    -d '{"ImageURI": "http://repo/bios.bin"}' \
    http://$ip/redfish/v1/UpdateService/SimpleUpdate
done

Rule: One loop replaces a week of manual clicking. But you must build error handling.

11. Reference Card
Section	Commands
The Endpoints	/UpdateService · /FirmwareInventory · /SimpleUpdate · /TaskService
The Simple Update	POST /SimpleUpdate · set ImageURI · returns 202 Accepted
The Task Monitor	Read Location header · GET /Tasks/ID · poll until Completed
The OEM Warning	Vendor extensions change the rules · PATCH requests may fail · check Messages
The Audit	Check FirmwareVersion before and after · read Messages for errors
Disclaimer
Every value in this guide comes from the DMTF Redfish Mockup Server — static sample data served over real HTTP, not a live BMC. The paths and the JSON structure are identical to real hardware. A real baseboard controller would reboot the server after the task completed. Always test your automation on a lab node before you point it at production.
