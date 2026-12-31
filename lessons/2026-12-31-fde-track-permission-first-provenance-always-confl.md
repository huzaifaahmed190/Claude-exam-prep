# FDE Track: Permission First, Provenance Always, Conflict Kept Visible

Source: connector slug `ecosystem-system-of-context` ("The System of Context: Connecting the Records to Real Work"), sections `permission-comes-before-the-model`, `provenance-travels-with-every-item` and `conflict-is-a-result-not-a-retrieval-failure`. Everything below comes from those sections.

Process note: the connector has no `begin_session` tool, so I could not call it. It also has no learner-record lookup, so I did not confirm the learner's current course through it. I chose this topic because the existing `lessons/` files do not teach these three sections. The 2026-12-16 lesson covers only the page's "three questions" and "what may be indexed" sections. I made no calls that change the learner record.

## What it is

These three sections set out three rules for a System of Context. The page defines that layer as the one that connects a Worker to the sources it needs for a task.

1. **Permission comes before the model.** "Information a reader may not see must never enter the model context at all."
2. **Provenance travels with every item.** A useful answer shows "where the sentence came from, which version it belongs to, what it governs, and whether it was current when it was used."
3. **Conflict is a result, not a retrieval failure.** "When two sources disagree, do not blend them into a sentence that neither source said."

## Why it works that way

**Permission.** A document's access rules live in its home system. When the layer copies a document, it copies the rules too. It re-checks them at query time for the specific person or Worker asking. The page's phrase is "Permission is inherited, never invented."

The page separates three permission questions:
1. May this human see this source?
2. May this Worker see this source, for this task?
3. May this Worker perform the action that could follow?

Read, reason, recommend, prepare and execute are separate grants. For example, a recruiting Worker may read one narrow salary field to run an approved check. That does not let it change payroll.

The safe order is:
1. Resolve identity.
2. Resolve source permissions.
3. Filter eligible records.
4. Retrieve and rank.
5. Assemble the packet.
6. Resolve action permission separately at the tool boundary.

The unsafe order retrieves everything, sends it to the model, and asks the model not to mention the forbidden parts. The page's verdict is "A hidden passage inside the model context is not hidden."

The page also says this is a control question, not only a privacy one. It is careful about how. Read access alone is usually not a segregation-of-duties problem. Segregation of duties concerns combinations of ability, such as creating and also approving a journal entry. The real exposure is that access control underpins the rest of the control environment. If the layer hands a user content their entitlements never granted, the periodic access review certifies a picture that is not true. In the page's words, the layer "quietly invalidates the review that certifies all of them." The exact rule a given firm is held to is a question for the domain expert.

**Provenance.** Every material item in the packet carries at least these fields:

| Field | Why it matters |
| --- | --- |
| Source system | Identifies the owner of the information |
| Stable ID | Lets a reviewer retrieve the exact item again |
| Authority class | Law, standard, contract, policy, transaction, guidance, message or example |
| Scope | Which question, customer, jurisdiction and case it governs |
| Version and effective period | Stops retired rules from silently returning |
| Owner | Who is responsible for the content or record |
| Retrieved or synchronized at | How fresh the item was |
| Permission basis | Why this reader was allowed to receive it |
| Citation | Lets a human check the claim |

The page splits content into two classes:
- **Governed truth** comes from a System of Record or another authoritative instrument. It is citable.
- **Supporting context** is the customer's working material. It can be attributed as evidence of what was said, observed or done. It is never the rule that governs the conclusion.

The rule: "A Worker may read any permitted, task-relevant supporting context. It may never present supporting context as the rule that governs the answer."

**Conflict.** A search tool has no opinion about disagreement, and a professional system must have one. A conflict has exactly three outcomes:
- **Resolved by scope.** The sources answer different questions, and both are right about their own.
- **Resolved by authority.** One applicable source governs, and the hierarchy says which.
- **Unresolved.** The Worker escalates with the evidence already organized.

A good escalation names which sources conflict, what each one states, which authority test was applied, what remains open, and which named person can settle it. The page's summary: "A trustworthy System of Context does not make disagreement disappear. It makes disagreement reviewable."

## What breaks without it

- **No permission-first ordering.** The layer is "*helpful* about leaking." A junior asks a reasonable question and gets the compensation memo they were never allowed to open, ranked first with a friendly summary. Nobody attacked anything. The layer did its job against the wrong rules. The page notes that skipping this invariant "makes everything easier for about six weeks."
- **No provenance.** The packet is "a pile of text" instead of reviewable evidence. A summary that merges five sources into one smooth paragraph erases the difference between a signed contract, an approved policy and an informal message. The page says "Fluency is never worth that loss."
- **No conflict handling.** The Worker blends sources into "one fluent sentence no source actually said." It can also treat supporting context as the rule. For example, an old internal email says "we always capitalise these," and a Worker that follows it repeats an accounting error. The page says the same holds for "one repeated in a thousand indexed messages."

## Worked example

This example uses the page's two cases.

**Case A: capitalisation question.** A Worker is asked whether a cost should be capitalised.
1. The best-matching passage is a three-year-old internal email: "we always capitalise these."
2. The layer labels the email as *supporting context*, so the Worker may read and attribute it as evidence of past practice.
3. The layer routes the requirement to the applicable standard in the governed record. That standard is *governed truth*, and the Worker cites it with version and jurisdiction.
4. If the two disagree, the Worker flags the disagreement. It does not follow the email.

**Case B: contract revenue.** Four sources are relevant:
- a signed modification that adds an optional service;
- a project system showing work already started;
- a salesperson's chat saying the option is "just an extension";
- the Vertical SoR rule that a modification must be evaluated against the governing recognition criteria before it is combined with the existing contract.

The layer keeps all four apart and labels each with authority, scope, version and date. It treats the chat message as supporting context, not as contract. It shows what is still unresolved. If authority cannot settle the question, the Worker escalates and names who can.

Throughout, the order is permission first. A chat message in a channel the reader cannot open never appears, because permission was inherited.

## Quiz

**1. Which pipeline order does the page call safe?**
- A. Retrieve everything, send it to the model, instruct the model not to mention restricted material
- B. Resolve identity, resolve source permissions, filter eligible records, retrieve and rank, assemble the packet, then resolve action permission at the tool boundary
- C. Retrieve and rank, assemble the packet, then resolve identity
- D. Assemble the packet, then let the model decide what the reader may see

**2. According to the page, why is "a hidden passage inside the model context" a problem?**
- A. It slows retrieval down
- B. It is not actually hidden
- C. It makes the packet too large
- D. It removes the source labels

**3. A salesperson's chat message says the customer accepted. How may the Worker use it?**
- A. Cite it as proof of acceptance
- B. Cite it as the governing rule
- C. Read it as a clue, attributed as supporting context, never as proof
- D. Discard it without reading

**4. Two sources disagree and neither authority nor scope settles it. What should the layer do?**
- A. Blend them into one fluent summary
- B. Pick the most recent one silently
- C. Drop both from the packet
- D. Keep them apart, label each, and escalate with the evidence organized and a named person identified

## Answers

1. **B.** The page's safe order ends with action permission resolved separately at the tool boundary. Option A is the unsafe order.
2. **B.** "A hidden passage inside the model context is not hidden." Asking the model not to mention it does not remove it from the context.
3. **C.** The page says such a message is "a clue, never as proof of acceptance." Supporting context may be read and attributed. It is never the rule that governs the answer.
4. **D.** An unresolved conflict is escalated "with the conflicting evidence already organized." The page's line is "It makes disagreement reviewable."
