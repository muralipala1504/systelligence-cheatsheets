# Build a Local Update Server (Replacing Satellite)

How to sync, host, and serve Linux patches to a fleet using standard CLI tools, without paying for Red Hat Satellite or SUSE Manager.

📺 Playlist: [RHEL 10 Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Architecture

1.  **Upstream Repos** (The internet)
2.  **Local Update Server** (Your VM running `httpd` and `reposync`)
3.  **Client Fleet** (Your servers downloading from the local server)

**Rule:** One server pulls the packages. The whole fleet downloads locally.

---

## 2. The Prerequisites

```bash
sudo dnf install -y httpd createrepo_c dnf-plugins-core
sudo systemctl enable --now httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

3. The Sync

sudo reposync --repoid=extras --download-path=/var/www/html/repo

Warning: Replace extras with the repository you need (e.g., baseos, appstream).
The Trap: If you only sync BaseOS, clients will fail because they are missing AppStream dependencies. Always sync the full tree.

4. Build the Metadata

sudo createrepo_c /var/www/html/repo/extras

Rule: You must generate the metadata after every sync so DNF knows what is inside the folder.

5. The Web Server
Verify the web server is serving the files:

curl -I http://127.0.0.1/repo/extras/repodata/repomd.xml

Look for HTTP/1.1 200 OK.

6. The Client Config
Create a repo file on the client:

sudo tee /etc/yum.repos.d/local-extras.repo << 'EOF'
[local-extras]
name=Local Extras
baseurl=http://192.168.1.100/repo/extras
enabled=1
gpgcheck=0
EOF

(Replace the IP with your server's IP).

7. The Client Test

sudo dnf clean all
sudo dnf --disablerepo="*" --enablerepo="local-extras" repolist
sudo dnf --disablerepo="*" --enablerepo="local-extras" update

Rule: The client is now pulling patches from your server, not the internet.

8. Automate the Sync
Add this to crontab -e to sync every night at 2 AM:

0 2 * * * /usr/bin/reposync --repoid=extras --download-path=/var/www/html/repo && /usr/bin/createrepo_c /var/www/html/repo/extras

9. The Disk Space Trap

df -h /var/www/html

Warning: A full RHEL or Alma mirror is hundreds of gigabytes. Check your disk space before you sync everything.

10. Reference Card
Section	Commands
Prerequisites	dnf install httpd createrepo_c dnf-plugins-core · systemctl enable --now httpd
The Sync	reposync --repoid=REPO --download-path=/var/www/html/repo
The Metadata	createrepo_c /var/www/html/repo/REPO
The Client	[local-extras] repo file pointing to http://IP/repo/REPO
The Automation	Add reposync && createrepo_c to crontab -e
Disclaimer
Verified on AlmaLinux 10.3. The commands are identical across the Red Hat family (RHEL, Rocky, Oracle). Always monitor disk space before syncing full repositories.
