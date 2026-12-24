# The One Law of the FDE AF Model: Repeated Work Moves Down

Source: connector slug `ecosystem-fde-af-model` ("The Forward Deployed Engineer Agent Factory Model", corpus generation 85), sections `where-this-model-comes-from` (the Palantir part), `the-one-law-of-the-model-repeated-work-moves-down` and `the-base-must-be-agent-readable`. Everything below comes from that page.

Process notes: the connector has no `begin_session` tool, so I could not call it. It also has no tool for reading the learner's current course. I chose this topic by comparing the connector's outline with the `Source:` lines of the existing files in `lessons/`. None of them covers `ecosystem-fde-af-model`. This was a read-only run, so I did not change any learner record.

## What it is

The FDE AF Model has five layers, from Layer 0 (the foundation machinery) up to Layer 4 (one customer's deployed instance). The page gives it **one law, and says it is not optional**:

> **Anything that repeats at a layer must be evaluated for promotion into the layer below it.**

"Promotion" means moving a reusable capability into a lower, shared layer so more people can use it. The page gives three examples:

- A Layer 4 customization used by **three or more customers** becomes a candidate for the Layer 3 vertical.
- A Layer 3 component that is useful in **any profession** becomes a candidate for the Layer 2 library.
- An infrastructure pattern needed by many components becomes a candidate for Layer 1 or Layer 0.

Two details matter:

- **Repetition starts a review. It does not cause automatic promotion.** A capability moves down only if it meets all six conditions below.
  1. It contains no confidential customer data.
  2. It can be separated from one customer's unique process.
  3. It fits the platform strategy.
  4. It passes security and compliance review.
  5. It includes tests and agent evaluations.
  6. It has a named long-term owner.
- **Customers get three protections**, because they can fairly ask why work they paid for becomes part of a shared platform.
  - **Clean-room promotion:** only the general pattern moves down. The customer's data and confidential ontology stay at Layer 4.
  - **Opt-in promotion:** the engagement contract must grant permission. Promotion rights are never assumed.
  - **Rewarded promotion:** the customer gets an incentive, such as lower ongoing fees.

Two companion rules apply the same idea at other boundaries:

- At Layer 2, a vertical does not customize the deployed generic products. It builds its own gateway from the shared components.
- At Layer 3, a customer does not get a separate fork of the domain builder. One versioned builder serves every company in the domain.

The page adds a requirement that goes with the law: **the base must be agent-readable**. It treats the AI agent as an important reader of the system, "not as an afterthought."

## Why it works that way

The page traces the law to Palantir. A company that sells one finished product finds it never quite fits any customer. A company that builds custom software for each customer ends up maintaining hundreds of separate systems. Palantir's third way was one core platform, plus Forward Deployed Engineers who fit it to each customer. The step that matters most is that when many customers need the same improvement, Palantir adds it to the shared platform. The page compares this to turning a gravel road into a paved highway: each project improves the path for the next one.

The page quotes Kevin Bai, who led FDE engagements at Palantir and was Rippling's first FDE hire. His line is that the engineers **never write software from scratch**. A set of shared primitives already exists, and the engineer assembles them for one customer. The promotion law is what keeps that true over time.

The law also creates a **return path**. Safe, reusable lessons move down into the shared foundation. Versioned improvements then flow back up to the products and customer deployments that can use them. The page says this loop is what separates a platform that gets stronger from a services business that repeatedly solves the same problem. Field work becomes paid delivery and also platform research and development.

Agent-readability follows from where the work happens. The page says prompt-based customization at Layer 4 can be fast and reliable only when the base clearly explains its content, rules and tools to the agent. It lists what the stack provides, and notes that none of it "comes free" with a code repository:

- **Versioned Markdown with stable identifiers.** The text is split the same way each time, so a citation still points to the right passage after an update.
- **MCP.** The agent gets defined tools to call instead of scraping a website, and tools with clear inputs and outputs can be tested.
- **Better Auth with JWKS verification at every boundary.** This confirms who is calling and whether they have permission, which makes the activity auditable.
- **The vector index and the governed corpus in the same Postgres system.** Retrieval follows the same version and approval status as the source, so an agent cannot retrieve a paragraph that governance has retired.

## What breaks without it

- **You become a dev shop.** Bai's warning on the page: if each engineer builds entirely from scratch, "you do not have an FDE function." It can be profitable, but "the maintenance cost will eventually eat the profit and loss statement, assuming the engineers have not resigned first."
- **Forks multiply.** If a customer gets its own fork of the domain builder, or a vertical customizes the deployed generic products, you get many separate versions that "must be maintained forever."
- **Promotion without the safeguards fails the customer.** Without clean-room, opt-in and rewarded promotion, customer data or confidential structure could leak into the shared layer, or the customer could resent paying for work that becomes everyone's.
- **A base that agents can't read forces guessing.** The page says code without clear context makes an agent assume things. A repository alone is "not enough," and a generic boilerplate lacks the versioning, tools, auth and retrieval governance listed above.

## Worked example

This example is mine, built from the page's rules. The page itself gives no case with numbers.

Suppose a graduate runs a Layer 4 engagement for an accounting firm. She writes a custom intake step for the firm's Workers. Over the next few months, three other firms in the same domain ask for nearly the same step.

1. **Trigger.** The step is used by three or more customers. By the page's rule, it becomes a candidate for the Layer 3 domain vertical. That starts a review. It does not move the step automatically.
2. **Check the contract.** Does the first firm's engagement contract grant promotion rights (opt-in)? If it doesn't, the step stays at Layer 4.
3. **Separate the pattern from the customer.** Strip out the firm's data and confidential ontology (clean-room). Confirm the step doesn't depend on that firm's unique process.
4. **Run the six conditions.** It needs a security and compliance review, tests and agent evaluations, a platform-strategy fit and a named long-term owner.
5. **Promote and reward.** The general step goes into the one versioned domain builder. The first firm receives an incentive such as lower ongoing fees.
6. **Return path.** The next versioned release of the builder carries the step back up to every customer in the domain, so nobody forks it.

## Quiz

**1. What does the model's one law say?**
- A. Every customer must receive a separate fork of the domain builder.
- B. Anything that repeats at a layer must be evaluated for promotion into the layer below it.
- C. Anything built at Layer 0 must be promoted upward to customers.
- D. A capability is automatically promoted once three customers use it.

**2. Which statement about the "three or more customers" example is correct?**
- A. Three customers trigger automatic promotion into Layer 3.
- B. Three customers make the capability a candidate for the Layer 3 vertical, and a review follows.
- C. Three customers means the capability must stay at Layer 4.
- D. Three customers means the capability moves up to a new Layer 5.

**3. Which of these is NOT one of the six conditions for promotion?**
- A. It has a named long-term owner.
- B. It includes tests and agent evaluations.
- C. It contains the customer's confidential ontology, so the platform can reuse it.
- D. It passes security and compliance review.

**4. According to the page, why is a code repository alone not enough as an agent-readable base?**
- A. Repositories cannot be written in Markdown.
- B. Code without clear context forces an agent to make assumptions, whereas a governed System of Record gives versioned, citable material reached through MCP.
- C. Agents can only read code that is hosted on Docusaurus.
- D. A repository cannot use Postgres.

## Answers

1. **B.** This is the law as the page states it. A is the opposite of the companion rule at Layer 3. C reverses the direction, since promotion moves down. D is wrong because repetition only starts a review.
2. **B.** The page says a Layer 4 customization used by three or more customers "becomes a candidate" for Layer 3, and that "repetition starts a review; it does not cause automatic promotion."
3. **C.** Confidential customer data and ontology must stay at Layer 4 (clean-room promotion). The first condition is that the capability contains no confidential customer data.
4. **B.** The page says code without clear context forces an agent to make assumptions. A governed System of Record provides versioned, citable material, MCP gives standard access to it, and pgvector helps find passages by meaning.
