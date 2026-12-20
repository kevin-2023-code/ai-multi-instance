# Changelog

[Release instructions](.github/signpath/SETUP.md#publish-a-windows-release)

## Unreleased

- Add a Windows setup script that finds or installs Git and Python, then puts AI Multi-Instance on the desktop with a shortcut.
- Attach the Windows installer to each GitHub release so the direct download stays current.
- Add Codex AFK for continuing a Desktop goal across signed-in accounts, with a quota budget and a stop control.
- Cycle compact, detailed, and hidden quota views in the menu. Show sign-in actions and allow refreshing one or all accounts.
- Verify goal resumption after switching Codex accounts and add a switch test with a clear result and activity log.
- Run automatic quota checks every five minutes while the manager has focus. Keep manual refresh available on demand.

## Fork — 2026-12-20

- Merge upstream v2.1.0 and the commits after it (Codex AFK with background rotation, inline quota controls, standalone Windows setup, Windows installer workflow, profile isolation and update recovery fixes) into the fork.
- Keep every fork behaviour on top of upstream's new process model: the auto-relaunch watcher (now logging to `data/watcher.log` and reading `auto_relaunch` from `data/state.json`), in-place swap of `Local\Claude-Data\<family>`, login-only re-sign, per-profile MCP login store, direct process termination with cookie-store wait, and the sign-in guard against a second tool window.
- The sign-in guard now blocks only launches of the app being signed in, so Codex launches and Codex AFK keep working during a Claude sign-in. Upstream's `claude_snapshot_lock` and the fork's `.signin.lock` both apply.
- `engine.launch_profile(name, exe, app=...)` and `engine.launch_default_slot(exe, app=...)` keep their fork signatures for external scripts; `running_instances(app)` now returns `(profiles, main_pids)` (a list, still truthy when main runs).

## Fork — 2026-12-08

- Sign-in no longer throws a good login away when Claude is slow to exit. Closing used `taskkill /T` once per process with a 10 s timeout; with Claude 18.x's larger process tree the main process outlived it, restarted its network service and kept the cookie store locked, so the session check read no `sessionKey` and the fresh login was discarded. Processes are now terminated directly as one set (main, Chromium children, helpers under the slot), the flow waits until the cookie store is actually unlocked, and the session read retries for up to 30 s.
- The profile being signed in is also closed completely (including helpers running from its folder) and waited for before its login entries are swapped.

## Fork — 2026-11-23

- Give each Claude profile its own MCP login store (`<profile>/.claude-credentials`, via `CLAUDE_SECURESTORAGE_CONFIG_DIR`). All instances used to share `~/.claude/.credentials.json`, so MCP servers in a profile ended up signed in as the main account. Each profile needs one fresh sign-in per MCP server; the main instance keeps the existing store.

## Fork — 2026-11-12

- Re-signing an existing profile swaps only the login entries (`Network/`, `Local State`, sign-in keys of `config.json`) instead of deleting the profile, so Claude Code sessions and settings survive a re-login.
- Merge upstream v2.0.1 into the fork, keeping the auto-relaunch watcher.
- Claude 5.x tracks `Local\Claude-Data\<family>` by NTFS file ID and keeps using it even when empty, so the snapshot sign-in now swaps that folder's contents in place instead of renaming it. Older layouts still move by rename.

## v2.1.0 — Shared history and live usage

<!-- source-only -->

- Add Shared history for Codex. Switch accounts in the main window while keeping local chats, or open separate windows in Isolated profiles. Confirm switches that close the current window.
- Add cancellable Codex browser sign-in and improve Claude sign-in recovery.
- Protect existing Claude data when more than one profile location is in use.
- Show remaining quotas in the menu and fetch current limits in Usage. Save the name or quota sort order across restarts.
- Improve desktop shortcuts, including a shortcut to the manager. Close instances in the background so the menu stays responsive.
- Check Git clones and GitHub ZIP downloads for changes to the program files. Offer fast-forward updates for clean clones of the official repository.
- Move profile manager settings and caches into `data/` and migrate existing files on startup.

## v2.0.1 — 2026-10-30

- Integrate #6: use Codex's bundled CLI to avoid package-identity startup errors. Thanks @nchiari.
- Integrate #9: find Claude's relocated data by its contents and restore backups to their original location. Thanks @gsuthrld01042026-commits.
- Isolate Claude's relocation target per profile, following the workaround confirmed in #7. Thanks @aszczu and @fichmand.
- Rediscover app executables after updates instead of crashing with WinError 2 (#8).
- Track profile names containing spaces correctly, including the top-level process when closing an instance.
- Follow data relocation during sign-in; support a first sign-in with no existing main data; recover correctly after cancellation or a failed restore.
- Reject invalid Windows profile names, report deletion and shortcut failures, and show launch errors in both entry points.
- Key usage caches by profile directory, avoid stale logins for signed-out profiles, and keep a corrupt account file from breaking the whole usage view.
- Share data-location checks with the diagnostic; handle cookie database paths containing `#` and release diagnostic SQLite handles promptly.
- Add Windows CI for Python 3.9 and 3.14, including builds of both executables. Fix Python 3.9 shortcut-launcher annotations.

Cowork VM startup and concurrent VMs remain unverified (#5). The full browser sign-in has not been tested with a new account; snapshot data moves and recovery are tested using temporary profiles.
