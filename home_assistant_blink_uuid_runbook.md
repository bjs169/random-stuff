# Home Assistant Blink UUID Workaround Runbook

## Purpose

Use this runbook when the Home Assistant Blink integration fails because Blink rejects the hardcoded non-UUID hardware ID `"Home Assistant"`.

This procedure was successfully used on:

- Home Assistant OS running as a Hyper-V VM
- Home Assistant Core running in the normal HAOS `homeassistant` container
- Terminal & SSH add-on available
- Studio Code Server / VS Code available for safely editing `.storage`

The same UUID must be used in both places:

1. `homeassistant/components/blink/const.py`
2. The Blink entry inside `.storage/core.config_entries`

---

## Important warnings

- Never edit `.storage/core.config_entries` while Home Assistant Core is running.
- Always edit a working copy, validate it, and only then replace the active file.
- Do not click **Submit** if Home Assistant reports a corrupt storage file. Restore the backup instead.
- Do not generate a new UUID after a Core upgrade. Reuse the UUID stored in `/config/blink-hardware-id.txt`.
- A Home Assistant Core update will probably overwrite the `const.py` patch. The `.storage` change should persist.

---

# Part 1 — Create a backup and UUID

Run these commands in the **Terminal & SSH add-on shell**.

## 1. Create a full Home Assistant backup

```bash
ha backups new --name "Before Blink UUID workaround"
```

Wait for the backup to complete.

## 2. Generate a UUID and save it persistently

```bash
UUID="$(cat /proc/sys/kernel/random/uuid)"
printf '%s\n' "$UUID" | tee /config/blink-hardware-id.txt
```

Verify it:

```bash
cat /config/blink-hardware-id.txt
```

Save this UUID. The same value must be used everywhere below.

---

# Part 2 — Patch the Blink integration inside the Core container

These commands require the underlying HAOS host shell.

## 3. Open the HAOS host shell

1. Open **Hyper-V Manager**.
2. Connect to the Home Assistant VM.
3. At the `ha >` prompt, enter:

```text
login
```

You should reach a root shell with a `#` prompt.

## 4. Load the saved UUID into the host-shell variable

```bash
UUID="$(docker exec homeassistant cat /config/blink-hardware-id.txt)"
echo "$UUID"
```

Confirm that it prints the expected UUID.

## 5. Define the Blink constants-file path

```bash
FILE=/usr/src/homeassistant/homeassistant/components/blink/const.py
```

Inspect the current value:

```bash
docker exec homeassistant grep -n 'HARDWARE_ID' "$FILE"
```

Before the patch, it should normally show:

```text
HARDWARE_ID = "Home Assistant"
```

## 6. Back up `const.py` inside the container

```bash
docker exec homeassistant cp "$FILE" "$FILE.blink-backup"
```

## 7. Replace the hardcoded value with the UUID

```bash
docker exec homeassistant sed -i \
  "s/^HARDWARE_ID = \"Home Assistant\"$/HARDWARE_ID = \"$UUID\"/" \
  "$FILE"
```

Verify the result:

```bash
docker exec homeassistant grep -n 'HARDWARE_ID' "$FILE"
```

It should now show:

```text
HARDWARE_ID = "<your-UUID>"
```

Do not stop Core until this container patch is complete, because `docker exec` requires the container to be running.

---

# Part 3 — Safely update the Blink config entry

Return to the **Terminal & SSH add-on shell**.

## 8. Stop Home Assistant Core

```bash
ha core stop
```

The Terminal & SSH add-on should remain available.

## 9. Create a timestamped backup of the active config-entry file

```bash
cp -p /config/.storage/core.config_entries \
  /config/.storage/core.config_entries.blink-backup-$(date +%Y%m%d-%H%M%S)
```

The timestamp contains no colons, so the filename is valid over SMB.

## 10. Create a separate working copy

```bash
cp -p /config/.storage/core.config_entries \
  /config/.storage/core.config_entries.blink-work
```

## 11. Edit only the working copy in VS Code

Open:

```text
/config/.storage/core.config_entries.blink-work
```

Search for:

```json
"hardware_id": "Home Assistant"
```

Confirm that the occurrence belongs to the Blink entry.

Replace only the value with the UUID from:

```bash
cat /config/blink-hardware-id.txt
```

The finished JSON should look like:

```json
"hardware_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

Make sure there is exactly one opening quote and one closing quote around the UUID.

Save `core.config_entries.blink-work`.

## 12. Validate the working copy

```bash
jq empty /config/.storage/core.config_entries.blink-work \
  && echo "Working copy is valid"
```

Do not continue unless it prints:

```text
Working copy is valid
```

## 13. Verify the Blink hardware ID in the working copy

```bash
jq -r \
  '.data.entries[] | select(.domain == "blink") | .data.hardware_id' \
  /config/.storage/core.config_entries.blink-work
```

It should print the exact UUID and nothing else.

## 14. Replace the active file with the validated working copy

```bash
cp -p /config/.storage/core.config_entries.blink-work \
  /config/.storage/core.config_entries
```

## 15. Validate the active file

```bash
jq empty /config/.storage/core.config_entries \
  && echo "Active file is valid"
```

Do not start Core unless it prints:

```text
Active file is valid
```

---

# Part 4 — Start and verify Home Assistant

## 16. Start Home Assistant Core

```bash
ha core start
```

## 17. Verify operation

After the web interface returns:

1. Open **Settings → Devices & services**.
2. Confirm that the Blink integration loads without a repair or reauthentication error.
3. Confirm that Blink devices and entities are updating normally.

---

# After a Home Assistant Core update

A Core update will normally replace the Core container and erase the `const.py` modification.

The following should persist:

- `/config/blink-hardware-id.txt`
- The UUID stored in `.storage/core.config_entries`

Usually only the container patch must be reapplied.

From the HAOS host shell:

```bash
UUID="$(docker exec homeassistant cat /config/blink-hardware-id.txt)"
FILE=/usr/src/homeassistant/homeassistant/components/blink/const.py

docker exec homeassistant grep -n 'HARDWARE_ID' "$FILE"

docker exec homeassistant sed -i \
  "s/^HARDWARE_ID = \"Home Assistant\"$/HARDWARE_ID = \"$UUID\"/" \
  "$FILE"

docker exec homeassistant grep -n 'HARDWARE_ID' "$FILE"
```

Then restart Core:

```bash
ha core restart
```

Do not generate a new UUID.

---

# Rollback procedure

Use this if Home Assistant reports storage corruption or unrelated integration errors after editing `core.config_entries`.

## 1. Stop Core

```bash
ha core stop
```

## 2. List available backups

```bash
ls -l /config/.storage/core.config_entries.blink-backup-*
```

## 3. Restore the desired known-good backup

Replace `<timestamp>` with the correct filename:

```bash
cp -p \
  /config/.storage/core.config_entries.blink-backup-<timestamp> \
  /config/.storage/core.config_entries
```

## 4. Validate the restored file

```bash
jq empty /config/.storage/core.config_entries \
  && echo "Restored file is valid"
```

## 5. Start Core

```bash
ha core start
```

Do not click **Submit** in Home Assistant's corrupt-storage dialog before restoring the known-good file.
