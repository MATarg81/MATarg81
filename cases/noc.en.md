[Profile](../README.en.md) · [Español](noc.md) · **English**

# NOC · The portal returns HTTP 502

**Simulated exercise** · Single Linux host running a reverse proxy and an application in the same network namespace. 1 December 2026, UTC. The entries below summarize the evidence.

```text
09:12:01Z  monitor    GET https://portal.example.test/health  HTTP 502
09:12:01Z  proxy      upstream=127.0.0.1:8080  connect=refused  path=/health
09:12:04Z  app.service  ActiveState=failed
09:12:06Z  host       tcp_listeners_on_8080=0
```

## Initial assessment

The monitor received an HTTP response. The proxy logged a refused connection to the local application. The failed unit and missing listener make the application the first place I would investigate. The cause of the failure and the impact on other routes are still unknown.

## What I would check

1. **Scope.** Compare the health check with a user-facing page from the same monitoring location and a second authorized location. Check when the errors began.
2. **Service.** On the host, check the expected port and inspect the service log around the first failure. Confirm the configured upstream matches the application’s listening address.

```bash
systemctl status app.service --no-pager
ss -ltn 'sport = :8080'
journalctl -u app.service --since '2026-12-01 09:07:00 UTC' --until '2026-12-01 09:17:00 UTC' --no-pager
```

3. **Escalation.** If users are affected, notify the application owner according to the incident procedure. Include the start time, affected routes, last known good check, and relevant log entries. Preserve the evidence before any authorized recovery action.

## Recovery check

Confirm the expected response for both the health endpoint and a user-facing page through the proxy. Check that the error rate returns to baseline and that the service stays up across several monitoring intervals.
