[Profile](../README.en.md) · [Español](soc.md) · **English**

# SOC · Failed SSH attempts followed by a successful login

**Simulated exercise** · Simplified authentication events from a Linux host. Times in UTC.

```text
14:02:01Z  lab-01  sshd[421]  Failed password for ops from 192.0.2.14 port 51001 ssh2
14:02:08Z  lab-01  sshd[428]  Failed password for ops from 192.0.2.14 port 51002 ssh2
14:02:32Z  lab-01  sshd[437]  Accepted publickey for ops from 192.0.2.14 port 51003 ssh2
```

## What the alert tells us

Two password attempts failed. Within 31 seconds of the first attempt, the server accepted a public key for the same account from the same source IP. The authentication method changed. There is no evidence here that anyone guessed the password.

A shared VPN gateway could place multiple people behind that IP. The excerpt alone cannot establish who logged in.

## What I would verify

| Question | Evidence to check |
| --- | --- |
| Was the source expected? | VPN session records, assigned device, and normal access hours for the account. |
| Was the key authorized? | Fingerprint from the full event, if recorded, compared with the approved key inventory at that time. |
| What happened next? | Session activity, privilege changes, and related Wazuh alerts on this host and others. |

## Decision

Escalate promptly if the owner denies the login, the key is unknown, or unexpected privileged activity follows. Preserve the original events and record the timeline, affected assets, and unresolved questions. Follow the approved containment procedure.

If independent records confirm an authorized session, document the match and investigate the failed attempts separately before closing the alert.
