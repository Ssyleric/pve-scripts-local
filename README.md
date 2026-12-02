# README: Monitoring of the `pve-scripts-local` container

## 1. Objective

The `pve-scripts-local` LXC container hosts the **PVE Scripts Local** application (ProxmoxVE-Local), which allows managing the Proxmox helper scripts locally, without depending directly on the website.

This README describes a Bash script that:

- Checks the general state of the container (OS, uptime, load, memory, disks).
- Checks the state of the **PVE Scripts Local** application:
  - systemd service (`pvescriptslocal`);
  - HTTP accessibility on `http://127.0.0.1:3000`.
- Lists all local scripts under `/opt/ProxmoxVE-Local/scripts`.
- Detects **changes** in these scripts:
  - **new** files (downloaded);
  - **deleted** files;
  - **modified** files (size or modification date).
- Sends a **summary** to a **Discord** channel + a **detailed log as an attachment**, while respecting:
  - the strict limit of **2000 characters**;
  - clean JSON through `jq -Rs`;
  - file upload through `curl -F`.

The script is designed to run **every day at 06:00** through `cron`.

---

## 2. Principle of operation

1. **Collection of system information**
   - OS, hostname, IP, human-readable uptime + start date, load average, used memory.
   - Disk space on `/` and on the application directory `/opt/ProxmoxVE-Local`.

2. **Check of PVE Scripts Local**
   - Reading of the application version (`VERSION` file if present).
   - Node.js version (`node -v`).
   - Status of the `pvescriptslocal` service through `systemctl`.
   - HTTP test on `http://127.0.0.1:3000` through `curl` (HTTP code or no response).

3. **Inventory of the local scripts**
   - Main directory: `LOCAL_SCRIPTS_DIR=/opt/ProxmoxVE-Local/scripts`.
   - Count of the number of script files.
   - Computation of the total size.

4. **Baseline and change detection**
   - The script maintains a reference file:
     - `BASELINE=/var/lib/pve-scripts-local/scripts_baseline.txt`
   - Format: `relative_path|size|mtime_epoch`, sorted.
   - First run:
     - All files are considered as the initial state.
   - Following runs:
     - Detection of:
       - **new files** (present now, absent before);
       - **deleted files** (present before, absent now);
       - **modified files** (size or modification date).
     - Summary of the changes in the form:
       - `X nouveau(x), Y supprimé(s), Z modifié(s).`

5. **Detailed log and sending to Discord**
   - A complete log is generated at each run in:
     - `/var/log/pve-scripts-local/pve-scripts-local_status_YYYY-MM-DDTHH-MM-SS+ZZZZ.log`
   - The Discord message contains a **short summary**:
     - state of the container;
     - state of the PVE Scripts Local application;
     - statistics on the scripts;
     - summary of the changes.
   - The message respects the limit of **2000 characters** (clean truncation if necessary).
   - The complete log is sent as an **attachment** with `curl -F`.

---

## 3. Prerequisites

- LXC container `pve-scripts-local` under **Debian 13**.
- **PVE Scripts Local** application installed in:
  - `/opt/ProxmoxVE-Local`
- Root access (or equivalent) in the container.
- Required tools:
  - `curl`
  - `jq` (installed automatically if missing).
- A valid **Discord webhook** (URL to set in the script).

---

## 4. Script installation

### 4.1. Creation of the scripts directory

In the `pve-scripts-local` container:

```bash
mkdir -p /home/scripts
```

### 4.2. Creation of the script

Create the file:

```bash
nano /home/scripts/pve-scripts-local-status.sh
```

Paste the **cleaned script** (see the appendix at the end of this README), then save.

Make the script executable:

```bash
chmod +x /home/scripts/pve-scripts-local-status.sh
```

### 4.3. Working directories

The script automatically uses:

- For the state / baseline:
  - `/var/lib/pve-scripts-local/`
- For the logs:
  - `/var/log/pve-scripts-local/`

They are created if necessary.

---

## 5. Manual test

Run a test:

```bash
/home/scripts/pve-scripts-local-status.sh
```

At the end:

- A log file must appear in:
  - `/var/log/pve-scripts-local/`
- A message must be visible in the Discord channel:
  - with a **summary** in the text;
  - and the **complete log** as an attachment.

---

## 6. Daily scheduling at 06:00

To run this check **every day at 06:00**, add a `cron` entry:

```bash
crontab -e
```

Add the following line:

```cron
0 6 * * * /home/scripts/pve-scripts-local-status.sh >/dev/null 2>&1
```

Explanation:
- `0 6 * * *` → every day at **06:00**.
- Standard output and errors are ignored (`>/dev/null 2>&1`), the detail being in the log and in Discord.

---

## 7. Location of the generated files

- **Scripts baseline**:
  - `/var/lib/pve-scripts-local/scripts_baseline.txt`

- **Logs**:
  - `/var/log/pve-scripts-local/pve-scripts-local_status_YYYY-MM-DDTHH-MM-SS+ZZZZ.log`

These files can be saved or copied in a backup procedure if necessary.

---

## 8. Resetting the baseline

If you want to start again from a “clean” state (for example after a large change of scripts), you can delete the baseline:

```bash
rm -f /var/lib/pve-scripts-local/scripts_baseline.txt
```

At the next run of the script:

- All the current scripts will be considered as the **new baseline**.
- The Discord summary will indicate an **initialization**.

---

## 9. Appendix: Complete script (cleaned)

> ⚠️ **Important:** this script is **cleaned**:
> - The Discord webhook URL is replaced by a **placeholder**.
> - No sensitive code, no real e-mail, no private data.

Remember to replace `"<DISCORD_WEBHOOK_URL>"` with your real URL.
