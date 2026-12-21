# Nginx Incident Summary

**Full Name:** Şükrü Tan
**Date:** 21/12/2026

## 1. Reported Symptom
The EpicReads React web application became unreachable on the Ubuntu lab server, and local HTTP requests to `http://localhost` failed to connect.

## 2. Evidence Collected
The read-only Bash triage script (`scripts/linux-triage.sh`) captured three failed checks in `reports/incident-failure-report.txt`:
- `[FAIL] Nginx service is not active`
- `[FAIL] Port 80 is not listening`
- `[FAIL] Local HTTP check returned status 000`
- `Overall Status: FAIL` and `Script Exit Code: 2`

## 3. Most Likely Cause
Based strictly on the collected evidence, the Nginx web server service was stopped (`inactive`), which caused port 80 to stop listening and local HTTP requests to fail with status `000`.

## 4. Human-Approved Recovery Action
After reviewing the evidence and Claude's recommendation, I manually executed `sudo systemctl start nginx`.

## 5. Verification
Post-recovery checks proved the service was healthy again:
- `systemctl is-active nginx` returned `active`
- `curl -I http://localhost` returned `HTTP/1.1 200 OK`
- The second `/linux-triage` run saved in `reports/recovery-report.txt` showed zero failed checks (`[PASS]` for Nginx service, port 80, and HTTP 200).

## 6. Safety Decision
The `/linux-triage` skill was intentionally restricted to read-only tools (`Bash`, `Read`, `Grep`) with no `Write` permission and strict `CLAUDE.md` rules. Gathering and analyzing evidence is safe to automate, whereas restarting services changes system state and must remain under human review and approval.

## 7. Agentic Loop Mapping
- **Gather:** `scripts/linux-triage.sh` collected deterministic system evidence and logs.
- **Analyze:** Claude Code read `CLAUDE.md` and `reports/linux-health-report.txt` via `/linux-triage`, explained the failed checks, and recommended `sudo systemctl start nginx`.
- **Human Act:** I reviewed the evidence and manually ran `sudo systemctl start nginx`.
- **Verify:** I verified with `systemctl`, `curl`, and a second `/linux-triage` run, then archived `reports/recovery-report.txt`.
