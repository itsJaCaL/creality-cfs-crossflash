# Creality CFS Nano won't work on another printer? CFS firmware crossflash fix (Nano / Mini / Lite / CFS-C)

Fix a **Creality CFS Nano** (or Mini / Lite / CFS-C) that **won't enable after moving it between
printers** — most commonly a **CFS Nano that was used on an Ender-3 V3 Neo** and now **won't work
on a SparkX i7** or other Creality printer. It's a firmware **version mismatch, not a lock** — this
crossflashes the box to a firmware version the printer supports.

**Problem it solves:** A CFS unit (CFS Nano, Mini, Lite or CFS-C) that was used on a printer
running newer firmware — e.g. an **Ender-3 V3 Neo (F033)** — gets its box firmware
force-upgraded. Move that CFS to a printer that ships **older** CFS firmware — e.g. a
**SparkX i7 (F022 / F030)** — and it's detected on the CAN bus but **won't enable**:
the screen never brings the CFS up, and `klippy.log` spams `box nano not enable`.

This is **not** a lock or serial pairing. It's a firmware **version mismatch** — the box app
is newer than the host knows how to drive. The bootloader is the same across versions, so it's
fully recoverable by flashing the printer's own CFS firmware onto the box.

---

## Symptoms — how to tell this is your problem

| What you see | Likely meaning |
|--------------|----------------|
| CFS is detected but the screen never brings it up / shows "not enable"; `klippy.log` repeats `box nano not enable` | Box app firmware is **newer** than this host supports — classic "it came off a newer printer" |
| `/tmp/.can_mcu_version` shows the box on a **higher** `cfsN_III_000` than `/usr/share/klipper/fw/<family>/version.json` | Version mismatch → **downgrade** needed (this guide) |
| The box loads/works on its old printer but not the new one | Same mismatch — the old printer matches the box, the new one doesn't |
| CFS completely absent from `/tmp/.can_mcu_version`, CAN bus errors, nothing on `can0` | Wiring / power / termination issue — **not** this guide |
| `mcu_util_can … -f` run by hand returns `send msg timeout` | Normal — the box only accepts a flash in the boot window; use the reboot method |

---

## Quick fix (the one-shot script)

**Want it done fast? Use this. Prefer to understand each step or do it by hand? [Skip to the manual steps](#the-fix-manual-steps).**

You need root/SSH on the printer first (screen: **Settings → Root account → turn it ON**, then
`ssh root@<printer-ip>` with the password shown there).

Save this on the printer as `cfs_fw.sh` and `chmod +x cfs_fw.sh`. It does backup → force → reboot
in one step, then verify → revert in a second step after the reboot:

```sh
#!/bin/sh
# cfs_fw.sh - force a Creality CFS box to the firmware this printer bundles.
# Run on the printer as root. Two steps, with a reboot between.
#
#   ./cfs_fw.sh set   <family> <boot_ver> <app_ver>   # back up, set force flag, reboot
#   ./cfs_fw.sh check <family>                         # after reboot: verify + revert
#
# <family> = folder in /usr/share/klipper/fw/ : cfsnano | cfsmini | cfslite | cfs
#
# Example (CFS Nano -> 1.5.4):
#   ./cfs_fw.sh set cfsnano cfs4_015_G31 cfs4_154_000   # reboots; box flashes at boot
#   ./cfs_fw.sh check cfsnano                           # run after it comes back up

FWROOT=/usr/share/klipper/fw
BK=/mnt/UDISK/cfs_backup

key_for() {
  case "$1" in
    cfsnano) echo CFSNano ;;
    cfsmini) echo CFSMini ;;
    cfslite) echo CFSLite ;;
    cfs)     echo CFSs ;;
    *)       echo "" ;;
  esac
}

fam="$2"; dir="$FWROOT/$fam"; key=$(key_for "$fam")

case "$1" in
  set)
    boot="$3"; app="$4"
    [ -d "$dir" ] || { echo "No such fw dir: $dir"; exit 1; }
    [ -n "$key" ] || { echo "Unknown family: $fam"; exit 1; }
    [ -n "$boot" ] && [ -n "$app" ] || { echo "Usage: $0 set <family> <boot_ver> <app_ver>"; exit 1; }
    mkdir -p "$BK"
    cp -a "$dir" "$BK/" 2>/dev/null
    cp -a /tmp/.can_mcu_version "$BK/can_mcu_version.before" 2>/dev/null
    cat > "$dir/version.json" <<EOF
{
  "$key":[
    {
      "boot_ver":"$boot",
      "app_ver":"$app",
      "force_update": true
    }
  ]
}
EOF
    echo "Wrote force version.json:"; cat "$dir/version.json"
    echo "Backup in $BK/$fam. Rebooting in 5s to flash at boot..."
    sleep 5; reboot
    ;;
  check)
    [ -n "$key" ] || { echo "Unknown family: $fam"; exit 1; }
    echo "=== box now reports ==="; cat /tmp/.can_mcu_version; echo
    echo "=== reverting version.json from backup ==="
    if [ -f "$BK/$fam/version.json" ]; then
      cp -a "$BK/$fam/version.json" "$dir/version.json"; cat "$dir/version.json"
    else
      echo "No backup at $BK/$fam/version.json - remove the force_update line by hand."
    fi
    ;;
  *)
    echo "Usage:"
    echo "  $0 set   <family> <boot_ver> <app_ver>   # back up, force, reboot"
    echo "  $0 check <family>                        # after reboot: verify + revert"
    ;;
esac
```

Find your `<boot_ver>`/`<app_ver>` from `cat /usr/share/klipper/fw/<family>/version.json`
(the version **this printer** ships — that's what the box will end up on). After `check` shows the
box on the target version, load filament to confirm it works.

---

## FAQ

**Why won't my CFS Nano work on my i7 (or another Creality printer)?**
Its firmware is almost certainly newer than that printer supports — common after the Nano was used
on an **Ender-3 V3 Neo**, which force-updates the box to a higher version. The printer sees a box
it can't drive and leaves it disabled.

**Is the CFS Nano firmware-locked or paired to the Neo?**
No. The bootloader is the same across versions — it's just a version mismatch, and it's fully
reversible. Nothing is serial-locked or paired.

**How do I downgrade CFS Nano firmware?**
Force the printer to flash its own bundled (lower) version at boot — the
[quick script](#quick-fix-the-one-shot-script) or the [manual steps](#the-fix-manual-steps).

**My CFS shows "box nano not enable" — how do I fix it?**
That log line means the box firmware is too new for the host. Crossflash the box to the printer's
version (this guide) and it'll enable.

**Can I move a CFS Nano between Creality printers?**
Yes — as long as their firmware versions match. If they don't, crossflash the box to the target
printer's version first.

**Does this work for CFS Mini / Lite / CFS-C as well?**
Yes. Same method — just use the matching firmware folder (`cfsmini` / `cfslite` / `cfs`).

**Will I brick the CFS Nano?**
Very unlikely — the bootloader is shared and untouched, and a failed flash just retries at the next
boot. Keep the backup until a load succeeds.

---

## Background: how to read CFS versions

CFS box app firmware is named `cfsN_0XX_GYY-cfsN_III_000` and shows in the UI/logs as `I.I.I`:

| CFS model | family | example app | shows as |
|-----------|--------|-------------|----------|
| CFS-C     | `cfs0` | `cfs0_000_109` | 0.0.109 |
| CFS Lite  | `cfs2` | `cfs2_000_054` | 2.0.54 |
| CFS Mini  | `cfs3` | `cfs3_000_062` | 3.0.62 |
| CFS Nano  | `cfs4` | `cfs4_154_000` | 1.5.4 |

The **bootloader** tag (e.g. `cfs4_015_G31`) is shared across app versions — that's why a
crossflash is safe.

**Why it happens:** the Neo (F033) bundles a newer CFS app and **force-flashes** any attached
box (`cmd_iap --compare 0`). The target printer's updater is upgrade-only, so it won't pull the
box back down on its own. Result: box too new → host can't bring it up.

---

## The fix (manual steps)

The quick script above automates exactly these steps — here they are if you'd rather do it by
hand or understand what's happening. The key trick is the `force_update` flag in the firmware's
`version.json`, plus a reboot: the box is only flashable in the **boot window** (it comes up in
`mode: boot`), which is why a manual flash from a running shell fails with `send msg timeout`.

### 0. Prerequisites
- Root/SSH access to the target printer (see step 1).
- The CFS physically connected to the target printer.
- 5 minutes and a reboot.

### 1. Enable root
On the printer screen: **Settings → Root account → turn "Root access" ON.**
It shows the account (`root`), a password, and the Fluidd IP. Note the password and IP.
(The password is a stock default shown on that screen — don't hardcode it in scripts.)

### 2. SSH in
From a PC on the same network (PuTTY, or `ssh`):
```sh
ssh root@<printer-ip>
```
Enter the password shown on the Root account screen.

### 3. Identify the box and the target firmware
```sh
# What the box is currently running:
cat /tmp/.can_mcu_version
# Which CFS firmware families this printer ships:
ls /usr/share/klipper/fw/
# The version this printer wants the box on (pick the folder for your CFS, e.g. cfsnano):
cat /usr/share/klipper/fw/cfsnano/version.json
ls -l /usr/share/klipper/fw/cfsnano/
```
You should see the box on a **higher** version (e.g. `cfs4_015_G31-cfs4_166_000`) than the
printer's bundle (e.g. `cfs4_154_000`). Note the **exact** `boot_ver` and `app_ver` from the
printer's `version.json` — you'll reuse them.

> Replace `cfsnano` throughout with your CFS family's folder if different
> (`cfs`, `cfslite`, `cfsmini`).

### 4. Back up (so this is reversible)
```sh
mkdir -p /mnt/UDISK/cfs_backup
cp -a /usr/share/klipper/fw/cfsnano /mnt/UDISK/cfs_backup/
cp -a /tmp/.can_mcu_version /mnt/UDISK/cfs_backup/can_mcu_version.before 2>/dev/null
ls -lR /mnt/UDISK/cfs_backup
```

### 5. Add the force flag
Rewrite the CFS `version.json` with `"force_update": true` added to the entry. **Use the exact
`boot_ver`/`app_ver` you read in step 3** — this example is for a CFS Nano going to 1.5.4:
```sh
cat > /usr/share/klipper/fw/cfsnano/version.json <<'JSON'
{
  "CFSNano":[
    {
      "boot_ver":"cfs4_015_G31",
      "app_ver":"cfs4_154_000",
      "force_update": true
    }
  ]
}
JSON
cat /usr/share/klipper/fw/cfsnano/version.json
```
(The top-level key matches the family: `CFSNano`, `CFSMini`, `CFSLite`, `CFSs`.)

### 6. Reboot — the flash happens at boot
```sh
reboot
```
At boot, the updater (`/etc/init.d/mcu_update` → `/usr/bin/mcu_util_can`) finds the box in
`mode: boot`, sees `force_update`, and writes the bundled firmware even though it's a downgrade.

### 7. Verify
SSH back in after ~1–2 min:
```sh
cat /tmp/.can_mcu_version
grep -aiE 'cfs|nano|force|old version|will update|mode: boot' /tmp/mcu_update.log 2>/dev/null | tail -40
```
Success looks like: `/tmp/.can_mcu_version` now shows the **lower** version with `"update":"ok"`,
and the log shows `addr: [..], dev: cfsnano, mode: boot` then the flash to the target version.

### 8. Revert version.json (important)
So the printer doesn't force-reflash on every boot:
```sh
cp -a /mnt/UDISK/cfs_backup/cfsnano/version.json /usr/share/klipper/fw/cfsnano/version.json
cat /usr/share/klipper/fw/cfsnano/version.json   # should no longer contain force_update
```
From now on the box matches the bundle, so normal boots leave it alone.

### 9. Test
Load filament through the CFS. It should feed, the screen should show the slot/material, and the
`box nano not enable` log spam should be gone.

---

## Going the other way (forcing a box UP)

The `force_update` flag works in **both** directions — it just bypasses the "don't downgrade"
guard. The catch: **a printer can only flash firmware it actually has** in
`/usr/share/klipper/fw/<family>/`. So to push a box to a *higher* version:

- **Easiest:** put the box on a printer whose firmware already bundles the higher version, enable
  root there, and follow the steps (the box will match-up to that printer's bundle), **or**
- **Manual:** drop the higher `cfsN_0YY_GZZ-cfsN_III_000.bin` into the family folder and
  **delete the old one** (the updater insists on exactly one `.bin` per board — it logs
  `we should keep only one firmware file for <board>!` otherwise), set `app_ver` in
  `version.json` to match that filename, add `"force_update": true`, reboot, verify, revert.

The flasher matches the box by its hardware/bootloader prefix and writes whatever single `.bin`
is in the folder — so the `.bin` present and the `app_ver` you set must agree.

---

<details>
<summary>Search terms / also known as</summary>

Ender-3 V3 Neo CFS Nano won't work on i7 · CFS Nano stuck or "locked" after a Neo · CFS Nano
firmware too high / too new · how to downgrade CFS Nano firmware · CFS firmware swap / crossflash
between printers · CFS Nano / Mini / Lite / CFS-C won't enable on another printer · box nano not
enable · Creality CFS firmware fix · move a CFS between Creality printers.

</details>

---

## Notes & safety

- **Works both ways.** The same `force_update` flag will push a box *up or down* — it just
  bypasses the "don't downgrade" guard.
- **Any CFS family.** Use the matching `/usr/share/klipper/fw/<family>/` folder and its
  `version.json` top-level key.
- **Low brick risk.** The bootloader is shared and never touched; a failed flash simply retries
  at the next boot. Keep the backup until you've confirmed a successful load.
- **Don't flash from a running shell.** `mcu_util_can ... -f` by hand returns `send msg timeout`
  because the box only answers IAP in the boot window. The `force_update` + reboot path is the
  reliable route.
- **Tooling reference.** `/usr/bin/mcu_util_can` (`-f/--force`, honours `force_update` in
  `version.json`), run by `/etc/init.d/mcu_update` at boot (START=03, before klipper), firmware
  in `/usr/share/klipper/fw/<board>/`. Only the CFS is on `can0`, so a forced CAN flash only
  touches the CFS.

---

*Tested: CFS Nano off an Ender-3 V3 Neo (1.6.6) downgraded to 1.5.4 on a SparkX i7 (F022),
loaded and printing. Unofficial, not affiliated with Creality. Root/modding is at your own risk.*
