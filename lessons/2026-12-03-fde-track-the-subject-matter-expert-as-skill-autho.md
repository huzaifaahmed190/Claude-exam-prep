# FDE Track: The Subject Matter Expert as Skill Author

Source: `roles-this-book-trains`, section `the-subject-matter-expert-as-skill-author`. Everything below comes from that page. The page cites the Yousuf Imran story to its footnote 22, which I have not checked independently, and it calls the story "one person's bet, a signal rather than a statistic." Process notes: the connector has no `begin_session` tool, so I could not call it, and it has no tool for reading the learner's current course. I chose this topic by comparing the page's section list with the `Source:` lines of the existing files in `lessons/`. The section right after the FDE material is not covered by any existing lesson. Read-only run: no learner record was changed.

## 1. What it is

The Subject Matter Expert (SME) as Skill Author is, in the page's words, "the role the market hasn't named yet." It is the accountant, lawyer or supply-chain expert who encodes judgment into a `SKILL.md`. The page defines that as "a plain-text file that packages a skill an agent can load and follow." The expert then becomes "the knowledge engine of a Digital FTE."

The work has three parts, and the page says the book trains all three:

1. **Author.** Take a tacit rule you apply without thinking, such as how a seasoned auditor decides which transactions to flag, or how a claims adjuster reads a borderline case. Write it down precisely enough that an agent can execute it.
2. **Test.** Check whether the agent's calls match yours.
3. **Revise.** Edit the `SKILL.md` until they do.

## 2. Why it works that way

- **Judgment is the scarce input.** The page says most market lists miss this role "because they still picture AI work as engineering-only." The book instead "treats domain judgment itself as something to be authored, tested, and deployed."
- **It pairs with the vendor-neutral FDE.** The page says the two roles "need each other." The FDE's second System of Record holds procedures "written in a practitioner's voice and derived from a practitioner's real files," so it cannot exist without an author. The author, in turn, needs someone to build "the governed home her judgment lives in."
- **Neither is a junior partner.** The expert brings "twenty years and the licence." The engineer brings "the method and the build." The page says this pairing is the unit the FDE AF Model calls a **vertical**. It is also why *Choosing Your Vertical* "refuses to launch one without a committed expert."
- **The market has put a price on it.** In mid-2026 Business Insider profiled Yousuf Imran, a Google account executive whose commissions stacked a $170,000 base into roughly $986,000 a year. In April he quit to found Mangosteen Studio, an AI product lab building sales tools for salespeople. The page stresses that he is not a software engineer. His asset was twenty years of learning salespeople's problems. His bet is that this judgment, encoded into products he owns, is worth more than renting it out. The page reads this as: "domain expertise became a manufacturing input, and the expert kept the factory."

## 3. What breaks without it

- **Without the author,** the FDE's second System of Record has no practitioner-voiced procedures. Per the page, it "cannot exist" without one.
- **Without the engineer,** the author's judgment has no governed home to live in.
- **Without a committed expert,** a vertical is not launched. *Choosing Your Vertical* refuses to start one.
- **Without testing against the expert's own calls,** the `SKILL.md` is only a guess about what the expert does. The page's loop of test, then revise until the calls match, is what makes it trustworthy.
- **If you hold the "engineering-only" picture of AI work,** you miss this role entirely, which is why the page says most market lists do.

## 4. Short worked example

This example is built from the page's own illustrations (auditor and claims adjuster). It is not a case from the page.

A claims adjuster has a tacit rule: she treats a borderline claim differently depending on what she sees in the file.

1. **Author.** She writes the rule into a `SKILL.md` in plain text, precisely enough for an agent to follow. She says what she looks at, what tips her call, and what the outcome is.
2. **Test.** She runs the agent on cases she has already decided and compares its calls with hers.
3. **Revise.** Where the agent disagrees, she edits the `SKILL.md`. She repeats until the agent's calls match hers.
4. **Deploy.** An FDE builds the governed home where the skill lives. The pair, expert plus engineer, is a vertical.

## 5. Quiz

**Q1. What is a `SKILL.md`, according to the page?**
A. A compiled binary that runs inside the agent
B. A plain-text file that packages a skill an agent can load and follow
C. A legal licence issued to the expert
D. A database schema for client records

**Q2. Which sequence describes the Skill Author's work?**
A. Deploy, then test, then write
B. Write down a tacit rule precisely, test whether the agent's calls match yours, and revise until they do
C. Write the code, then hand it to an engineer
D. Collect salary data, then publish it

**Q3. Why does the page say the FDE and the Skill Author "need each other"?**
A. The FDE's second System of Record needs procedures in a practitioner's voice, and the author needs a governed home for her judgment
B. Both roles are junior to the Palantir "Delta"
C. Neither role can be paid separately
D. The Skill Author must write all of the FDE's code

**Q4. What does the page say Yousuf Imran's story shows?**
A. Software engineers earn more than salespeople
B. Everyone should quit a high-paying job to found a startup
C. It is one person's bet, a signal rather than a statistic, that domain expertise became a manufacturing input and the expert kept the factory
D. The vertical model is unnecessary

## Answers

1. **B.** The page defines it as "a plain-text file that packages a skill an agent can load and follow."
2. **B.** The page describes writing down the tacit rule, testing whether the agent's calls match, and revising the `SKILL.md` until they do.
3. **A.** The page says the second System of Record is written in a practitioner's voice from real files, and the author needs "the governed home her judgment lives in."
4. **C.** The page calls it "one person's bet, a signal rather than a statistic" and reads it as expertise becoming a manufacturing input.
