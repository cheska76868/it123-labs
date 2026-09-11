# IT 123 – Week 5 Laboratory Notes
**System Initialization and Service Management**

**Students:** Angel M. Baldonado & Francheska Jean Precioso — BSIT4A

## Screenshots
`week5_part1_boot_targets` · `Week5_SS2_ServiceManagement` · `Week5_SS3_Troubleshooting` · `Week5_SS4_WindowsServer` · `Week5_SS5_InstallServices` · `Week5_SS6_ConfigureServices` · `Week5_SS7_VerifyAfterReboot`

## Part 1 – Boot Process
| Command | Explanation |
|---|---|
| `systemctl get-default` | Shows default boot target (got `graphical.target`) |
| `systemctl list-units --type=target` | Lists available systemd targets |
| `sudo systemctl isolate rescue.target` | Switches to rescue mode |
| `sudo systemctl isolate multi-user.target` | Returns to normal mode |

## Part 2 – Service Management
| Command | Explanation |
|---|---|
| `systemctl list-units --type=service --state=running` | Lists running services |
| `systemctl status ssh` | Shows SSH service status |
| `sudo systemctl start ssh` | Starts SSH |
| `sudo systemctl stop ssh` | Stops SSH |
| `sudo systemctl restart ssh` | Restarts SSH |
| `sudo systemctl enable/disable ssh` | Sets SSH to run (or not) at boot |
| `systemctl is-enabled ssh` | Checks if SSH is enabled at boot |

## Part 3 – Troubleshooting
| Command | Explanation |
|---|---|
| `sudo systemctl stop ssh` | Simulates a stopped/failed service |
| `systemctl status ssh` | Confirms `inactive (dead)` state |
| `journalctl -u ssh --since "5 minutes ago"` | Checks recent logs for the service |
| `sudo systemctl start ssh` | Restarts service to fix it |

*Note: `system status ssh` is invalid — correct command is `systemctl status ssh`.*

## Part 4 – Windows Server
| Action | Explanation |
|---|---|
| `services.msc` | Opens Windows Services console |
| Right-click service → Start/Stop | Manually controls a service (Print Spooler: stopped) |
| Properties → Startup Type | Sets Automatic/Manual/Disabled (changed to Manual) |

## Part 5 – Apache & FTP Exercise
| Command | Explanation |
|---|---|
| `sudo apt update` | Refreshes package list |
| `sudo apt install apache2 vsftpd -y` | Installs Apache and vsftpd |
| `sudo systemctl enable apache2` | Sets Apache to start at boot |
| `sudo systemctl disable vsftpd` | Prevents vsftpd from starting at boot |
| `systemctl is-enabled apache2` | Verified after reboot → `enabled` |
| `systemctl is-enabled vsftpd` | Verified after reboot → `disabled` |

## Summary
This lab covered how systemd manages boot targets, starting with checking the default target (`graphical.target` on our VM) and switching to rescue mode for maintenance purposes. We practiced core service management by starting, stopping, restarting, enabling, and disabling the SSH service, then confirmed each change using `systemctl status` and `is-enabled`. For troubleshooting, we simulated a stopped service and used `journalctl` to trace the exact log entries showing when and why it went down, then restored it. We also compared this to Windows Server, where the same start/stop/startup-type actions are done through the Services GUI instead of the CLI. Finally, we applied everything in a practical scenario — installing Apache and vsftpd, enabling Apache to auto-start at boot while keeping vsftpd manual, and confirming both settings survived a full VM reboot.
