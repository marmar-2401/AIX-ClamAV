# clamav.ksh — AIX ClamAV Management Script

**Author:** Mark Pierce-Zellfrow | **Platform:** AIX 7.1/7.2/7.3 (Korn Shell) | **Version:** 2.3.1

---

## Quick Start

```sh
ksh clamav.ksh --stageclamav    # 1. Verify staging files are present
ksh clamav.ksh --setupclamav    # 2. Full install
ksh clamav.ksh --clamavcheck    # 3. Health check
ksh clamav.ksh --testclamav     # 4. EICAR detection test
```

> Always run as `root`.

---

## All Options

| Option | What it does |
|---|---|
| `--help` | Show option list |
| `--ver` | Version history |
| `--stageclamav` | Verify staging files exist; print placement steps if missing |
| `--setupclamav` | Full install: libunwind → RPM → config → freshclam → cron |
| `--freshclam` | Update virus databases |
| `--clamavcheck` | Full health status report |
| `--testclamav` | EICAR detection test (single-file + directory) |
| `--scan <dir>` | Scan a specific directory |
| `--manualscan` | Trigger an immediate incremental scan (same logic as daily cron) |
| `--whitelsclamav` | Manage false-positive whitelist |
| `--runtests` | Run automated self-tests (`--pre` / `--post` / `--all`) |
| `--removeclamav` | Full uninstall |

---

## Staging

> **`clamaix.tar` is required before installation can proceed.**
> `--setupclamav` will refuse to run until all three files are present.

`clamaix.tar` must be obtained separately and extracted to `/SCC-TMP/` on the target AIX host. It contains:

```
clamaix/clamav-1.4.3-1.aix7.2.ppc.rpm   ← ClamAV binary RPM for AIX 7.x
clamaix/libunwind.17.1.3.0.bff            ← required AIX library (BFF fileset)
clamaix/freshclam.conf                    ← pre-configured database update config
```

Once you have `clamaix.tar`, stage it alongside `clamav.ksh`:

```sh
# On the target AIX host as root:
mkdir -p /SCC-TMP && cd /SCC-TMP
scp <source>:/SCC-TMP/clamaix.tar .
scp <source>:/SCC-TMP/clamav.ksh .
tar -xvf clamaix.tar                     # creates /SCC-TMP/clamaix/
ksh clamav.ksh --stageclamav             # all three should show [PRESENT]
```

---

## What Gets Installed

```
/usr/lpp/xlC/lib/libunwind.a                    ← restored from BFF
/usr/lib/libunwind.a                            ← symlink
/opt/freeware/bin/clamscan
/opt/freeware/bin/freshclam
/opt/freeware/etc/clamav/freshclam.conf
/var/lib/clamav/                                ← virus databases + state
/var/log/clamav/                                ← logs
/usr/local/bin/aix_clamav_scan.sh               ← daily scan (cron)
/usr/local/bin/aix_freshclam.sh                 ← daily DB update (cron)
/usr/local/bin/aix_clamav_weekly_report.sh      ← weekly email (cron)
/etc/profile                                    ← LIBPATH block appended
```

---

## Cron Jobs

Installed automatically into root's crontab by `--setupclamav`:

| Schedule | Script | Purpose |
|---|---|---|
| Daily 01:00 | `aix_clamav_scan.sh` | Incremental scan |
| Daily 02:00 | `aix_freshclam.sh` | Update virus databases |
| Sunday 09:00 | `aix_clamav_weekly_report.sh` | Email weekly summary |

**How scanning works:**
- **First run** — full scan of `/` (excludes `/proc`, `/dev`, `/sys`, `/var/lib/clamav`, `/var/log/clamav`). Creates a checkpoint.
- **Daily after that** — only files newer than the last checkpoint. If nothing changed, clamscan is skipped entirely (zero CPU).
- **On error (rc=2)** — checkpoint not advanced; same files retried next run.

To change the schedule: `crontab -e`
To change the alert email after install: edit `EMAIL_ADDR=` in each script under `/usr/local/bin/`.

---

## Whitelist

Suppress known false positives:

```sh
ksh clamav.ksh --whitelsclamav
```

- Entries are **exact absolute paths** — no wildcards
- Suppressed detections are logged as `[WHITELIST]` in the audit log — no alert sent
- File: `/var/lib/clamav/whitelist.txt`

---

## Logs

| File | Contents | Cleared? |
|---|---|---|
| `/var/log/clamav/clamav-YYYY-MM-DD.log` | Full scan output | Never |
| `/var/log/clamav/freshclam-YYYY-MM-DD.log` | freshclam output | Never |
| `/var/log/clamav/infected_audit.log` | Detections + whitelist events | Never |
| `/var/log/clamav/weekly_report.log` | One line per scan run | After weekly email |

```sh
tail -f /var/log/clamav/clamav-$(date '+%Y-%m-%d').log   # follow live
```

AIX has no `logrotate`. To compress logs older than 30 days:
```sh
0 3 * * 0  find /var/log/clamav -name "*.log" -mtime +30 -exec compress {} \;
```

---

## Testing

Built into the script — no separate file needed.

```sh
ksh clamav.ksh --runtests --pre     # before install: syntax, staging, options
ksh clamav.ksh --runtests --post    # after install: detection, scans, cron, whitelist
ksh clamav.ksh --runtests           # both (default)
```

Must run as root. Exits 0 if all pass, 1 if any fail. Skipped tests are normal when staging files are absent.

---

## Troubleshooting

**`clamscan: error while loading shared libraries`**
```sh
. /etc/profile && echo $LIBPATH   # reload LIBPATH for this session
```

**freshclam fails or times out**
```sh
nslookup database.clamav.net     # check DNS
# No internet — copy .cvd files manually from a server that has them:
# scp <source>:/var/lib/clamav/*.cvd /var/lib/clamav/
```

**Cron jobs missing after install**
```sh
crontab -l | grep clamav    # confirm entries
lssrc -s cron               # confirm cron daemon is running
```

**First scan is very slow**
Expected — `Full-Initial` scans all of `/`. Daily scans only process changed files.
```sh
ls -l /var/lib/clamav/scan_checkpoint   # confirm checkpoint was created
```

**Alert emails not arriving**
`sendmail` must be installed and running before `--setupclamav`:
```sh
lssrc -s sendmail
echo "test" | mail -s "test" root
```

**`restore` fails on the BFF**
The BFF must match your AIX level. Check with `lslpp -h`.

**RPM install fails with dependency errors**
`--nodeps` is intentional — libunwind is installed separately via BFF. If another library is missing:
```sh
dump -H /opt/freeware/bin/clamscan | grep -i needed
```
