# The Arvelom Manifesto

*Full edition · By the Arvelom founders · January 2027*

[Short edition](../README.md) · [The operating model](#compile-the-way-the-company-works) · [The Monday test](#the-monday-test) · [Three ways to test independence](#three-ways-to-test-independence) · [A test for the next buyer](#a-test-for-the-next-buyer)

## Can the buyer do it again?

Imagine asking a buyer why she accepted a supplier’s price increase without going back to the workshop director.

*The director said I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

One remembers a precedent. The other remembers an exception.

Give both of them a perfect record of the conversation. Their AI agents can retrieve every word. The workshop still has to decide whether the buyer can do it again.

A person directing a dozen agents does a thirteenth job. She decides what yesterday’s answers mean for tomorrow’s work. Spread that work across a hundred people and the person who remembers the exception may never meet the one who turns it into policy.

The buyer tells an assistant to accept small increases. Production treats the assistant’s reply as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

The problem can cross departments, too. A sales agent promises a customer delivery on Friday. A purchasing agent accepts a discount for delaying the parts until the following Monday. Letting the two agents read each other’s messages might expose the conflict. It would still leave open who can renegotiate the promise.

A company has to specify what turns a proposal into a commitment. In our example, a change that would put Friday at risk must wait until the people authorized to renegotiate have agreed on new terms with the customer. That protection holds only if purchasing actually has to use the checked route.

## Who owns the means of production?

A reasonable first move is to put decisions on a shared platform. The workshop settles the price rule once. Buyers see the same limit, production knows when to start and a new employee can pick up where the last one left off.

Ten years later, the platform changes its terms.

The director can export every purchase the workshop ever made. Can the workshop also take the rule that would stop the next unauthorized purchase? Can a new engineer run it against the disputed order, explain what happened and change it under the director’s authority?

**A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.**

A rule buried in a departing employee’s chat and a rule locked inside a vendor’s platform have something in common. The company depends on someone else’s continued presence to exercise its own judgment.

That is why we care about ownership. As software takes on more of the work of production, the power to change the terms on which it runs becomes economic power.

## Compile the way the company works

*Core concept by Arvelom’s founder*

**A company should be able to change its rules without replacing its AI, and replace its AI without rewriting its rules.**

We describe the organization in one formal, hierarchical model. Follow a goal down to a decision. Keeping a delivery promise constrains purchasing. At the step where a buyer accepts a quote, the model specifies which dates to compare and what the buyer and the agent may each do.

Can a revised order bypass approval? Arvelom formally verifies the routes in the model against declared limits of authority. From that same model the compiler deterministically generates process code, agent prompts and automated tests. Those tests check the resulting software.

![A process owner states a rule and an AI agent asks about exceptions. A formal model compiles into code, prompts and tests. People review past cases and approve changes. The history of decisions helps the owner revise the process even after the AI changes.](../assets/operating-model.svg)

**Keep the promise visible.** Sales records Friday on the order. Within that process, a shared data bus lets people, agents and code work from the same facts. Each application keeps a local history of the work done inside it. That includes agent sessions, decisions and conversations between people, between people and agents, and among agents.

**Change the AI.** Once a team has tested several models for a task, code can switch among them through a command-line interface or an API. One model might spot “delivery Monday” in a supplier’s footnote where another missed it. Neither has authority to move Friday.

**Learn from the difference.** If the agent missed the footnote, revise its prompt. If it flagged the delay but the buyer never saw the warning, revise the process. The team can keep the quote as a test. We plan to support fine-tuning local models on examples the team approves.

**Change the rule.** Which orders would the new rule have stopped? The team can backtest the revision in the compiler against sanitized past cases, inspect the differences and decide whether to adopt it.

The company chooses who hosts and maintains the application. We retain the compiler. Our own test of independence comes on the day the workshop wants to change a rule without us.

## What a company ought to keep

The buyer and director agree that the workshop needs an exact-price rule to protect the margin on fixed-price jobs. They record their reasoning, preserve a sanitized version of the disputed order and set out two tests.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and satisfy the other conditions. The order must go through.

A system that blocks everything would pass the first test.

The next buyer inherits the benefit of a mistake she never had to make. Intelligence becomes capital when that effort leaves the workshop more capable of acting on its own.

Like other productive assets, a rule can lose value. Suppose suppliers start making frequent small adjustments. Production waits for a fresh signature every time. The new buyer adds up what those delays cost and finds that the rule designed to protect the margin is now eating it away.

The rule and its reason have parted company. A successor who inherits both can tell which one to keep.

## Which work should disappear?

We would judge a change by its effect on the whole company. A manager might spend an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a customer promise. Give purchasing and production a shared revision and the hour can disappear. The minute is why we need the manager.

Replacing every person on the organization chart with an agent would have preserved the hour. The question for the director is how much of that remaining minute can be safely delegated.

## The Monday test

On Friday the director tells an AI agent what she wants to change.

*Starting Monday, buyers can accept a price increase if the order total stays within their spending limit.*

The agent asks one question.

*What about the orders already on your desk on Monday morning?*

*Those stay under the old rule. The new limit applies only to orders opened from Monday onward.*

The director writes down what should happen to two otherwise identical orders. The same price increase arrives on Monday. All other conditions are satisfied.

| Order | Revised quote received on Monday | Expected result |
| --- | --- | --- |
| Opened on Friday | Total within the new ceiling | Hold for approval. The signature covered the earlier price. |
| Opened on Monday after the change | Same revised total | The buyer may proceed under the new delegation. |

A second workshop might keep the exact-price rule because its margins are thinner. A third might extend the new discretion to every open order. The difference between those policies is a business decision.

In Arvelom two compiled versions can run side by side. Each order finishes on the version it started under. That fits the first workshop. Applying the rule to open orders would require a separate plan. If both versions draw on one budget, the workshop’s accounting system or another external service must enforce the shared limit.

Our ambition is for a thousand independent enterprises to use the same compiler and organize their businesses in a thousand different ways.

## A limit on what intelligence may change

In a [synthetic factory exercise](https://arvelom.com/watch/why-arvelom/?t=34), an agent had to move two of sixteen panels, A and B, to the back of a cutting queue. It wrote *A/B*. The factory software treated that as the name of a new panel.

There were now seventeen panels. The two that had to wait were still first.

Checking the count would have caught that error. We also tried sixteen entries with one panel doubled and another missing. The count passed. The panels were different widths. One could never fill the space left by the other.

Suppose the manager authorizes moving only A and B. An acceptable queue must contain exactly the original sixteen panels, each once, with nothing added. A and B must occupy the final two positions, in either order. The other fourteen must retain their relative order.

These conditions belong at the step where the application accepts the proposed queue. The last condition is a management decision. Leave it out and the agent can reschedule the other fourteen panels while satisfying both of the first two conditions.

The Monday test and the cutting queue ask the same question. **When we give someone the power to make a change, what must stay unchanged?** In the first workshop, protecting the old orders is part of implementing the new policy.

## Why compile a business process?

A good engineer can write a price check. Now imagine that a rejected order can be corrected and resubmitted. The ordinary release route calls the check. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

Suppose the specification includes both routes and requires approval of the current revision before release. Arvelom flags the resubmission path that can go straight to release. An informal route through another system that the company never described remains outside the check.

An experienced team might give every order a single route to release. If that solves the problem, we would stop there.

Then the director changes the rule. How many things must stay in agreement? The buyer needs to see what she can approve. The director wants to inspect every route to production. The engineer needs to know whether an exception can bypass the new rule.

The process owner can describe a change in plain language to an AI agent, with help from an engineer or consultant if needed. The agent asks about ambiguous cases and drafts a formal specification for the owner to review. It names the steps, roles, reporting relationships, evidence, authority and exceptions. The same revision determines what we check and what we generate.

| Question | Where to look | What can still go wrong |
| --- | --- | --- |
| Could an order bypass approval? | Arvelom checks modeled branches for missing approvals and violations of declared limits, including on resubmission. The director can trace the routes on a read-only process map. | The team might have omitted a route through an external system. |
| Does the application do what the director intended? | Run the director’s two orders against the generated application. | A specification and the tests generated from it can agree on the same mistake. That is why the director supplies independent examples. |
| What happened on this order? | The local case history records actions, proposals, signatures and blocked attempts inside the process. | A conversation outside the application needs to be brought into the record. Identifying an individual signer also depends on access controls and host administration. |

The compiler deterministically generates coordination code, interfaces for each role, instructions and limits for AI steps, tests and the process map. Engineers still write specialized calculations and integrations. They have to test those against the systems they connect to.

A self-hosted workflow engine with source code the company can maintain may give it more control over the next change than Arvelom does. That is a serious reason to choose it.

Our wager is narrower. We think there are businesses where checking routes before deployment and regenerating the application, tests and map together will save enough work over a succession of changes to justify depending on our compiler. The company gets to test that wager.

## Three ways to test independence

The workshop should be able to replace its software without disturbing its agreements with the supplier. To know whether that worked, we need evidence from both sides.

### Replace the buyer’s software and compare records

Ask the supplier which revision of each quote the workshop accepted, if any. Ask the workshop independently. If their answers differ, an impeccable internal audit trail is little comfort.

We want independent enterprises to be able to exchange verifiable commitments while keeping their own operating rules private. The supplier needs to know the accepted price. It need never learn the buyer’s spending ceiling. The workshop should be free to change that ceiling without forcing the supplier to change its software.

Today the supplier can keep using email. The workshop chooses a technical team to connect the systems and check the agreed revision. Now replace the buyer’s software and compare the records again. If that change unsettles an agreement the supplier relied on, the two companies have yet to achieve the independence we want.

### Replace the AI model

Keep the approval policy fixed. Give the same quotes to a different local or cloud model. How often does it pick the wrong line, overlook a condition or send an ordinary case to a person? A model that costs less per call can cost more per completed order.

An AI model proposes a price. In this example the buyer checks it against the source. If the buyer confirms the wrong figure, code will enforce a limit against the wrong fact. Changing the model should leave the power to commit money exactly where the director put it.

### Disconnect the workshop from Arvelom

Under our default pilot terms, confirmed in writing in advance, the company permanently keeps its specifications, records, compiled applications and offline tests for its own business. It can finish Monday’s orders without a proprietary Arvelom runtime or a per-execution fee from us.

On Tuesday the director wants to change the limit again.

An engineer of the company’s choice can edit the exported code and run the bundled tests. The team should also preserve the director’s own cases alongside them. The team still needs our compiler to formally verify a revision, replay past cases against it and generate a new application. If we ceased operating during a pilot, the workshop would lose that way of making changes.

Direct edits to generated code can leave the map out of date. Recompilation can overwrite those edits unless they go back into the specification. Separate business logic and integration adapters survive normal recompilation. Changes to their interfaces require updates and tests for the affected versions.

We plan to license the compiler. That gives us economic power over Tuesday’s change. If the company needs independent recompilation, we would advise against a pilot.

## When to keep the existing system

We would start with a recurring decision where mistakes cross teams and carry a real cost. A discount that changes what a delivery team can afford to promise is one example. A rare exception two people can settle in a short conversation may be cheaper left alone.

Compare a compiled process with the best realistic extension to the company’s existing software. Make the same policy change on both, then reverse it. Include the cost of discovering the rules, building integrations, hosting, model calls, maintenance, missed errors and needless stops. Count freed staff time separately from cash saved.

If the existing team can change and reverse the policy with equal confidence at lower total cost, keep the existing system.

## Where Arvelom stands today

Individual compiled processes handle real work in select companies through closed, founder-led pilots. No company yet runs this way end to end. Commercial licensing has yet to open.

The company appoints the person accountable for the process. Its own team can handle deployment, hosting and integrations, or it can work with Arvelom or an agreed technical partner. Whoever handles the technical work, the process owner decides which rules to adopt.

The application uses readable Python and a local SQLite store on a single server for departmental work. We have yet to publish high-concurrency benchmarks.

Arvelom runs the compiler in an isolated environment. The specification, including approval logic, and synthetic or sanitized cases go through it. We confirm access and deletion terms upfront. The company keeps its live records on servers under its control. A cloud AI provider receives the inputs assigned to its steps.

## A test for the next buyer

Try this with a colleague and an AI agent before choosing any software. Take one decision where reasonable people disagreed about what they were allowed to do. Remove sensitive details and hide the outcome.

| Who answers | What each account can establish |
| --- | --- |
| A colleague who was uninvolved and an AI agent, working independently | What did the written policy permit, given the evidence available at the time? What was missing? |
| The person who had authority to set the rule | What did you intend to allow? What would convince you to change it? |
| The people who carried out the decision | What happened? What work did you have to do outside the official process? |

A team can follow a bad rule precisely or get a good result by ignoring one. The useful part of this exercise is finding the place where those accounts diverge.

Then let the original author of the rule sit out. Can a successor explain why the order stopped? Can the director specify which other orders a change should affect? Can a different engineer show that the rest still behave as intended?

If only the person who left can answer, the company has simply moved the thirteenth job from one person’s head to another’s.

We want the next buyer to be able to say, *I know why we stopped that order. I can show you what would happen today. And I think it is time we changed the rule.*

---

[Short edition](../README.md) · [Explore Arvelom](https://arvelom.com/) · [Talk to the founders](mailto:founders@arvelom.com)
