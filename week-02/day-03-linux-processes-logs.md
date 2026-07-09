## Day 3 — Logs: journalctl, /var/log, checking errors

### What I learned today

Today I learned that logs are records of what happens inside a Linux system. Logs are very important for troubleshooting because they help explain why a service failed, why login did not work, or why an application crashed.

The two main ways to check logs in Linux are:

```text
journalctl
/var/log

journalctl shows systemd logs, while /var/log contains log files stored on the system.

Commands I practiced
journalctl -- Shows system logs.

journalctl -n 50 -- Shows the latest 50 log lines.

journalctl -f -- Follows logs live.

journalctl -u ssh -- Shows logs for the SSH service.

journalctl -p err -- Shows error logs.

cd /var/log
ls -- Shows available log files.

tail -n 50 /var/log/syslog -- Shows the last 50 lines of the syslog file.

tail -f /var/log/syslog -- Follows syslog live.

grep -i error /var/log/syslog -- Searches for errors inside the syslog file.

Important note
I learned that journalctl works on Linux systems that use systemd. Since macOS does not use systemd, journalctl may not work directly on my Mac terminal. To practice it properly, I should use an Ubuntu VM, Linux server, WSL, or another Linux environment.

My summary

Logs are one of the first places to check when something breaks on a Linux server. journalctl is useful for checking system and service logs, while /var/log stores many log files. Commands like tail, tail -f, and grep help me read and search logs quickly.