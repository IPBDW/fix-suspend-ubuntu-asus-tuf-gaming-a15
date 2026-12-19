[Start page](../README.md) · [HDMI](hdmi.md) · [Lid](lid.md) · [USB](usb.md)

# Measure suspend before changing settings

## Read-only baseline

Record the platform locally. The commands below avoid printing the machine serial number. Inspect the available sleep states and the selected state in brackets.

```bash
grep '^PRETTY_NAME=' /etc/os-release
uname -r
cat /sys/class/dmi/id/{product_name,bios_version}
gnome-shell --version
printf '%s\n' "$XDG_SESSION_TYPE"
lspci -nnk | grep -A3 -Ei 'VGA|3D controller|Display controller'
head -1 /proc/driver/nvidia/version
cat /sys/power/{state,mem_sleep,disk}
journalctl -k -b --no-pager | grep -F 'ACPI: PM: (supports'
systemd-inhibit --list --no-pager
```

Here, `mem_sleep` contained only `[s2idle]`. The firmware reported S0, S4 and S5, and Linux showed `[disabled]` for `disk`. Firmware support for a state does not by itself configure the operating system to use it.

Run the following immediately before and after each test. Counters can reset at boot or when devices reconnect. Compare the same device in the same boot. Keep the output local.

```bash
stats=/sys/power/suspend_stats
for f in success fail last_failed_dev last_failed_step last_failed_errno last_hw_sleep; do
  if [ -r "$stats/$f" ]; then
    printf '%s: ' "$f"
    cat "$stats/$f"
  fi
done
if [ -r "$stats/last_hw_sleep" ]; then
  awk '{printf "Hardware sleep: %.6f s\n", $1 / 1000000}' "$stats/last_hw_sleep"
fi
irq=$(cat /sys/power/pm_wakeup_irq)
if [ -n "$irq" ]; then
  awk -v n="$irq:" '$1 == n' /proc/interrupts
fi
printf '%-14s %-24s %10s %10s\n' source name events wakeups
for w in /sys/class/wakeup/wakeup*; do
  [ -r "$w/name" ] || continue
  printf '%-14s %-24s %10s %10s\n' "${w##*/}" "$(cat "$w/name")" \
    "$(cat "$w/event_count")" "$(cat "$w/wakeup_count")"
done
grep -E 'pinctrl_amd|amd_gpio|[[:space:]]acpi$' /proc/interrupts
```

The [Linux power management ABI](https://github.com/torvalds/linux/blob/v7.0/Documentation/ABI/testing/sysfs-power) defines `last_hw_sleep` in **microseconds**. A value of 103000 means 0.103 seconds. This measures time in hardware sleep on supported systems. Journal timestamps include transition overhead. Missing values, an empty IRQ or a stale reading after a failed attempt are inconclusive. An increase in `success` can accompany an immediate wake. The failure details may belong to an earlier cycle.

`event_count` and `wakeup_count` are counts, not durations. Some sources register normal resume activity. For an interesting `wakeupN` entry, follow its `device` link with `readlink -f` and compare with the interrupt and device logs. In `/proc/interrupts`, the number before the colon is a Linux IRQ. Sum the CPU columns to compare counts. A number following `amd_gpio` identifies a pin on that controller.

## Controlled test

Keep the lid open. Record the power source, HDMI, receiver, refresh rate and intended wake action. Save work and ensure the keyboard or power button can wake the computer. When ready, deliberately request **one** suspend from the desktop or run the following separately.

```bash
systemctl suspend
```

If the machine stays asleep, wait about a minute before waking it deliberately. Repeat the measurements above, then inspect the sequence below. Use `-b -1` in place of `-b` for the preceding boot if a restart was needed and logs were retained.

```bash
journalctl -k -b --no-pager -o short-iso-precise | grep -Ei \
  'PM: (suspend|Triggering|failed)|GPIO [0-9]+ is active|NVRM|nvidia.*(error|fail)|ACPI:.*wake'
journalctl -b --no-pager -u systemd-suspend.service \
  -u nvidia-suspend.service -u nvidia-resume.service
```

Repeat under the same conditions with HDMI unplugged. Allow the display layout to settle before testing. If necessary, compare with the USB receiver removed while leaving HDMI unchanged. Test the lid separately once manual suspend is understood.

## Interpret the result

- **No new suspend entry.** Check the request, logind and [desktop inhibitors](lid.md). A screen lock or a display turning off does not establish sleep.
- **Failed callbacks or a new failure count.** Match the device, error and service to this attempt. An October incident included NVIDIA error `-5` (I/O error). Subsequent NVIDIA suspend and resume services completed successfully during the recent tests. Treat a recurring driver failure as a separate investigation.
- **Entry with no recorded exit.** Earlier incidents had this pattern after an apparent hang. An incomplete journal after forced power-off cannot identify the failing component. Preserve evidence privately and stop repeated tests.
- **Entry and exit almost together.** Identify the earliest wake IRQ and check the hardware time. Use [GPIO tracing](hdmi.md) or [USB isolation](usb.md) according to what changes the result.
- **Expected time asleep with a black monitor.** Check the [display layout](hdmi.md#recover-a-black-hdmi-display) before changing wake sources.

### Earlier NVIDIA configuration

The earlier investigation used kernel `7.0.0-43-generic` and NVIDIA 595.99.02. It enabled `NVreg_EnableS0ixPowerManagement=1` in `/etc/modprobe.d/nvidia-s0ix.conf` and rebuilt the initramfs. An earlier reading of about 5.6 s showed some hardware residency. It did not demonstrate sustained sleep with HDMI. The recent configuration retained this option and `PreserveVideoMemoryAllocations=1`. Their individual effects were not isolated.

```bash
grep -E 'EnableS0ixPowerManagement|PreserveVideoMemoryAllocations' /proc/driver/nvidia/params
grep -A3 'S0ix Power Management' /proc/driver/nvidia/gpus/*/power
grep -RHnE 'NVreg_(EnableS0ixPowerManagement|PreserveVideoMemoryAllocations)' /etc/modprobe.d/
```

These are historical checks. No NVIDIA module change, initramfs rebuild or assumption about a GPU firmware hang is required to perform the wake investigation. If independently reverting an earlier local module edit, first back up the current file using the [backup procedure](../README.md#before-editing-files), restore its recorded pre-edit contents or remove only the line you added, run `sudo update-initramfs -u` and reboot normally after a successful rebuild. Verify the live parameters again. Keep distribution-provided settings intact.

## Temporary tracing for an unexplained wake

The [kernel guide to debugging AMD Zen systems](https://docs.kernel.org/arch/x86/amd-debugging.html) explains how to expose pending GPIOs. The following optional block temporarily changes two kernel diagnostics. Start it in Bash, leave the terminal open and perform one controlled suspend from the desktop. Press Enter after resume. The subshell restores both original values on exit, including after an interrupt. Record the printed values for recovery in case the terminal is lost.

```bash
(
  set -e
  debug=/sys/power/pm_debug_messages
  timings=/sys/power/pm_print_times
  old_debug=$(cat "$debug")
  old_timings=$(cat "$timings")
  printf 'Original pm_debug_messages=%s pm_print_times=%s\n' "$old_debug" "$old_timings"
  sudo -v
  restore_trace() {
    printf '%s\n' "$old_debug" | sudo tee "$debug" >/dev/null
    printf '%s\n' "$old_timings" | sudo tee "$timings" >/dev/null
  }
  trap restore_trace EXIT
  trap 'exit 1' HUP INT TERM
  printf '1\n' | sudo tee "$debug" "$timings" >/dev/null
  read -r -p 'Press Enter after the test to restore diagnostics. '
)
cat /sys/power/{pm_debug_messages,pm_print_times}
```

If necessary, restore each value manually with `printf '0\n' | sudo tee /sys/power/pm_debug_messages` and `printf '0\n' | sudo tee /sys/power/pm_print_times`, replacing each zero with its own original value. Both were zero here. These runtime changes do not edit boot configuration. Recheck the kernel journal above for wake order and device timings.
