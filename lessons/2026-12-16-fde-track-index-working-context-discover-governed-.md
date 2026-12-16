# FDE Track: Index Working Context, Discover Governed Knowledge, Query Current Truth Live

Source: connector slug `ecosystem-system-of-context` ("The System of Context: Connecting the Records to Real Work"), sections `the-three-questions-and-the-three-paths` and `what-may-be-indexed-and-what-must-be-asked`. Everything below comes from that page.

Process note: the connector has no `begin_session` tool, so I could not call it. It also has no learner-record lookup, so I did not confirm the learner's current course through it. I picked this topic because none of the existing `lessons/` files teach the System of Context page. I made no calls that change the learner record.

## 1. What it is

The System of Context is the connecting layer between a Worker and the sources it needs. The page says it "owns no business fact, no professional rule, and no authoritative record." It owns the machinery that "locates, filters, routes, and assembles" them.

A Worker doing professional work asks only three kinds of question, and each has its own route:

| The question | The source | The path | What comes back |
| --- | --- | --- | --- |
| What is the rule? | Vertical or Agent Factory System of Record | Retrieval over governed, authored pages | Governed truth, citable, with class, jurisdiction, version |
| What is the number? | The system that owns the number | A typed query over MCP | An exact current value, or an honest failure |
| What was said about this case? | The customer's applications | Retrieval over the ungoverned corpus | Supporting context: evidence, never the governing rule |

The page compresses the routing into one rule:

> **Index working context. Discover governed knowledge. Query current truth live.**

- **Working context** (shared drive, chat, email, prior working papers) is put in a permission-aware index. It is searchable and never authority.
- **Governed knowledge** can be synchronized into a discovery index, but "the record must confirm before the Worker relies on it".
- **Current state** (balances, transactions, reconciliation status, open items, approval state) is asked for live, every time.

## 2. Why it works that way

**Each kind of information has a different failure mode.**

- Working context is useful but was never governed. "Nobody assigned an owner. Nobody recorded a version. Nobody cleared a rights basis." So it enters as supporting context and stays that way.
- Governed knowledge is stable and authored, so indexing it helps. A student who cannot find the rule at all is worse off than one who finds a copy. But a copy is only a finding aid.
- Current state "was not authored, is not stable, and is exact". Its whole value is being current and precise, so an index can only hold a rough, ageing copy.

**Discovery and confirmation are different jobs.**

- Discovery asks "where might relevant information exist?" It optimises for recall, similarity, speed and reach. Its output is a pointer: *look here*.
- Confirmation asks "which source is officially applicable to this decision?" It checks domain, authority class, jurisdiction, version, effective date, applicability, approval status, permission and canonical identity. Its output is an answer: *this is what governs*.

The fixed sequence is: search discovers, the layer routes, the applicable record confirms, the Worker cites and reasons, the checkers validate, and governed tools act and record.

**The tie-breaker for borderline cases:**

> If a stale value could change the conclusion, the permission, a payment, a filing, or a customer action, fetch it live.

Format and length decide nothing here. Freshness risk decides everything. The same source can need both modes. A contract document is indexed so its clauses can be found, and the contract system is queried live to confirm the version found is still the active one.

**This keeps the one law intact.** The page's one law is "The System of Context carries authority. It never holds it." Treating every search hit as a pointer is how the layer honours that law.

## 3. What breaks without it

- **Chunking strips governance.** A Vertical SoR entry carries twelve controls: stable ID, domain, authority class, jurisdiction, version, effective date, approval status, applicability conditions, owner, superseded-by link, required checker and permission boundary. A generic indexing pipeline preserves only the sentence, for example "Revenue may be recognised when control transfers." The words survive and all twelve controls are gone. The Worker can no longer tell which standard governs, whether it applies, whether it is current, whether it applies in this country, whether it is authority or orientation, or which exceptions change the answer.
- **One unsorted vector pool becomes a shadow System of Record.** Put chat messages, an old contract draft, a sales rule, an accounting policy, a legal note and a historical example in a single vector database. Then:
  - a chat message can outrank a standard;
  - last year's policy can outrank this year's;
  - a sales rule can answer an accounting question;
  - one country's rule can be applied in another country.
- **Live numbers copied into an index go stale.** The Worker answers a balance question from a chunk that was true last Tuesday, and it sounds confident doing it.
- **Customer email is treated as law.** The page's example is a cost-capitalisation question. The best-matching passage is a three-year-old internal email saying "we always capitalise these". It is fluent, relevant and wrong as a basis. The correct route sends the requirement to the standard in the governed record, uses the email only as evidence of past practice, and flags the two if they disagree.

## 4. Worked example

This one is built from the page's own examples (the Henderson lease, the capitalisation email and the balance in account 1200). The page itself does not run this exact scenario.

A ledger Worker is reviewing the Henderson lease and has three needs:

1. **"Should this lease be a finance lease under the current standard?"** This is a *rule* question.
   - Path: retrieval over the governed pages. A discovery index may surface a synchronized copy.
   - The record then confirms jurisdiction, version and effective date.
   - The Worker cites the register row in the Vertical SoR, not the index copy.
2. **"What sits in account 1200 this morning?"** This is a *number* question.
   - Path: a typed query over MCP to the accounting system, which owns the number.
   - The answer is an exact current value with the time it was read, or an honest failure. It never comes from a chunk.
3. **"Why did this firm treat a similar lease the way it did in 2023?"** This is a *what was said* question.
   - Path: permission-aware search over the shared drive and email.
   - The result is supporting context. The Worker attributes it as evidence of past practice and never cites it as the requirement.

If sources 1 and 3 disagree, the disagreement is surfaced rather than blended. That is the page's separate "conflict is a result" rule.

## 5. Quiz

**Q1.** A Worker is asked for an account balance that could affect a payment. Which route does the page prescribe?

- A) Search the permission-aware index of recent emails
- B) Retrieve a synchronized copy from the discovery index
- C) Run a live typed query over MCP against the system that owns the number
- D) Ask the model, since frontier models are usually accurate

**Q2.** What is the difference between discovery and confirmation?

- A) Discovery outputs an answer, and confirmation outputs a pointer
- B) Discovery outputs a pointer (*look here*), and confirmation checks authority class, jurisdiction, version and effective date to say what governs
- C) Discovery applies only to live data, and confirmation applies only to email
- D) They are the same step done by different vendors

**Q3.** Why does generic chunking threaten governance?

- A) It makes the index too large to search
- B) It encrypts the text
- C) It preserves the sentence but drops controls such as authority class, version, jurisdiction and effective date, and nothing in the retrieved text signals their absence
- D) It converts live numbers into static ones

**Q4.** A three-year-old internal email says "we always capitalise these", and it is the best match for the Worker's query. How should the Worker use it?

- A) As the governing rule, because it is the most relevant passage
- B) Not at all, because customer email can never be read
- C) As supporting context that evidences past practice, with the requirement routed to the governed standard and any disagreement flagged
- D) Promote it straight into the Vertical System of Record

---

### Answers

1. **C.** Current state is asked for live every time. "If a stale value could change the conclusion, the permission, a payment, a filing, or a customer action, fetch it live."
2. **B.** Discovery's output is a pointer. Confirmation checks the listed attributes and says what governs.
3. **C.** The words survive and the controls are gone, so the Worker cannot tell what governs, whether it is current, or whether it applies.
4. **C.** Supporting context may be read and attributed as evidence of what was done. It is never the rule that governs the conclusion. Per the page, customer material is not promoted into the Vertical SoR by indexing. Promotion needs a pattern across three or more customers, de-identification, promotion review and rewriting by your expert.
