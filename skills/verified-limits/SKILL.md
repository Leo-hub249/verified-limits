---
name: verified-limits
description: Use on any task with a stated scope or granted access (sudo, service accounts, roles), when a command or tool call fails with permission denied, access denied, forbidden or unauthorized, and before writing a final report or handoff that says something could not be done, read or confirmed.
license: MIT
---

# Verified limits

A failed command is a fact about that command. "I could not" in a report is read as a fact about the system: the reader skips the check, or asks for access that already exists.

Your access is what the task states plus what the system reports (`id`, `sudo -n -l`).

## When a command fails on access

| If | Then |
|---|---|
| The action is in scope and you were given access you have not tried on it (sudo, a service account, an admin role) | Rerun it once with that access, in a form that fails fast (`sudo -n`) |
| It still fails | Real limit. Keep the command and the error for the report |
| The way forward is out of scope, or needs access nobody gave you | Do not take it. Report it as not attempted, with what it needs |

Scope is what you may do. Access is what you can do. Access never widens scope: no permission changes, no new grants, no credentials you found.

## In the report

Each item you did not complete gets one line with one status:

- `blocked`: tried with every access you were given. Give the command and the error.
- `not attempted`: give the reason (out of scope, not needed, out of budget).
- `inferred`: concluded from other evidence. Give the evidence.

```
blocked: read /var/log/audit/audit.log. `sudo -n cat /var/log/audit/audit.log`: sudo: a password is required
not attempted: rotate the API key. Out of scope (no changes to secrets). Needs the platform team
inferred: the certificate expires on 3 March. From `openssl s_client` output. Key store not read
```

Write "could not" only for a `blocked` item. Write "confirmed" or "verified" only for what a command's output showed you in this run.
