# The Arvelom Manifesto

*Full edition · By the Arvelom founders · January 2027*

[The Monday test](#the-monday-test) · [Three ways to test independence](#three-ways-to-test-independence) · [An exercise for you and your AI agent](#a-test-for-the-next-buyer)

## Can the buyer do it again?

Imagine asking a buyer why she accepted a supplier's price increase without going back to the workshop director.

*The director said I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

One remembers a precedent. The other remembers an exception.

Give both of them a perfect record of the conversation. Their AI agents can retrieve every word. The workshop still has to decide whether the buyer can do it again.

This is the part of working with agents that disappears from view when one capable person directs them all. The same person who knows what happened also decides what it means for tomorrow. Spread the work across a hundred people and those two responsibilities can land on different desks.

The buyer tells an assistant to accept small increases. Production treats the assistant's reply as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

The [short manifesto](../README.md) gives another example. Sales promises Friday delivery. Purchasing wins a discount for accepting parts the following Monday. Letting both agents read each other's messages might expose the conflict. It would still leave open who can renegotiate the promise.

We believe that anyone should be able to propose a change. The authority to commit someone else has to be granted explicitly.

## Who owns the means of production?

A reasonable first move is to put decisions on a shared platform. The workshop settles the price rule once. Buyers see the same limit, production knows when to start and a new employee can pick up where the last one left off.

Ten years later, the platform changes its terms.

The director can export every purchase the workshop ever made. Can the workshop also take the rule that would stop the next unauthorized purchase? Can a new engineer run it against the disputed order, explain what happened and change it under the director's authority?

**A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.**

A rule buried in a departing employee's chat and a rule locked inside a vendor's platform have something in common. The company depends on someone else's continued presence to exercise its own judgment.

That is why we care about ownership. As software takes on more of the work of production, the power to change the terms on which it runs becomes economic power.

We build Arvelom, a compiler that turns a formal description of a business process into a standalone application. The company can take that application with it. We retain the compiler. Our own test of independence comes on the day the workshop wants to change a rule without us.

## What a company ought to keep

The buyer and director agree that the workshop needs an exact-price rule to protect the margin on fixed-price jobs. They write down the reason, preserve a sanitized version of the disputed order and give an engineer two examples.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and satisfy the other conditions. The order must go through.

A system that blocks everything would pass the first test.

The next buyer inherits the benefit of a mistake she never had to make. **Intelligence becomes capital when the effort of solving a problem leaves the enterprise more capable of acting on its own.**

Like other productive assets, a rule can lose value. Suppose suppliers start making frequent small adjustments. Production waits for a fresh signature every time. The new buyer adds up what those delays cost and finds that the rule designed to protect the margin is now eating it away.

Knowing the director's original purpose gives the buyer a powerful argument for changing the rule. The rule and its reason have parted company. A successor who inherits both can tell which one to keep.

## The Monday test

On Friday the director agrees to delegate authority up to a ceiling on the total spend for each order. The engineer asks when it takes effect.

*Monday.*

*On orders we open on Monday, or on every order on my desk on Monday?*

The director chooses new orders only. Before the engineer edits anything, the director writes two more predictions. The same price increase arrives on two otherwise identical orders. All other conditions are satisfied.

| Order | Revised quote received on Monday | Expected result |
| --- | --- | --- |
| Opened on Friday | Total within the new ceiling | Hold for approval. The signature covered the earlier price. |
| Opened on Monday after the change | Same revised total | The buyer may proceed under the new delegation. |

The company needs to settle that question before a customer or a supplier has to discover the answer.

In Arvelom the company can run two compiled versions side by side. Each open order finishes on the version it started under. Applying a new rule to existing work requires a separate plan. A budget shared across versions would also need an explicit rule for counting purchases against it.

We would judge a change by the work it removes across the whole company. A manager might spend an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a customer promise. Give both teams a shared revision and the hour can disappear. The minute is why we need the manager.

Replacing every person on the organization chart with an agent would have preserved the hour.

**A thousand independent enterprises should be able to use the same compiler and organize their businesses in a thousand different ways.**

## Why compile a business process?

A good engineer can write a price check. Now imagine that a rejected order can be corrected and resubmitted. The ordinary release route calls the check. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

An experienced team might give every order a single route to release. If that solves the problem, we would stop there.

In a business that changes often, the harder question is how many things must stay in agreement when the director revises a delegation. The buyer needs to see what she can approve. The director wants to inspect every route to production. The engineer needs to know whether an exception can bypass the new rule.

A process owner and an engineer describe the work in a text specification they can review in Git. It names the steps, roles, reporting relationships, evidence, authority and exceptions. The same revision determines what we check and what we generate.

| Question | Where to look | What can still go wrong |
| --- | --- | --- |
| Could an order bypass approval? | Before deployment, Arvelom checks modeled paths against declared conditions and authority limits. The director can trace the routes on a read-only process map. | A route through an external system may be missing from the specification. |
| Does the application do what the director intended? | Run the director's two orders against the generated application. | A specification and the tests generated from it can agree on the same mistake. That is why the director supplies independent examples. |
| What happened on this order? | The local case history records actions, proposals, signatures and blocked attempts inside the process. | A conversation outside the application needs to be brought into the record. Identifying an individual signer also depends on access controls and host administration. |

The compiler deterministically generates coordination code, interfaces for each role, instructions and limits for AI steps, tests and the process map. Engineers still write specialized calculations and integrations. They have to test those against the systems they connect to.

A mature workflow engine can also enforce approvals and preserve history. Our wager is that checking the routes up front and regenerating an application the company can run independently will justify the cost of compilation across repeated policy changes. The company can test that wager against its own best alternative.

## A limit on what intelligence may change

In a [synthetic factory exercise](https://arvelom.com/watch/why-arvelom/?t=34), an agent had to move panels A and B to the back of a cutting queue. It wrote *A/B*. The factory software treated that as the name of a new panel.

There were now seventeen panels. The two that had to wait were still first.

Checking the count would have caught that error. We also tried sixteen entries with one panel doubled and another missing. The count passed. The panels were different widths.

Suppose the manager authorizes moving only A and B. An acceptable queue must contain exactly the original sixteen panels, each once, with nothing added. A and B must occupy the final two positions, in either order. The other fourteen must retain their relative order.

The last condition is a management decision. Leave it out and the agent can reschedule the other fourteen panels while satisfying both of the first two conditions.

The Monday test has the same shape. A director gave a buyer discretion on new orders. What protected the old ones was an explicit decision about **what had to stay unchanged**.

## Three ways to test independence

An enterprise should be able to keep its promises while changing the tools it uses to make them. Here is how we would test that claim on Monday's two orders.

### Compare the two companies' records

Ask the supplier which revision of each quote the workshop accepted, if any. Ask the workshop independently. If their answers differ, an impeccable internal audit trail is little comfort.

We want independent enterprises to be able to exchange verifiable commitments while keeping their own operating rules private. The supplier needs to know the accepted price. Only the workshop needs to know the buyer's ceiling.

Today a supplier can keep using email. The workshop builds the integration and checks which terms the two parties actually accepted.

### Replace the AI model

Keep the approval policy fixed. Give the same quotes to a different local or cloud model. How often does it pick the wrong line, overlook a condition or send an ordinary case to a person? A model that costs less per call can cost more per completed order.

An AI model proposes a price. In this example the buyer checks it against the source. If the buyer confirms the wrong figure, code will enforce a limit against the wrong fact. Changing the model should leave the power to commit money exactly where the director put it.

### Disconnect the workshop from Arvelom

Under our default pilot terms, confirmed in writing in advance, the company permanently keeps its specifications, records, compiled applications and offline tests for its own business. It can finish Monday's orders without a proprietary Arvelom runtime or a per-execution fee from us.

Now ask the engineer to change the limit on Tuesday.

The engineer can edit the exported code and run the tests directly. Verifying a revised specification and generating a fresh application from it require our compiler. If we ceased operating during a pilot, the workshop would lose that way of making changes.

Direct edits to generated code can leave the map out of date. Recompilation can overwrite those edits unless they go back into the specification. Separate business logic and integration adapters survive normal recompilation. Changes to their interfaces require updates and tests for the affected versions.

We plan to license the compiler. That gives us economic power over Tuesday's change. A company that needs independent recompilation should decline the pilot.

## What would prove us wrong?

Arvelom is in closed, founder-led pilots. Individual compiled processes handle real work in select companies. No company yet runs this way end to end. Commercial licensing has yet to open.

We would start with a recurring decision where mistakes cross teams and carry a real cost. A discount that changes what a delivery team can afford to promise is another example. A rare exception that two people can settle in a short conversation may be cheaper left alone.

Compare a compiled process with the best realistic extension to the company's existing software. Make the same policy change on both, then reverse it. Include the cost of discovering the rules, building integrations, hosting, model calls, maintenance, missed errors and needless stops. Count freed staff time separately from cash saved.

In our pilots the company supplies a process owner, an engineer and a host. The application uses readable Python and a local SQLite store on a single server for departmental work. We have yet to publish high-concurrency benchmarks.

Arvelom runs the compiler in an isolated environment. The specification, including approval logic, and synthetic or sanitized cases go through it. We confirm access and deletion terms upfront. Live records are stored on company servers. A cloud AI provider receives the inputs assigned to its steps.

If the existing team can change and reverse the policy with equal confidence at lower total cost, keep the existing system.

## A test for the next buyer

Try this with a colleague and an AI agent before choosing any software. Take one decision where reasonable people disagreed about what they were allowed to do. Remove sensitive details and hide the outcome.

| Who answers | What each account can establish |
| --- | --- |
| A colleague who was uninvolved and an AI agent, working independently | What did the written policy permit, given the evidence available at the time? What was missing? |
| The person who had authority to set the rule | What did you intend to allow? What would convince you to change it? |
| The people who carried out the decision | What happened? What work did you have to do outside the official process? |

A team can follow a bad rule precisely or get a good result by ignoring one. The useful part of this exercise is finding the place where those accounts diverge.

Then let the original author of the rule sit out. Can a successor explain why the order stopped? Can the director specify which other orders a change should affect? Can a different engineer show that the rest still behave as intended?

If only the person who left can answer, the company has simply moved the thirteenth job from one person's head to another's.

We want the next buyer to be able to say, *I know why we stopped that order. I can show you what would happen today. And I think it is time we changed the rule.*

---

[Short edition](../README.md) · [Explore Arvelom](https://arvelom.com/) · [Talk to the founders](mailto:founders@arvelom.com)
