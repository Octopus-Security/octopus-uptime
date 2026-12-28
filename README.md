# octopus-uptime

An outside check that the Octopus Technology sites are answering. It runs on
GitHub Actions every few minutes, so it keeps working when the server, or the
service that sends every other alert, is the thing that is down.

- **Up** means the site answered with a status below 500. A login redirect,
  401 or 404 still proves the app is running. Cloudflare's 502, 520–526 and
  530, and no answer at all, mean it is down. Targets marked `strict` must answer
  exactly 200 (used for the chat bots' health check, which returns 503 when a bot is offline).
- A target that fails is retried once, 20 seconds later.
- **It alerts once** when a target has failed two runs in a row, and once when
  it comes back, with how long it was down. A restart during a deploy that
  lasts one run never alerts.
- Alerts go to a Discord webhook and/or Telegram, whichever is configured
  (repository secrets `DISCORD_WEBHOOK_URL`, or `TELEGRAM_BOT_TOKEN` +
  `TELEGRAM_CHAT_ID`). With neither, the run that finds a new outage fails, and
  GitHub's failed-run email is the alert.
- **Email** is a third optional channel, sent on the same events (one email per
  outage, one on recovery). It is skipped silently unless the repository secrets
  `SMTP_HOST`, `ALERT_EMAIL_TO` and `MAIL_FROM` are all set; also `SMTP_USER`,
  `SMTP_PASS` and `SMTP_PORT` (465 = implicit TLS, default; 587 = STARTTLS;
  credentials are never sent without TLS). Migadu: `smtp.migadu.com`. The SMTP
  client is `mail.mjs`, dependency-free, so no third-party action touches the secrets.
  Telegram needs `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (create a bot with
  BotFather; the chat id is from messaging the bot and reading `getUpdates`); both
  are already wired in the workflow, they just are not set yet.
- Alert state lives on the `state` branch (`state.json`), so a run knows what
  the previous one saw.

GitHub runs scheduled workflows on a best-effort basis: expect a check every
5–15 minutes, not exactly every 5.

## Using it

Uptime has no page. It watches by itself and writes to you only when something changes.

1. **Read an alert.**
    1. Open the alert in Discord, Telegram or your email, whichever is set up.
    2. A line under **🔴 DOWN** names a site that failed two checks in a row, with the reason.
    3. **🟢 Back up** names a site that answers again, and says how long it was down.
    4. With nothing set up, GitHub's own email about a failed run is the alert.

2. **See the latest checks.**
    1. Open this repository on GitHub.
    2. Press **Actions**.
    3. Press **uptime** in the list on the left.
    4. Press the newest run, then **Check**. Each site is on its own line, marked **up** or **DOWN**.

3. **Check now instead of waiting.**
    1. Open **Actions**, then **uptime**.
    2. Press **Run workflow**, then the green **Run workflow** under it.

## Run it

Node alone: there is no `package.json` and nothing to install.

```sh
node --test               # tests
node check.mjs /tmp/s.json # one real run from your machine
```

The argument is the state file, so a local run never touches the `state` branch. With no alert settings in your environment, an alert prints "sent to no channel" and nothing goes out; the run exits 1 when it raises a down alert (two failed runs in a row). It uses Node 22 in the workflow. Targets are in `targets.json`.

**Secret-backed targets.** `targets.json` is public, so a target that must not
be published (the `octopus-ids` heartbeat on the server) names environment
variables instead: `urlEnv` for the URL and `headersEnv` for request headers,
filled from repository secrets in the workflow. Its URL is never printed (logs
and alerts show `(secret NAME)`), it obeys the same https-on-our-domain rule,
and until its secrets are set every run prints a `SKIP … not configured` line
rather than passing quietly. The heartbeat needs `IDS_HEARTBEAT_URL` and
`IDS_HEARTBEAT_TOKEN` (the token is `/var/lib/octopus-ids/heartbeat.token` on
the host); see `nixos-hetzner/MONITORING.md`.

## Map

- `targets.json`: the list of sites to check. Public, so it holds only public URLs (or the names of secrets).
- `check.mjs`: the whole check. `isUp` (the up/down rule), `step` (alert state machine: two failed runs to alert, one alert on recovery), `allowedUrl` and `resolveTarget` (which URLs may be probed), `notify` (Discord/Telegram/email), `main` (reads targets, runs them, writes the state file).
- `mail.mjs`: dependency-free SMTP client for the optional email channel.
- `.github/workflows/uptime.yml`: the schedule, and where repository secrets are passed to `check.mjs` as environment variables. On a push to `main` it only runs the tests.
- `test/check.test.mjs`: tests for all of the above, including a rule check over `targets.json`.
- The `state` branch (created by the workflow, not on `main`) holds `state.json`.

## Adding things

- **A target.** Add an object to `targets.json`: `{ "name": "...", "url": "https://<host>.octopustechnology.net/api/build" }`. Use the app's `/api/build` where it has one. Add `"strict": true` only when it must answer exactly 200. `name` must be unique (it is the key in the alert state); the optional `note` is appended to the outage alert. The URL must be https on the project's own domain, with no bare port and no private-service name (`allowedUrl` in `check.mjs`). `node --test` fails otherwise (test "targets are https, uniquely named...").
- **A secret-backed target.** Use `urlEnv` (and `headersEnv`, a map of header name to env var name) instead of `url`, then pass each named variable in the `env:` block of the "Check" step in `.github/workflows/uptime.yml` from `${{ secrets.NAME }}`, and set the repository secret. An env var the workflow does not pass is never seen, and the target prints `SKIP ... not configured` on every run. Test: "a secret-backed target resolves from env, is skipped until configured, and never prints its URL".
- **A notification channel.** Add it to `notify` in `check.mjs`, pass its secrets in the same workflow `env:` block, and make it a silent no-op when unset (as email is: `emailConfig` in `mail.mjs`). Follow the email tests in `test/check.test.mjs` for the pattern.
- **Check a change.** `node --test`, then `node check.mjs /tmp/s.json` for one real run (the argument is the state file).
