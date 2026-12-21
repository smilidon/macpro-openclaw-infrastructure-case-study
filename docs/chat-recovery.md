# Chat recovery: restore, temporary service, and handback

**Evidence boundary:** A backup transferred to a second host matched the source checksum and restored into a fresh staging directory. Four offline tests with synthetic data checked conflict preservation, retries, withdrawal, damaged output and unsafe inputs. Neither exercise demonstrates automatic routing, native session merging or a production failover.

## Prepare and verify

Keep a private immutable baseline using the [OpenClaw backup and restore commands](https://docs.openclaw.ai/cli/backup). Restore into staging, not over a running Gateway. For subsequent refreshes, send only changes, including consistent snapshots for changed databases. Record the parent manifest, removals and verified hashes. Never advance the recovery point on a partial transfer. Measure its age from the last verified capture, not the scheduled check.

## Proposed chat-only switch

Use a private entry point independent of the primary. Check authenticated chat readiness, not just whether a port opens. After sustained failure, route **new chats only** to a separately authenticated standby. Do not replay pending requests or start copies of primary jobs. A network partition is not proof the primary stopped. Keep both histories intact; isolate standby state as described in [Multiple Gateways](https://docs.openclaw.ai/gateway/multiple-gateways).

## Return and reconcile

1. Require sustained primary health and a successful client chat before routing new sessions back. Drain existing standby chats before the final export.
2. Export outage conversations and collect their attachments privately. Record source IDs, counts and checksums. Verify receipt on the primary; retry by identity and digest, not by sending messages again. Keep exports as readable records unless a supported import has been verified for both versions. See [OpenClaw sessions](https://docs.openclaw.ai/cli/sessions).
3. For workspace files, compare each host with the last verified common baseline. Stage one-sided changes; retain both versions when edits conflict. Record deletions for review. Never combine live database files or overwrite the only copy.
4. Check that an outage conversation and attachment are readable on the primary, a conflicting file retains both versions, and a repeated handback neither duplicates records nor triggers jobs. On any failure, keep the standby history, stop reconciliation and return to the last verified routing configuration. Do not declare recovery complete.

Keep actual archives, manifests, transcripts, credentials and endpoint details outside this public repository.
