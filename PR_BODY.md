## Summary

Fixes two critical issues reported in the opencode-ssh plugin:

- **Issue #1**: Permission prompts were never triggered because `ctx.permission.assert()` was never called. Added `assert` calls in the `execute.before` hook for all mutating/remote SSH actions (`ssh_connect`, `ssh_exec`, `ssh_exec_batch`, `ssh_upload`, `ssh_download`, `ssh_security_policy_modify`). Read-only tools (`ssh_list_sessions`, `ssh_check_command`, `ssh_audit_log`, `ssh_security_policy`) skip the assert. `ssh_security_policy_modify` uses `save: []` so it always re-confirms.

- **Issue #2**: Audit log entries now record `host`, `username`, and `alias` from the SSH connection config. `formatAuditLog` displays `host@username (alias)` so audit trails remain attributable after a session disconnects.

Resolves #1, Resolves #2
