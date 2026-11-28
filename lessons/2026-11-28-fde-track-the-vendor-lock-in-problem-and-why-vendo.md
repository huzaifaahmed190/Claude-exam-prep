# FDE Track: The Vendor Lock-In Problem, and Why Vendor-Neutral Matters

*Source: connector slug `roles-this-book-trains` (section: "The Forward Deployed Engineer (FDE): the vendor-neutral version the market can't find"). Everything below is taken from that page.*

## What it is

Every vendor that sends out Forward Deployed Engineers sends them out to build on **that vendor's own product**. The page lists the pattern:

- Every FDE at Palantir builds on Palantir's platform.
- Every FDE at OpenAI builds on OpenAI's models.
- Every FDE at Salesforce builds on Salesforce's tools.
- Every FDE at Cursor deploys Cursor's agents and builds on the Cursor SDK.

The page calls this the **vendor lock-in problem**. The engineer goes deep into the client's company, wires one vendor's product into everything, and leaves. The **vendor-neutral FDE** is the alternative. Their method is bound to no vendor. They carry the full pipeline (spec the intent, build the Worker, design the system, run it in production) into the client without tying the client to one platform.

## Why it works that way

For the vendor, lock-in is the point of the role. The page cites Andrew Ng in *The Batch*: clients struggle to find FDEs who are not tied to a single vendor, "because the whole point of the role, for the vendor, is to lock the client in."

The page gives two pieces of evidence that vendors themselves concede this:

- **AWS.** It promised clients would leave self-sufficient and able to keep building. In the same announcement it specified that the agentic systems they keep run inside their own AWS environment. The page's reading: "Self-sufficiency, on one vendor's cloud."
- **Microsoft.** Pressed on the comparison to Palantir, the executive running Frontier argued that Microsoft supports more models, more data connectors, and more integrations with open systems of record. The page's reading: a vendor measuring its own lock-in against a rival's and calling the looser cage the feature.

The page also names an economic tradeoff. A vendor's FDE is heavily subsidized, sometimes free, because the vendor earns the cost back through lock-in. A vendor-neutral FDE is paid for by the client or by an independent firm. The page frames this as the feature: the client buys optionality now instead of paying switching costs later.

The objection also reaches beyond AI labs and hyperscalers. The page describes PwC One, a platform shipped by a professional services firm. A PwC professional deployed into a client builds on it, and what the client keeps runs there. The page calls this "a new cage", with a consultancy in the vendor's seat.

## What breaks without it

Without vendor neutrality, the client is stuck with that vendor. The page's analogy is a plumber who only installs one brand of pipes. The plumbing works, "but you can never hire a different plumber without ripping out the walls." Switching later is painful and expensive.

A vendor-neutral engineer can switch stacks. In the page's words: "When a better model appears next quarter, or a cheaper runtime ships next year, you switch. The client keeps the freedom to choose, and you keep the discipline that works on any stack."

## Worked example

A client wants an agent that handles an internal workflow.

1. **Vendor FDE path.** The engineer arrives from a vendor and builds the agent on the vendor's SDK and runtime. It works. A year later a cheaper model or runtime ships, but the agent is wired into the vendor's tooling. Moving means ripping out the walls, which is the plumber problem.
2. **Vendor-neutral path.** The engineer arrives carrying the method: spec the intent, build the Worker, design the system, run it in production. They build the same agent without binding it to one platform. When the better option appears, they switch, and the client's discipline and spec carry over.

The client pays for the engineer in path 2, where path 1 is subsidized. That is the optionality-versus-switching-costs tradeoff.

**Scope note from the page.** The book trains the *technical core* of the vendor-neutral FDE. Client discovery, prioritization, ROI framing, and pushing back on unrealistic asks belong to the Certified Agentic AI Business Strategist track.

## Quiz

**1. According to the page, why is lock-in the point of the role from the vendor's side?**
- A) Vendors want engineers to learn their tools
- B) The vendor's FDE wires the vendor's product into the client's company, which makes switching painful
- C) Clients prefer a single vendor
- D) Vendors cannot afford to hire neutral engineers

**2. What does the page say about AWS's promise that clients would be self-sufficient?**
- A) It was false
- B) The systems clients keep building run inside their own AWS environment, so self-sufficiency stays on one vendor's cloud
- C) It required clients to leave AWS
- D) It applied only to Microsoft clients

**3. What is the page's reading of Microsoft's defense against the Palantir comparison?**
- A) Microsoft has no lock-in
- B) It proved Palantir's platform was superior
- C) A vendor measures its own lock-in against another's and calls the looser cage the feature
- D) It showed clients prefer Microsoft models

**4. What tradeoff does the page name for the vendor-neutral FDE versus the vendor's FDE?**
- A) Vendor FDEs are heavily subsidized, sometimes free, because the vendor recoups it in lock-in. Vendor-neutral FDEs are paid by the client or an independent firm, who buy optionality now instead of paying switching costs later.
- B) Vendor-neutral FDEs are cheaper but slower
- C) Vendor FDEs are better engineers
- D) There is no tradeoff

## Answers

1. **B**: the engineer wires one vendor's product into everything and leaves; switching is then painful and expensive.
2. **B**: the promise came with the specification that the agentic systems run inside the client's own AWS environment.
3. **C**: the page treats it as a concession of the objection from the vendor's own stage.
4. **A**: the page says the client is buying optionality now instead of paying switching costs later.
