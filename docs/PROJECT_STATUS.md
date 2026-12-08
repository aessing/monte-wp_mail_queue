# Project Status

Reviewed on 2026-12-08 against `main` at `1d9e416`, the GitHub default branch.

## Current State

- Monte Mail Queue Throttle is a WordPress plugin. The `v0.4.0` release shipped queued `wp_mail()` replay, the admin views, and the upload ZIP. `v0.5.0` adds rolling minute and hour limits, configurable WP-Cron cadence, and optional Azure Communication Services Email REST delivery.
- PR #4 merged `codex/azure-hourly-throttle` (tip `8c2edc4`) into `main` at `db34ff5`. Tag `v0.5.0` points to `5f15e86`. The only later change at the reviewed baseline updates the checkout action in the label-sync workflow. `main` was the only branch in the local and live remote listings, so there is no known unmerged implementation branch.

## Decisions

- Keep Azure opt-in so installations can retain their existing WordPress transport. Configure verified sender domains manually so the plugin only needs ACS send credentials. Treat HTTP `202` as acceptance by the provider and verify mailbox delivery separately. See the [transport and settings guide](../README.md#azure-email).
- Count accepted sends per transport across WP-Cron runs to enforce rolling limits. Keep cadence configurable so the worker can match the site's cron runner. Claim one row at a time so stopping at a limit or deadline leaves the remaining rows queued. See the [worker defaults](../README.md#default-behavior) and [cron guidance](../README.md#godaddy-and-wp-cron).
- Restrict settings and test sends to `manage_options` because they expose provider configuration and can send mail. Keep operational views available to users with `edit_others_posts`. See the [admin screens](../README.md#admin-screens).

The [original queue design](superpowers/specs/2026-05-01-monte-mail-queue-design.md) and [implementation plan](superpowers/plans/2026-05-01-monte-mail-queue.md) describe the first release. The [Azure design](superpowers/specs/2026-06-26-azure-hourly-throttle-design.md) and [implementation plan](superpowers/plans/2026-06-26-azure-hourly-throttle.md) record the `v0.5.0` design. The code and README describe the shipped behavior.

## Verified Results

- The release record shows 29 passing PHP tests and a clean syntax check before PR #4. A fresh export of the reviewed `main` passed all 29 tests and linted all 21 tracked PHP files using PHP 8.5.13 via `@php-wasm/cli@3.1.68`. The WASM test run used `php-wasm-cli -d sys_temp_dir=. tests/run.php` to give the attachment test a writable temporary directory. Reproduce with the [local checks](../README.md#development-checks).
- The tracked ZIP passed integrity checks. All 17 runtime, asset, and license files in it match the reviewed tree. GitHub Actions contains the label-sync workflow. No PHP test run was available from Actions for the feature tip or reviewed `main`.
- The available `v0.5.0` discussion includes the delegated implementation and review reports. The searched archives returned no matching chats, and the earlier `v0.4.0` discussion and standalone delegate transcripts were unavailable. The chat inventory may be incomplete. Earlier milestones were reconstructed from Git and the checked-in design documents.

## Open Work

- A real WordPress/MySQL upgrade from `v0.4.0`, delivery to an inbox through ACS, and execution on the declared minimum PHP version still need verification.
- The `wp_mail()` test action can enter the queue in all-mail mode and remove its temporary attachment before the worker reads it. Confirm the intended test-mail behavior before changing this path. See the [settings notes](../README.md#settings) and [admin code](../includes/class-monte-mail-queue-admin.php).
- Uninstall leaves the send-window table and any persisted worker lock option. Verify cleanup on a disposable install before changing the [uninstall handler](../uninstall.php).

**Next step**

On staging, upgrade a `v0.4.0` install using the tracked ZIP and confirm the send-window table exists. Use low test limits and a controlled inbox to verify an ACS test message, a queued message, and the worker's stop and resume behavior. Record mailbox receipt and log evidence here before the next rollout.
