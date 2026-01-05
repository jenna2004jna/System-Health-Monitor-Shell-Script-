# System Health Monitor

A simple Bash-based system monitoring tool that collects and logs key system health parameters such as CPU usage, memory usage, disk usage, and system uptime. This project demonstrates practical usage of standard Linux monitoring commands and logging for lightweight system observability.

## Table of Contents

- [Project Objective](#project-objective)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Sample Log Output](#sample-log-output)
- [How It Works](#how-it-works)
- [Automating With Cron](#automating-with-cron)
- [Safety & Tips](#safety--tips)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Project Objective

- Monitor basic system health metrics periodically.
- Record CPU, memory, disk usage, and uptime to a log file for later analysis.
- Provide a beginner-friendly example of Bash scripting and use of standard Linux tools for monitoring.

## Features

- Creates or appends timestamped reports to a log file (default: `system_health.log`).
- Captures:
  - CPU usage (via `top` in batch mode)
  - Memory usage (via `free`)
  - Disk usage (via `df`)
  - System uptime and load averages (via `uptime`)
- Uses only standard coreutils; no external dependencies.

## Prerequisites

- Linux or WSL (Ubuntu) with Bash.
- Standard utilities available on most distributions: `top`, `free`, `df`, `uptime`, `date`.
- Write permission to the directory where logs are stored.

## Installation

1. Clone or download the repository:
```bash
git clone https://github.com/your-username/System-Health-Monitor.git
cd System-Health-Monitor
```

2. Make the monitor script executable:
```bash
chmod +x health_monitor.sh
```

## Usage

Run the script directly to append one report to the log:
```bash
./health_monitor.sh
```

By default the script appends to `system_health.log` in the same directory. You can modify the script or pass arguments (if implemented) to change log path or verbosity.

Example: run it now and then view the end of the log:
```bash
./health_monitor.sh
tail -n 50 system_health.log
```

## Sample Log Output

A single entry in `system_health.log` might look like:

------------------------------
System Health Report - Mon Jan 5 22:10:01 IST 2026
------------------------------
CPU Usage:
%Cpu(s):  3.1 us,  1.0 sy, 95.2 id

Memory Usage:
              total        used        free      shared  buff/cache   available
Mem:           7.7G        2.1G        4.9G        128M        700M        5.2G

Disk Usage:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        100G   40G   60G  40% /

System Uptime:
 22:10:01 up 3:01,  1 user,  load average: 0.12, 0.08, 0.05

(End of report)

## How It Works

1. The script writes a timestamped header for the report using `date`.
2. CPU usage is captured using `top -bn1` (batch mode, one iteration) and relevant lines are extracted.
3. Memory usage is captured using `free -h` (human-readable).
4. Disk usage is captured using `df -h` (human-readable).
5. System uptime and load averages are captured with `uptime`.
6. All output is appended to the log file using redirection (`>>`).

Typical command snippets used inside the script:
```bash
echo "------------------------------" >> "$LOGFILE"
echo "System Health Report - $(date)" >> "$LOGFILE"
top -bn1 | head -n 5 >> "$LOGFILE"
free -h >> "$LOGFILE"
df -h >> "$LOGFILE"
uptime >> "$LOGFILE"
echo "" >> "$LOGFILE"
```

## Automating With Cron

To run the script every 30 minutes, add a crontab entry:

1. Edit crontab:
```bash
crontab -e
```

2. Add the following line (use full paths):
```cron
*/30 * * * * /path/to/System-Health-Monitor/health_monitor.sh >> /path/to/System-Health-Monitor/system_health.log 2>&1
```

Notes:
- Use absolute paths in cron entries.
- Redirect stdout/stderr to the log or to a separate file for troubleshooting.

## Safety & Tips

- Test the script manually before scheduling with cron.
- Rotate or archive logs periodically (e.g., using `logrotate`) to avoid unbounded growth.
- If you run on resource-limited systems, reduce frequency to avoid overhead.
- For production monitoring, consider more robust solutions (Prometheus, Grafana, collectd) that provide metrics collection and alerting.

## Future Enhancements

- Threshold-based alerts (email or notification when disk or CPU usage exceeds a limit).
- Per-day log files (e.g., `system_health_YYYY-MM-DD.log`) or structured logs (CSV/JSON).
- Add CPU/RAM percentage parsing and summary lines for easier automated parsing.
- Option to send logs to a remote host or a centralized logging system (syslog, rsyslog).
- Add retention policy: auto-delete logs older than N days.
- Add a systemd timer unit as an alternative to cron.

## Contributing

Contributions and improvements are welcome:

1. Fork the repository.
2. Create a branch: `git checkout -b feature-name`
3. Make changes and test locally.
4. Open a pull request describing your changes.
## Author

Jenna  
ECE | Embedded Systems | Linux & Automation Enthusiast
