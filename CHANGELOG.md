# Changelog

## Fork — 2026-12-08

- Sign-in no longer throws a good login away when Claude is slow to exit. Closing used `taskkill /T` once per process with a 10 s timeout; with Claude 18.x's larger process tree the main process outlived it, restarted its network service and kept the cookie store locked, so the session check read no `sessionKey` and the fresh login was discarded. Processes are now terminated directly as one set (main, Chromium children, helpers under the slot), the flow waits until the cookie store is actually unlocked, and the session read retries for up to 30 s.
- The profile being signed in is also closed completely (including helpers running from its folder) and waited for before its login entries are swapped.

## Fork — 2026-11-23

- Give each Claude profile its own MCP login store (`<profile>/.claude-credentials`, via `CLAUDE_SECURESTORAGE_CONFIG_DIR`). All instances used to share `~/.claude/.credentials.json`, so MCP servers in a profile ended up signed in as the main account. Each profile needs one fresh sign-in per MCP server; the main instance keeps the existing store.

## Fork — 2026-11-12

- Re-signing an existing profile swaps only the login entries (`Network/`, `Local State`, sign-in keys of `config.json`) instead of deleting the profile, so Claude Code sessions and settings survive a re-login.
- Merge upstream v2.0.1 into the fork, keeping the auto-relaunch watcher.
- Claude 5.x tracks `Local\Claude-Data\<family>` by NTFS file ID and keeps using it even when empty, so the snapshot sign-in now swaps that folder's contents in place instead of renaming it. Older layouts still move by rename.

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
