# How I work with AI agents

I don't write most of the code in these repositories by hand. I direct agents that
do, and then I own the result.

That distinction is the whole job, and it's widely misunderstood in both
directions — some people hear it as "he types prompts" and dismiss it, others
hear it as "he's an AI engineer" and expect PyTorch. Neither is right.

## The honest description

**I run a small fleet of AI agents as if they were a team, and my contribution is
the part the model cannot do: deciding what is true, what is safe, and what
ships.**

Concretely, my loop is:

1. **Specify.** Turn a vague want into something checkable. "Make my calendar
   better" is not a spec. "A month grid, two visual states for documented versus
   projected dates, and an iCalendar feed with unique UIDs so a refresh doesn't
   duplicate" is.
2. **Constrain.** Decide what the agent is *not allowed* to do before it starts.
   Read-only where possible. Loopback-only model calls. No secrets in a prompt.
   No access to financial data from anything that can be published.
3. **Verify.** Never accept "done." Accept a test that fails when the thing
   breaks, a hash that matches, a status code, a packet, a screenshot.
4. **Own it.** If it ships wrong, my name is on it, not the model's.

## What I actually run

- A **primary coding agent** that builds and edits repositories, runs commands,
  and reports back — with me reviewing every claim against real output
- **Specialised agents** for voice (a phone receptionist), outreach, writing and
  social posting, each with its own service, credentials and blast radius
- **A local inference layer** — 19 models on owned GPUs — so that anything
  touching personal documents never crosses the network
- **Workflow automation** for the scheduled, boring parts

## The rules I hold agents to

These exist because I learned them the hard way, not because they're on a
compliance checklist.

**Give it a way to be wrong.** A model that can only return a plausible value
will return a plausible value. A schema with a `null` option lets it say "I don't
know" instead of inventing a number — and every one of those nulls is a fact I
then go and find in the source document.

**Distrust confident prose.** An agent will tell you a job posting says something
it doesn't, a payment is $453 when it's $59, or a service is "healthy" because the
unit is active. The correction has to come from a statement, a log line, or a
command — never from a summary.

**Least privilege, always.** Read-only wherever a write isn't needed. Credentials
generated on the target and referenced by path, never pasted into a conversation.
Locks, cameras and alarms are never exposed to a model — the convenience is not
worth the failure mode.

**Isolation is a feature.** The agents run on hardware I own. The public
repository is a one-way push target with no webhooks, no deploy keys, and no
workflow that can call back into my network. That was a design decision, and it
is verifiable: the audit checklist in this folder is how I check.

## What this role is called

Titles in this space are still settling. The ones that describe the work honestly:

- **AI enablement** — building tools and guardrails so other people can use AI
  safely, then scaling what works. This is the most accurate label for what I do
  and the closest match to roles now paying $160k–$190k remote.
- **AI operations / agent operations** — running agents in production: monitoring,
  cost control, failure handling.
- **Automation engineer** — accurate, undersells the AI part.
- **AI coordinator** — sounds administrative. Avoid it; it reads as meeting
  scheduling, not building.

I don't call myself an **AI engineer**, because that job means training and
evaluating models, and I don't do that. Knowing which label you can defend under
questioning is part of the skill.

## Why this is a real skill and not a shortcut

The failure modes are mine to catch, and they're subtle. In a single working
session on one project, an agent:

- reported a working install while silently using the wrong Python environment
- changed a data type from float to string in a way that would have broken every
  downstream calculation
- produced a confident analysis of a job posting that was a different job
- built a working feature and described its own verification as complete when
  nothing had been run

Every one of those was caught by checking output against a source of truth. That
checking *is* the work. The agent made each mistake fast, and it made ten other
things correctly that would have taken me a week.

**The leverage is real and the risk is real, and holding both of those at once is
the job.**
