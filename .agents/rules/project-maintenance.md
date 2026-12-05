# Repository Maintenance & Documentation Rule

Always keep this workspace clean and well-documented:

1. **Auto-Save Documentation Every Session:**
   - Whenever you make code/config changes, complete a device test, or finish a build in this repository, update both `README.md` (status, notes, build instructions) and `docs/CHAT_BACKUP.md` (chronological commits, CI runs, verified device findings, and remaining work) before finishing.

2. **Keep Root Directory Clean:**
   - This repository is an Android/OrangeFox device tree (`device/nubia/NX789J`).
   - Place all notes, diagnostics, and session backups under `docs/`.
   - Never leave temporary files, build logs, screenshots, `*.Zone.Identifier` metadata, or stray `.mk`/`.bp` files in the repository root.

3. **Strict Privacy & Secret Hygiene:**
   - Never write, echo, or commit user PINs, passwords, raw cryptographic keys, salts, or Gatekeeper/Keystore blob signatures into `README.md`, `docs/`, or any tracked file. Always use placeholders such as `<PIN>`.
