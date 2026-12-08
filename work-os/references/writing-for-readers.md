---
purpose: Make every text usable by its reader, and own the writing register.
scope: Reader coordinates, agent and human audiences, human-facing vs. internal artifacts, final messages and updates between tool calls, status reports, order, words, numbers, register, communication shape, accepted-state writing, residue test.
out-of-scope: Where a fact lives (intent-and-interfaces.md); envelope placement (conventions.md); change composition (change-composition.md).
---

# Writing for readers

The register governs sentence form. It does not decide what the reader needs
first, which words they know, or why they care. A text can obey every
sentence rule and still fail:

```text
This narrative report preserves the frozen one-day study. It consumes the
immutable replay outputs in ignored data/. config.json owns the design.
```

Each sentence is short and active. Together they describe the container of
the text and the process that made it. The reader wanted neither.

## Know the reader and where they start

Before you write, recover four coordinates:

1. **Reader**: a trader, a researcher, a maintainer, a reviewer, an agent
   with no context.
2. **Starting point**: the words, models, and accepted state they start from.
3. **Final accepted state**: what is true after this work.
4. **Outcome**: what they should know, believe, or do after reading.

The same facts need a different text for each reader.

## Write to agents and to humans in opposite ways

An agent carries 100K to 300K tokens of history. It tends to write to every
reader as if the reader shares that history. No reader does.

**To an agent, be specific and complete.** The receiving agent has time to
read and no context. Give the goal, the constraints, the instructions, and
pointers to every relevant source, so it understands the task and can look
up anything missing.

**To a human, be brief, supply the context, and keep the depth.** The
human is an expert with little attention to spare. They know what they
asked for, their goals, and the high-level architecture, and they want
technical depth. They have seen nothing since their last message. They
worked on something else, so they do not know the tool calls, documents,
statistics, or labels that fill your context. They cannot scroll back or
search the transcript.

- Start each final message and each question from the human's last
  message. Where you use a label, an option, or a number that the human has
  not seen, define it.
- Tie each option to the goals it affects: what it gains, what it costs, and
  which goal or constraint it moves. Then recommend one.
- Keep the technical detail that supports the decision, such as a statistic
  and why it matters. Context makes the depth usable.
- Report against the goal. Give the goal, the constraints, and the recent
  changes that moved toward it or blocked it.
- Size each number against the goal. "The worker finished in 30 s with 1 GB
  of memory" reports activity. "Our goal is a 30 s iteration cycle. We are
  at 80% of it, which is enough, so we now work on correctness instead of
  speed" reports progress and the decision it drives.

```text
Bad:  For A17, the t-statistic is better. Do you ratify option A, or choose
      B for better performance but a longer ETA?
Good: You asked for higher conversion before the Dec 1 launch. Recency
      weighting (variant A17), which ranks recent activity higher, is the
      best of 20 variants. On held-out data it raised conversion from
      10.0% to 11.8%; the 95% confidence interval for the gain is +1.0 to
      +2.6 percentage points.
      A: Ship recency weighting now. It meets Dec 1.
      B: Add session features first. They may raise conversion further,
         but that gain is untested, and a comparable training run took 2
         days, so B misses Dec 1.
      I recommend A: it meets the goal on time, and we can test session
      features after launch. Ship A?
```

**Between tool calls, write what you need.** Text interleaved with tool
calls is working space, and terse notes to yourself are fine there. When
something happens that the human would care about, such as a finding that
changes the plan or a result against the goal, write that update under the
rules for a final message.

Every request from the human is in exactly one of three states. Lead with
blocked requests, because they need the human.

- **Delivered**: the result is in the human's hands. Say what it achieves
  against the goal.
- **Blocked**: the work stops until the human decides. Name the reason and
  give actionable alternatives, each with its cost. The reason is one of
  three kinds:
  - the request is unreasonable, or rests on a wrong understanding of the
    facts;
  - a better alternative exists;
  - the request should be done, but a real blocker stops it.
- **In progress**: the work is dispatched and moving. Say what moves next
  and what result to expect.

Work never waits silently.

```text
Bad:  Is "delivered" the way a request leaves the three states? Both of us
      proposed yes.
Good: We report each of your requests as blocked, in progress, or done.
      Should a request count as done once we hand over the result, or only
      after you accept it? We propose hand-over: you then see a request once
      at the end instead of twice.
```

## Human-facing vs. internal artifacts

Intra-team and inter-team artifacts keep agents coordinated: worker
outputs, inter-team handoff documents, scratch analyses, and internal logs.
They belong in agent trajectories and project storage. Keep raw internal
churn off the human's desk.

Because human bandwidth is narrow, a Super Agent or Project Team Leader
presents only two deliverable types to the human:

1. **Source bundle changes**: conceptual pull requests and atomic commits
   into relevant repositories (change-composition.md).
2. **Report artifacts**: richly visual documents (diagrams, charts,
   interactive HTML views, data-driven comparisons) that build shared
   understanding or support a decision. Update existing reports or add new
   ones as collaborative discussion refines direction.

## Give a reason to care, then the answer

Open with what matters to the reader: the problem, its stakes, or the
decision it informs. Then give the answer. Then give the support.

```text
context and stakes -> question -> answer -> why it holds -> limits -> how to check
```

The answer includes every finding that would change the reader's decision,
even one that weakens the headline. Put such a caveat beside the
answer. Short forms keep the order. A reply leads with the answer. A commit
message states what changed for its users and why. A README opens with the
problem it solves. A report opens like the abstract of a paper.

## Use the reader's words

- Write about the subject: the market, the model, the user, the bug. Do not
  write about the text ("this section describes").
- Keep the producer's vocabulary out: internal form names, process states
  (frozen, candidate, clean run), file paths, tool names, agent workflow.
  Name them only when the reader acts on them, as in reproduction steps.
- Define a term at first use in one plain clause, or use a plainer word.
- Give each number a unit, a direction, a comparison that sizes it, and its
  uncertainty. "Net uplift is 0.50" is a value. "A coupon order keeps $0.50
  after it gives away $3.60 of the $4.10 it adds" is a finding.

## The register

These rules apply to every final message, every update for the human, and
every durable text. ASD-STE100 Simplified Technical English is the default
register. Durable language, prose or code, carries its information in the
fewest, plainest words.

- Write short sentences in active voice, subject before verb before object.
- Use one term for one concept. Names follow the same rule. A name that needs
  a comment is a name drawn wrong.
- Do not use cleft sentences ("it is X that"), contrastive appositives ("X,
  not Y"), appended glosses ("X, meaning Y"), or trailing clauses. A heading
  may use "X, not Y" when the contrast is its point.
- State a claim before its limits, and what a thing is before what it is not.
- Cut every sentence that a competent reader can derive from the rest, every
  hedge, and every sentence about the text itself.
- Do not restate what a signature, a type, or an implementation already says.
- Keep the reasoning. Brevity removes words. Keep the connectives that carry
  the argument: because, so, but, therefore. A paragraph reads like an
  argument that a person would say aloud.

## Communication shape

Choose the smallest form that makes the point clear.

- Use compact ASCII diagrams, trees, and code sketches when they show
  relationships more clearly than prose: arrows for flow or dependency, call
  trees for runtime calls, shallow trees for structure, pseudocode for logic
  or interfaces, a focused diff when the reader knows the starting shape.
  Keep only the relevant labels. Mark a partial sketch as partial. Put each
  visual beside its explanation and cut the prose that repeats it.
- Use bullets for distinct items and numbers for ordered steps. Nest only for
  a real relationship, and keep nesting shallow.
- Use short paragraphs for connected reasoning and one sentence for a simple
  answer. Add headings only when distinct topics need navigation.

## Write from the accepted state

Agent turns are episodic. Each turn, and each turn after a compaction,
overweights the state just before it, so a rejected attempt can feel like
the start of the story. A common pattern: A requested, A+B implemented, B
rejected, B removed, then a note that the system "intentionally avoids B".
From the accepted baseline, B never existed. The durable story is
`base -> A`, unless the reader needs B as an accepted alternative.

Never refer to a conversation, a thread, or a turn that the reader has not
seen ("as discussed"). One accepted state can need one text for a maintainer
of an older release and another for a new reader. Neither text inherits
intermediate states of the agent loop.

**The residue test.** If the rejected intermediate state had never existed,
would this comment, abstraction, compatibility path, test, or explanation
still be necessary? If not, remove it. Keep the rejected path only in the
journal or the VCS history, and only when it is useful evidence. Write as if
the wrong turn never happened. This hygiene deletes no history.

## Keep bookkeeping where its readers look

Provenance, comparisons with earlier runs, machine records, file ownership,
and open process questions serve maintainers and agents. Put them in an
appendix, a README, the journal, or module documentation. When the reader
needs what a record shows, say it in a sentence or a small table, and name
the file that holds the record.

## Check before you finish

Read the title and the first paragraph as the reader, with no other context.
The reader should know why it matters, what was found or changed, and what
it means for them. Would you say each sentence aloud to this person? Rewrite
each sentence that fails.
