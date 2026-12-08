# DriveSync User Guide

DriveSync keeps a backup copy of a folder (the **Source**) in another location (the **Destination**), such as an external drive. It runs automatically on a schedule you choose, and you can also run it manually at any time.

**Requirements:** macOS 26 or later

---

## 1. How DriveSync Works

- DriveSync copies new and changed files from the Source to the Destination.
- It **does not delete anything** from the Destination. If you delete a file from the Source, the backup copy remains.
- If the Source or Destination isn't available (for example, an external drive is unplugged), the sync is skipped quietly and tried again at the next scheduled time.
- Only one sync can run at a time.
- File details are preserved, including dates, extended attributes, and access control lists. A few macOS-added markers (such as the download quarantine flag) are not copied.

---

## 2. First-Time Setup

When you first open DriveSync, the Setup window appears.

1. **Choose Source:** the folder you want to back up.
2. **Choose Destination:** where the copy should be stored.
3. **Exclusions (optional):** choose folders or files inside the Source to skip. Use **Add Folder** or **Add File**. Items must be inside the Source folder.
4. Review the **Sync Schedule**. The default is once a day at 12:00 AM. You can change it later in Settings.
5. Click **Finish Setup**.

During setup DriveSync tests that it can read the Source, and read from and write to the Destination. **macOS may show permission prompts** (for example, for removable drives or protected folders). Click **Allow** when asked. If you don't respond, the test times out after two minutes and setup reports an error.

If any step fails, DriveSync restores your previous settings and shows an error message so you can try again.

---

## 3. The Main Window

| Item | What it shows or does |
|---|---|
| **Last Successful Sync** | When the last complete, error-free sync finished. |
| Warning icon | Appears when there are unresolved issues. Click it to open the Issues window. |
| **Check for Stale** | Checks whether the last successful sync is older than your Stale Sync Threshold and shows how long remains until it becomes stale. |
| **Current Status** | **Idle** or **Syncing**. While syncing, **Open Log** opens the live log. |
| **Run Sync Now / Stop Sync** | Starts a sync immediately, or stops the one in progress. |
| **Automatic Syncing** switch | Turns scheduled syncing and health checks on or off. |
| **Source / Destination** | The folders currently in use. |

**Manual syncs** run immediately and ignore the schedule.

**Stopping a sync** is safe. Partially copied files are kept and picked up by the next sync. Stopping is not treated as an error.

**Automatic Syncing** can't be changed while a sync is running. Turning it off asks for confirmation (you can choose "Don't show this warning again"). While it's off, scheduled syncs and health checks don't run, but you can still run syncs manually.

---

## 4. The Menu Bar Icon

The DriveSync icon in the menu bar gives you quick access to:

- Current status (Syncing or Idle)
- **Run Sync Now / Stop Sync**
- **Issues**, shown only when there are unresolved issues, accompanied by the number of issues
- **Open DriveSync**
- **Open Settings**
- **Quit DriveSync**

DriveSync can keep running in the menu bar after you close its windows. Scheduled syncs are run by macOS in the background, but **notifications are delivered by the DriveSync app**, so keep it running if you want to be alerted to problems.

---

## 5. Settings

Open Settings from the menu bar icon or the DriveSync menu. Changes take effect only when you click **Apply Changes**. If you click **Close** with unapplied changes, DriveSync asks whether to discard them.

### Configuration tab

| Setting | Meaning |
|---|---|
| **Source / Destination** | The folders to copy from and to. |
| **Sync Times** | One or more times of day to sync. At least one is required. **Add Sync Time** adds the next unused whole hour. Use the minus button to remove a time. |
| **Schedule Window** (1–59 min) | How long after a scheduled time DriveSync is still allowed to start. If your Mac is asleep at the scheduled time and wakes within this window, the sync runs. If it wakes later, that run is skipped. |
| **Log Retention** (1–365 days) | How long logs and issue history are kept. Default: 90 days. |
| **Stale Sync Threshold** (1–365 days) | How old the last successful sync can be before DriveSync considers the backup stale. Default: 14 days. |

### Exclusions tab

- **User Exclusions** are folders and files you've chosen to skip. Remove one with the minus button.
- **System Exclusions** are managed by DriveSync and can't be edited. Click **Show** to see them: `.Spotlight-V100/`, `.Trashes/`, `.TemporaryItems/`, `.fseventsd/`, `Thumbs.db`, `._*`, and `.DS_Store`.
- Excluding an item prevents it from being copied in the future. It does **not** remove a copy that is already in the Destination.

### Diagnostics tab

- **Status:** last successful sync, current status, and **Check for Stale**.
- **Logs:** open the logs folder or the latest completed log.
- **Reset Dismissed Warnings:** restores confirmation messages you previously chose to hide.
- **Repair:** shows whether the **Sync Service** and **Health Service** are Active.
  - **Refresh Status** rechecks them.
  - **Repair Services** reinstalls both services (shown as **Enable Automatic Syncing** if both are off).
  - **Disable Automatic Syncing** removes both services.
  - Repair and disable are unavailable while a sync is running.

---

## 6. Health Checks and Stale Backups

A background health check runs every day at 12:00 PM and whenever your session starts. It checks whether the last successful sync is older than your Stale Sync Threshold. If it is, you get a **"DriveSync backup is stale"** notification, repeated at most once every 7 days until a sync succeeds.

A backup can become stale because the Destination drive is disconnected, the Mac is off during scheduled times, or syncs keep failing. Open the Issues window to find out which.

---

## 7. Issues and Notifications

When something goes wrong, DriveSync records an issue, may send a notification, and shows a warning triangle in the main window and an **Issues** item in the menu bar. Open the Issues window from either, from the **Issues** menu, or with **⌘I**.

Issues are grouped by sync run. Each group has an **Open Log** button. Turn on **Technical Details** to see the issue type, path, rsync exit code, and error text. Issues clear automatically after the next successful sync.

| Issue | What it means | What to do |
|---|---|---|
| **Destination is full** | The destination ran out of space. | Free up space, then run the sync again. |
| **Some items couldn't be transferred** | The sync finished but some files or attributes couldn't be copied. | Run the sync again. If it persists, check the log. |
| **DriveSync can't access the source/destination** | macOS denied permission. | In **System Settings → Privacy & Security**, allow DriveSync access (for example, Files and Folders or Full Disk Access), then run again. |
| **Source/Destination became unavailable** | A drive disconnected mid-sync. | Reconnect it and run again. |
| **Configuration problem** | A configuration or exclusions file is missing or invalid. | Review Settings and try again. |
| **Internal problem** | A component DriveSync needs is missing. | Restart DriveSync. If it continues, reinstall. |
| **Sync failed** | An unexpected error occurred. | Try again, then check the log. |

Notifications require permission in **System Settings → Notifications → DriveSync**.

---

## 8. Troubleshooting

**Scheduled syncs aren't happening.**
Check Diagnostics → Repair. If either service says "Not Loaded", click **Repair Services** or **Enable Automatic Syncing**. Also confirm your Mac was awake during the Schedule Window and that the Source and Destination were connected.

**I unplugged my drive and nothing seemed wrong.**
That's expected. Syncs are skipped quietly when a location is unavailable. You'll be notified only if the backup becomes stale.

**A file I deleted is still in the Destination.**
DriveSync never deletes from the Destination. Remove it there manually if you want it gone.

**I changed the Destination in Settings and now syncs fail with access denied.**
The permission test runs only during first-time setup. Run **Run Sync Now** once and approve any macOS prompts, or grant access in System Settings.

**"Open Latest Log" shows an older log than I expected.**
It opens the most recent *completed* log. During a sync, use **Open Log** next to the status.

---

## 9. Uninstalling

Choose **Help → Uninstall DriveSync…**. This launches **DriveSync Uninstaller.app**, which must be in the same folder as DriveSync.

---

## 10. For Advanced Users

### File locations

All data lives in `~/Library/Application Support/DriveSync/`:

| Path | Contents |
|---|---|
| `config/config.plist` | Source, destination, schedule, retention, stale threshold, setup state |
| `config/exclusions-user` | Your exclusion patterns, one per line, relative to the Source |
| `logs/DriveSync-<timestamp>.log` | One log per sync run |
| `logs/health/HealthCheck-<timestamp>.log` | Health check logs |
| `state/` | Last-success marker, running lock, current-log pointer, `issues.jsonl` |

LaunchAgents are installed in `~/Library/LaunchAgents/`: `com.drivesync.sync.plist` (scheduled syncs) and `com.drivesync.health.plist` (daily health check).

### Sync engine

DriveSync uses a bundled copy of `rsync` with `--archive --no-perms --crtimes --xattrs --acls --partial`, and no `--delete`. Exclusions come from the built-in `exclusions` file, your `exclusions-user` file, and an extended-attribute filter that skips `com.apple.quarantine`, `com.apple.provenance`, `com.apple.macl`, and `com.apple.assetsd.importedBy`.

### Scheduling behavior

launchd starts the script at each scheduled time. The script runs only if the current time is within the Schedule Window after a scheduled time, otherwise it logs "outside scheduled window" and exits. Manual runs skip this check.

### rsync exit codes

Exit codes 23 and 24 are treated as a partial transfer. Any other non-zero code, unless explained by an access error, full destination, or unavailable location, is reported as "Sync failed".

### Log and issue retention

Logs older than the Log Retention setting are deleted at the start of each script run. Issue history is pruned when DriveSync opens.