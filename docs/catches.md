# Things I caught

Claims that looked right and were not, and the check that found them.

Every entry names how it was caught, because the method is the point. No amounts, names, addresses or identifiers appear here -- the full ledger is private, and the render refuses to publish anything a scrub scan flags.

## C-002 — A confident verdict on an entirely different job posting

**What it looked like:** The posting was an on-site role in another state requiring three years of production code, so it was a hard no.

**What was true:** The ID had been transposed by one digit when it was fetched, so the analysis covered a different posting than the one submitted.

**Caught by** ron — Re-sent the link; re-fetched the exact ID several times and compared titles and locations.

**Why it mattered:** The posting that was dismissed as impossible was the single best-fit role in the set.

`verification` `transcription`

## C-004 — A venv handoff that silently never fired

**What it looked like:** The script re-executed itself into the environment holding its dependencies.

**What was true:** It did not. Both environments were built on the same interpreter binary, so comparing realpaths said 'already there' and it kept running without the dependency.

**Caught by** agent — Ran it under the scheduler's interpreter and read the traceback; switched the guard to compare sys.prefix and added an import probe.

**Why it mattered:** The scheduled job would have failed on every single run.

`python` `venv` `scheduling`

## C-005 — A number silently changing type in a rewrite

**What it looked like:** The rewrite preserves the existing output contract.

**What was true:** It did not. An amount was serialised as text where the production record held a number, so the field's type changed without anything failing.

**Caught by** agent — Diffed a fresh run against an existing production record instead of trusting the stated contract.

**Why it mattered:** Every downstream arithmetic operation on that field would have broken.

`types` `regression` `contract`

## C-006 — Every bill flagged overdue when none were

**What it looked like:** All six accounts showed past-due dates.

**What was true:** None were. The source documents were a billing cycle old, so a date that had already passed was a previous cycle, not delinquency.

**Caught by** agent — Compared each statement date against today before drawing a conclusion from the due date.

`data-freshness` `labelling`

## C-007 — A pre-existing failure nearly blamed on my own change

**What it looked like:** A system maintenance unit was failing, immediately after an unrelated package install.

**What was true:** It had already been failing the day before. The cause was a duplicate log entry in a vendor config, entirely unrelated to the install.

**Caught by** agent — Read the unit's journal timestamps and compared against the install time before attributing anything.

**Why it mattered:** Would have led to 'rolling back' something that was never the problem.

`attribution` `incident`

## C-008 — My own scanner crying wolf on placeholders

**What it looked like:** Four real API credentials were committed to a public repository.

**What was true:** All four were placeholders. The pattern matched on length and prefix, and 'gsk_your_key_here' is 17 characters that begin with a real key's prefix.

**Caught by** agent — Printed masked lengths and prefixes instead of values, and read the strings before escalating.

**Why it mattered:** A correct-looking security alarm that would have caused an unnecessary key rotation and lost trust in the audit.

`security` `false-positive`

## C-009 — A private network identifier published for four months

**What it looked like:** The public repositories contained no sensitive identifiers, having been checked at the time of publishing.

**What was true:** A private overlay-network identifier appeared in a deployment config, a language module, and three published pages including two blog posts.

**Caught by** agent — Cloned every public repository fresh and grepped for network identifiers, then resolved each name through public DNS to see what was actually exposed.

**Why it mattered:** Also surfaced nine tracked bytecode files and a dead proxy config pointing at a host that no longer resolved.

`privacy` `audit`

## C-010 — The scrubber matched four-digit years

**What it looked like:** A public catch entry mentioning a year would be safely publishable.

**What was true:** The pattern \b\d{4,}\b matched '2026', so any entry naming a year was excluded from the public render.

**Caught by** agent — Wrote a test entry mentioning 2026, ran the render, and read the exclusion list.

**Why it mattered:** Seven real catches would have been silently dropped if any of them mentioned a year. Tightened to grouped-thousands (comma-separated) and kept the currency pattern.

`scrub` `false-positive` `security`

