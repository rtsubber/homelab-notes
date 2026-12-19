# Auditing your own public repos

Written after finding my own private network identifier sitting in a public
repository for four months.

Nothing was compromised. But the finding was real, and the reason it survived
was that I had never looked. This is the checklist I now run before publishing
anything, and periodically on everything already published.

## Step 1 — clone everything and look at it

Don't trust the web UI. Clone each public repo shallowly and scan the working
tree:

```bash
for r in $(gh repo list "$USER" --json name,visibility \
           -q '.[] | select(.visibility=="PUBLIC") | .name'); do
  git clone -q --depth 1 "https://github.com/$USER/$r.git" "$r"
done
```

## Step 2 — scan for real credentials, not key-shaped noise

The failure mode here is a scanner that cries wolf. `gsk_your_key_here` matches
"looks like a Groq key" and is not one. Match on shapes that **cannot** be
placeholders:

```python
STRICT = {
    "openai":     r"\bsk-proj-[A-Za-z0-9_\-]{40,}\b",
    "github":     r"\bgh[pousr]_[A-Za-z0-9]{36}\b",
    "aws":        r"\bAKIA[0-9A-Z]{16}\b",
    "private key":r"-----BEGIN [A-Z ]*PRIVATE KEY-----",
    "stripe live":r"\bsk_live_[A-Za-z0-9]{24,}\b",
    "twilio":     r"\bAC[0-9a-f]{32}\b",
}
```

If a hit is short or contains `your`, `example`, `change`, or `xxx` — it's a
placeholder. Read it before you panic, and say so when you were wrong.

## Step 3 — scan for the things that aren't credentials

This is the part most people skip. None of these are secrets, all of them are
information:

| Pattern | What it reveals |
|---|---|
| `<tailnet>.ts.net` | Your private overlay network's identifier, and by extension its naming scheme |
| `/home/<user>` | Your account name and that you run Linux |
| `192.168.x.x`, `10.x.x.x` | Your LAN layout |
| `100.64.0.0/10` addresses | Overlay-network peers |
| Absolute paths in `systemd` units | Directory structure and host layout |
| Committed `__pycache__` | Same, plus repo hygiene |

## Step 4 — check what a name actually resolves to

Do not conclude a hostname is private because it looks private. Ask public DNS:

```bash
dig +short @1.1.1.1 host.example.ts.net
```

If it returns an address, something is publishing it — a tunnel, a funnel, a
proxy. Find out which, and decide whether you meant to.

Then test what an unauthenticated caller gets:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://that-host/
curl -s -o /dev/null -w "%{http_code}\n" https://that-host/rest/login
```

200 on a login page plus 401 on the auth endpoint is a gatekept service. 200 on
an API endpoint is an incident.

## Step 5 — fix, and prefer placeholders over history rewriting

For a config file, replace the host with a clearly fake placeholder and document
what it should be. Rewriting git history to remove a hostname is usually worse
than the hostname — it breaks every clone and the value is in reflogs anyway for
a while.

```diff
-  "destination": "https://<private-host>/api/:path*"
+  "destination": "https://api.your-domain.example/api/:path*"
```

For a `.pyc` accidentally committed:

```bash
git rm -r --cached .
git add -A
```

## Step 6 — decide what shouldn't be public at all

Some things are better private than sanitised. In my case that was a project
involving camera traps: the code is unremarkable, but the project implies a
physical location. Sanitising it properly means inventing a fake property, and at
that point the repo demonstrates nothing true.

**Keep it private.** Not everything needs to be a portfolio piece.

## The uncomfortable part

The audit found more in the projects I'd published earliest and never revisited
than in the ones I built recently. Publish once and forget is how this happens.
Put the scan on a schedule.
