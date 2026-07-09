Day 2 — Processes: ps, top, kill, systemctl
What I learned today

Today I learned that a process is a running program in Linux. Every process has a unique Process ID, called PID. Processes can be checked, monitored, and stopped using different Linux commands.

The main commands I learned were:

ps = show running processes
top = live process monitor
kill = stop a process
systemctl = manage Linux services
Commands I practiced
ps

Shows processes running in the current terminal.

ps aux

Shows all running processes on the system.

ps aux | grep process_name

Searches for a specific running process.

Example:

ps aux | grep ssh
top

Shows live CPU and memory usage.

kill PID

Stops a process using its PID.

Example:

kill 2030
kill -9 PID

Forcefully stops a process. This should be used carefully.

Practice lab

I practiced using the sleep command as a test process.

First, I ran:

sleep 1000

Then from another terminal, I searched for it:

ps aux | grep sleep

After finding the PID, I stopped it:

kill PID

This helped me understand how Linux processes work.

systemctl note

I tried to run:

systemctl status ssh

But I got this error:

zsh: command not found: systemctl

I learned that this happened because I was using macOS. The systemctl command is used on Linux systems that use systemd. It does not work directly on macOS.

On Linux, systemctl is used like this:

systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
sudo systemctl disable ssh

On macOS, I can check SSH/Remote Login using:

sudo systemsetup -getremotelogin


My summary

A process is a running program. The ps command shows processes, top monitors them live, and kill stops them. The systemctl command manages Linux services such as SSH, Nginx, MySQL, Docker, and cron. Since I am currently using macOS, I learned that some Linux service commands must be practiced inside a Linux VM, WSL, or real Linux server.