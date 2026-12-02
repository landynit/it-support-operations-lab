# Phase 0: Environment Build

**Date:**
**Time spent:**

## Goal

Build a clean domain for a fictional 25-person company, with realistic help desk defaults, separate from my security-focused IAM lab.

## Design decisions

| Decision | Choice | Why |
|---|---|---|
| Company | Fictional (name it) | No real data, easy to describe in an interview |
| Domain name | e.g. `northwind.local` | |
| Network | VirtualBox internal network `itops-lan`, 192.168.50.0/24 | Isolated from the home network and from my other lab |
| IP plan | DC1 .10, FS1 .11, DHCP scope .100-.200 | Servers static, clients by DHCP |
| Departments | HR, Sales, IT, Finance, Operations | Drives OUs, groups, and shares |
| Password / lockout policy | (record it) | Realistic for an office, not the strict security-lab policy |

## OU structure

```
(paste the tree)
```

## Build checklist

- [ ] VM `DC1` created, static IP set, renamed
- [ ] AD DS and DNS installed, forest created
- [ ] DHCP installed, authorized, scope created
- [ ] OUs, department groups, and 25 fictional users created
- [ ] `CLIENT1` created, joined to the domain, moved to the Workstations OU
- [ ] Snapshots named `clean-domain` taken on every VM

## Commands

```powershell
# paste the commands you actually ran, with a one-line explanation above each
```

## Verification

| Check | Command | Result |
|---|---|---|
| DC health | `dcdiag /q` | |
| DNS resolves the domain | `nslookup <domain>` | |
| Client got an address from DHCP | `ipconfig /all` | |
| A domain user can sign in on `CLIENT1` | | |
| Policy reaches the client | `gpresult /r` | |

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| | | |

## What I learned

- 

## Gate questions (answer in writing before starting Phase 1)

1. What roles does the domain controller run in this lab, and why must every domain member use the DC for DNS?
2. Why are file shares going on a separate member server instead of the domain controller?
3. Explain your OU structure and why a computer must be in the right OU for a Group Policy to apply to it.

- [ ] I answered all three in writing without looking at my notes.
