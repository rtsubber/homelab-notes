# homelab-notes

Working notes from a real homelab: what I run, how I verify it, and the
procedures I reach for when something breaks.

This is not a build guide and it contains no topology. No hostnames, no
addresses, no ports, no network names. If you want the *thinking*, it's here.
If you want a map of my house, you'll have to ask.

## Why this exists

I moved from bedside clinical work toward systems work, and the gap was never
"can you learn a tool." It was whether you could be trusted with a system that
other people depend on. These notes are the evidence I could point at.

The four habits below are the whole point:

1. **[Backups you have restored from](docs/verified-backups.md)** — encryption,
   upload, download, decrypt, hash-compare. A backup you've never restored is a
   hope.
2. **[Packet captures when logs lie](docs/packet-capture.md)** — how to answer
   "it's slow" or "it connects but doesn't work" with evidence.
3. **[CI that can actually fail](docs/ci-that-can-fail.md)** — a test that
   passes no matter what is worse than no test.
4. **[Auditing your own public repos](docs/public-repo-audit.md)** — the
   checklist I run before publishing anything, written after finding my own
   network identifiers sitting in a public repository.

And the one that explains the rest:

**[How I work with AI agents](docs/working-with-agents.md)** — I don't write most
of the code here by hand. I direct agents that do, and then I own the result.
That document is the honest description of what that job actually is, what it is
called, and the failure modes I catch.

And the receipts:

**[Things I caught](docs/catches.md)** — claims that looked right and weren't, and
the specific check that found each one. Kept as a working ledger: every time
something gets caught before it causes harm, it goes in, with the method named.
The private ledger holds more than this file; this is the curated subset that
survives a scrub scan for amounts, names and identifiers.

## What's running

A single always-on host plus a second machine that never reboots for
maintenance.

- Containerised services for home automation, workflow automation, monitoring,
  and a local inference gateway (11 containers)
- Local language models on owned GPUs — served locally so document work never
  leaves the network
- ~30 systemd services for the pieces that don't belong in a container
- Private overlay networking, with exactly one deliberately published endpoint
- Encrypted nightly off-site backups with a verified restore

## Ground rules

- **Capability, never topology.** Describe what the system does. Never where it
  lives.
- **Real numbers or no numbers.** Every figure in these notes came from a command
  I ran, not an estimate.
- **Publish the thinking, not the keys.** Procedures are shareable. Addresses,
  identifiers and credentials are not.

## Licence

MIT — the prose and the scripts, not any system they describe.
