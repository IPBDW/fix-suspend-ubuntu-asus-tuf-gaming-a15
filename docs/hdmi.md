[Start page](../README.md) · [Diagnostics](diagnosis.md) · [Lid](lid.md) · [USB](usb.md)

# Trace an HDMI wake to its firmware event

## Establish the source

With HDMI attached, the pre-change manual test recorded about 0.103 s of hardware sleep. Without HDMI, suspend entry at 17:17:28 and exit at 17:34:50 were 17 min 22 s apart. The comparison justified investigating the display path. It did not identify a pin by itself.

Use the [temporary tracing procedure](diagnosis.md#temporary-tracing-for-an-unexplained-wake). On this machine the first reported wake IRQ was **7** (`pinctrl_amd`), followed by **9** (ACPI). Several devices share the GPIO controller. The first IRQ can also occur during an intentional wake. Check the order, the pin status and the controlled comparison together.

| GPIO | Register value | Meaning for this AMD controller |
| --- | --- | --- |
| 8 | `0x10146b00` | Bit 28 set, bit 29 clear. ELAN touchpad interrupt only. |
| 16 | `0x30057c00` | Bits 28 and 29 set. Interrupt and wake status both asserted. |

The Linux [AMD pin controller definitions](https://github.com/torvalds/linux/blob/v7.0/drivers/pinctrl/pinctrl-amd.h) identify these status bits. Decode the recorded values and inspect the local controller before and after unplugging HDMI once while awake.

```bash
for value in 0x10146b00 0x30057c00; do
  printf '%s interrupt=%d wake=%d\n' "$value" "$((value >> 28 & 1))" "$((value >> 29 & 1))"
done
ls /sys/bus/platform/drivers/amd_gpio/
cat /sys/bus/acpi/devices/AMDI0030:00/path
grep -E 'pinctrl_amd|amd_gpio' /proc/interrupts
```

The sum of the CPU interrupt counts on the `amd_gpio 16` row rose from 4 to 5 on unplug. The controller path was `\_SB_.GPIO`. Repeat the comparison on your firmware. **Do not copy the pin number from a laptop model name or an IRQ number.**

## Match the ACPI table

Follow the [Linux AMD debugging guide](https://docs.kernel.org/arch/x86/amd-debugging.html) with the tables from the running firmware. The following requires the ACPICA disassembler `iasl`. If it is unavailable, stop before making a boot change. Work locally in a private directory. Read only DSDT and SSDT files, never publish the tables or generated source, and do not modify or load any firmware.

```bash
(
  set -eu
  command -v iasl
  umask 077
  work=$(mktemp -d)
  printf 'Private directory: %s\n' "$work"
  cd "$work"
  for table in /sys/firmware/acpi/tables/{DSDT,SSDT*}; do
    [ -f "$table" ] || continue
    name=${table##*/}
    sudo cat "$table" > "$name.aml"
    iasl -d "$name.aml" || printf 'Inspect disassembly errors for %s\n' "$name" >&2
  done
  grep -nHE '_AEI|_EVT|GpioInt|Case \(0x10\)|PEGP|XHC1' ./*.dsl
)
printf 'GPIO 16 = 0x%X, GPIO 59 = 0x%X\n' 16 59
cat /sys/bus/pci/devices/0000:01:00.0/firmware_node/path
lspci -nn -s 01:00.0
```

Open the matching `.dsl` files locally with `less`. Table numbering can change. If a method reference is unresolved, run `iasl -da ./*.aml` inside that private directory to disassemble the DSDT and SSDTs together. Do not rely on an ambiguous or incomplete decode. Remove the private working directory and its contents when finished.

1. Locate the GPIO controller by its ACPI path. In its `_AEI` event resources, find the matching `GpioInt` descriptor, pin list and wake capability. The resources and event handler may span multiple tables.
2. Follow the same controller’s `_EVT` method and its dispatch on the pin argument. Match decimal 16 to hexadecimal `0x10`. A matching constant in an unrelated scope has no diagnostic value.
3. On BIOS 304, `SSDT12` contained `Case (0x10)` with `Notify (\_SB.PCI0.GPP0.PEGP, 0x81)`. The PCI firmware path matched `\_SB_.PCI0.GPP0.PEGP` (the namespace pads short names with underscores). PCI `01:00.0` was the RTX 2050. [Table B-4 of the ACPI specification](https://uefi.org/htmlspecs/ACPI_Spec_6_4_html/Apx_B_Video_Extensions/notifications-for-display-devices.html) defines `0x81` as an output device status change. Linux names this event [ACPI_VIDEO_NOTIFY_PROBE](https://github.com/torvalds/linux/blob/v7.0/include/acpi/video.h).

The matching wake bit, firmware notification and HDMI interrupt change support excluding this display signal from wake. A [similar report on a different ASUS G16](https://github.com/omarchy-asus/omarchy-asus/issues/132) provides context only.

## Exclude only the confirmed display wake

This can prevent a display connection change from waking the laptop. Confirm another wake method first. If the mapping differs or is unclear, stop. On Ubuntu using GRUB, a one-boot trial is possible by pressing `e` on the selected GRUB menu entry, appending the confirmed parameter to the Linux kernel line and booting with Ctrl+X. The temporary edit expires at the next boot.

For persistence on the tested machine, set the target and check for existing options.

```bash
file=/etc/default/grub.d/99-asus-hdmi-wake.cfg
grep -Hn 'gpiolib_acpi.ignore_wake' /etc/default/grub /etc/default/grub.d/*.cfg
```

Follow the [system file backup procedure](../README.md#before-editing-files). Avoid duplicate parameters or overwriting another exclusion. Use `sudoedit "$file"` and preserve the literal variable reference. The active file appends the option to existing flags.

```sh
# ASUS FA506NFR HDMI status change on GPIO 16 wakes s2idle.
GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT gpiolib_acpi.ignore_wake=AMDI0030:00@16"
```

Run `sudo sh -n "$file" && sudo update-grub`. Resolve errors before rebooting. Save work and reboot normally, then verify all three checks.

```bash
tr ' ' '\n' </proc/cmdline | grep '^gpiolib_acpi.ignore_wake='
cat /sys/module/gpiolib_acpi/parameters/ignore_wake
journalctl -k -b --no-pager | grep -F 'Ignoring wakeup on pin 16'
```

Expect the boot argument, the value `AMDI0030:00@16` and a confirmation from that controller. If missing, confirm the selected boot entry, kernel support and whether a later drop-in replaced the flags. Repeat the [manual test](diagnosis.md#controlled-test) with HDMI. Here, hardware sleep lasted 60.975 s until deliberate wake and both displays worked.

**Rollback.** Restore the saved file or remove the newly created drop-in, run `sudo update-grub` and reboot normally. Verify that the added argument is absent. If necessary, remove only the added argument temporarily from the kernel line at the GRUB menu to boot before restoring the file.

## Recover a black HDMI display

If the laptop has resumed, use the internal panel. Disconnect HDMI briefly if needed to regain a desktop, then reconnect. In the Wayland session run `gdctl show --modes` and record the current connectors, modes, positions, scales, rotation and primary display. Use only advertised modes. The example below matches the tested portrait display on the left. Adapt the complete layout before running it. An omitted monitor may be disabled.

```bash
display_layout() {
  local mode=$1
  shift
  gdctl set "$@" \
    --logical-monitor --monitor HDMI-1 --mode "$mode" --transform 90 --scale 1 --x 0 --y 0 \
    --logical-monitor --monitor eDP-1 --mode 1920x1080@144.000 --primary --scale 1 --right-of HDMI-1
}
display_layout 1920x1080@60.000 --verify
```

Verification checks the proposed layout without applying it. If accepted, run the following in the same shell to request a temporary mode and check the image on both screens.

```bash
display_layout 1920x1080@60.000 && gdctl show
```

No `--persistent` flag is used. To restore the previous layout, use GNOME Displays or the recorded configuration. Restore 200 Hz only if that exact mode is advertised and the connection is stable.

```bash
display_layout 1920x1080@200.000 --verify &&
  display_layout 1920x1080@200.000 && gdctl show
```

If the screen goes black again, return to the supported lower rate and check the cable and display separately. Changing the refresh rate is a display recovery measure.
