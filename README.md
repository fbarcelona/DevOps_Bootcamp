# 6.2 - Install and Run Nexus on a Cloud Server

> DevOps Bootcamp (Nana) — notes from Saturday, September 5, 2026

These steps install Sonatype Nexus Repository 3 on an Ubuntu droplet. The droplet in the notes is a 4 vCPU / 8 GB DigitalOcean server.

## 1. Add a firewall for SSH access

Create a firewall rule that allows SSH, then connect:

```bash
ssh root@<SERVER_IP>
```

## 2. Update the VM and install netstat and Java 21

```bash
apt update && apt upgrade -y
apt install net-tools
apt install openjdk-21-jre-headless
```

## 3. Download and extract Nexus

Download page: https://help.sonatype.com/en/download.html
Older versions: https://help.sonatype.com/en/download-archives---repository-manager-3.html

```bash
cd /opt
wget https://download.sonatype.com/nexus/3/nexus-3.99.0-15-linux-x86_64.tar.gz
tar -zxvf nexus-3.99.0-15-linux-x86_64.tar.gz
```

<details>
<summary>Other versions tried</summary>

```bash
wget https://download.sonatype.com/nexus/3/nexus-3.98.1-01-linux-x86_64.tar.gz
wget https://download.sonatype.com/nexus/3/nexus-3.96.0-09-linux-x86_64.tar.gz
wget https://download.sonatype.com/nexus/3/nexus-3.94.0-12-linux-x86_64.tar.gz
wget https://download.sonatype.com/nexus/3/nexus-3.79.2-01-linux-x86_64.tar.gz
wget https://download.sonatype.com/nexus/3/nexus-unix-x86-64-3.78.2-04.tar.gz

tar -zxvf nexus-3.98.1-01-linux-x86_64.tar.gz
tar -zxvf nexus-3.96.0-09-linux-x86_64.tar.gz
tar -zxvf nexus-3.94.0-12-linux-x86_64.tar.gz
```

</details>

Extracting the archive creates two folders in `/opt`:

```text
nexus-3.99.0-15   sonatype-work
```

> The earlier run used `nexus-3.96.0-09`. In the steps below, replace `nexus-3.99.0-15` with the version you downloaded.

## 4. Create a user for the service

> Note: you can swap this step with step 5.

```bash
adduser nexus
```

## 5. Make Nexus run as the `nexus` user

```bash
vim nexus-3.99.0-15/bin/nexus.rc
```

Set:

```bash
run_as_user="nexus"
```

## 6. Set permissions for the service

The `nexus` user needs execute and read/write access to both folders:

```bash
chown -R nexus:nexus nexus-3.99.0-15
chown -R nexus:nexus sonatype-work/
```

## 7. Check ownership

```bash
ls -l
```

Both `nexus-3.99.0-15` and `sonatype-work` should now be owned by `nexus nexus`.

## 8. Switch to the `nexus` user

```bash
su - nexus
```

## 9. Start Nexus

```bash
/opt/nexus-3.99.0-15/bin/nexus start
```

Expected output: `Starting nexus`

## 10. Check status

```bash
ps aux | grep nexus
```

```bash
netstat -lnpt
```

Nexus (`java`) should be listening on port **8081** (`:::8081`).

## 11. Open the Nexus UI

Get the server's public IP:

```bash
ip a
```

Open `http://<SERVER_IP>:8081` in a browser. Allow port 8081 in the firewall first.

The default repositories are maven-central, maven-public, maven-releases, maven-snapshots, nuget-group, nuget-hosted and nuget.org-proxy.

## 12. Log in as admin

Get the initial admin password:

```bash
cat /opt/sonatype-work/nexus3/admin.password
```

## Troubleshooting

Follow the log:

```bash
tail -f /opt/sonatype-work/nexus3/log/nexus.log
```

### Open issue: setup wizard does not appear

Steps tried:

- Re-created the Ubuntu droplet with a firewall
- Installed the Java 25 JRE
- Installed Nexus with the `nexus` user, `run_as_user` and permissions
- Opened the UI in a Firefox private window
- `admin.password` still exists
- Logged in as admin with that password
- **But the setup wizard did not appear**
