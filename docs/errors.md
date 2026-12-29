# Error reference

<!-- Generated from the error registry: do not edit this page, change the registry and generate it again. -->

Every error `pilae` reports has a code, such as `MACHINE_OFFLINE`. A code keeps its meaning forever, so
scripts can branch on it; the message that comes with it is for people and may change.

In text mode, `pilae apps show` and `pilae doctor` print a problem's code with a short explanation and a link to
the code's entry below. With `--output json`, a command that fails prints the whole error:
`{"error": {"category": …, "code": …, "message": …, "retryable": …, "retryAfter": …, "details": {…}}}`, where
`retryAfter` and `details` appear only when they apply.

## Categories

Every code belongs to one of 16 categories. The category sets the exit code of `pilae` and the HTTP status.

| Category | Exit code | HTTP | Retryable | What it means | Client action |
|---|---|---|---|---|---|
| `INVALID_ARGUMENT` | 2 | 400 | No | Fix the command line, the input or the file | Fix the request |
| `FAILED_PRECONDITION` | 3 | 400 | No | Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed) | Fix the state first ("do not retry until the system state has been explicitly fixed") |
| `OUT_OF_RANGE` | 2 | 400 | No | Fix the command line, the input or the file | Fix the request |
| `UNAUTHENTICATED` | 4 | 401 | No | Not allowed: run as root, use a new token, or a policy forbids it | Authenticate again |
| `PERMISSION_DENIED` | 4 | 403 | No | Not allowed: run as root, use a new token, or a policy forbids it | — |
| `NOT_FOUND` | 5 | 404 | No | No such app, operation, repository or file | — |
| `ALREADY_EXISTS` | 6 | 409 | No | Already done: already connected, operation id reused | — |
| `ABORTED` | 7 | 409 | Yes | Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry | Retry at a higher level: re-read, then retry |
| `RESOURCE_EXHAUSTED` | 7 | 429 | Depends on the code | Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry | Wait `retryAfter` |
| `CANCELLED` | 130 | 499 | No | Interrupted, declined at a confirmation, or the operation was cancelled | — |
| `DEADLINE_EXCEEDED` | 9 | 504 | No (same `opId`) | Expired or timed out; the CLI may have stopped waiting while the work continues | Start a new operation if still wanted |
| `UNAVAILABLE` | 8 | 503 | Yes | Daemon, hub or network unavailable, or the machine offline: retry later | Retry the same call with backoff |
| `UNIMPLEMENTED` | 10 | 501 | No | Not supported by this version or platform | — |
| `INTERNAL` | 1 | 500 | No | A bug or corrupted data: report it | A bug; transient platform faults use `UNAVAILABLE` |
| `DATA_LOSS` | 1 | 500 | No | A bug or corrupted data: report it | — |
| `UNKNOWN` | 1 | 500 | No | A bug or corrupted data: report it | — |

## Retrying

`retryable` is the code's own value; a few codes take it from a `details` value, as their entry says.

- `true`: the same request may succeed later. Retry with exponential backoff and full jitter, and wait at least
  `retryAfter` when the error carries it. For `ABORTED`, read the state again before you retry.
- An operation that ended with a retryable error is retried as a new operation: submitting the same operation id again
  only returns the stored result.
- `false`: the same request fails the same way until its cause is fixed.

## Codes

### <a id="ABORTED"></a>`ABORTED`

The generic code of category `ABORTED`: no more specific code applies, and the message and `details` say more.

- **Category:** `ABORTED` · exit code 7 · HTTP 409
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.

### <a id="ALREADY_EXISTS"></a>`ALREADY_EXISTS`

The generic code of category `ALREADY_EXISTS`: no more specific code applies, and the message and `details` say more.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `field`, `restoreRequestId`, `opId`, `msgId`, `repositoryId`

### <a id="API_CREDENTIALS_GONE"></a>`API_CREDENTIALS_GONE`

The one-time reveal of install credentials was used or expired: the console says where to reset the password.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 410
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason` (`revealed`, `expired`)

### <a id="API_EVENTS_GAP"></a>`API_EVENTS_GAP`

`after` is older than the retained events: re-read state through REST, then follow from `lastSeq`.

- **Category:** `OUT_OF_RANGE` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `oldestSeq`, `lastSeq`

### <a id="API_IDEMPOTENCY_IN_PROGRESS"></a>`API_IDEMPOTENCY_IN_PROGRESS`

A request with the same `Idempotency-Key` is still running: retry the same request later.

- **Category:** `ABORTED` · exit code 7 · HTTP 409
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.

### <a id="API_IDEMPOTENCY_MISMATCH"></a>`API_IDEMPOTENCY_MISMATCH`

The key was used with another request: a client bug, use a new key.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 422
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.

### <a id="API_INSUFFICIENT_ROLE"></a>`API_INSUFFICIENT_ROLE`

The caller's role in the workspace is below the route's minimum: the console hides the action and names the role needed.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `required`, `actual`

### <a id="API_INSUFFICIENT_SCOPE"></a>`API_INSUFFICIENT_SCOPE`

The credential lacks a scope the call needs: a client re-authorises with more scope (MCP's scope challenge).

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **The CLI suggests:**
  - `the remote CLI never holds pilae:destructive: start it in the console`
- **Details:** `required`

### <a id="AUTH_BOT_CHECK_FAILED"></a>`AUTH_BOT_CHECK_FAILED`

The bot check failed, expired or was reused.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.

### <a id="AUTH_USER_BANNED"></a>`AUTH_USER_BANNED`

The user is banned.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.

### <a id="BACKUP_CREDENTIALS_UNAVAILABLE"></a>`BACKUP_CREDENTIALS_UNAVAILABLE`

No valid grant for an R2 repository (offline over 12 h, or vending failed).

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `repositoryId`, `validUntil`, `cause`

### <a id="BACKUP_DESTINATION_AUTH"></a>`BACKUP_DESTINATION_AUTH`

VM identity or static key missing or refused.

- **Category:** `UNAUTHENTICATED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `destinationId`, `source` (`vm-identity`, `static`)

### <a id="BACKUP_DESTINATION_FORBIDDEN"></a>`BACKUP_DESTINATION_FORBIDDEN`

The customer's bucket refuses an operation.

- **Category:** `PERMISSION_DENIED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `destinationId`, `operation`

### <a id="BACKUP_DESTINATION_NOT_FOUND"></a>`BACKUP_DESTINATION_NOT_FOUND`

Bucket or container missing.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `destinationId`

### <a id="BACKUP_DESTINATION_UNREACHABLE"></a>`BACKUP_DESTINATION_UNREACHABLE`

Network, DNS, TLS, `5xx` or timeout towards the gateway or a bucket.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `destinationId`, `step`

### <a id="BACKUP_DISABLED"></a>`BACKUP_DISABLED`

The instance has no repository in its applied policy. `enabled` false never raises it: manual, pre-change and `pre-remove` runs still work.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`

### <a id="BACKUP_DISK_FULL"></a>`BACKUP_DISK_FULL`

Local space for staging, temporary files or scratch.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7
- **Retryable:** no
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `path`, `neededBytes`, `availableBytes`

### <a id="BACKUP_GRANT_INVALID"></a>`BACKUP_GRANT_INVALID`

Gateway: grant missing, undecodable, for another audience or environment, with an unknown `requires`, or expired. Machine: a fetched grant for another machine, workspace or identity key, or with an unknown `requires`.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `check` (`missing`, `decode`, `audience`, `environment`, `requires`, `expired`, `machine`, `workspace`, `key`), `notAfter`, `code`

### <a id="BACKUP_JOB_LEASE_LOST"></a>`BACKUP_JOB_LEASE_LOST`

Job API: the lease lapsed or the job moved to another worker.

- **Category:** `ABORTED` · exit code 7 · HTTP 409
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `jobId`

### <a id="BACKUP_KEY_MODE_UNSUPPORTED"></a>`BACKUP_KEY_MODE_UNSUPPORTED`

Customer-held key on a Pilae destination.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `destinationId`

### <a id="BACKUP_KEY_RECORD_INVALID"></a>`BACKUP_KEY_RECORD_INVALID`

A key record does not open under `BACKUP_KEY_WRAP_KEY`, names another repository or machine, or its password does not open the repository.

- **Category:** `DATA_LOSS` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `repositoryId`, `check` (`suite`, `wrap-key`, `open`, `binding`, `key-check`)

### <a id="BACKUP_KEY_WRONG"></a>`BACKUP_KEY_WRONG`

The key does not open the repository (restic exit 12) or its `keyCheck` differs.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `repositoryId`

### <a id="BACKUP_OPERATION_DENIED"></a>`BACKUP_OPERATION_DENIED`

Gateway or relay: the grant's access forbids the request (delete, overwrite, write under `READ`, another's lock).

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `access`, `operation`

### <a id="BACKUP_PROFILE_UNSUPPORTED"></a>`BACKUP_PROFILE_UNSUPPORTED`

A profile this machine does not implement.

- **Category:** `UNIMPLEMENTED` · exit code 10
- **Retryable:** no
- **What to do:** Not supported by this version or platform.
- **Details:** `profile`

### <a id="BACKUP_REPOSITORY_CONFLICT"></a>`BACKUP_REPOSITORY_CONFLICT`

Another repository sits at the location and the key does not open it.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `repositoryId`

### <a id="BACKUP_REPOSITORY_LOCKED"></a>`BACKUP_REPOSITORY_LOCKED`

An exclusive lock outlasted `--retry-lock` or a pre-change routine's 10 min budget, or `CheckForChange` found one (restic exit 11).

- **Category:** `ABORTED` · exit code 7
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `repositoryId`

### <a id="BACKUP_REPOSITORY_MISSING"></a>`BACKUP_REPOSITORY_MISSING`

No repository at the location (restic exit 10).

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `repositoryId`

### <a id="BACKUP_REPOSITORY_NOT_READY"></a>`BACKUP_REPOSITORY_NOT_READY`

The repository cannot take backups yet, or a restore has no key for it.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no (the scheduler retries `key-record-pending`)
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `repositoryId`, `reason` (`uninitialized`, `key-record-pending`, `key-missing`, `retired`)

### <a id="BACKUP_SOURCE_FAILED"></a>`BACKUP_SOURCE_FAILED`

A part could not be produced.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `volume`, `part`, `reason` (`engine-not-running`, `dump-failed`, `lock-wait`, `sqlite-busy`, `sqlite-check`, `bgsave`, `artefact-check`), `check` (`pg-toc`, `globals-head`, `mysql-trailer`, `sqlite-quick-check`, `rdb-crc`, `tar-walk`), `exitCode`

### <a id="BACKUP_TOOL_FAILED"></a>`BACKUP_TOOL_FAILED`

restic, the producer helper or rclone failed for an unclassified reason.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `tool`, `exitCode`, `code`

### <a id="BILLING_CARD_REQUIRED"></a>`BILLING_CARD_REQUIRED`

A write outside the setup in an `awaiting-card` workspace.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `billingState`

### <a id="BILLING_ENTITY_MISMATCH"></a>`BILLING_ENTITY_MISMATCH`

`billingCountry` belongs to the other selling entity; staff migrate.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `billingEntity`

### <a id="BILLING_PAYMENT_REQUIRED"></a>`BILLING_PAYMENT_REQUIRED`

A `provider` request without a paid quote.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `provisionRequestId`

### <a id="BILLING_PROVIDER_UNAVAILABLE"></a>`BILLING_PROVIDER_UNAVAILABLE`

Stripe did not answer.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.

### <a id="BILLING_RESTRICTED"></a>`BILLING_RESTRICTED`

The workspace's billing state refuses this write.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `billingState`

### <a id="BILLING_TRIAL_USED"></a>`BILLING_TRIAL_USED`

A trial was already used by this person, e-mail domain or card.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `claim` (`user`, `domain`, `card`)

### <a id="BUSY"></a>`BUSY`

Another operation holds the target's lock.

- **Category:** `ABORTED` · exit code 7 · HTTP 409
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **The CLI suggests:**
  - `see what holds the lock: sudo pilae ops`
  - During `pilae update` without the daemon: `see the running update: systemctl status pilae-update`
- **Details:** `blockingOpId`

### <a id="CANCELLED"></a>`CANCELLED`

The generic code of category `CANCELLED`: no more specific code applies, and the message and `details` say more.

- **Category:** `CANCELLED` · exit code 130 · HTTP 499
- **Retryable:** no
- **What to do:** Interrupted, declined at a confirmation, or the operation was cancelled.
- **Details:** `reason` (`machine-revoked`, `cancelled-before-delivery`, `interrupted`, `declined`, `preempted`, `superseded`, `staff-log-access-denied`, `logs-origin`), `byOpId`, `cancelReason` (`staff`, `update`), `message`

### <a id="CAPABILITY_MISSING"></a>`CAPABILITY_MISSING`

The target did not advertise a capability this request needs.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `capability`

### <a id="CERT_CAA_FORBIDS"></a>`CERT_CAA_FORBIDS`

The domain's CAA forbids Let's Encrypt or `tls-alpn-01`.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `caaRecord`

### <a id="CERT_ISSUANCE_FAILED"></a>`CERT_ISSUANCE_FAILED`

ACME order failed.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `acmeProblem`, `identifier`

### <a id="CERT_RATE_LIMITED"></a>`CERT_RATE_LIMITED`

CA rate limit (`retryAfter` set).

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `limit`

### <a id="CLI_CHECKS_FAILED"></a>`CLI_CHECKS_FAILED`

`doctor` or `recipe test`: one or more checks or tests failed.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **The CLI suggests:**
  - `details: pilae doctor --check <first failed id>`
- **Details:** `checks`

### <a id="CLI_CONFIRMATION_REQUIRED"></a>`CLI_CONFIRMATION_REQUIRED`

A confirmation is needed and there is no terminal and no `--yes`.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **The CLI suggests:**
  - `no terminal to confirm on: add --yes`
- **Details:** `command`

### <a id="CLI_DAEMON_UNAVAILABLE"></a>`CLI_DAEMON_UNAVAILABLE`

The local API did not answer.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **The CLI suggests:**
  - `start it: sudo systemctl start pilae`
  - `if it does not start: sudo systemctl start pilae-rescue`
  - `diagnose: sudo pilae doctor`
  - `reinstall: sudo pilae update --force`
- **Details:** `socket`, `reason` (`not-running`, `not-listening`, `not-responding`)

### <a id="CLI_DAEMON_UNTRUSTED"></a>`CLI_DAEMON_UNTRUSTED`

The socket is served by a process with an unexpected uid.

- **Category:** `PERMISSION_DENIED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `socket`, `uid`

### <a id="CLI_HOST_ONLY"></a>`CLI_HOST_ONLY`

A host-only command on a namespace install.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `command`

### <a id="CLI_MANAGED_SERVER"></a>`CLI_MANAGED_SERVER`

`recipe test` refused to start on a server pilae manages or managed: Docker holds an object labelled `com.pilae.managed=true` outside a `pilae-test-*` project, or, as root, `/var/lib/pilae/identity/` or `/var/lib/pilae/apps/` exists.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason` (`managed-object`, `identity-dir`, `apps-dir`), `object`

### <a id="CLI_NOT_ENROLLED"></a>`CLI_NOT_ENROLLED`

The machine has no usable identity for this request.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **The CLI suggests:**
  - With `state` = `unenrolled`: `connect this server with a token from the console (Servers → Connect a server): sudo pilae connect --token <token>`
  - With `state` = `revoked`, `superseded` or `foreign`: what happened to the server's identity, and how to connect it again
- **Details:** `state`

### <a id="CLI_ROOT_REQUIRED"></a>`CLI_ROOT_REQUIRED`

The command needs root, or the local API peer is neither root nor the daemon's user.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **The CLI suggests:**
  - `run it as root: sudo pilae <same arguments>`
- **Details:** `uid`, `command`

### <a id="CLI_WAIT_TIMEOUT"></a>`CLI_WAIT_TIMEOUT`

The CLI stopped waiting; the work continues.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **The CLI suggests:**
  - `it continues; follow it: pilae ops show <opId> --follow`
  - During `pilae update` without the daemon: `it continues; follow it: journalctl -u pilae-update -f`
- **Details:** `opId`, `waited`

### <a id="CLOCK_SKEW"></a>`CLOCK_SKEW`

`issuedAt` beyond its class tolerance: a `Hello` or a connect proof outside ±300 s of the receiver, or a frame more than 300 s in the future.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `skewSeconds`, `hubTime`

### <a id="COMPOSE_ADDRESS_POOL_EXHAUSTED"></a>`COMPOSE_ADDRESS_POOL_EXHAUSTED`

dockerd has no free subnet for a network.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7 · HTTP 429
- **Retryable:** no
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `network`

### <a id="COMPOSE_CLI_FAILED"></a>`COMPOSE_CLI_FAILED`

`docker compose` failed for an unclassified reason, or left a container on another volume than its binding.

- **Category:** `UNKNOWN` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **The CLI suggests:**
  - `send a support bundle: sudo pilae doctor --bundle`
- **Details:** `command`, `exitCode`, `volume`

### <a id="COMPOSE_CONFIG_INVALID"></a>`COMPOSE_CONFIG_INVALID`

Compose refused the rendered project.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **The CLI suggests:**
  - `send a support bundle: sudo pilae doctor --bundle`
- **Details:** `command`

### <a id="COMPOSE_ENGINE_UNAVAILABLE"></a>`COMPOSE_ENGINE_UNAVAILABLE`

dockerd does not answer, its socket is absent, or the Docker CLI is missing.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.

### <a id="COMPOSE_ENGINE_UNSUPPORTED"></a>`COMPOSE_ENGINE_UNSUPPORTED`

A Docker setting this executor needs is not met (cgroup driver or version, Swarm, version floor); a setting that only waits for dockerd's restart is a warning instead.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `check` (`cgroup-driver`, `cgroup-version`, `swarm`, `engine-version`), `actual`

### <a id="COMPOSE_PLUGIN_MISSING"></a>`COMPOSE_PLUGIN_MISSING`

The Compose plugin is absent or not the applied pin.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `expected`, `actual`

### <a id="CONNECTOR_CREDENTIAL_MISSING"></a>`CONNECTOR_CREDENTIAL_MISSING`

The machine holds no credential for a call that needs one.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`

### <a id="CONNECTOR_OPERATION_UNKNOWN"></a>`CONNECTOR_OPERATION_UNKNOWN`

No such operation in the instance's entry.

- **Category:** `NOT_FOUND` · exit code 5 · HTTP 404
- **Retryable:** no
- **What to do:** No such app, operation, repository or file.
- **Details:** `operation`

### <a id="CONNECTOR_REPLY_PENDING"></a>`CONNECTOR_REPLY_PENDING`

The Pilae API stopped waiting; a write's outcome is unknown.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `opId`

### <a id="CONNECTOR_UNAVAILABLE"></a>`CONNECTOR_UNAVAILABLE`

The instance has no usable connector now.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason` (`no-entry`, `no-recipe-section`, `disabled`, `not-connected`, `credential-rejected`, `bootstrap-session`)

### <a id="DATA_LOSS"></a>`DATA_LOSS`

The generic code of category `DATA_LOSS`: no more specific code applies, and the message and `details` say more.

- **Category:** `DATA_LOSS` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.

### <a id="DEADLINE_EXCEEDED"></a>`DEADLINE_EXCEEDED`

The generic code of category `DEADLINE_EXCEEDED`: no more specific code applies, and the message and `details` say more.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no (same `opId`)
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.

### <a id="DENIED_BY_POLICY"></a>`DENIED_BY_POLICY`

A kill switch, a verb denial, the local `policy.toml`, a workspace policy or a Pilae floor forbids it.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **The CLI suggests:**
  - `<source> forbids it: a kill switch, /etc/pilae/policy.toml or a workspace policy`
  - With `source` = `local-policy`: `see the rules in force: sudo pilae policy show`
- **Details:** `source` (`kill-switch`, `local-policy`, `workspace-policy`, `pilae-floor`), `rule` (`maintenance-window`, `fast-lane`, `immediate-system`, `manual-updates`, `profile-opt-out`, `verb-denied`, `staff-connector`, `machine-denied`, `runner-guard`, `retention-guard`, `copy-delete-guard`, `freeze`, `manual-reboots`, `invalid-file`, `person-required`, `immediate`, `logs-origin`, `confirmation-required`, `pinned`, `staff-log-access-denied`, `app-installs`, `unverified-workspace`, `mcp-disabled`, `assistant-disabled`), `reason` (`guarded-forgets`, `net-loss`, `purges`, `deleted-objects`, `duplicate-blobs`, `too-late`), `switch`, `windowSource` (`local-policy`, `instance`, `machine`, `default`), `nextStart`, `until`, `changeType` (`patch`, `minor`, `major`), `actorKind` (`user`, `staff`, `system`), `instanceId`, `denySource` (`lifecycle`, `staff`)

### <a id="DNS_CHALLENGE_REFUSED"></a>`DNS_CHALLENGE_REFUSED`

The machine may not publish a challenge now.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason`

### <a id="DNS_PROVIDER_ERROR"></a>`DNS_PROVIDER_ERROR`

DNS provider call failed, or the broker's 6 s deadline passed with the outcome unknown.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `status`, `reason` (`provider`, `deadline`)

### <a id="DOMAIN_FORBIDDEN"></a>`DOMAIN_FORBIDDEN`

Host under a Pilae domain (`reason` = `pilae-domain`), or an apex (`apex`); a malformed host is `400 INVALID_ARGUMENT`.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason` (`pilae-domain`, `apex`)

### <a id="DOMAIN_NOT_VERIFIED"></a>`DOMAIN_NOT_VERIFIED`

CNAME or TXT not found or wrong.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `expected`, `found`

### <a id="DOMAIN_TAKEN"></a>`DOMAIN_TAKEN`

A verified claim for the host exists, or this workspace already claims it on another route.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.

### <a id="ENROL_ALREADY_ENROLLED"></a>`ENROL_ALREADY_ENROLLED`

The machine has an identity; the token was not used (`--replace` lets a token replace it).

- **Category:** `ALREADY_EXISTS` · exit code 6
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `machineId`, `workspaceId`

### <a id="ENROL_CERT_EXPIRED"></a>`ENROL_CERT_EXPIRED`

Machine certificate expired: renew through the identity endpoint, then reconnect.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `notAfter`

### <a id="ENROL_ENVIRONMENT_UNKNOWN"></a>`ENROL_ENVIRONMENT_UNKNOWN`

The token names an environment the binary holds no anchors for.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `environment`

### <a id="ENROL_HOST_MISMATCH"></a>`ENROL_HOST_MISMATCH`

The identity was created on another host.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `machineId`

### <a id="ENROL_KEY_SUPERSEDED"></a>`ENROL_KEY_SUPERSEDED`

The signing key is not the machine's current key (rotation, replacement, disconnect); the problem carries the epoch's notice when one exists (replacement, disconnect); a rekey leaves none.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `keyEpoch`

### <a id="ENROL_PLATFORM_UNSUPPORTED"></a>`ENROL_PLATFORM_UNSUPPORTED`

OS, version, architecture or platform outside the matrix.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `osId`, `osVersionId`, `arch`, `platform`

### <a id="ENROL_PREFLIGHT_FAILED"></a>`ENROL_PREFLIGHT_FAILED`

One or more preflight checks failed; the token was not used and no component was installed.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `checks`

### <a id="ENROL_TARGET_INVALID"></a>`ENROL_TARGET_INVALID`

`replace-identity` target revoked, deleted or in another state that forbids it.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `machineId`, `state`

### <a id="ENROL_TOKEN_EXPIRED"></a>`ENROL_TOKEN_EXPIRED`

Token past `expiresAt`.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `expiresAt`

### <a id="ENROL_TOKEN_INVALID"></a>`ENROL_TOKEN_INVALID`

Malformed token, wrong check characters or unknown token.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.

### <a id="ENROL_TOKEN_REVOKED"></a>`ENROL_TOKEN_REVOKED`

Token revoked by a member.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `revokedAt`

### <a id="ENROL_TOKEN_USED"></a>`ENROL_TOKEN_USED`

Token already redeemed with another key.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `usedAt`

### <a id="ENROL_WORKSPACE_UNAVAILABLE"></a>`ENROL_WORKSPACE_UNAVAILABLE`

Workspace suspended or deleted.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `state`

### <a id="EXPIRED"></a>`EXPIRED`

The deadline passed before the operation started, so it never ran; or a machine frame is older than its class allows (hub ack); or a queued frame's deadline passed before its delivery was confirmed.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `deadline`, `waitingFor` (`generation`, `engine`, `lock`, `slot`), `reason` (`never-delivered`, `delivery-unknown`)

### <a id="FAILED_PRECONDITION"></a>`FAILED_PRECONDITION`

The generic code of category `FAILED_PRECONDITION`: no more specific code applies, and the message and `details` say more.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `state` (`instance-not-running`, `procedure-active`, `needs-attention`, `machine-unconfirmed`, `key-mismatch`, `confirmed`, `confirmation-required`, `no-previous`, `no-facts`, `legal-hold`, `no-restore-request`, `workspace-suspended`, `domain-not-active`, `running-not-cancellable`, `superseded`, `used`, `revoked`, `no-rekey-operation`, `provision-in-progress`, `request-not-cancellable`, `setup-incomplete`, `instance-absent`, `instance-not-desired`, `instance-desired`, `instance-not-ready`, `instance-running`, `restore-pending`, `instance-failed`, `instance-removed`, `release-change`, `release-mismatch`, `change-pending`, `owner-claim-pending`, `procedure-step`, `no-rollback-point`, `volume-in-use`, `engine-bound-secret`, `pilae-maintained`, `active`, `dirty-tree`, `workload-not-running`, `no-routes`, `slug-not-fixed`, `tunnel-key-revoked`, `next-key-exists`, `no-next-key`, `too-many-signing-keys`, `last-signing-key`, `recipient-undeliverable`, `r2-not-empty`, `profile-off`, `criteria-not-met`, `card-state`, `resume-required`, `rescue-not-stable`, `gate-too-old`, `gate-ahead`, `not-applicable`, `component-set-not-target`, `drill-release`, `cleared`, `released`, `not-acknowledgeable`, `workspace-slug-required`, `release-not-installable`, `no-backup-destination`, `not-data-missing`, `nothing-held`, `not-pilae-hosted`, `quarantined`, `staff-quarantine`, `withdrawn`, `failed`, `blocked`, `halted`, `not-database-major`, `submitted`, `destination-in-use`, `prerequisite-failed`, `hosting-party`, `exclusive-app`, `last-owner`, `invitation-expired`, `workspace-deleting`, `accepted`, `pool-not-ready`, `move-in-progress`, `relays-over-cap`, `no-tunnel-key`, `slug-fixed`, `reserved`, `tombstoned`, `free`, `not-pilae-maintained`, `no-complete-backup`, `no-copy`, `initializing`, `ready`, `retired`, `retained`, `purging`, `purged`, `detached`, `enrolled`, `disconnected`, `deleted`, `provisioning`, `warming`, `draining`, `deferred`, `applied`, `not-withdrawn`, `backup-not-restorable`, `instance-not-restorable`, `restore-request-closed`, `pilae-cloud-closed`), `reason` (`data-migrated`, `manual-procedure`, `no-target`, `up-to-date`), `aspect` (`presence`, `release`, `config`, `secrets`, `links`, `routes`, `gate`, `backup`, `run-state`), `expected`, `actual`, `volume`, `instanceId`, `opId`, `paths`, `objectCount`, `minGateVersion`, `step`, `appSlug`

### <a id="GATE_ACCESS_DENIED"></a>`GATE_ACCESS_DENIED`

A gate rule refused the request.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason` (`network`, `country`, `csrf`, `not-admitted`, `revoked`, `path-scope`)

### <a id="GATE_APP_UNAVAILABLE"></a>`GATE_APP_UNAVAILABLE`

The app behind a route failed, is stopped, or is under maintenance.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 502, 503, 504 (the answered status)
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `reason` (`upstream`, `stopped`, `maintenance`)

### <a id="GATE_AUTH_UNAVAILABLE"></a>`GATE_AUTH_UNAVAILABLE`

auth could not be reached during a sign-in.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `step` (`discovery`, `keyset`, `token`, `reach`)

### <a id="GATE_CONFIG_INVALID"></a>`GATE_CONFIG_INVALID`

A machine-wide part of a `GateConfig` is invalid.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `field`

### <a id="GATE_NOT_READY"></a>`GATE_NOT_READY`

The gate cannot decide for this host, or cannot authenticate to auth.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `reason` (`no-config`, `no-policy`, `policy-invalid`, `client-not-registered`, `client-auth-failed`, `insecure-route`)

### <a id="GATE_SESSION_REQUIRED"></a>`GATE_SESSION_REQUIRED`

No valid gate session for a request that is not a navigation.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `signInUrl`

### <a id="GATE_SIGN_IN_FAILED"></a>`GATE_SIGN_IN_FAILED`

The callback could not complete a sign-in.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `check` (`iss`, `state`, `transaction-expired`, `auth-error`, `token-response`, `id-token`), `claim`, `error`

### <a id="HOST_APT_BUSY"></a>`HOST_APT_BUSY`

The dpkg lock stayed held, or `apt-daily-upgrade` kept running, for 10 min.

- **Category:** `ABORTED` · exit code 7
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `holder`

### <a id="HOST_COMPONENT_FAILED"></a>`HOST_COMPONENT_FAILED`

A component failed its post-install check.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `component`, `check`, `rolledBack`

### <a id="HOST_DRAIN_FAILED"></a>`HOST_DRAIN_FAILED`

An instance could not be stopped before an engine update.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`

### <a id="HOST_NOT_READY"></a>`HOST_NOT_READY`

Instances not ready within their budget after a drain or a reboot.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `notReadyCount`

### <a id="HOST_PACKAGE_FAILED"></a>`HOST_PACKAGE_FAILED`

apt or dpkg failed on a pinned package, or an interrupted dpkg could not be repaired.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `package`, `exitCode`, `reason` (`dpkg-interrupted`)

### <a id="HOST_REBOOT_BLOCKED"></a>`HOST_REBOOT_BLOCKED`

Other programs' inhibitors held for 15 min, an apt run held for 15 min, or the host did not reboot within 10 min of the call.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason` (`inhibitor`, `apt`, `no-reboot`), `inhibitor`

### <a id="HUB_MACHINE_UNKNOWN"></a>`HUB_MACHINE_UNKNOWN`

The machine has no hub object: it never connected, or its object was purged. The Pilae API keeps the work until `machine.online` with `first: true` or `hub.object-initialised` (`rebuilt`), then submits held commands only while `deadline` − now ≥ 2 s.

- **Category:** `NOT_FOUND` · exit code 5
- **Retryable:** no
- **What to do:** No such app, operation, repository or file.
- **Details:** `machineId`

### <a id="HUB_QUEUE_FULL"></a>`HUB_QUEUE_FULL`

1,024 frames already queued for this machine.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7 · HTTP 429
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `limit`, `queued`

### <a id="INSTANCE_DATA_MISSING"></a>`INSTANCE_DATA_MISSING`

Data volumes expected on this machine are absent; the instance is held and never re-initialised.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`, `volume`

### <a id="INSTANCE_DISK_LOW"></a>`INSTANCE_DISK_LOW`

Free space is below the reserve or the needed headroom.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `path`, `freeBytes`, `requiredBytes`

### <a id="INSTANCE_IMAGE_INVALID"></a>`INSTANCE_IMAGE_INVALID`

An image cannot be pulled: unknown manifest, unauthorized, no manifest for the platform, digest mismatch.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `image`, `reason` (`not-found`, `unauthorized`, `platform`, `digest`)

### <a id="INSTANCE_LINK_UNRESOLVED"></a>`INSTANCE_LINK_UNRESOLVED`

A link names a provider or endpoint that does not exist or uses another executor.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `link`, `providerInstanceId`, `endpoint`

### <a id="INSTANCE_MASS_ABSENCE"></a>`INSTANCE_MASS_ABSENCE`

A generation would stop most running instances at once; they keep running.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `absent`, `running`, `generation`

### <a id="INSTANCE_NAME_CONFLICT"></a>`INSTANCE_NAME_CONFLICT`

An object the instance needs (with Compose: a project, container, volume, network or slice) exists and is not pilae's for this instance.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `objectKind` (`instance`, `replica`, `volume`, `network`, `budget`), `nativeRef`

### <a id="INSTANCE_PULL_FAILED"></a>`INSTANCE_PULL_FAILED`

An image could not be pulled within the budget for a transient reason.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `image`, `reason` (`network`, `rate-limited`)

### <a id="INSTANCE_ROLLBACK_FAILED"></a>`INSTANCE_ROLLBACK_FAILED`

The previous rendering could not be restored after a failed apply; the instance's state is unknown.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`, `step`

### <a id="INSTANCE_UNHEALTHY"></a>`INSTANCE_UNHEALTHY`

A workload exited, turned unhealthy, was OOM-killed or kept restarting during an apply.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `workload`, `reason` (`exited`, `unhealthy`, `oom`, `restarting`), `exitCode`

### <a id="INTERNAL"></a>`INTERNAL`

The generic code of category `INTERNAL`: no more specific code applies, and the message and `details` say more.

- **Category:** `INTERNAL` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `file`, `reason` (`restart-loop`), `step`

### <a id="INVALID_ARGUMENT"></a>`INVALID_ARGUMENT`

The generic code of category `INVALID_ARGUMENT`: no more specific code applies, and the message and `details` say more.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400, or 405 with `method`
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `field`, `allowed`, `reason` (`not-mutable`, `unknown`, `floor`, `fixed`, `public-email-domain`, `e2e-prefix`, `owner-minimum`, `no-connector-endpoint`), `candidates`, `flag`, `argument`, `line`, `file`, `method`, `rule`, `monthlyCostUsd`

### <a id="KEY_UNKNOWN"></a>`KEY_UNKNOWN`

No trusted key of the required role (unknown, expired or revoked).

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `keyid`, `role`, `check` (`epoch`, `compromised-signer`, `cert-signer`)

### <a id="LOGS_COLLECTION_DISABLED"></a>`LOGS_COLLECTION_DISABLED`

The machine's local configuration disables log collection; nothing can be read.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `machineId`

### <a id="LOGS_CURSOR_EXPIRED"></a>`LOGS_CURSOR_EXPIRED`

The cursor points to deleted log data or to another scope, window, filter or order; restart without a cursor.

- **Category:** `OUT_OF_RANGE` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `reason` (`deleted`, `mismatch`)

### <a id="MACHINE_MISMATCH"></a>`MACHINE_MISMATCH`

Header `machineId` differs from the authenticated machine.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.

### <a id="MACHINE_OFFLINE"></a>`MACHINE_OFFLINE`

The machine is not connected; nothing was delivered.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **The CLI suggests:**
  - `see why: sudo pilae doctor --group network`
- **Details:** `machineId`, `lastSeenAt`

### <a id="MACHINE_REVOKED"></a>`MACHINE_REVOKED`

The machine identity is revoked; nothing is accepted from or sent to it. A problem response carries the signed notice in its `revocation` member.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `machineId`

### <a id="NOT_FOUND"></a>`NOT_FOUND`

The generic code of category `NOT_FOUND`: no more specific code applies, and the message and `details` say more.

- **Category:** `NOT_FOUND` · exit code 5 · HTTP 404
- **Retryable:** no
- **What to do:** No such app, operation, repository or file.
- **Details:** `resource`, `id`, `reason` (`expired`), `version`, `arch`

### <a id="OUT_OF_RANGE"></a>`OUT_OF_RANGE`

The generic code of category `OUT_OF_RANGE`: no more specific code applies, and the message and `details` say more.

- **Category:** `OUT_OF_RANGE` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `oldest`

### <a id="PAYLOAD_TYPE_REJECTED"></a>`PAYLOAD_TYPE_REJECTED`

Payload type not allowed for this direction or state.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `payloadType`

### <a id="PERMISSION_DENIED"></a>`PERMISSION_DENIED`

The generic code of category `PERMISSION_DENIED`: no more specific code applies, and the message and `details` say more.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason` (`origin`, `credential-kind`, `installer-only`, `staff-role`, `read-socket`, `staff-connector`, `install-role`), `claim`, `required`

### <a id="PIPELINE_ARTIFACT_MISSING"></a>`PIPELINE_ARTIFACT_MISSING`

A result references an artifact this job did not upload.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `digest`

### <a id="PIPELINE_BUDGET_EXCEEDED"></a>`PIPELINE_BUDGET_EXCEEDED`

A model budget cap was reached.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7
- **Retryable:** no (until the period resets; `retryAfter` = the reset)
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `budget`, `limitUsd`, `spentUsd`

### <a id="PIPELINE_DATA_CLASS_DENIED"></a>`PIPELINE_DATA_CLASS_DENIED`

`ModelClient` refused a call carrying a class other than `public` or `internal`, or a Pilae id, address or token.

- **Category:** `PERMISSION_DENIED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `dataClass`, `check`

### <a id="PIPELINE_ENTITLEMENT_MISSING"></a>`PIPELINE_ENTITLEMENT_MISSING`

The workspace lacks the entitlement a setting needs: a policy write of `aiDiffAudit: true`, refused for every workspace for now.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `entitlement`

### <a id="PIPELINE_JOB_CLOSED"></a>`PIPELINE_JOB_CLOSED`

The job already ended; nothing more is accepted.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `jobId`, `state`

### <a id="PIPELINE_JOB_RUN_MISMATCH"></a>`PIPELINE_JOB_RUN_MISMATCH`

The calling workflow run is not the run bound to this job.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `jobId`, `boundRunId`

### <a id="PIPELINE_MODEL_OUTPUT_INVALID"></a>`PIPELINE_MODEL_OUTPUT_INVALID`

The model's output failed validation after one repair turn, or stopped at its maximum output.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `task`, `check`

### <a id="PIPELINE_MODEL_UNAVAILABLE"></a>`PIPELINE_MODEL_UNAVAILABLE`

The model provider failed or throttled after retries.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `modelClass`

### <a id="PIPELINE_OUTPUT_INVALID"></a>`PIPELINE_OUTPUT_INVALID`

A job result fails its schema or a consistency rule.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `field`, `rule`

### <a id="PROTO_DIGEST_MISMATCH"></a>`PROTO_DIGEST_MISMATCH`

Bytes differ from their declared digest or size (blob, document, stream).

- **Category:** `DATA_LOSS` · exit code 1 · HTTP 422
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `expected`, `actual`

### <a id="PROTO_INTERRUPTED"></a>`PROTO_INTERRUPTED`

The daemon stopped while the operation ran and its verb does not resume.

- **Category:** `ABORTED` · exit code 7
- **Retryable:** yes (re-read, then retry)
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `outcome` (`no-change`, `rolled-back`, `partial`, `unknown`)

### <a id="PROTO_MACHINE_QUARANTINED"></a>`PROTO_MACHINE_QUARANTINED`

Two live daemons used this identity (or staff quarantined it); nothing is accepted or delivered until the Pilae API clears it, the machine is re-enrolled or revoked.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason` (`fork`, `staff`), `since`, `bootId`, `currentBootId`

### <a id="PROTO_SESSION_REQUIRED"></a>`PROTO_SESSION_REQUIRED`

A poll without `Hello` and no current polling session of its boot.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 409
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason` (`no-session`, `other-transport`, `other-boot`)

### <a id="PROTO_UPGRADE_REQUIRED"></a>`PROTO_UPGRADE_REQUIRED`

The WebSocket path received a request without a valid upgrade: an intermediary removed it.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 426
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.

### <a id="PROVISION_BOOT_TIMEOUT"></a>`PROVISION_BOOT_TIMEOUT`

The machine never redeemed its token.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `elapsedSeconds`

### <a id="PROVISION_OFFER_UNAVAILABLE"></a>`PROVISION_OFFER_UNAVAILABLE`

The offer is hidden, retired or unknown.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `offerId`, `state`

### <a id="PROVISION_PLAN_INVALID"></a>`PROVISION_PLAN_INVALID`

The plan cannot run on this offer or in this workspace; every failing item is listed.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `items`

### <a id="PROVISION_PROVIDER_AUTH"></a>`PROVISION_PROVIDER_AUTH`

The provider refused the credentials, or the role is missing; staff are alerted.

- **Category:** `INTERNAL` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `provider`

### <a id="PROVISION_PROVIDER_CAPACITY"></a>`PROVISION_PROVIDER_CAPACITY`

The provider has no capacity for that size in that place.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** no (another offer)
- **What to do:** The same request fails the same way: make a new request with another offer.
- **Details:** `provider`, `region`, `sku`

### <a id="PROVISION_PROVIDER_QUOTA"></a>`PROVISION_PROVIDER_QUOTA`

An account limit at the provider; an operator raises the provider quota.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `provider`, `region`

### <a id="PROVISION_PROVIDER_REJECTED"></a>`PROVISION_PROVIDER_REJECTED`

The provider refused the request as invalid: a bug or a stale offer.

- **Category:** `INTERNAL` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `provider`, `providerCode`

### <a id="PROVISION_PROVIDER_TIMEOUT"></a>`PROVISION_PROVIDER_TIMEOUT`

The provider did not finish creating the machine in time.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `state`

### <a id="PROVISION_PROVIDER_UNAVAILABLE"></a>`PROVISION_PROVIDER_UNAVAILABLE`

The provider throttled, answered with a server error or timed out.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `provider`, `region`

### <a id="PROVISION_QUOTE_EXPIRED"></a>`PROVISION_QUOTE_EXPIRED`

The quote is older than 1 h, or was already used.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `provisionRequestId`, `expiredAt`

### <a id="QUOTA_EXCEEDED"></a>`QUOTA_EXCEEDED`

A plan or capacity quota was reached.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7 · HTTP 429
- **Retryable:** no
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `quota` (`blob-storage`, `active-enrolments`, `machines`, `challenge-values`, `unverified-domains`, `log-tails`, `log-tail-minutes`, `route-hosts`, `pending-invitations`, `members`, `sign-in-domains`, `api-keys`, `assistant-threads`, `provider-spend`, `hosted-machines`), `limit`, `valueSha256s`

### <a id="RATE_LIMITED"></a>`RATE_LIMITED`

A rate limit was hit.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7 · HTTP 429
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `limit` (`principal-requests`, `unauthenticated`, `principal-mutations`, `workspace-mutations`, `machine-operations`, `logs-queries`, `enrolments`, `invitations`, `reveals`, `live-sockets`, `events-feed`, `profile-refresh`, `domain-checks`, `identity-requests`, `catalog-publish`, `machine-blobs`, `relay-sync`, `backup-jobs`, `machine-publications`, `release-imports`, `pipeline-polls`, `connector-calls`, `ip`, `machine-connects`, `machine-polls`, `machine-requests`, `gate-anonymous`, `gate-sign-in`, `gate-session`, `gate-secret`, `code-sends-ip`, `code-checks-ip`, `authorize-ip`, `assistant-turns`, `assistant-concurrency`, `provision-staff-day`, `provision-workspace-day`)

### <a id="RECIPE_DATABASE_MAJOR_REQUIRED"></a>`RECIPE_DATABASE_MAJOR_REQUIRED`

An automatic path crosses a `databaseMajor` or `manual` edge.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `releaseKey`, `engine`, `fromMajor`, `toMajor`

### <a id="RECIPE_DIGEST_MISMATCH"></a>`RECIPE_DIGEST_MISMATCH`

A bundle, file, file list, manifest or `recipe.json` does not match its digest.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `path`, `expected`, `actual`

### <a id="RECIPE_FEATURE_UNSUPPORTED"></a>`RECIPE_FEATURE_UNSUPPORTED`

The reader lacks the `schemaVersion`, a feature it checks, the minimum `pilae` version, or the executor version the target needs.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `feature`, `schemaVersion`, `minPilaeVersion`, `executor`, `minExecutorVersion`

### <a id="RECIPE_HOOK_FAILED"></a>`RECIPE_HOOK_FAILED`

A recipe check, hook or claim step failed.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `hook`, `step`, `reason` (`status`, `assertion`, `capture`, `timeout`, `unreachable`, `too-large`, `exit-code`, `claimed-elsewhere`, `budget`, `invalid`, `interrupted`), `httpStatus`, `exitCode`

### <a id="RECIPE_INVALID"></a>`RECIPE_INVALID`

A recipe, bundle or manifest fails the schema, a structural rule or a consistency check.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `rule`, `field`, `path`

### <a id="RECIPE_OWNER_CLAIMED_ELSEWHERE"></a>`RECIPE_OWNER_CLAIMED_ELSEWHERE`

The app already had an owner Pilae did not create; the instance is stopped and unrouted.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `instanceId`

### <a id="RECIPE_PARAMETER_INVALID"></a>`RECIPE_PARAMETER_INVALID`

A parameter value is missing or fails its constraints.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `parameter`, `constraint` (`presence`, `undeclared`, `encoding`, `length`, `owner-email`, `owner-name`, `derived`, `kind`, `pattern`, `smuggling`, `literal`)

### <a id="RECIPE_PLATFORM_UNSUPPORTED"></a>`RECIPE_PLATFORM_UNSUPPORTED`

The machine's architecture or executor is not supported by the release.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `architecture`, `executor`

### <a id="RECIPE_POLICY_VIOLATION"></a>`RECIPE_POLICY_VIOLATION`

The recipe's `compose.yaml` or the rendered project breaks the runtime policy; nothing was started.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `rule`, `field`

### <a id="RECIPE_RELEASE_CONFLICT"></a>`RECIPE_RELEASE_CONFLICT`

The release key is published with other content.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `releaseKey`, `releaseDigest`

### <a id="RECIPE_RESOURCES_INSUFFICIENT"></a>`RECIPE_RESOURCES_INSUFFICIENT`

The machine lacks the declared minimum resources.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `resource`, `required`, `available`

### <a id="RECIPE_UPGRADE_PATH_MISSING"></a>`RECIPE_UPGRADE_PATH_MISSING`

No path of eligible releases leads from the current release to the target.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `from`, `to`

### <a id="RECIPE_WITHDRAWN"></a>`RECIPE_WITHDRAWN`

The release is withdrawn: no new install or upgrade to it.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `releaseKey`

### <a id="RELAY_FEED_MISSING"></a>`RELAY_FEED_MISSING`

The relay holds no verified feed yet (rebuilt relay before its first sync) and refuses logins.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `relay`

### <a id="RELAY_UNREACHABLE"></a>`RELAY_UNREACHABLE`

No tunnel to a needed pool connected within the step's timeout.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `relay`, `pool`

### <a id="RELEASE_ARTIFACT_INVALID"></a>`RELEASE_ARTIFACT_INVALID`

An archive, binary, `.deb` or image does not match its pinned size or digest, or its URL is outside the compiled prefixes.

- **Category:** `DATA_LOSS` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `artifact`, `expected`, `actual`, `check` (`url`, `form`, `size`, `sha256`)

### <a id="RELEASE_BAD_ON_MACHINE"></a>`RELEASE_BAD_ON_MACHINE`

This version failed here within 7 days; `force` overrides.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `version`, `failedAt`, `check`

### <a id="RELEASE_BELOW_FLOOR"></a>`RELEASE_BELOW_FLOOR`

Target below `minVersion`.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `minVersion`

### <a id="RELEASE_BINARY_CHECK_FAILED"></a>`RELEASE_BINARY_CHECK_FAILED`

The staged binary does not run, or reports another version, OS or architecture; or its `units/` fail `systemd-analyze verify`, or its `pilae.service` or `pilae-gate.service` lacks a setting the rescue relies on.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `check` (`version`, `units`), `version`, `unit`, `setting`

### <a id="RELEASE_DOWNGRADE"></a>`RELEASE_DOWNGRADE`

Target below the running version.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `running`, `target`

### <a id="RELEASE_DOWNLOAD_FAILED"></a>`RELEASE_DOWNLOAD_FAILED`

An artifact download failed after retries.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `artifact`, `url`, `reason`

### <a id="RELEASE_HEALTH_FAILED"></a>`RELEASE_HEALTH_FAILED`

Verdict faulty: a role failed its health window and was switched back.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `role`, `check`, `version`

### <a id="RELEASE_HEALTH_INCONCLUSIVE"></a>`RELEASE_HEALTH_INCONCLUSIVE`

The hub could not be reached during the window; switched back; retry later.

- **Category:** `UNAVAILABLE` · exit code 8
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `role`, `check`, `version`

### <a id="RELEASE_INDEX_INVALID"></a>`RELEASE_INDEX_INVALID`

The Pilae API refused an index commit.

- **Category:** `DATA_LOSS` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `commit`, `check` (`schema`, `not-descendant`, `sha256sums`, `channels`, `withdrawn`, `retention`, `state-formats`, `compose`, `engine-skew`, `restic`, `frpc`, `stable-not-rolled-out`), `field`

### <a id="RELEASE_NOT_FOUND"></a>`RELEASE_NOT_FOUND`

The command carries no artifact for this architecture, a local request names a version the machine holds no artifact for, or a staff request names a version the imported index does not list.

- **Category:** `NOT_FOUND` · exit code 5 · HTTP 404
- **Retryable:** no
- **What to do:** No such app, operation, repository or file.
- **Details:** `version`, `arch`

### <a id="RELEASE_PLATFORM_UNSUPPORTED"></a>`RELEASE_PLATFORM_UNSUPPORTED`

No package set for this distro, codename or architecture.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `distro`, `codename`, `arch`

### <a id="RELEASE_ROLLBACK_FAILED"></a>`RELEASE_ROLLBACK_FAILED`

The previous version failed its checks too; it stays linked; the rescue acts.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `role`, `check`

### <a id="RELEASE_STATE_INCOMPATIBLE"></a>`RELEASE_STATE_INCOMPATIBLE`

The new binary's preflight refuses the on-disk state.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `path`, `reason`

### <a id="RELEASE_SWAP_FAILED"></a>`RELEASE_SWAP_FAILED`

The updater could not start, a link or unit operation failed, or the swap was interrupted; the old version runs.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `step`, `reason`

### <a id="RELEASE_UPGRADE_PATH"></a>`RELEASE_UPGRADE_PATH`

Running version below the target's `minUpgradeFrom`.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `minUpgradeFrom`

### <a id="RELEASE_WITHDRAWN"></a>`RELEASE_WITHDRAWN`

Version withdrawn.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `version`, `withdrawnAt`

### <a id="REPLAY_DETECTED"></a>`REPLAY_DETECTED`

A `msgId`, or a verb's `opId`, already seen with another envelope digest; a `Hello` whose `seq` is not above the one recorded for its boot (`stale-seq`) or whose boot was retired less than 600 s ago (`retired-boot`); a relay sync whose `seq` is not above the last one of its boot (`stale-seq`). Identical bytes get an `ACK_STATUS_DUPLICATE` ack instead; frames older than their class allows get `EXPIRED`.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `msgId`, `reason` (`stale-seq`, `retired-boot`)

### <a id="RESCUE_BUDGET_EXHAUSTED"></a>`RESCUE_BUDGET_EXHAUSTED`

The rescue's action budget is used.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7
- **Retryable:** no
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `nextAllowedAt`

### <a id="RESCUE_NO_TARGET"></a>`RESCUE_NO_TARGET`

The daemon is unhealthy and no allowed action applies.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `reason`

### <a id="RESCUE_REINSTALL_FAILED"></a>`RESCUE_REINSTALL_FAILED`

The rescue's action left the daemon unhealthy.

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `action`, `version`, `check`

### <a id="RESOURCE_EXHAUSTED"></a>`RESOURCE_EXHAUSTED`

The generic code of category `RESOURCE_EXHAUSTED`: no more specific code applies, and the message and `details` say more.

- **Category:** `RESOURCE_EXHAUSTED` · exit code 7 · HTTP 429
- **Retryable:** depends on `resource`: no for `disk`; yes for `outbox`, `operations`, `state-disk`
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `resource` (`disk`, `outbox`, `operations`, `state-disk`), `path`

### <a id="RESTORE_BACKUP_INCOMPLETE"></a>`RESTORE_BACKUP_INCOMPLETE`

No manifest, or a listed snapshot is missing.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `backupId`, `repositoryId`, `snapshotId`

### <a id="RESTORE_ENGINE_FAILED"></a>`RESTORE_ENGINE_FAILED`

A database part could not be loaded (`pg_restore`, `mysql`, Redis start), or `verify` found an RDB the target engine cannot load.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `volume`, `part`, `exitCode`, `rdbVersion`

### <a id="RESTORE_RELEASE_MISMATCH"></a>`RESTORE_RELEASE_MISMATCH`

The backup's release does not fit the target instance: it must be the instance's release, or one the app migrates the restored data forward from when it starts.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `expected`, `actual`

### <a id="RESTORE_ROLLBACK_FAILED"></a>`RESTORE_ROLLBACK_FAILED`

The rollback failed; the instance is stopped.

- **Category:** `DATA_LOSS` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `retainedVolumes`, `preRestoreBackupId`

### <a id="RESTORE_ROLLED_BACK"></a>`RESTORE_ROLLED_BACK`

An in-place restore failed and the previous data is back.

- **Category:** `ABORTED` · exit code 7
- **Retryable:** yes (re-read)
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `cause`

### <a id="ROLLOUT_ALREADY_ACTIVE"></a>`ROLLOUT_ALREADY_ACTIVE`

The version already has a non-terminal rollout in this environment.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `rolloutId`

### <a id="ROLLOUT_COMPONENTS_INCOMPATIBLE"></a>`ROLLOUT_COMPONENTS_INCOMPATIBLE`

The version's component set fails the Compose floor or the frp order.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `component`, `rule`, `pinned`, `required`

### <a id="ROLLOUT_HALTED"></a>`ROLLOUT_HALTED`

The rollout halted on a rule (the code of the rollout's `halt`).

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `rule`, `metric`, `value`, `threshold`

### <a id="ROLLOUT_STATE_CONFLICT"></a>`ROLLOUT_STATE_CONFLICT`

The action is not allowed in the rollout's state.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `state`, `action`

### <a id="ROUTE_CONFIG_INVALID"></a>`ROUTE_CONFIG_INVALID`

A rendered Traefik or frpc file failed validation, so it was not installed and the previous one stays; `login.json` unreadable or over the token budget; a protected host answered without the gate (`check` = `gate-wiring`).

- **Category:** `INTERNAL` · exit code 1
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `file`, `check`

### <a id="ROUTE_GRANT_EXPIRED"></a>`ROUTE_GRANT_EXPIRED`

Grant outside `notBefore`-`expiresAt`.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `expiresAt`

### <a id="ROUTE_GRANT_INVALID"></a>`ROUTE_GRANT_INVALID`

Login token or grant fails format, signature, environment, `requires` or host checks.

- **Category:** `UNAUTHENTICATED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `check`

### <a id="ROUTE_GRANT_REVOKED"></a>`ROUTE_GRANT_REVOKED`

Grant, machine or workspace revoked or suspended in the feed.

- **Category:** `PERMISSION_DENIED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `reason`

### <a id="ROUTE_GRANT_TOO_LARGE"></a>`ROUTE_GRANT_TOO_LARGE`

The machine's hosts do not fit one grant.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `hosts`, `sizeBytes`

### <a id="ROUTE_HOST_BLOCKED"></a>`ROUTE_HOST_BLOCKED`

Host blocked (takedown, move): refused by a relay, or withheld from the grant.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `host`, `reason`

### <a id="ROUTE_HOST_NOT_GRANTED"></a>`ROUTE_HOST_NOT_GRANTED`

Host not in the grant for this pool (relay), or in neither the held nor a freshly pulled grant (`route.set`; a host status elsewhere).

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `host`

### <a id="ROUTE_LABEL_TAKEN"></a>`ROUTE_LABEL_TAKEN`

Host label already used in the workspace.

- **Category:** `ALREADY_EXISTS` · exit code 6 · HTTP 409
- **Retryable:** no
- **What to do:** Already done: already connected, operation id reused.
- **Details:** `host`

### <a id="ROUTE_PROOF_INVALID"></a>`ROUTE_PROOF_INVALID`

Login proof fails signature, binding, audience, freshness, replay or user.

- **Category:** `UNAUTHENTICATED` · exit code 4
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `check`

### <a id="ROUTE_PROXY_REJECTED"></a>`ROUTE_PROXY_REJECTED`

frp proxy shape not allowed.

- **Category:** `INVALID_ARGUMENT` · exit code 2
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `field`

### <a id="ROUTE_TUNNEL_PROXY_UNSUPPORTED"></a>`ROUTE_TUNNEL_PROXY_UNSUPPORTED`

The configured `https://` proxy presents a certificate frpc cannot verify: it chains only to `network.caFile`, which frpc does not apply to the proxy handshake. `http://` and `https://` proxies otherwise carry tunnels.

- **Category:** `FAILED_PRECONDITION` · exit code 3
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `scheme`

### <a id="SIGNATURE_INVALID"></a>`SIGNATURE_INVALID`

No candidate key verifies the envelope.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `keyid`, `check` (`cert-signer`)

### <a id="STALE_GENERATION"></a>`STALE_GENERATION`

Built on an older generation or version: re-read, then retry.

- **Category:** `ABORTED` · exit code 7 · HTTP 409
- **Retryable:** yes
- **What to do:** Busy, conflicting, rate-limited or over a quota: wait or re-read, then retry.
- **Details:** `expected`, `actual`, `field`, `reason` (`same-generation`, `before-enrolment`, `plan-missing`, `plan-expired`, `hop-not-in-plan`, `plan-changed`)

### <a id="TIMED_OUT"></a>`TIMED_OUT`

The operation started and exceeded its run timeout or a step budget.

- **Category:** `DEADLINE_EXCEEDED` · exit code 9 · HTTP 504
- **Retryable:** no
- **What to do:** Expired or timed out; the CLI may have stopped waiting while the work continues.
- **Details:** `outcome` (`rolled-back`, `unknown`, `partial`, `no-change`), `step`

### <a id="TOO_LARGE"></a>`TOO_LARGE`

A size cap was exceeded.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 413
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `limitBytes`, `sizeBytes`, `field`

### <a id="UNAUTHENTICATED"></a>`UNAUTHENTICATED`

The generic code of category `UNAUTHENTICATED`: no more specific code applies, and the message and `details` say more.

- **Category:** `UNAUTHENTICATED` · exit code 4 · HTTP 401
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
- **Details:** `check` (`missing`, `decode`, `requires`, `audience`, `body`, `credential-host`, `refresh`, `session-revoked`, `type`, `alg`, `kid`, `signature`, `claims`, `subject`, `workspace`, `route-principal`, `token`, `role`), `claim`

### <a id="UNAVAILABLE"></a>`UNAVAILABLE`

The generic code of category `UNAVAILABLE`: no more specific code applies, and the message and `details` say more.

- **Category:** `UNAVAILABLE` · exit code 8 · HTTP 503
- **Retryable:** yes
- **What to do:** Daemon, hub or network unavailable, or the machine offline: retry later.
- **Details:** `reason` (`api-timeout`, `record-fetch-failed`, `draining`, `gate-not-answering`, `app-unreachable`, `app-timeout`, `app-protocol-error`, `connectors-off`, `model-provider`), `component` (`ingress`, `gate`, `tunnel-helper`), `digest`, `dependency` (`slack`, `r2`, `ovh`), `retryAfterSeconds`

### <a id="UNIMPLEMENTED"></a>`UNIMPLEMENTED`

The generic code of category `UNIMPLEMENTED`: no more specific code applies, and the message and `details` say more.

- **Category:** `UNIMPLEMENTED` · exit code 10 · HTTP 501
- **Retryable:** no
- **What to do:** Not supported by this version or platform.

### <a id="UNKNOWN"></a>`UNKNOWN`

The generic code of category `UNKNOWN`: no more specific code applies, and the message and `details` say more.

- **Category:** `UNKNOWN` · exit code 1 · HTTP 500
- **Retryable:** no
- **What to do:** A bug or corrupted data: report it.
- **Details:** `reason` (`machine-revoked`, `unconfirmed-30d`)

### <a id="UNSUPPORTED"></a>`UNSUPPORTED`

Unknown verb or unknown local API endpoint.

- **Category:** `UNIMPLEMENTED` · exit code 10 · HTTP 501
- **Retryable:** no
- **What to do:** Not supported by this version or platform.
- **The CLI suggests:**
  - With `kind` = `endpoint`: `the daemon runs <daemonVersion>, older than this command (<cliVersion>): sudo systemctl restart pilae`
- **Details:** `kind` (`verb`, `endpoint`), `path`, `daemonVersion`

### <a id="UNSUPPORTED_MEDIA_TYPE"></a>`UNSUPPORTED_MEDIA_TYPE`

Body media type not accepted.

- **Category:** `INVALID_ARGUMENT` · exit code 2 · HTTP 415
- **Retryable:** no
- **What to do:** Fix the command line, the input or the file.
- **Details:** `mediaType`

### <a id="UPDATE_ROLLBACK_FAILED"></a>`UPDATE_ROLLBACK_FAILED`

An abort or a rollback (automatic, recovery or manual) did not bring the previous release back to ready; the instance is stopped behind its maintenance page with every artefact kept (needs attention).

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `trigger` (`check-failed`, `apply-failed`, `backup-failed`, `cancel`, `run-timeout`, `daemon-restart`, `manual`), `phase` (`abort`, `rollback`, `revert`), `step`, `cause`, `backupId`

### <a id="VERSION_UNSUPPORTED"></a>`VERSION_UNSUPPORTED`

Peer version or `protocolRev` below the supported floor; only the bootstrap subset works.

- **Category:** `FAILED_PRECONDITION` · exit code 3 · HTTP 400
- **Retryable:** no
- **What to do:** Fix the machine's state first (not connected, preflight failed, confirmation missing, checks failed).
- **Details:** `minVersion`

### <a id="WORKSPACE_MISMATCH"></a>`WORKSPACE_MISMATCH`

Header `workspaceId` differs from the pinned workspace.

- **Category:** `PERMISSION_DENIED` · exit code 4 · HTTP 403
- **Retryable:** no
- **What to do:** Not allowed: run as root, use a new token, or a policy forbids it.
