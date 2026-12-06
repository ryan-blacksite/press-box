# Hourly dispatch (legacy Worker)

**Production scheduling** is the in-repo GitHub Actions workflow `.github/workflows/press-box-hourly.yml`. It uses the repository `GITHUB_TOKEN` to run `press-box.yml` once per hour for five hours, then starts another copy of itself so hourly coverage continues without a personal token or Cloudflare Cron Trigger.

GitHub's own `7 * * * *` schedule on `press-box.yml` remains a backup (~once per hour at :07). The `17 */6 * * *` schedule on `press-box-hourly.yml` restarts the chain if a long job is cancelled or fails before it can re-chain.

This directory still contains the former `press-box-hourly-dispatch` Worker, which called GitHub Actions at minute 2 each hour using a fine-grained PAT (typically expiring after 30 days). It is no longer the recommended path.

## Legacy Worker setup (optional)

1. In GitHub, create a fine-grained token limited to `ryan-blacksite/press-box` with Actions: read and write. Do not put it in source control or command history.
2. In Cloudflare, create the Worker with `workers/press-box-dispatch/wrangler.toml`, set `GITHUB_ACTIONS_TOKEN` as an encrypted Worker secret using the dashboard or `wrangler secret put`, and deploy. Ensure the account has an available free Cron Trigger slot.
3. Confirm a scheduled invocation dispatches the workflow and check the run summary for `checked`, `deferred`, feed failures and KV writes.

Automatic daily runs select one of four partitions by UTC hour; four consecutive successful, timely runs cover all teams. A missed or deferred run can delay a team beyond four hours. Manual team-specific runs bypass partitioning.

The workflow permits one free-model request per run, including retries. Source headlines remain available when AI is unavailable. The free quota can still be exhausted by other usage, and free services can reject or delay calls. No spending or purchased credits are required.
