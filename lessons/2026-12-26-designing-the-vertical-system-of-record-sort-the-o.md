# Designing the Vertical System of Record: Sort the Old Workflow Into Three Bins

Source: connector slug `ecosystem-designing-the-vertical-sor` ("Designing the Vertical System of Record from First Principles", corpus generation 85). I read the first window of the page, from the intro through "Ayesha sorts her aunt's checklist". That covers the sections on why the old workflow is the wrong blueprint, first principles, starting from the outcome, workflow archaeology, the three-bin sort, the source hierarchy, authority versus orientation, mapping decisions, rules/judgment/permissions, exceptions, reflexes, the thin slice and the failure modes. I did not read the templates, the two appendices (sales and general ledger), the poster, the flashcards or the page's own quiz. Everything below comes from what I read. The page says its examples use US laws and dollars and that the method is the same in any country.

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline with the `Source:` lines of the existing files in `lessons/`. `ecosystem-choosing-your-vertical` (12-25) is covered, and this page is the one its intro says comes next. None of the existing lessons covers `ecosystem-designing-the-vertical-sor`. This was a read-only run, so I did not change any learner record.

## What it is

Once you have chosen a vertical, the page asks what goes inside its System of Record (SoR). The tempting answer is to collect the profession's current workflows, make them searchable and call that a SoR. The page says this is wrong. Its method is **first-principles, legacy-informed redesign**: "Study the old work to find its truths. Then rebuild the work from those truths, for AI Workers."

The method has six moves:

1. **Start from the outcome.** Write the finished, correct result as an outcome contract. The contract's fields are outcome, trigger, inputs, evidence, acceptance criteria, main number and guardrails, forbidden actions, final authority and record.
2. **Workflow archaeology.** Study the old work through real cases. The page asks the expert for five files: a normal case, a difficult one, one that failed, one that needed escalation, and one where an experienced professional caught what a beginner missed.
3. **The three-bin sort.** Ask of every element of the old workflow, "why does this exist?"
   - **Bin 1: law and trust require it. Keep it.** Record these as **invariants**, meaning rules that stay true when the workflow, software and customer all change.
   - **Bin 2: human limits require it. Redesign it.** The purpose survives. It is rebuilt as Worker capability plus a checker.
   - **Bin 3: old technology required it. Delete it.** Examples are retyping between systems and status spreadsheets.
4. **Govern.** Give sources a hierarchy and a register. Separate rules, judgment and permissions. Design the exceptions first.
5. **Rebuild the reflexes.** A reflex is a complete procedure the Worker loads and follows as a whole. Write new ones from the outcome and the Bin 1 invariants.
6. **Build one thin slice and prove it.** One outcome, covered completely, then tested with real reviewers.

The page applies first principles unevenly across the SoR's three forms of knowledge:
- The **external corpus** is the given. It is faithfully served, never redesigned.
- The **reflexes** are derived from scratch.
- The **map** is redrawn around what the Worker needs to know exists.

## Why it works that way

The page says most of a profession's workflow is not the profession. It is accommodation for five limits: scarce human attention, information scattered across systems, software that could not understand the work, departmental handoffs, and managers who could not see how work was done. The page says these answer "human-only era" limits and are "None of that is accounting, or credit, or recruitment."

It ties this to the operating-layer argument. In a SaaS application the workflow UI exists only so a human can drive the capabilities by hand. When an agent operates them, "the workflow UI dies first." The same applies to a profession. The knowledge, evidence and judgment are the record, and the steps and screens around them are the workflow UI. The page says to "Carry the truths. Leave the museum."

The sort has one rule that makes it precise: **a control's purpose is Bin 1, and its mechanism is usually Bin 2.** In the page's example, "a manager reviews every transaction" exists because the old system could not tell normal transactions from unusual ones. The purpose, keeping risk controlled, stays. The mechanism, reviewing everything, is redesigned. Routine cases pass automated checks and the manager's attention goes to exceptions.

The page cites the market for support. It quotes PwC's US CEO on putting AI on top of an inefficient process, which gives "a more complicated process, and a very fast report on how bad the process always was." It also cites PwC's 2026 Global CEO Survey, in which 56% of CEOs reported no financial return from AI. I have not checked those external figures myself.

## What breaks without it

The page lists eight failure modes. The four most tied to this lesson are:

- **The AI-readable SOP.** The old procedure converted to Markdown. It is "the previous era, only faster." The cure is the three-bin sort.
- **First-principles theater.** Deleting Bin 1 because it looked like an old habit, then finding out in the customer's compliance meeting that it was the law. The cure: "when in doubt, Bin 1."
- **Rules hidden in prompts.** Controls that exist only as sentences in a system prompt, unversioned, untested and unenforced.
- **The happy-path demo.** One clean example, with no test for missing evidence or the wrong jurisdiction.

The other four are the document dump, technology first, authority before evidence, and the unmarked textbook.

## Worked example

This is the page's own example: Ayesha sorts the 41-item working-paper checklist her aunt's accounting firm has refined over twenty years.

1. **Outcome first.** She writes the outcome: produce a complete working paper that supports its conclusion under the applicable standards, links every material conclusion to sufficient evidence, lists unresolved exceptions, and is ready for reviewer approval.
2. **Archaeology.** She walks through five real files with her aunt. She asks, "what do you check that the checklist does not say?"
3. **Sort.**
   - "Photocopy supporting invoices into the file" is Bin 3 and is deleted. The Worker attaches sources digitally, with a hash.
   - "Tick and tie every balance to the ledger" is Bin 2. The purpose, completeness, becomes an invariant. The mechanism becomes an automated check with an exception report. The reviewer reads five exceptions instead of ticking four hundred lines.
   - "Junior prepares, senior reviews, manager reviews" is split by purpose. Review required by the standards or the firm's quality policy is Bin 1. Review that only caught arithmetic and missing references is Bin 2.
   - "Partner signs off on going-concern judgment" is Bin 1, untouched. The standards assign it to a named human, and clients buy that signature.
4. **Reflex.** The Worker confirms the period and standard, ties every balance, attaches every source and runs the checker. It then hands humans an exception report and a judgment file. Every sort decision is recorded, with its reason, in the SoR.

The page says the result is four hours cut to forty minutes, all spent on work only a human can sign. It adds that four hours is the aunt's number, not a baseline. The contract baseline must be the customer's own, measured later.

## Quiz

1. A firm's checklist says "Manager reviews every transaction." The page says this control exists because the old system could not separate normal from unusual transactions. How should it be sorted?
   - A. Delete it entirely, as old technology.
   - B. Keep both the purpose and the mechanism unchanged, because it is a control.
   - C. Keep the purpose as an invariant and redesign the mechanism so routine cases pass automated checks and the manager reviews exceptions.
   - D. Move it into the corpus as orientation.

2. Which element belongs in Bin 3, delete?
   - A. A partner's signature on a going-concern judgment.
   - B. Retyping figures from one system into another.
   - C. A tick-and-tie checklist that exists because tired humans miss items.
   - D. A retention period that might come from a regulator's rule.

3. According to the page, how should first principles be applied to the external corpus (law and standards)?
   - A. Rethink it from scratch, like the reflexes.
   - B. Serve it faithfully, kept complete, versioned and citable, and never redesign it.
   - C. Redraw it around departments.
   - D. Replace it with the expert's own summaries.

4. A builder converts the firm's old SOP to Markdown, loads it into a vector database and calls it a System of Record. Which failure mode is this closest to?
   - A. The AI-readable SOP.
   - B. First-principles theater.
   - C. Authority before evidence.
   - D. The happy-path demo.

## Answers

1. **C.** The purpose (risk stays controlled) is Bin 1. The mechanism (review everything) is a human-limits workaround, so Bin 2.
2. **B.** Re-keying exists because old systems could not talk to each other, which is Bin 3. A is Bin 1, C is Bin 2, and D is a case where the page says to keep it in Bin 1 until the sources and expert confirm otherwise.
3. **B.** The page calls the external corpus "the given". Faithful service is the discipline. Only the reflexes are derived from scratch.
4. **A.** The page defines the AI-readable SOP as the old procedure converted to Markdown, "the previous era, only faster". The cure is the three-bin sort. A related failure, the document dump, applies if there is also no hierarchy, owners or versions.
