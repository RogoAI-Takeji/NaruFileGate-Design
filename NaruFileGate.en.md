# NaruFileGate Design and Build Guide

**Version 1.1 · 2026-11-23 · Windows · Python 3.12**

[日本語原文](NaruFileGate.md) · [README](README.md)

Use this guide to build an encrypted vault on your own PC with a coding assistant such as Codex or Claude Code. The repository provides a design and instructions. It does not distribute a finished application.

Double-check all numbers and configuration values yourself.

> **Build the first version for synthetic data only.** Keep real data out of the vault until you have completed verification, including the conditions in Section 10.

## 1. What to build

Build an encrypted file vault that runs entirely on your PC.

- Store content in a SQLCipher database. Anyone without the key should see only ciphertext.
- Keep a revision history for text edits so users can restore earlier versions.
- Route AI access through the temporary permissions broker in Section 6. Require human approval before saving a proposed edit.
- Make no external network connections. Never send vault contents to cloud AI services.

## 2. Technology choices

| Component | Specification |
| --- | --- |
| Language | Python 3.12 |
| GUI | PySide6 6.8.3 |
| Encrypted database | SQLCipher 4.19.0 with the Python binding `sqlcipher3==0.6.4` |
| Windows packaging | PyInstaller in one-directory mode. Avoid one-file packages that extract files at runtime. |
| Dependencies | Pin versions and record download sources and hashes. |

Keep the prototype small enough to test using SQLCipher's existing cryptographic features. Do not design your own cryptography. Explicitly prohibit the coding assistant from implementing unreviewed custom cryptographic protocols.

## 3. Architecture

```text
[GUI (PySide6)]
│  In-process calls (future process boundary)
[Broker issuing and validating temporary permissions]
│
[Vault module]
├─ SQLCipher database (nodes / revisions / meta)
├─ Encrypted backups (app/backups/)
└─ Vault files (app/data/)
```

The prototype runs in one process. Document the limitations of this arrangement. For production, run the key-holding component and the GUI in separate processes with different privileges. Authenticate interprocess communication (IPC).

## 4. Data model

- `nodes` stores the ID, parent ID, name, type (folder, note, image, etc.), current revision and trash status.
- `revisions` stores file content, type, creation time and the reason for each revision.
- `meta` stores the format version, a synthetic-data-only flag and the vault ID.

**Required checks when opening a vault**

- Check encrypted page integrity, database integrity and foreign key consistency.
- Reject cycles in the folder hierarchy, active items under deleted parents and references to revisions belonging to other files.

## 5. Security requirements

### Required

1. Require SQLCipher encryption and confirm that it is active with `cipher_status`.
2. Set `temp_store=MEMORY`, `synchronous=FULL`, `journal_mode=DELETE`, `foreign_keys=ON` and `secure_delete=ON` on the connection.
3. Disable SQLCipher internal logging, dynamic extension loading and SQL statement caching.
4. Acquire write access with `BEGIN IMMEDIATE` before writing. Validate move destinations, the scope of deletions and restore destinations within the same transaction.
5. Lock the vault after five minutes of inactivity in the application. On automatic lock, keep unsaved edits as an encrypted draft in revision history. Leave the current revision unchanged.
6. If edits are pending, offer **Save**, **Discard** and **Cancel** before navigating away, manually locking or exiting.
7. Encrypt backups with a separate password. Finalize each backup only after it passes integrity checks. Restore into a new vault.
8. Run all tests exclusively on synthetic data you generate yourself.

### Prohibited

1. Falling back to plaintext SQLite. If encryption fails, stop the operation.
2. Exporting plaintext, launching external editors or deleting source files after import.
3. Downloading anything over the network at application startup. Obtain dependencies during setup only.
4. Inventing or implementing custom cryptography.
5. Using real data before verification is complete.

### Known limitations of the prototype

- While the vault is unlocked, plaintext exists in the application process. The prototype cannot protect it against arbitrary code running on the host or interaction with the screen.
- Data may remain in the page file, GPU memory, crash dumps or similar locations.
- Only the in-app timer is implemented. Immediate locking in response to Windows session locking or hibernation is still pending.

## 6. Temporary permissions and the broker

Give the local language model a temporary permission. Keep the vault key out of its reach.

Bind each permission to all of the following fields.

| Field | Scope |
| --- | --- |
| File ID | One target file |
| Base revision ID | The revision from which the proposal starts |
| Job ID | The job requesting access |
| Allowed operation | Distinguish reading from submitting a proposed edit |
| Expiration | Two minutes after issue |

### Rules

- Show the original, the proposal and a diff. Do not write the proposal to the database until a person approves it.
- Reject approval if the permission has expired or been revoked, the vault has locked or the base revision has changed.
- A permission is single-use once approved.
- Test rejection of access to other files, forged tokens, tokens from another job and writes under read-only permissions.
- Limit proposal size. Example limits are 128 KiB and 2,000 lines.

This prototype tests permission logic within one process. Arbitrary code in that process can bypass the checks. A real local AI integration also requires a separate OS privilege boundary.

## 7. Minimum user interface

| Pane | Purpose |
| --- | --- |
| Left | Folder tree |
| Center | List sortable by name, type, size and date/time |
| Right | Editor |

Support creating, renaming, moving, copying, searching, moving to trash, restoring, browsing revision history, locking with `Ctrl+L` and saving with `Ctrl+S`.

Disable standard copy, cut and paste actions inside the application. Explain that these controls do not prevent data leakage at the OS level.

## 8. Build in phases

- Place an instruction file (`AGENTS.md` or `CLAUDE.md`) in the working directory. Copy Sections 2 and 5 into it verbatim.
- Request one phase at a time. Keep each request small.
- Proceed only when the current phase meets its completion criteria and passes its tests.
- Manage the configuration files that enforce permissions separately from the instructions that ask the assistant to follow rules.

### Phase 0 — Set up the environment

> Create a Python 3.12 virtual environment. Pin PySide6 6.8.3 and sqlcipher3 0.6.4 in requirements.txt and install them. Show the version check output.

**Done when** the reported versions match the requested versions.

### Phase 1 — Create, unlock and lock a vault

> Build a minimal module to create a SQLCipher-encrypted database and support password-based unlocking and locking. Follow required items 1–4 and prohibited item 1 in Section 5. Show a test proving that ordinary SQLite cannot open the vault.

**Done when** a wrong password fails, ordinary SQLite cannot read the database and the plaintext marker appears in neither the database nor its journal.

### Phase 2 — Notes and revisions

> Use nodes and revisions to create text notes, save edits as new revisions and restore earlier versions from history.

**Done when** edits remain in history, earlier revisions can be restored and conflicting saves cannot silently overwrite another edit.

### Phase 3 — Folders, trash and backups

> Implement a folder hierarchy, moves, trash and recovery. Encrypt backups with a separate password and restore them into a new vault.

**Done when** the restored backup can be unlocked again and a backup that fails validation cannot be finalized.

### Phase 4 — GUI and automatic locking

> Build the three-pane GUI from Section 7. Add automatic locking after five minutes of inactivity, prompts for unsaved edits and draft protection during automatic locking.

**Done when** automatic locking preserves the draft without replacing the current revision and locking clears plaintext from the screen.

### Phase 5 — Proposed edits and the broker, with AI disconnected

> Implement the temporary permissions in Section 6. Build a demonstration that only proposes trimming trailing whitespace, with no AI connection. Keep the proposal out of the database until approval.

**Done when** tests demonstrate rejection after expiration, revocation, locking or a revision change, as well as rejection of reuse and access to an unrelated file.

### Phase 6 — Acceptance tests

Automate the tests in Section 9 and report the results for each item. Identify tests that require extensions and record optional checks separately.

### Phase 7 — Package the Windows executable

> Package the application in PyInstaller one-directory mode and provide a .cmd launcher. Run `--self-test` to check the encrypted database, wrong-password rejection, history, backup restoration, GUI rendering and locking. Confirm `passed=true`.

**Done when** the self-test passes and the distribution includes the entire application directory. The executable alone is insufficient.

### Phase 8 — Connect a local language model (extension)

> Connect a model running entirely on this PC through Ollama, using the temporary permissions from Phase 5. Have it propose an edit to one file. Show the diff, request human approval and save the approved edit as a new revision. Do not connect any AI service that sends data off the machine.

**Done when** the model's proposal stays out of the database until approval, becomes a new revision after approval and survives locking and unlocking.

### Phase 9 — Integrate ComfyUI (advanced)

> Generate one image in the designated ComfyUI environment. Collect the image, prompt, workflow, history and logs into the vault. Decrypt the collected files, compare them with the originals and clean up the dedicated workspace.

**Done when** all collected files decrypt correctly, match the original outputs and pass the same comparison after reopening the vault.

## 9. Acceptance tests

Each check pairs an action with an expected result. Use only synthetic data. If any applicable test fails, treat that area as unfinished and fix it before moving on.

### 9.1 Encryption and locking

- [ ] A1 Open the vault database with an ordinary SQLite tool. It cannot read the contents as plaintext.
- [ ] A2 Try an incorrect password. The vault refuses to unlock.
- [ ] A3 Save a note containing a distinctive synthetic plaintext marker. Search the database file and journal. Neither contains the marker.
- [ ] A4 Modify part of a disposable test database and try to open it. The application detects tampering and refuses to open it.
- [ ] A5 Lock the vault. Plaintext disappears from the screen. Unlock it again and confirm that the original content is readable.
- [ ] A6 Leave an edit unsaved and wait five minutes without interacting. The vault locks automatically, keeps an encrypted draft and leaves the current revision unchanged.

### 9.2 Revisions and recovery

- [ ] B1 Edit and save a note. A new revision appears and the previous one opens from history.
- [ ] B2 Restore an earlier revision. The content matches that revision.
- [ ] B3 Save the same note concurrently from two places. The later save cannot silently overwrite the other change.
- [ ] B4 Move a note to trash and restore it with its folder. The original hierarchy returns. Do not implement permanent deletion.

### 9.3 Backups

- [ ] C1 Create an encrypted backup and restore it into a new vault. Unlock it with the backup password and verify that its contents match.
- [ ] C2 Attempt to restore a deliberately damaged test backup. Integrity checks stop the operation before it is finalized.

### 9.4 Temporary permissions and the broker

- [ ] D1 Attempt approval after the two-minute permission expires. The broker refuses.
- [ ] D2 Attempt approval with a revoked permission. The broker refuses.
- [ ] D3 Attempt approval after locking the vault. The broker refuses.
- [ ] D4 Change the base revision after issuing permission, then attempt approval. The broker refuses.
- [ ] D5 Reuse a permission that has already been approved. The broker refuses.
- [ ] D6 Try to write to a file outside the permission's scope. The broker refuses.
- [ ] D7 Try writing with a forged token, a token for another job and a read-only permission. All three attempts fail.
- [ ] D8 Inspect the database before approval. The proposed edit has not been written.

### 9.5 Local language model integration (if Phase 8 is implemented)

- [ ] E1 Select one text file in the vault and issue a temporary permission. A real local model running through Ollama or a similar runtime proposes an edit.
- [ ] E2 Review the diff and reject it. The database remains unchanged.
- [ ] E3 Approve a proposal. The vault saves it as a new revision.
- [ ] E4 Lock and unlock the vault. The approved revision remains intact.
- [ ] E5 Check the destinations used during the integration in your own environment. All connections stay local and no content goes to external AI or cloud services.

### 9.6 ComfyUI and external work (if Phase 9 is implemented)

- [ ] F1 Use a fictional prompt to generate one image. Confirm that an image is produced.
- [ ] F2 Collect the generated image, prompt, workflow, history and logs. Verify that the entire set is in the vault.
- [ ] F3 Decrypt and open the files from the vault. They match the original outputs.
- [ ] F4 Clean up the dedicated workspace, reopen the vault and compare again. No plaintext remains in the workspace and the files still match.

### 9.7 Outstanding checks (optional advanced tests)

These checks are optional for the prototype. The author has yet to verify the complete cycle. Record any advanced results separately. Section 10 still applies before real data can be used.

- [ ] G1 Record one complete cycle of stopping cloud AI agents, processing data with the local model, locking the vault and restarting cloud AI agents.
- [ ] G2 Document exactly what the stop check covers. The current approach relies mainly on detecting candidate processes and asking the user to confirm. It does not track copies outside the designated folder or monitor every process's network traffic.
- [ ] G3 Check for residual data across the OS, observe network activity and test screen isolation.

## 10. Conditions for using real data

Keep the vault in synthetic-data-only mode until every item below is complete.

- [ ] Confine AI agents that send data externally to a virtual machine. Block all routes that could bypass isolation and reach the host. Verify the controls through measurement.
- [ ] Separate the privileges of the key-holding service and the GUI. Authenticate IPC.
- [ ] Enforce and revoke local AI permissions per file. Block outbound traffic from the local AI and its child processes.
- [ ] Respond immediately to Windows session locking, hibernation and resume events.
- [ ] Evaluate exposure through the page file, dumps, temporary files, screen capture and UI Automation.
- [ ] Establish procedures for password changes, recovery information and retaining multiple backup generations.
- [ ] Before distribution, include required licenses, verify dependency hashes, confirm the sources of binaries and sign the build.

## 11. Sample instructions for a coding assistant

```text
# Project rules
- Use only existing SQLCipher cryptographic features. Never implement custom cryptography.
- Never fall back to plaintext SQLite. Fail the operation if encryption fails.
- Do not communicate over the network or download anything at startup.
- Generate synthetic data for tests. Never read real user files.
- Implement one phase per request. Show the test results for its completion criteria.
- Never weaken or delete existing tests to make the suite pass.
```

## 12. The author's verification record

These results come from saved records for the author's implementation. They describe what the author verified in that environment. Results may differ on other systems.

**On 2026-11-23 the author reviewed existing records. No hardware tests were rerun that day.**

### Recorded results

- **Encrypted vault.** The implementation supports importing, editing, revision history, saving, locking and unlocking. Vault migration can pause and resume. All 249 regression tests passed. The packaged executable passed its self-test and launched successfully.
- **Local language model.** The author selected one text file in the vault. A real model running through Ollama proposed an edit. A person approved the diff, the vault saved a new revision and the lock and unlock cycle succeeded.
- **ComfyUI.** The author generated an image from a fictional prompt in a specific Qwen Image environment. The vault collected 12 files, including the image, prompt, workflow, history and logs. Decrypted contents matched the originals. The author cleaned up the dedicated workspace, reopened the vault and repeated the comparison successfully. The development records mark the standard build for this configuration as complete.
- **External tool demonstration.** A GUI test with synthetic data covered restoring selected assets to a dedicated folder, collecting the results, checking for remaining plaintext and locking the vault. This was a separate demonstration. The standard executable does not include it.

### Still unverified

- The full cycle in Section 9.7, in which cloud AI agents stop, a local model operates ComfyUI, the vault locks and cloud AI agents restart.
- The full scope of cloud AI shutdown. The current check relies mainly on detecting candidate processes and user confirmation. It cannot account for copies outside the designated folder or the network activity of every process.

This guide adapts the author's NaruFileGate design from the video *AI Agent Security Measures — Advanced Edition* so viewers can reproduce the project in their own environments.

The guide offers no guarantee that a resulting application will be secure. You are responsible for reproducing and verifying your build. Begin with synthetic data.
