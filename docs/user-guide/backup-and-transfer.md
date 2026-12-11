# Backup & Transfer

Back up a local Elnox installation before moving it or making changes to its storage. This guide covers local backups, not migration to a hosted account.

## Back up

Use **Settings → Backup & Transfer** where available, or save an archive from the CLI:

```bash
elnox backup -o my-agent.zip
```

Treat the archive as sensitive. It may contain conversation history, memory, settings, and authentication material. Keep it somewhere private, restrict access, and do not upload it to a public issue. For sharing a profile rather than backing up the whole Elnox home, see [Sharing an agent](profiles.md#sharing-a-profile). Inspect what you share even if an export is intended to exclude credentials.

## Before restoring

Keep the original archive. Stop the relevant Elnox processes before modifying a profile’s active SQLite store. If you are recovering conversations from a damaged database rather than restoring the whole home, start with the read-only inspection in [Session storage recovery](session-storage-recovery.md).
