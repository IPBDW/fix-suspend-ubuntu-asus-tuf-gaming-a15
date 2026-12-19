# Ubuntu suspend on the ASUS TUF Gaming A15 FA506NFR

The owner reported sleep problems beginning with Ubuntu 24.04 LTS. Closing the lid could leave the screen dark while the keyboard stayed lit, the laptop became hot and the battery drained. Some earlier incidents required a forced shutdown. In the recent tests, the laptop often **entered suspend and woke almost immediately**. With HDMI connected, GNOME could also prevent lid closure from requesting suspend in the first place.

This guide documents one machine. The changes were verified only on the configuration below. Start with the measurements. A dark screen alone cannot distinguish a locked desktop, a failed suspend, an early wake or a display problem after resume.

## Choose the next step

| Observation | Next step |
| --- | --- |
| Unsure whether the laptop slept | [Measure one manual cycle with the lid open](docs/diagnosis.md). Save work first and keep the laptop on a ventilated surface. |
| No suspend entry, a driver error, or an entry without a recorded exit | [Check the journal and NVIDIA history](docs/diagnosis.md#interpret-the-result). Resolve a failed transition before changing wake sources. |
| Manual suspend ends immediately with HDMI, but lasts without it | [Identify the interrupt and ACPI event](docs/hdmi.md). Change the boot option only after confirming the pin and its function. |
| Manual suspend works, but closing the lid does nothing or the session returns unlocked | [Check logind, GNOME and the lid switch](docs/lid.md). Use the optional service only for the observed GNOME inhibitor. |
| Suspend starts on lid close and ends immediately with the receiver connected | [Isolate the USB receiver](docs/usb.md). Keep the keyboard and lid available for wake. |
| The journal shows a normal resume but HDMI stays black | [Recover the display at 60 Hz](docs/hdmi.md#recover-a-black-hdmi-display). |

**For transport, shut down fully until repeated tests are reliable.** Do not test in a closed bag. Save work, disconnect storage safely, keep a known way to wake the laptop and stop if it becomes hot or unresponsive. Do not bypass inhibitors or use repeated forced shutdowns as a test procedure.

## Tested configuration

| Component | Configuration |
| --- | --- |
| Laptop | ASUS TUF Gaming A15 FA506NFR, BIOS 304 |
| Processor and graphics | AMD Ryzen 7 7435HS, NVIDIA GeForce RTX 2050, NVIDIA open kernel modules 595.112.07 |
| System | Ubuntu 26.04.1 LTS, Linux `7.0.0-48-generic`, GNOME 50 on Wayland |
| Sleep | `[s2idle]` only. No `deep` option. Hibernation was disabled. |
| Displays | Internal 1920 × 1080 at 144 Hz, Xiaomi HDMI 1920 × 1080 at 200 Hz in portrait orientation |

The tests did not establish the absence of integrated graphics as a cause. Firmware, kernel, driver, USB devices and display wiring can change the result even on similarly named laptops. The owner’s earlier Ubuntu releases were not retested.

**Sleep** is the general term used here for **suspend**. Linux kept the session in powered memory using suspend-to-idle (`s2idle`). **Locking** requires authentication to return to the session and can leave the computer fully awake. Blanking a display only switches off its image. **Hibernation** saves a memory image to persistent storage for later restoration. It was outside this investigation. See [Linux system sleep states](https://docs.kernel.org/admin-guide/pm/sleep-states.html). Do not force S3 with `mem_sleep_default=deep` on firmware that exposes only `s2idle`.

## What changed and what was measured

| Stage | Evidence on this laptop |
| --- | --- |
| Before the HDMI change | With HDMI attached, hardware sleep lasted about 0.103 s. Without HDMI, the journal showed 17:17:28 to 17:34:50, about 17 min 22 s of elapsed time. |
| After excluding the confirmed display notification from wake and rebooting | With HDMI attached, manual suspend lasted 60.975 s of hardware sleep until the owner woke the laptop. Both displays returned normally. |
| After restoring lid handling | With HDMI and the mouse receiver attached, closing the lid triggered suspend followed by a wake after about 0.104 s. The display pin counter did not increase. |
| Receiver removed | Hardware sleep lasted about 304.8 s until the lid opened. Both displays returned normally. |
| After the receiver rule | The laptop slept until the owner opened the lid. Both displays and the mouse worked. The receiver re-enumerated only after resume and its wake setting was disabled. |

The boot option survived reboot, the lid policy and user service were installed, and the USB rule reapplied on enumeration. **A full lid cycle with the receiver continuously attached after the rule remains unconfirmed.** Coverage of all AC, battery and HDMI combinations also remains incomplete. The [final test checklist](docs/usb.md#final-test-checklist) separates those tests from the observed results.

## Before editing files

Run the examples in Bash. Use your normal graphical account for GNOME and user services. Commands marked with `sudo` require administrative access. Start with the read-only checks in each guide. Change one item at a time and record the previous state. Keep journals, identifiers, configuration backups and firmware data private.

Each file procedure sets `file` to one target. Before editing a system file, run the following with that variable set. Stop on any error or if the target is a symbolic link. Keep the printed backup location for rollback, including across reboots. If the backup directory cannot be created, do not continue.

```bash
printf 'Target: %s\n' "${file:?Set file to the target first}"
backup=$(sudo mktemp -d /root/suspend-backup.XXXXXXXX) &&
  printf 'Backup directory: %s\n' "$backup"
if sudo test -L "$file"; then
  printf 'Symbolic link found. Stop and inspect the target.\n' >&2
elif sudo test -e "$file"; then
  sudo cp -a -- "$file" "${backup:?Backup directory required}/original"
else
  printf 'Target previously absent\n'
fi
```

Use `sudoedit "$file"` for a system file. Compare any existing content first and preserve unrelated directives. For rollback, set `file` again and use `sudo cp -a -- "$backup/original" "$file"` with the recorded directory. If the file was previously absent, remove only the file you created with `sudo rm -- "$file"`. Then perform the guide’s reload or rebuild step. The per-user service and GNOME preferences have their own backup instructions.
