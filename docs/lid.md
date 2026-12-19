[Start page](../README.md) · [Diagnostics](diagnosis.md) · [HDMI](hdmi.md) · [USB](usb.md)

# Suspend on lid close and lock the session

The requested policy is to suspend when the lid closes on AC or battery, including when HDMI is attached. Opening the lid should wake the laptop to a locked session. This prevents continued docked use with the lid closed. Keep the lid open during setup and test manual suspend first.

## Inspect the current policy

```bash
systemd-analyze cat-config systemd/logind.conf | grep -E '^\[Login\]|^HandleLidSwitch'
systemctl show systemd-logind.service -p CanReload
systemd-inhibit --list --no-pager --no-legend
cat /sys/bus/platform/devices/PNP0C0D:00/power/wakeup
busctl --system get-property org.freedesktop.UPower /org/freedesktop/UPower \
  org.freedesktop.UPower LidIsClosed
gsettings list-recursively org.gnome.settings-daemon.plugins.power | grep 'lid-close'
gsettings list-recursively org.gnome.desktop.screensaver | grep 'lock'
```

On this machine the lid wake attribute was `enabled`, and UPower returned `b false` while open. If the path differs, inspect `/sys/bus/platform/devices/PNP0C0D:*/power/wakeup`. If disabled, investigate the platform wake policy and retain a working keyboard or power button before testing. The service below does not enable hardware wake.

The original logind configuration set `HandleLidSwitch=ignore`. The [systemd logind manual](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html) explains that the docked setting takes precedence when docked or using multiple displays. The external-power setting must be explicitly configured to select a separate AC action. A low-level `handle-lid-switch` inhibitor transfers handling to the application that holds it. Inspect the **WHAT** and **MODE** columns separately from ordinary sleep delay inhibitors.

## Configure logind

Set the target and follow the [system file backup procedure](../README.md#before-editing-files) before editing.

```bash
file=/etc/systemd/logind.conf.d/90-laptop-lid-suspend.conf
sudo mkdir -p /etc/systemd/logind.conf.d
```

Use `sudoedit "$file"`. The active drop-in contains the following.

```ini
[Login]
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=suspend
HandleLidSwitchDocked=suspend
```

On the tested system `CanReload=yes`. Reload only. Restarting logind can disrupt graphical sessions. If reload is unsupported, defer activation to the next normal boot.

```bash
sudo systemctl reload systemd-logind.service
systemd-analyze cat-config systemd/logind.conf | grep '^HandleLidSwitch'
journalctl -b -u systemd-logind.service --no-pager | tail -20
```

An earlier `ignore` line may still be visible in the merged files. Confirm that the last value for each key is `suspend` and check for parsing errors. **Rollback** by restoring the original file or removing the new drop-in, then reloading logind and checking the values again.

## Check GNOME preferences

Run the following once as the logged-in user. This saves the effective values of just the relevant keys as shell commands. Keep the file private and record its location. If a key is missing or locked, skip that setting and investigate the installed schema or administrative policy. The Ubuntu lock key is distribution-specific.

```bash
power=org.gnome.settings-daemon.plugins.power
screen=org.gnome.desktop.screensaver
saved=$(mktemp "$HOME/lid-settings.XXXXXXXX")
printf 'Restore file: %s\n' "$saved"
for schema in "$power" "$screen"; do
  if [ "$schema" = "$power" ]; then
    keys=(lid-close-ac-action lid-close-battery-action lid-close-suspend-with-external-monitor)
  else
    keys=(lock-enabled ubuntu-lock-on-suspend lock-delay)
  fi
  for key in "${keys[@]}"; do
    value=$(gsettings get "$schema" "$key") || continue
    printf 'gsettings set %q %q %q\n' "$schema" "$key" "$value" >> "$saved"
    printf '%s writable: ' "$key"
    gsettings writable "$schema" "$key"
  done
done
```

Only set supported, writable keys that need changing. The observed preferences were as follows. The zero delay requests immediate locking when the screen saver activates.

```bash
gsettings set "$power" lid-close-ac-action 'suspend'
gsettings set "$power" lid-close-battery-action 'suspend'
gsettings set "$power" lid-close-suspend-with-external-monitor true
gsettings set "$screen" lock-enabled true
gsettings set "$screen" ubuntu-lock-on-suspend true
gsettings set "$screen" lock-delay 0
```

Repeat the read-only checks and test the lock with a manual suspend. Confirm authentication is required before relying on it. These preferences persist for the user. **Rollback** by inspecting the saved commands and running `bash "$saved"` with the original file path. This restores effective values. For a key known to have inherited its default, use `gsettings reset` with its schema and key to remove the override.

## Optional GNOME 50 service

Allow the monitor configuration to settle and run `systemd-inhibit --list --no-pager --no-legend` again. In this case `gsd-power` continued to hold a blocking `handle-lid-switch` inhibitor with HDMI attached despite the settings above. [GNOME Settings Daemon 50.0 power management source](https://github.com/GNOME/gnome-settings-daemon/blob/50.0/plugins/power/gsd-power-manager.c#L2773-L2793) shows how the plugin takes that inhibitor during display changes and external monitor use. A temporary polkit rule was ineffective and was removed. No polkit change is needed.

**Skip this service if normal lid handling works.** Use it only if UPower reports lid changes, manual suspend works and the matching inhibitor explains a missing request. To inspect events from the graphical session, run the following monitor and stop it with Ctrl+C after the test. Closing the lid may already suspend the computer.

```bash
gdbus monitor --system --dest org.freedesktop.UPower --object-path /org/freedesktop/UPower
```

Look for a `PropertiesChanged` signal with `LidIsClosed` set to `<true>` on closure. The service matches this text, checks the inhibitor, confirms the lid is still closed and requests ordinary suspend. It leaves logind responsible when the inhibitor is absent. It runs only in the user’s graphical session. A change in tool output or a new desktop policy may require removing or revising it.

Record the previous enabled and active states. An absent unit is expected on first installation. Back up any existing regular file before using an editor as your own user.

```bash
unit=laptop-lid-suspend.service
file="$HOME/.config/systemd/user/$unit"
systemctl --user is-enabled "$unit"
systemctl --user is-active "$unit"
mkdir -p "$HOME/.config/systemd/user"
if [ -f "$file" ]; then
  user_backup=$(mktemp -d "$HOME/lid-service.XXXXXXXX")
  cp -a -- "$file" "$user_backup/original"
  printf 'Backup directory: %s\n' "$user_backup"
fi
```

Save the following as `~/.config/systemd/user/laptop-lid-suspend.service`. Preserve the literal `$$event` so systemd passes `$event` to the shell. Keep the continuation backslashes at the ends of the lines.

```ini
[Unit]
Description=Suspend on lid close when GNOME holds the lid switch
PartOf=graphical-session.target
After=graphical-session-pre.target

[Service]
Type=exec
Environment=LC_ALL=C
ExecStart=/bin/sh -c '\
    /usr/bin/stdbuf -oL /usr/bin/gdbus monitor --system --dest org.freedesktop.UPower --object-path /org/freedesktop/UPower | \
    while IFS= read -r event; do \
        case "$$event" in *PropertiesChanged*LidIsClosed*"<true>"*) ;; *) continue ;; esac; \
        /usr/bin/systemd-inhibit --list --no-pager --no-legend | /usr/bin/grep -q "gsd-power .*handle-lid-switch" || continue; \
        /usr/bin/busctl get-property org.freedesktop.UPower /org/freedesktop/UPower org.freedesktop.UPower LidIsClosed | /usr/bin/grep -qx "b true" || continue; \
        echo "Lid closed while GNOME holds the lid switch. Requesting suspend."; \
        /usr/bin/systemctl suspend; \
    done'
Restart=always
RestartSec=5s
NoNewPrivileges=yes

[Install]
WantedBy=graphical-session.target
```

Verify before activation. Stop on a unit error or missing executable.

```bash
systemd-analyze --user verify "$file"
systemctl --user daemon-reload
systemctl --user enable --now "$unit"
systemctl --user is-enabled "$unit"
systemctl --user is-active "$unit"
journalctl --user -b -u "$unit" --no-pager
```

If updating an already running unit, `systemctl --user restart "$unit"` loads the new command. A new installation should show `enabled` and `active`. Check for one request on closure while the inhibitor is present. Compare with the system suspend journal. If the request appears and the system immediately resumes, [check the receiver](usb.md). If requests are duplicated, disable the service and check other lid handlers.

**Rollback.** Run `systemctl --user disable --now "$unit"`. Restore a previous unit with `cp -a -- "$user_backup/original" "$file"` or remove only the newly created file with `rm -- "$file"`. Run `systemctl --user daemon-reload` and restore the recorded enablement and running state if applicable. Recheck normal lid handling.
