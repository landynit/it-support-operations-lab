# Phase 1: File Server and Least-Privilege Permissions

**Date:**
**Time spent:**

## Goal

Build a file server with one share per department, where each department can access only its own folder.

## What I built

- Member server `FS1`, joined to the domain, in a Servers OU
- Shares: (list)
- Groups used: (list)

## Design: why it is built this way

- Why a member server instead of the domain controller:
- Why permissions go to groups, not individual users:
- How share permissions and NTFS permissions combine (the more restrictive one wins):

## Commands

```powershell
# paste the commands you actually ran, with a one-line explanation above each
```

## Verification

Tested from `CLIENT1` while signed in as each test user (not from the domain controller).

| User | Department | Folder | Expected | Actual |
|---|---|---|---|---|
| | | | Allow | |
| | | | Deny | |

Screenshots: `screenshots/day-01-...`

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| | | |

## What I learned

- 

## Gate questions (answer in writing before starting the next phase)

1. Explain why permissions are granted to groups instead of individual users, and what happens when someone changes departments.
2. What is the difference between share permissions and NTFS permissions, and which one decides the final access when they disagree?
3. How did you prove that one department could not open another department's folder, and why did you test from a client machine instead of the domain controller?

- [ ] I answered all three in writing without looking at my notes.
