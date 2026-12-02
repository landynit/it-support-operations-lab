# IT Support Operations Lab

A hands-on lab that simulates running IT for a small company (about 25 users): Windows Server and Active Directory, file shares with least-privilege permissions, Group Policy, backups with a tested restore, and a ticketing system where every ticket was reproduced and fixed in the lab.

> **Status:** in progress. See the checklist below for what is finished. Only completed items are claimed.

## Why this project exists

Entry-level IT work is mostly: create and remove accounts, fix access problems, answer tickets clearly, keep systems backed up, and document what you did. This lab practices exactly that, and every fix is written up so another technician could follow it.

## Lab environment

| Component | Role |
|---|---|
| Windows Server 2019 (`DC1`) | Domain controller for a fictional company: Active Directory, DNS, DHCP |
| Windows Server 2019 member server (`FS1`) | File server and shares |
| Windows 10/11 client (`CLIENT1`) | Domain-joined test workstation for user scenarios |
| osTicket (container) | Helpdesk ticketing system |
| Virtualization | VirtualBox |

Network diagram: `diagrams/` (add yours when finished).

## Relationship to my other labs

This is a **separate environment** from my Active Directory IAM lab (`https://github.com/YOUR_USERNAME/Active-Directory--IAM-lab`). That lab is security-focused: large-scale user automation and strict lockout and password policies. This one is built around help desk operations, with realistic, user-friendly defaults, so the two do not interfere with each other. Where I reuse ideas or adapt scripts from the IAM lab, I note what I changed.

## Progress checklist

- [ ] Domain build: DC, DNS, DHCP, OU structure, 25 fictional users, client joined (`docs/00-environment-build.md`)
- [ ] File server with department shares and least-privilege permissions
- [ ] Group Policy: drive mapping, screen lock, update settings
- [ ] Backup of the file share with a **tested restore**
- [ ] osTicket installed with departments and categories
- [ ] 12+ tickets reproduced, fixed, and documented (`tickets/`)
- [ ] 5+ knowledge-base articles (`knowledge-base/`)
- [ ] Incident log (`incidents/`)
- [ ] Runbooks: password reset, new hire, termination (`runbooks/`)
- [ ] Asset inventory

## Repository layout

```
docs/             Build notes for each phase, with commands and verification
tickets/          One file per ticket: problem, troubleshooting, root cause, resolution
knowledge-base/   Short how-to articles written for end users
incidents/        What broke, root cause, fix, and lesson learned
runbooks/         Step-by-step procedures (with rollback)
scripts/          Scripts used here (or links to the ones in the IAM lab repo)
diagrams/         Network and permission diagrams
screenshots/      Evidence, named by day and topic
```

## Skills demonstrated (fill in as you complete them)

- Windows Server administration (AD, DNS, file services)
- NTFS and share permissions using group-based access
- Group Policy
- Backup and restore verification
- Ticket triage, troubleshooting, and customer-ready communication
- Technical documentation

## Notes on honesty

Everything in this repository was built and tested in my own lab. Names, users, and tickets are fictional.
