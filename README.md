![Monte Mail Queue Throttle comic illustration](assets/monte-mail-queue-comic-banner.jpg)

# Monte Mail Queue Throttle

A WordPress plugin that intercepts `wp_mail()` calls, queues eligible messages, and sends them later at a controlled pace through the configured transport.

Built for WordPress sites that send bulk mail through providers with strict rate limits, with optional Azure Communication Services Email delivery when direct provider transport is preferred.

## Highlights

| Area | What it does |
| --- | --- |
| Queueing | Captures WordPress `wp_mail()` calls before immediate delivery. |
| Throttling | Checks rolling 60-second and 60-minute send windows per transport. Defaults are 25 mails per minute and 1500 mails per hour. |
| Cron cadence | Runs through a configurable WP-Cron schedule, defaulting to every 2 minutes. |
| Azure delivery | Can send queued mail through Azure Communication Services Email REST API. |
| WordPress delivery | Replays through `wp_mail()` when Azure is disabled, so existing transports such as FluentSMTP can still handle delivery. |
| Source filtering | Can queue all mail or only mail detected from selected plugin slugs such as `send-users-email`. |
| Admin UI | Includes Dashboard, Settings, Queue, and Logs views. |
| Reporting | Shows status cards, a stacked 30-day mail activity chart, paginated queue rows, and log history. |
| Recovery | Requeues stale `processing` jobs after 15 minutes if a cron run is interrupted. |
| Retention | Prunes old logs and completed queue rows using the configured retention window. |

## Current Version

`0.5.0`

This release adds hourly throttling, configurable worker cadence, Azure Communication Services Email delivery, test-mail support, send-window tracking, updated dashboard usage cards, and the final upload package refresh.

## Architecture

Default WordPress mail flow:

```text
WordPress or plugin -> wp_mail() -> FluentSMTP -> SMTP provider
```

With Monte Mail Queue Throttle:

```text
WordPress or plugin -> wp_mail() -> Monte Mail Queue Throttle -> queued database row
WP-Cron worker -> Azure Communication Services Email REST API
WP-Cron worker -> wp_mail() replay -> FluentSMTP -> SMTP provider
```

When Azure transport is enabled, the worker sends directly through the Azure Communication Services Email REST API. When Azure transport is disabled, the plugin enables an internal bypass so the worker's own `wp_mail()` replay is not queued again.

## Installation

1. Upload `monte-mail-queue-throttle.zip` in WordPress under **Plugins > Add New > Upload Plugin**.
2. Activate **Monte Mail Queue Throttle**.
3. Open **Mail Queue > Dashboard** and confirm the worker schedule is visible.
4. Open **Mail Queue > Settings** and review the send rate, worker interval, retry count, source mode, Azure transport settings, and retention settings.
5. If Azure delivery is enabled, add the ACS connection string and verified sender settings before sending mail.

Activation creates the queue, log, and send-window tables, stores default settings when needed, and schedules the queue worker using the configured interval.

## Default Behavior

Out of the box, the plugin:

- Queues all eligible `wp_mail()` calls.
- Processes the queue every 2 minutes with WP-Cron.
- Uses `rate_per_minute = 25` and `rate_per_hour = 1500`.
- Uses `worker_interval_minutes = 2`.
- Leaves the Azure transport disabled until an administrator enables it.
- Caps the rows attempted per run at `rate_per_minute * worker_interval_minutes`. Before claiming each row, the worker checks both rolling limits for the active transport. It stops for the current run if either is full and checks again on the next run.
- Counts accepted messages in the send window. A message addressed to multiple recipients uses one entry. The counter tracks plugin sends and cannot see sends outside the plugin.
- Allows 3 total attempts per message. The **Max retries** setting includes the first attempt.
- Keeps logs for 30 days and sent queue rows for 180 days by default. Failed queue rows are kept for at least 365 days.
- Delays retries using exponential backoff or the Azure retry delay for the affected queue row when available.
- Uses `email-users,send-users-email` as the default allowed plugin slug list when selected-plugin queueing is enabled.
- Falls back to normal immediate delivery if queue insertion fails.

## Admin Screens

Dashboard, Queue, and Logs require `edit_others_posts`. Settings and test sends require `manage_options`.

### Dashboard

The plugin start screen gives administrators a clear operational overview:

- Active queue counts.
- Failed and sent totals.
- Configured minute and hour rates, rolling usage for both windows, and active transport.
- Configured worker interval and calculated batch size per run.
- Next scheduled worker run.
- Stacked 30-day activity chart for queued volume plus `processing`, `failed`, and `sent` outcomes.
- Preview of up to 10 active queue rows.

### Settings

Configure:

- Mails per minute.
- Mails per hour.
- Worker interval minutes.
- Maximum attempts per message.
- Queue mode: all sources or selected plugins.
- Allowed plugin slugs.
- Log retention in days.
- Completed queue retention in days.
- Enable Azure Email transport.
- Azure connection string.
- Verified sender domains.
- Default sender username.
- Default sender domain.
- Reply-to email.

Settings are stored in the `wmqt_settings` option.

**Send test email** uses the saved transport and takes a sender domain and username, one recipient, a subject, a body, and an optional attachment. The action checks the active send window. With Azure enabled, it sends directly through the API and records accepted tests in that transport's window.

With the WordPress transport in all-mail mode, the interceptor can queue the test. The action can report and count acceptance before the worker sends it. The temporary upload is removed after submission, so the attachment may be missing at replay.

### Queue

The queue view focuses on actionable work by default:

- Shows only `queued` and `processing` messages initially.
- Supports status filtering for other queue states.
- Uses pagination for large queues.
- Shows recipients, subject, source plugin, status, attempts, last error, queued time, and sent time.

### Logs

The logs view is built for audit and diagnosis:

- Shows all events by default.
- Supports event filtering.
- Uses pagination for large log tables.
- Keeps the same related message context as the queue view.
- Includes events such as enqueue, claim, worker lock skips, throttle stops, send success, Azure provider feedback, test-mail outcomes, retry, failure, recovery, missing attachments, and encode failures.

## Azure Email

In **Mail Queue > Settings**, enable Azure and enter the ACS connection string from the resource connected to your verified Email domain. Enter verified sender domains as a newline- or comma-separated list. Set a default sender domain and username that form an authorized MailFrom address. The test form uses the saved domain list. The optional **Reply-to email** controls where replies go. Keep the connection string in WordPress and out of shared documentation.

The client signs the Email REST request using the access key from the connection string and sends it through the WordPress HTTP API. The payload uses the `To` recipients, subject, plain-text or HTML body, readable attachments, and configured reply-to. Use `To` for recipients on this transport, which only reads WordPress headers to determine the body format.

HTTP `202` means ACS accepted the request. The worker marks the message `sent` at that point and logs the operation ID if it can extract one from `Operation-Location`. Check the recipient mailbox to confirm delivery. For retryable responses such as `429`, a numeric `Retry-After` or `x-ms-retry-after-ms` header sets the delay for that item, subject to a 60-second minimum.

## FluentSMTP Notes

Monte Mail Queue Throttle does not replace FluentSMTP when Azure transport is disabled. In that mode, it controls when WordPress sends, then hands delivery back to the normal `wp_mail()` pipeline.

Configure FluentSMTP first when you want WordPress-based delivery. If Azure transport is enabled, FluentSMTP is bypassed and the worker sends through Azure Communication Services Email instead. Attachments are stored and replayed as their original local WordPress file paths, so queued payloads should be treated as trusted internal mail data.

## Source Plugin Filtering

The plugin can queue either all mail or only mail from selected plugin slugs.

Source detection uses the PHP call stack and looks for files under:

```text
wp-content/plugins/{plugin-slug}/
```

Known mail transport plugins such as `fluent-smtp` are ignored during detection so the original sender, for example `send-users-email`, can be recognized instead.

This detection is a throttling convenience, not a security boundary. Developers can customize ignored transport plugin slugs with:

```php
add_filter( 'wmqt_ignored_source_plugin_slugs', function ( array $slugs ): array {
	$slugs[] = 'my-transport-plugin';
	return $slugs;
} );
```

## GoDaddy And WP-Cron

This plugin is designed to work with managed WordPress hosting where a host or external cron calls WordPress regularly. Set **Worker interval minutes** to match the actual cron cadence, for example `1` when WP-Cron runs every minute.

Saving a changed interval reschedules `wmqt_process_queue`. The setting accepts 1 to 60 minutes.

WP-Cron normally depends on site traffic. For reliable delivery on quiet sites, make sure the host or a real server cron calls `wp-cron.php` regularly. If `DISABLE_WP_CRON` is enabled, an external cron runner is required.

If a cron request is interrupted after claiming messages, the next worker run recovers stale `processing` rows older than 15 minutes and returns them to `queued`.

## Database Tables

The plugin creates three custom tables using the site's WordPress table prefix:

- `{prefix}wmqt_queue`
- `{prefix}wmqt_logs`
- `{prefix}wmqt_send_windows`

The installer checks `wmqt_db_version` on admin and WP-Cron requests so a ZIP upgrade can create the send-window table without reactivation. Worker runs prune old send-window rows after 48 hours and apply the configured log and queue retention. Deactivation clears the scheduled worker hook and keeps stored data. In `v0.5.0`, uninstall removes the settings and database version options and drops the queue and log tables. The send-window table and any remaining worker lock option are left behind.

## Upload Package

The repository includes an upload-ready ZIP:

```text
monte-mail-queue-throttle.zip
```

Upload that file directly through the WordPress plugin installer.

## Development Checks

Run these checks from the repository root with PHP and unzip installed.

```sh
php tests/run.php
git ls-files -z -- '*.php' | xargs -0 -n1 php -l
unzip -t monte-mail-queue-throttle.zip
unzip -l monte-mail-queue-throttle.zip
```

The PHP harness uses WordPress stubs. Keep the upload ZIP rooted at `monte-mail-queue-throttle/` with the plugin entry point, `includes/`, `assets/`, `uninstall.php`, `README.md`, and `LICENSE`. The ZIP is a release snapshot and its README reflects the release it was built from. See the [project status](docs/PROJECT_STATUS.md) for recorded results and integration checks still to run.

## Requirements

- WordPress 5.8 or newer.
- PHP 7.1 or newer.
- A working WordPress mail transport or a configured Azure Communication Services Email resource.
- WP-Cron or an external cron runner.

## Author

Created by [Andre Essing](https://www.linkedin.com/in/aessing/).
