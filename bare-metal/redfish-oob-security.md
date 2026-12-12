# Securing Out-of-Band Management - The Hidden Backdoor

How to lock down the Baseboard Management Controller (BMC) using the Redfish API. If the host OS is secure but the BMC is exposed, an attacker owns the hardware.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Exposed BMC

- The BMC has its own IP, OS, and attack surface.
- It sits below the host operating system.
- **Rule:** The BMC should never be reachable from the production data network.

---

## 2. The Default Password Trap

Factory defaults are often `root` and `calvin` (or similar).
```bash
# Check the account service policy
curl -s http://BMC_IP/redfish/v1/AccountService | jq '{ServiceEnabled, MinPasswordLength, AuthFailureLoggingThreshold}'

Rule: Change default credentials immediately. Enforce a minimum password length and lock out accounts after failed attempts.

3. The Accounts Collection

curl -s http://BMC_IP/redfish/v1/AccountService/Accounts | jq

Rule: Enumerate the accounts. If you see a default root account, disable it. Create a new administrator with a strong password.

4. The Session Service (Token Auth)

curl -s http://BMC_IP/redfish/v1/SessionService | jq '{ServiceEnabled, SessionTimeout}'

Warning: Never use basic authentication in scripts. Create a session token and use a header. The session will expire (e.g., 30 minutes) and your script must handle the timeout.

5. The Protocol Trap (IPMI)

Warning: IPMI (port 623) is an old, insecure protocol and is often enabled by default. Disable it if you do not use it.

6. The Certificate Trap
By default, the BMC uses a self-signed certificate.
Rule: Replace it with a trusted certificate or your scripts will skip validation, making them vulnerable to man-in-the-middle attacks.

7. The Log Service (Audit)

curl -s http://BMC_IP/redfish/v1/Managers/BMC/LogServices | jq

Rule: The BMC logs every login attempt. Read them to find brute force attacks.

8. Network Isolation
Rule: Put the BMC on a dedicated management VLAN.

Block it from the production data network and the internet.

9. Firmware Vulnerabilities
The BMC runs its own firmware. If you do not update it, you are running vulnerable code.

Rule: Patch the BMC just like you patch the OS.

10. The Fleet Security Script

for ip in $(cat servers.txt); do
  curl -k -s https://$ip/redfish/v1/Managers/BMC/NetworkProtocol | jq '.IPMI.ProtocolEnabled'
done

Rule: One script to find every server in the fleet still exposing insecure protocols.

11. Reference Card
Section	Actions
Credentials	Change default root, min length 8, lockout after 3 failures
Protocol	Disable IPMI if unused, force HTTPS, restrict SSH
Network	Management VLAN, firewall rules, no internet access
Certificates	Replace self-signed cert, validate with curl
Audit	Read /Managers/BMC/LogServices/Log, check for brute force
Disclaimer
Verified against the DMTF Redfish Mockup Server on Alma Linux 10.3. The mockup is static and does not actually enforce password policies. The API paths and JSON responses are identical to real hardware. Always test security controls on a lab node before locking down a production server.

