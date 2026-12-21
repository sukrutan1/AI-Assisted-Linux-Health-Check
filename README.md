# AI-Assisted Linux Health Check

An AI-assisted incident triage workflow for diagnosing Linux server and Nginx health issues on Ubuntu.

This project separates evidence collection from recovery: a read-only Bash script gathers system data, Claude Code analyzes the report, and a human reviewer explicitly approves any recovery action.

## Features

- Checks whether Nginx is active
- Checks whether port 80 is listening
- Sends a local HTTP request to `http://localhost`
- Reports root filesystem usage
- Reports available memory
- Captures recent Nginx service logs
- Produces a clear `PASS`, `WARN`, `FAIL`, and overall health summary
- Returns an exit code for automation: `0` for healthy, `1` for warnings, and `2` for failures

## Repository Structure

```text
.
├── CLAUDE.md
├── incident-summary.md
├── scripts/
│   └── linux-triage.sh
└── reports/
    ├── incident-failure-report.txt
    ├── linux-health-report.txt
    └── recovery-report.txt
```

## Requirements

- Ubuntu Linux
- Bash
- `systemd`
- Nginx
- `curl`
- Standard utilities: `ss`, `awk`, `grep`, `df`, `free`, `journalctl`, and `sed`

## Usage

Run the triage script from the repository:

```bash
bash scripts/linux-triage.sh
```

Or make it executable first:

```bash
chmod +x scripts/linux-triage.sh
./scripts/linux-triage.sh
```

The script writes its report to:

```text
reports/linux-health-report.txt
```

The script may be rerun safely because it collects evidence only.

## Interpreting the Report

Each check is marked as one of the following:

- **PASS:** The check is within its healthy range.
- **WARN:** The check needs attention but is not currently an explicit failure.
- **FAIL:** A required service or system condition is unavailable.

The thresholds are defined at the top of `scripts/linux-triage.sh`:

| Check | Warning | Failure |
| --- | --- | --- |
| Root disk usage | 80% or more | 90% or more |
| Available memory | Less than 100 MB | No failure threshold |

## Incident Triage Workflow

1. **Gather evidence:** Run the Bash triage script and review the generated report.
2. **Analyze evidence:** Use `CLAUDE.md` and the report to determine likely causes.
3. **Approve recovery:** A human reviews one recommended recovery command.
4. **Execute recovery:** The human manually runs the approved command.
5. **Verify:** Run the triage script again and confirm the result.

An example incident summary is documented in [`incident-summary.md`](incident-summary.md).

## Safety and Human Oversight

The Bash script is read-only. It does not start or stop services, install or remove packages, edit Nginx configuration, reboot the server, or delete files.

AI analysis can recommend a recovery action, but it must not execute that action. Recovery commands are reviewable and require explicit human approval.

## Example

```bash
$ bash scripts/linux-triage.sh
========================================
Linux Incident Triage Report
========================================
[PASS] Nginx service is active
[PASS] Port 80 is listening
[PASS] Local HTTP check returned status 200
[PASS] Root disk usage is 66%
[PASS] Available memory is 553 MB

Summary:
PASS: 5
WARN: 0
FAIL: 0
Overall Status: HEALTHY
Script Exit Code: 0
```
