# Incident 002: The UPS shut the server down, but nothing came back on its own

| | |
| --- | --- |
| Date found | 2026-12-11 |
| Date resolved | 2026-12-12 |
| Impact | Every test outage ended with the server off until someone pressed a button, first on the server, later on the UPS itself. A real power cut while nobody was home would have left the family cloud offline indefinitely. |
| Data loss | None. Every shutdown was clean. |
| Time to resolve | About two days of test outages, one BIOS update and six separate fixes |

## Background

The server got a UPS: a CyberPower CP1500PFCLCD (pure sine wave, which the server's power supply needs). Only the server is plugged into it; the router is not, for now. The UPS talks to the Proxmox host over USB, and NUT (Network UPS Tools 2.8.1, from Debian) watches it.

The goal was a fully hands off power cut:

1. Power fails. The UPS keeps the server running.
2. After 5 minutes on battery, NUT shuts the host down cleanly, which stops every VM cleanly first.
3. The UPS switches its outlets off, so the server is truly without power.
4. Power returns. The UPS switches its outlets back on.
5. The motherboard sees power and starts the server by itself.
6. The server boots, the always on VMs start, and a message arrives on Discord.

Steps 1 and 2 worked on the first day. Steps 3 to 6 each failed at least once, for a different reason every time.

## Symptom

During the first full outage test (UPS unplugged from the wall), NUT shut the host down exactly on schedule, and the VMs stopped cleanly. Then:

* The UPS never switched its outlets off. It sat on battery with the server already halted.
* When the UPS was plugged back in, the server stayed off. It only started when its power button was pressed.

Later fixes uncovered more problems in turn: a UPS that stayed dark forever, a server that booted on battery in the middle of the outage, and a boot loop after a BIOS update.

## Diagnosis

### Problem 1: the NUT driver could not open the UPS

The very first start of the NUT driver failed:

```
nut-driver@ups.service: activating
usbhid-ups: ... insufficient permissions on everything
No matching HID UPS found
```

The NUT driver runs as the unprivileged `nut` user. NUT ships a udev rule that hands the UPS's USB device to the `nut` group, but udev rules only apply when a device is **added**. The UPS was already plugged in when NUT was installed, so the rule had never run for it.

Fix: replay the "device added" event once.

```bash
udevadm control --reload-rules
udevadm trigger --subsystem-match=usb --attr-match=idVendor=0764 --action=add
```

The device became `root:nut`, the driver started, and `upsc` showed live data. At every later boot the rule applies by itself.

### Problem 2: the shutdown timer left no trace in the logs

NUT's `upssched` runs the "shut down after 5 minutes on battery" timer. Short test outages (25 s and 40 s) logged "on battery" and "back on wall power", but nothing about the timer starting or being cancelled, so there was no proof it existed.

`upssched` in this NUT version simply doesn't log timers at normal settings. To prove it, a temporary 10 second timer was added that only writes a log line. It fired 11 seconds after the UPS went on battery. The test lines were then removed.

### Problem 3: the UPS never switched itself off

NUT's standard design ("killpower") works like this: when the host decides to shut down, it writes a flag file. At the very end of shutdown, after the disks are read only, a hook (`/usr/lib/systemd/system-shutdown/nutshutdown`) sees the flag and tells the UPS to switch off after a delay.

On this UPS, that last step did nothing, twice. The host halted cleanly, and the UPS stayed on battery. Nothing from that final hook can be logged, because by then the journal has already stopped and the disks are read only. A phone video of the server's screen showed nothing either, because the console had gone blank.

To separate "the UPS ignores commands" from "the command never gets sent", the same kind of command was sent while the system was running normally:

```
$ upscmd ... ups@localhost load.off.delay 600
$ upsc ups@localhost ups.timer.shutdown
540
$ upscmd ... ups@localhost shutdown.stop
$ upsc ups@localhost ups.timer.shutdown
-60
```

The UPS accepted the countdown (it reports in whole minutes, refreshed every 30 seconds), then cancelled it on request. So the UPS obeys commands, and the late hook is what fails. Other owners of CyberPower units report the same problem.

### Problem 4: switching the UPS off with wall power present left it dark

The first fix was to send the "turn off, then come back" command (`shutdown.return`) at the **start** of the shutdown, while everything is still running and can log.

The first test used `upsmon -c fsd` (a "pretend the battery is critical" command), with the UPS still plugged into the wall. The host shut down, the UPS switched off two minutes later as planned, and then **stayed off**, with wall power available the whole time. The UPS power button had to be pressed.

This UPS only "comes back" when wall power *returns*. If wall power never left, there is nothing to return, so it stays dark. A real outage can't cause this, but a manual test or a false alarm could.

### Problem 5: the motherboard ignored "Restore after AC Power Loss"

With the UPS now switching off and back on correctly, the server still didn't start when power returned. The BIOS setting **Restore after AC Power Loss** was already set to **Power On**.

To rule out the operating system and the UPS completely, the setting was tested on its own: power the server off from the BIOS, pull its power cord for 30 seconds, 1 minute, then 2 minutes, and plug it back in. It never started. The board (MSI PRO X870E P WIFI, BIOS 2A40) was simply not honouring its own setting, and it has no separate AMD menu to set it elsewhere.

MSI's release notes for a sister board on the same chipset listed "Fix AC Power Loss function fail" in a newer version. The board was updated to BIOS **2A55**:

* The file was checked against MSI's published SHA256 hash before use.
* The BIOS menu's own flash tool (M FLASH) restarted into a screen this monitor never displayed. A clear CMOS (power supply off, button held for 10 seconds) cancelled the pending flash safely, because nothing is written until a file is chosen.
* An old 2 GB USB stick died along the way ("Please insert a disk" in Windows).
* The board's rear **Flash BIOS** button worked: the file renamed to `MSI.ROM` on a FAT32 stick, one press, about 5 minutes of blinking. No screen needed.

After the update, SVM (virtualization) and Restore after AC Power Loss were set again, and the isolated test (cord out, cord in) passed: the server started by itself.

### Problem 6: a boot loop after the BIOS update

The first boot after the update stopped on a blue screen titled **Boot Option Restoration** (Reset system / Continue boot / Always continue boot), and without a key press it restarted over and over.

```
$ efibootmgr
BootCurrent: 0001
BootOrder: 0000,0001
Boot0000* proxmox   ...\EFI\proxmox\shimx64.efi
Boot0001* UEFI OS   ...\EFI\BOOT\BOOTX64.EFI
```

The BIOS reset had cleared its saved boot entries, and the new firmware only boots the generic fallback path (`\EFI\BOOT\BOOTx64.efi`, listed as "UEFI OS"); it ignores the `proxmox` entry even though it sits first in the boot order. That fallback copy of shim (the Secure Boot first stage loader) finds `fbx64.efi` next to it, recreates the `proxmox` entry from `\EFI\proxmox\BOOTX64.CSV`, and resets the machine to use it. On this board the reset lands right back on the fallback path, so it loops.

Choosing **Always continue boot** once tells shim's fallback to carry on booting after restoring the entry, without the reset. That choice is stored in the board's memory. Since then, every boot shows the blue screen for about 5 seconds and continues on its own. Secure Boot stays on.

### Problem 7: the UPS came back too early, or never

The command that arms the UPS has two delays: `offdelay` (how long until the outlets switch off) and `ondelay` (how long until they may switch back on). Three test outages showed how this particular unit treats `ondelay`:

| `ondelay` | What happened |
| --- | --- |
| 180 | The outlets came back 3 minutes after arming **while still on battery**, with the wall plug still out. The server booted on battery in the middle of the outage. (This at least proved the BIOS fix worked.) |
| -1 | The outlets never came back, not even after wall power returned. The UPS power button was needed. |
| 0 | The outlets stayed off for as long as wall power was out, and came back as soon as it returned. |

NUT's driver documentation describes this three way behaviour for CyberPower units, but names `offdelay` as the setting that controls it. On this unit it was `ondelay`. Only measuring it showed that.

## Root cause

Six independent problems stood between "the server shuts down" and "the server comes back by itself":

| # | Cause | Fix |
| --- | --- | --- |
| 1 | NUT's udev rule had never applied to a UPS that was plugged in before NUT was installed | Replay the udev "add" event once |
| 3 | NUT's late "killpower" hook never reached this CyberPower UPS | Arm the UPS at the start of the shutdown instead, and disable the late hook |
| 4 | This UPS stays dark if switched off while wall power is present | Only arm the UPS when it is actually on battery; otherwise reboot |
| 5 | BIOS 2A40 ignored Restore after AC Power Loss | BIOS update to 2A55 |
| 6 | After the BIOS reset, shim's boot entry recovery looped | Choose Always continue boot once |
| 7 | `ondelay` above 0 restarts on battery; below 0 never restarts | `ondelay = 0` |

(Problem 2 was a visibility gap, not a fault.)

## Fix

All files below are on the Proxmox host. Passwords are generated randomly and kept in root only files; they are shown here as placeholders.

### NUT driver, `/etc/nut/ups.conf`

```
[ups]
    driver = usbhid-ups
    port = auto
    vendorid = 0764
    productid = 0601
    desc = "CyberPower CP1500PFCLCD"
    offdelay = 120
    ondelay = 0
    ignorelb
    override.battery.charge.low = 30
    override.battery.runtime.low = 600
```

`offdelay = 120` gives the host two minutes to halt (it needs about 20 seconds). `ignorelb` plus the two overrides make NUT shut down at 30% charge or 10 minutes of runtime left, as a backstop in case the 5 minute timer never fires. The UPS's own built in low battery point (10%) was too late and can't be changed on this model.

### Listening only on the host itself

`upsd` listens on `127.0.0.1` and `::1` only, so nothing on the network can talk to the UPS. Two local NUT accounts exist: one for the monitor, and one that may send exactly three commands (`shutdown.return`, `shutdown.stop`, `load.off.delay`), nothing else.

### The 5 minute timer, `/etc/nut/upssched.conf`

```
CMDSCRIPT /usr/local/sbin/nut-upssched-cmd
PIPEFN /run/nut/upssched.pipe
LOCKFN /run/nut/upssched.lock
AT ONBATT * EXECUTE onbatt
AT ONBATT * START-TIMER onbatt-shutdown 300
AT ONLINE * CANCEL-TIMER onbatt-shutdown
AT ONLINE * EXECUTE online
AT SHUTDOWN * EXECUTE shutdown
AT COMMBAD * EXECUTE commbad
AT COMMOK * EXECUTE commok
AT REPLBATT * EXECUTE replbatt
```

When the timer runs out, the command script runs `upsmon -c fsd`, which starts the shutdown. Every event also posts a short message to a private Discord channel. The webhook address lives in a curl config file readable only by root and the `nut` group, so it never appears on a command line or in a process list. A small boot service posts "back online" after a UPS shutdown, retrying until the network is up.

### Arming the UPS early, `/etc/nut/upsmon.conf`

```
MONITOR ups@localhost 1 upsmon_local <password> primary
SHUTDOWNCMD "/usr/local/sbin/nut-poweroff"
# POWERDOWNFLAG "/etc/killpower"     (disabled: nut-poweroff arms the UPS instead)
NOTIFYCMD /usr/sbin/upssched
```

Commenting out `POWERDOWNFLAG` turns off Debian's late hook, which never worked on this unit anyway. `nut-poweroff` (root only) decides what to do based on the UPS's state:

```sh
#!/bin/sh
STATUS=$(upsc ups@localhost ups.status 2>/dev/null)
case "$STATUS" in
    *OB*)
        P=$(cat /etc/nut/upsadmin.pw 2>/dev/null)
        if [ -n "$P" ] && upscmd -u upsadmin_local -p "$P" ups@localhost shutdown.return >/dev/null 2>&1; then
            logger -t nut-poweroff "On battery ($STATUS): UPS armed with shutdown.return; powering off"
        else
            logger -t nut-poweroff "On battery ($STATUS): could not arm the UPS; powering off anyway"
        fi
        unset P
        exec /sbin/shutdown -h +0
        ;;
    *OL*)
        logger -t nut-poweroff "Wall power present ($STATUS): UPS not armed; rebooting instead"
        exec /sbin/shutdown -r +0
        ;;
    *)
        logger -t nut-poweroff "UPS status unknown: powering off without arming"
        exec /sbin/shutdown -h +0
        ;;
esac
```

* **On battery (`OB`):** arm the UPS while everything still runs and can log, then halt. The UPS switches off 2 minutes later and comes back when wall power does.
* **On wall power (`OL`):** a manual test or a false alarm. Arming would leave the UPS dark (problem 4), so the host reboots instead.
* **Unknown:** halt without arming, the safest default.

### BIOS and boot

* BIOS 2A55, Restore after AC Power Loss **Power On**, SVM **Enabled** (the update reset it to Auto), Secure Boot unchanged.
* **Always continue boot** chosen once at the shim fallback screen.

## Verification

The final test was a real outage: the UPS unplugged from the wall, with no hands on anything until it was over.

| Time | Event |
| --- | --- |
| 16:51:52 | UPS on battery; Discord alert |
| 16:56:52 | 5 minute timer expires; shutdown starts; Discord alert |
| 16:56:57 | `On battery (FSD OB DISCHRG): UPS armed with shutdown.return; powering off` |
| 16:57:13 | Host halted (VMs stopped cleanly before that) |
| about 16:59 | UPS switches its outlets off and goes dark |
| about 17:03:20 | UPS plugged back into the wall after about 4½ minutes dark; it turns itself on |
| 17:03:43 | Server starts by itself; blue fallback screen for 5 seconds, then Proxmox |
| 17:03:50 | Discord: "NAS is back online after a UPS shutdown" |

Afterwards, all three always on VMs were running, the battery was recharging, and the UPS reported normal wall power (`OL`). The whole outage used roughly 10 to 15% of the battery.

## Lessons

* **A UPS power cycle has two halves.** "The server shuts down" was proven on day one. "Everything comes back without a human" took five more fixes. Test the whole cycle, with the wall plug actually pulled.
* **Test one layer at a time.** The motherboard was tested on its own (cord out, cord in, from the BIOS) before blaming NUT or Linux. That isolated a firmware bug in minutes instead of hours.
* **Prefer steps you can observe.** The standard late killpower hook runs after logging has stopped, so its failure was invisible. Moving the command earlier made it both work and leave a log line.
* **Udev rules apply when a device is added.** Software installed after the hardware may need its rules replayed once.
* **Documentation is a starting point, not proof.** The NUT manual names the right behaviour but the wrong setting for this unit. Three short outages settled it.
* **Firmware can be wrong.** A setting being set doesn't mean it works. Release notes for sister boards are worth reading when a feature misbehaves.
* **Have a recovery path before flashing firmware.** Checking the hash, knowing where the Clear CMOS button is, and having a second USB stick ready turned a black screen and a dead stick into minor delays.
* **Keep notes during the outage.** A simple timeline (when it went on battery, when it armed, when it came back) is what made each test comparable to the last.
