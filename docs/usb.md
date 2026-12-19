[Start page](../README.md) · [Diagnostics](diagnosis.md) · [HDMI](hdmi.md) · [Lid](lid.md)

# Isolate the USB mouse receiver

With HDMI connected after the display and lid changes, one lid-close test slept for about **0.104 s**. The GPIO 16 counter was unchanged. GPIO 59 activity on the XHC1 USB controller path coincided with events from an XCTECH receiver. A controller serves multiple devices, so the observation alone could not identify the peripheral.

With the receiver removed and HDMI still connected, hardware sleep lasted **304.8 s** until the lid opened. Both screens returned normally. This comparison motivated a rule limited to the receiver.

## Identify the device locally

Use the [before and after measurements](diagnosis.md#read-only-baseline), including the GPIO counts and wakeup sources. Follow the [ACPI mapping procedure](hdmi.md#match-the-acpi-table) for pin 59 (`0x3B`) and XHC1 if needed. Check USB topology and compare the following output with the receiver connected and removed. Reconnect it before editing.

```bash
lsusb -t
lsusb -d 249a:5c2f
journalctl -k -b --no-pager -o short-iso-precise | grep -Ei \
  'PM: suspend (entry|exit)|GPIO 59 is active|idVendor=249a, idProduct=5c2f|XHC1'
for dev in /sys/bus/usb/devices/*; do
  [ -r "$dev/idVendor" ] && [ -r "$dev/idProduct" ] || continue
  [ "$(cat "$dev/idVendor"):$(cat "$dev/idProduct")" = 249a:5c2f ] || continue
  printf 'Device: %s\n' "$dev"
  cat "$dev/manufacturer" "$dev/power/wakeup"
  udevadm info --query=property --path="$dev" | grep '^DEVTYPE='
done
```

Expect manufacturer `XCTECH` and `DEVTYPE=usb_device`. Record the original wake value. If the attribute is missing, the device was already disabled, or the comparison does not implicate it, investigate further before adding a rule. Use the current device directory printed above in place of the placeholder. Read the serial **privately**. Never paste it into a report.

```bash
receiver=/sys/bus/usb/devices/REPLACE_WITH_DEVICE
cat "$receiver/serial"
```

Check that the value is present, stable and distinguishes this receiver from other devices. If missing or shared, stop and determine a reliable match. Avoid serial strings containing rule metacharacters or quotes unless you have verified the escaping. Device paths may change on replug.

## Disable wake for this receiver only

The [Linux USB power management documentation](https://docs.kernel.org/driver-api/usb/power-management.html) describes `power/wakeup`. Disabling it removes this receiver as a wake method **for manual suspend as well as lid suspend**. Mouse input should work again after resume. Keep a keyboard and the lid enabled. Do not disable the whole USB controller, all HID devices or the GPIO 59 signal.

```bash
file=/etc/udev/rules.d/99-xctech-receiver-wakeup.rules
```

Follow the [system file backup procedure](../README.md#before-editing-files), then use `sudoedit "$file"`. Replace `YOUR_RECEIVER_SERIAL` inside the quotes with the exact local value. Keep the entire second line on one line. The [udev rule syntax](https://www.freedesktop.org/software/systemd/man/latest/udev.html) uses `==` to match and `=` to assign. The rule reapplies on add, bind or change when the attribute exists.

```udev
# Keep this XCTECH receiver usable without waking the laptop from suspend.
ACTION=="add|bind|change", SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="249a", ATTR{idProduct}=="5c2f", ATTR{manufacturer}=="XCTECH", ATTR{serial}=="YOUR_RECEIVER_SERIAL", TEST=="power/wakeup", ATTR{power/wakeup}="disabled"
```

Check syntax before reloading the rules.

```bash
sudo udevadm verify "$file" && sudo udevadm control --reload-rules
```

Reloading does not reprocess existing devices. Unplug and reconnect **only this receiver** while awake. Run `udevadm settle`, repeat the discovery loop and confirm `disabled`. Check after resume and after the next boot. If still enabled, check the current device directory, manufacturer, serial, device type and later rules. Confirm keyboard and lid wake independently. For a USB keyboard, identify its own directory using `lsusb -t` and the vendor and product attributes, then read its `power/wakeup`. Both the keyboard and lid remained enabled here.

**Rollback.** Restore the backed-up rule or remove the file if newly created. Run `sudo udevadm control --reload-rules` and reconnect the receiver. Check its new path and wake value. If originally enabled and still disabled, set `receiver` to the verified current path and run `printf 'enabled\n' | sudo tee "$receiver/power/wakeup"`. Recheck after replug to detect any other policy.

## Final test checklist

The final observed lid test lasted until the lid opened, both screens returned and the mouse worked. The receiver re-enumerated **after** resume with wake disabled. That confirms the rule applied on enumeration. The test did not establish uninterrupted receiver attachment throughout sleep.

For each row below, keep the receiver connected throughout the cycle. These are planned checks, not recorded passes. Test undocked and docked conditions separately and allow the display layout to settle.

| Power | Display | Check |
| --- | --- | --- |
| AC | Internal only | Lid close requests suspend once. Opening wakes to a locked session. |
| AC | Internal and HDMI | Repeat and confirm both screens return at the intended settings. |
| Battery | Internal only | Repeat without changing the power source during sleep. |
| Battery | Internal and HDMI | Repeat with the full display layout and receiver attached. |

1. Record the wake attributes and suspend counters. Save work, close the lid and wait a measured interval before opening it. Watch for heat or an immediate wake.
2. Confirm authentication is required, the mouse works after unlocking, and the journal has one entry and one exit. Compare hardware sleep with elapsed time and check for USB disconnects, resets or re-enumeration. Repeat any inconclusive test.
3. Test manual suspend separately. Verify that mouse activity alone does not wake the machine and that an enabled keyboard still can. Recheck the lid independently.
4. After firmware, kernel or desktop upgrades, verify the mapping, inhibitor and rule again. Remove unnecessary overrides one at a time and repeat the comparison.
