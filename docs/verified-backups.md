# Backups you have actually restored from

The failure mode this prevents is specific and common: a backup job that reports
success every night for a year and cannot produce a single readable file when
you need one.

Writing files is not the deliverable. **A successful restore is the deliverable.**

## The rule

A backup counts as working when, without human intervention, the job:

1. creates the archive
2. encrypts it
3. uploads it
4. **downloads it again from the remote**
5. decrypts it
6. compares a hash against the local original
7. reports failure loudly if any step disagrees

Steps 4 to 6 are the ones people skip. They're the only steps that test the
thing you actually care about.

## Shape of the script

```bash
set -euo pipefail

# 1-2. archive and encrypt in one pass. The key never leaves this host.
tar -C "$SOURCE" -cf - . \
  | age --encrypt --recipient "$(cat "$PUBKEY")" \
  > "$ARCHIVE"

# 3. push
rclone copy "$ARCHIVE" "$REMOTE:$DEST" --checksum

# 4. pull it back from the remote - not from the local copy
rclone copy "$REMOTE:$DEST/$NAME" "$TMPDIR" --checksum

# 5-6. decrypt and compare. Compare the plaintext, not the ciphertext:
#      a truncated upload can still decrypt to a shorter, valid-looking stream.
LOCAL_SHA=$(tar -C "$SOURCE" -cf - . | sha256sum | cut -d' ' -f1)
REMOTE_SHA=$(age --decrypt --identity "$KEY" "$TMPDIR/$NAME" | tar -xf - -O \
  | sha256sum | cut -d' ' -f1)

[ "$LOCAL_SHA" = "$REMOTE_SHA" ] || { echo "RESTORE VERIFICATION FAILED" >&2; exit 1; }
```

## Things that bit me

- **Comparing ciphertext instead of plaintext.** `age` output is deterministic
  given the same input, so comparing encrypted hashes feels like it works. It
  doesn't prove the archive extracts.
- **Assuming `rclone copy` verified the upload.** It compares size and, with
  `--checksum`, a hash — but only if the remote supports it. Re-downloading is
  the only check that doesn't depend on the remote telling the truth about
  itself.
- **Running the restore check only when writing.** Run it on the whole archive,
  including the oldest object. Old backups rot silently.
- **Letting the key live next to the archive.** An encrypted backup whose key
  sits in the same cloud bucket is a backup with extra steps.

## What I check monthly

- The newest archive restores
- The oldest retained archive restores
- The key file is present, readable only by its owner, and not in the backup
  itself
- The job's last exit code, not just its last log line
