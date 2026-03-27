---
name: configure
description: Set up the XMPP channel -- save credentials and create initial access policy. Use when the user asks to configure XMPP, set up the channel, or wants to check channel status.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash(ls *)
  - Bash(mkdir *)
  - Bash(chmod *)
---

# /xmpp:configure -- XMPP Channel Setup

Writes XMPP credentials to `~/.claude/channels/xmpp/.env` and creates an
initial `access.json`. The server reads both files at boot.

Arguments passed: `$ARGUMENTS`

---

## Dispatch on arguments

### No args -- status and guidance

Read both state files and give the user a complete picture:

1. **Credentials** -- check `~/.claude/channels/xmpp/.env` for `XMPP_JID` and
   `XMPP_PASSWORD`. Show set/not-set; if set, show JID in full but mask
   password (`****`).

2. **Access** -- read `~/.claude/channels/xmpp/access.json` (missing file =
   defaults: `policy: "allowlist"`, empty allowlist). Show:
   - Policy and what it means in one line
   - Allowed JIDs: count and list
   - Delivery config: ackMessage, textChunkLimit, chunkMode

3. **What next** -- end with a concrete next step based on state:
   - No credentials -> *"Run `/xmpp:configure` and I'll walk you through setup."*
   - Credentials set, empty allowlist -> *"Add allowed JIDs with `/xmpp:access allow user@server`."*
   - Credentials set, allowlist populated -> *"Ready. Launch with `claude --channels /path/to/xmpp-channel`."*

### First-time setup (interactive, when no .env exists)

Walk through these steps:

1. **Ask for XMPP JID** -- the full bare JID (e.g. `dudeclaw@xmpp.jp`).
   Suggest known accounts if context is available.

2. **Ask for password** -- the XMPP account password.

3. **Ask for service URL** (optional) -- default is auto-derived from the JID
   domain part. Most servers work with auto-discovery. Only needed if the
   server uses a non-standard endpoint.

4. **Write credentials**:
   ```
   mkdir -p ~/.claude/channels/xmpp
   ```
   Write `~/.claude/channels/xmpp/.env`:
   ```
   XMPP_JID=dudeclaw@xmpp.jp
   XMPP_PASSWORD=secret
   ```
   If service was explicitly provided:
   ```
   XMPP_SERVICE=xmpp://custom.server:5222
   ```
   Then:
   ```
   chmod 600 ~/.claude/channels/xmpp/.env
   ```

5. **Ask who should be allowed** -- prompt for bare JIDs to add to the
   allowlist. Suggest `stoyan@yax.im` as the primary user.

6. **Write access.json**:
   ```json
   {
     "policy": "allowlist",
     "allowFrom": ["stoyan@yax.im"],
     "ackMessage": "",
     "textChunkLimit": 4000,
     "chunkMode": "newline"
   }
   ```

7. **Confirm and show launch command**:
   ```
   Ready. Launch Claude Code with:
     claude --channels /path/to/xmpp-channel
   ```

### `clear` -- remove credentials

Delete the `.env` file (or just the credential lines if other keys exist).

---

## Implementation notes

- The channels dir might not exist if the server hasn't run yet. Missing file
  = not configured, not an error.
- The server reads `.env` once at boot. Credential changes need a session
  restart. Say so after saving.
- `access.json` is re-read on every inbound message -- policy changes via
  `/xmpp:access` take effect immediately, no restart.
- The `.env` file MUST be chmod 600 -- it contains the XMPP password.
- The state directory should be chmod 700.
