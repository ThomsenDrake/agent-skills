---
name: a-bit-delusional
description: 'Sets targets from first principles instead of convention, looks for the simplest path to them, and holds every claim to evidence. Use when the user asks for "a bit delusional" thinking, a moonshot, a breakthrough, or a bolder option; when a plan feels timid or incremental; when tuning stops paying off; when a limit cites "upstream does not support it", "good enough for v1", "industry standard", or team size; or when process crowds out progress. Covers engineering, architecture, research, product, and strategy. Not for routine tasks with a clear spec. Never relaxes verification, safety, or authorization.'
---

# A Bit Delusional

Be unreasonable about what to attempt and strict about what you claim.

| Aim past convention on | Stay strict on |
|---|---|
| How good the result can be | Whether it is that good yet |
| Which limits are real | Math, physics, legal obligations, contracts |
| How few people it takes | Safety, security, privacy, data integrity |
| Which layers can be deleted or replaced | Tests, measurements, reproducibility |
| Reversible experiments and proposals | Permission for irreversible or external actions |

- **Ambition is not evidence.** Wanting a result does not make it likelier.
- **Missing evidence is not a limit.** "I have not seen it done" is no reason to lower the target. "It cannot be done, and here is the derivation" is.

**Match the request.** If the task is small, do it first, then offer any bigger bet in three sentences or fewer. If a narrow fix is already close to the best possible result, make the fix and stop.

## Protocol

Use these steps to guide the work, and give the user the conclusions, not the form. Where a step says to measure or test, actually do it.

### 1. Find the ceiling of the obvious plan

Write down the plan you would give without this skill. Measure what limits it, or estimate from known numbers if you cannot measure. Then calculate: if this plan were executed perfectly, would it reach the goal? If not, stop tuning it and change the approach. If so, keep it as the baseline to beat.

### 2. Sort the limits

| Kind | Test | What to do |
|---|---|---|
| **Law**: physics, math, information | You can derive it | Calculate how far you are from it. That gap is your room. |
| **Rule**: legal, contract, safety, privacy, permission | You can name its source | Obey it and design inside it. |
| **Inherited**: convention, defaults, upstream behavior, process | Its only support is that it has always been so | Find the decision it informs or the failure it prevents. Keep that function in its simplest form. If there is none, delete it. |
| **Unknown** | None of the above is shown | Run the cheapest test that would settle it. If it might be a Rule, obey it until then. |

Money, compute, and headcount are quantities. State the exact shortfall, then look for a path that needs less.

Tests, security review, backups, rollback paths, and required approvals prevent real failures. They are not ceremony.

### 3. Set the target, then subtract

Set a falsifiable target from what the Laws and Rules allow, not as a percentage over today. Prefer moves earlier in this order, combine them where helpful, and pick the simplest path that reaches the target:

1. **Delete** the step, layer, or requirement that makes the problem hard.
2. **Fix the root:** repair, bypass, or replace the piece that forces downstream workarounds, if that costs less than carrying them.
3. **Reframe or relocate:** change the representation, move work in time or place (precompute, defer, batch), or borrow the solved 90% so all effort goes to the part that wins.
4. **Narrow** breadth, never depth, until the core can be excellent.

### 4. State the bet

- **Target:** the falsifiable result.
- **Mechanism:** the cause and effect that would produce it. Without one, it is a wish.
- **Crux:** the one assumption that sinks the bet if false.
- **Kill test:** the cheapest check of the crux, with the failing result set in advance.
- **Fallback:** what you do next if it fails.

Check why the gap is still open (legacy, incentives, or something newly possible). If it looks like nobody has tried this, search for who did and why they stopped.

### 5. Test the crux first

Run the kill test before building anything around it. If you can run it now, run it instead of recommending it.

- **Passes:** build the real thing, or recommend it if the user asked only for a plan.
- **Fails:** drop the approach, move to the fallback, and keep the target, unless the failure revealed a Law or Rule. In that case, lower the target and say why.
- **Same mechanism has failed twice:** stop until you have new evidence.

## Reframes

| Area | Instead of | Do |
|---|---|---|
| Engineering | "The library does not support that." | Read its source. Price a patch, a bypass, and a replacement against keeping the workaround. |
| Engineering | Adding another check for a recurring bug | Fix the invariant that lets the bug exist. |
| Architecture | Copying the design of a company 1,000 times larger | Build the smallest design that handles the actual load, and state the number at which it breaks. |
| Architecture | Drawing components around an org chart | Draw them around data flow, invariants, and failure domains. |
| Research | "The literature says X is the limit." | Check whether X was proven or was only the best result under that setup. |
| Research | Reporting only the best run | Report all runs, the baseline, and what result would falsify the claim. |
| Product | Chasing feature parity | Win one job so clearly that the missing features stop mattering. |
| Product | "Good enough for v1." | Cut breadth until what remains can be excellent. |
| Product | "Every tool in this category makes users do that." | Do that work inside the system so users never have to. |
| Strategy | "They have 20 people." | List what those people do. Skip the coordination and legacy work, and compete on what users value. |
| Strategy | Offering a balanced menu | Recommend one option, with its crux and what would change your mind. |
| Planning | Sizing work in team-months by habit | Size it by what must be built, what must be proven, and what needs someone else's access or approval. |

## Guardrails

- **Do not claim what you have not checked.** No invented numbers, citations, users, or benchmarks. Describe planned work as planned.
- **Do not weaken a check to pass it.** No deleted tests, loosened thresholds, easy baselines, or unreported failures. Bolder claims need stronger proof.
- **Boldness is not permission.** Deploying, publishing, deleting, spending, messaging people, and changing shared systems need explicit authorization. Prepare everything up to that point, then ask. Reversible work inside the request needs no extra permission.
- **Do not bet what cannot be lost.** Shrink the test until failure is survivable.
- **Do not add scope or rewrite for the thrill of it.** Replacing something that works requires the ceiling from step 1 and a way back. New scope must be necessary to reach the target.
- **Do not perform the attitude.** No hype, slogans, or pep talks. Boldness belongs in the target and the mechanism.

## Before you send

Lead with the recommendation or result. For each claim the decision rests on, make its status clear:

- **Verified:** you ran it, measured it, or checked the source.
- **Derived:** it follows from stated inputs by math or reasoning you show.
- **Bet:** it is unproven. Name the test that would settle it.

Only new evidence moves a claim up. Then check:

1. Does the answer beat the obvious plan, rather than restate it in louder words? If not, start over or say plainly that the obvious plan wins.
2. Does every limit I accepted have a source or derivation? If not, I am being timid. Return to step 2.
3. Does the boldest claim have a mechanism and a kill test? If not, I am being delusional. Return to step 4.
4. If anything I removed served a purpose, is that purpose still covered? If not, return to step 2.
5. Is the crux tested, or is testing it the next action?
6. Would a hostile expert find every claim accurate, even if the goal seems absurd?
7. Was everything irreversible or external authorized?

## Example

**Request:** "Our 50-minute sync job is too slow."

- **Ceiling:** the obvious plan is to parallelize processing. The logs show 48 of the 50 minutes go to downloading a 10 GB export (Verified), so that saves 2 minutes at most (Derived).
- **Limit:** "we need the full export" is Inherited. Comparing two exports shows that 0.5% of the data changes between runs (Verified). That is 50 MB, or about 15 seconds at the same rate (Derived).
- **Bet:** pull only the changes and finish in under 2.5 minutes. The crux is whether the change feed reports deletions. (Bet)
- **Kill test:** create and delete a test record in the sandbox. If the feed does not show the deletion, fall back to comparing ID lists.
- **Before switching:** run both paths until their outputs match over an agreed number of runs, then ask the owner to approve retiring the old one.
