# Day 4 – Linux Processes, Services & Log Files

On Day 4 of my Cybersecurity Internship, I learned about Linux processes, system services, and log file management.

I practised different Linux commands to monitor running processes, check process IDs (PID), manage system services, and explore system log files.

### Key Learnings

- **Linux Processes:** Understood how programs run in Linux and how to monitor them using commands like `ps`, `ps aux`, and `top`.
- **Process ID (PID):** Learned how Linux identifies individual running processes.
- **Linux Services:** Explored background services and practised checking service status using `systemctl`.
- **Log Files:** Learned how Linux records system activities, authentication events, and errors.
- **Log Analysis:** Practised using `journalctl`, `grep`, and `tail` to examine system logs.

### Commands Practised

```bash
ps
ps aux
top
pidof bash
systemctl list-units --type=service
systemctl status ssh
ls -l /var/log/
sudo journalctl -n 20
sudo journalctl | grep -i "authentication"
```

### Practical Experience

Explored running processes, checked system service information, and examined Linux system logs to understand how system activities can be monitored.

### Outcome

Gained practical knowledge of Linux process monitoring, service management, and log analysis, which are important skills for system administration and cybersecurity operations.
