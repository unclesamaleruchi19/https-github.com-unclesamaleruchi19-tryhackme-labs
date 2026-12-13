# TryHackMe - Offensive Security Intro
Status: COMPLETED 100% - Flag: BANK-HACKED

## What I did
1. Used Dirb for directory enumeration:
   dirb http://fakebank.thm
2. Found hidden page: /bank-transfer (not /admin - that gave 404)
3. Accessed Admin Portal - it had no login, so I could enter directly
4. Deposited $2000 into account 8881 (Mrs G. Benjamin)
5. Balance went from -$1,232.32 to +$767.68, which triggered the flag

## Tools Used
Kali Linux (AttackBox), Terminal, Dirb, Firefox

## What I Learned
- Directory enumeration finds hidden pages
- Missing authentication is a critical vulnerability
- Always check status codes: 200 = found, 404 = not found, 301 = redirect
