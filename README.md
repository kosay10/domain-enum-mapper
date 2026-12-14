# Domain Mapper — Staged Network Enumeration Tool (ZX305)

A Bash tool that runs a staged scan → enumerate → exploit workflow against a target host, with selectable depth at each stage, built for a network security course.

## What it does

1. Takes a target IP, optional domain name, optional AD credentials, and a path to a password list.
2. Verifies required tools are installed (`nmap`, `crackmapexec`, `enum4linux`, `python3`, `enscript`, `ps2pdf`).
3. **Scan stage** (selectable depth 0–3): from a simple ping check up to a full `nmap -A -p-` scan.
4. **Enumeration stage** (selectable depth 0–3): service version detection, then `enum4linux`, SMB share/OS discovery, LDAP search, and — with AD credentials — `crackmapexec` enumeration of users/groups/shares/password policy.
5. **Exploitation stage** (selectable depth 0–3): vulnerability scripts, password spraying against discovered usernames, and (with a domain) Kerberos ticket extraction via Impacket's `GetNPUsers.py`.
6. Converts the full text output to PDF automatically at the end (`enscript` → `ps2pdf`).

## Lab setup

Two VMs on a host-only network (no internet dependency):
- **Attacker:** Kali Linux, running the script.
- **Target:** Samba-based Linux host, the subject of the enumeration.

## Results

- Scan found 3 open ports: 22 (SSH), 139 (NetBIOS), 445 (SMB).
- `enum4linux` revealed the system name, password policy (minimum length 5, no complexity requirement), default groups (Guests, Users, Administrators, etc.), and visible (but inaccessible) shares like `IPC$` and `nobody`.

## Challenges and fixes

- Lost time initially troubleshooting a lack of domain response before realizing the lab network intentionally had no real domain — adjusted expectations and script logic accordingly.
- The script broke on missing optional parameters (password list path, AD credentials) — added handling so it degrades gracefully instead of crashing on empty input.
- Tool output (especially `enum4linux`) was long and noisy — had to learn to read the output and identify the lines that actually mattered.
- Figuring out the PDF conversion pipeline from inside the VM, and then transferring the result to the host machine, took real troubleshooting (ended up using a VMware shared folder).

## Tools used

`bash`, `nmap`, `enum4linux`, `crackmapexec`, `python3` (Impacket), `enscript`, `ps2pdf`

## What I learned

- Running `crackmapexec`, `enum4linux`, and `nmap` at progressively deeper levels rather than all at once.
- Writing a script that correctly handles missing/optional input instead of breaking.
- How domain-less networks behave differently and what that limits during enumeration.
- Automating report generation (text → PDF) directly from the terminal.
- This was one of the more demanding projects in the program — getting it fully working end to end, including edge cases, took real persistence.

## Disclaimer

Built and run entirely inside an isolated lab network as part of a cybersecurity degree. Only used against infrastructure I owned or controlled.
