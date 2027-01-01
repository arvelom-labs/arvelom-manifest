# The Arvelom Manifesto

*By the Arvelom founders · January 2027 · Full edition for people and their AI agents*

[The Monday test](#the-monday-test) · [Three ways to test independence](#three-ways-to-test-independence) · [Try the exercise](#a-test-for-the-next-buyer)

## A precedent or an exception?

Imagine asking a buyer why she accepted a supplier's price increase without going back to the workshop director.

*The director said I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

**One remembers a precedent. The other remembers an exception.**

Now give both a perfect record of the conversation. Their AI agents can retrieve every message and every attachment. The workshop still has to decide whether the buyer can do it again tomorrow.

A person directing a dozen agents does a thirteenth job. She knows which answers belong together, which promises still bind and who can change them. Much of that work is invisible until it crosses desks.

The buyer tells an assistant to accept small increases. Production takes the assistant's confirmation as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

We believe a business has to decide what constitutes a commitment before it delegates the work. In this workshop we would let an agent propose a purchase. Production would require an authorized release tied to the current quote. A private chat could never supply the missing signature within that process.

## The hour we can remove and the minute we need

Suppose a manager spends an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a promise. An agent could draft the emails and another could summarize the replies.

Give purchasing and production a shared revision of the order and the hour can disappear. The minute is why we need her.

Both tasks occupied the same box on an organization chart. Replacing each employee with an agent in the same box would preserve the work we should have questioned first.

Follow the order to the customer. If purchasing clears its inbox twice as fast by passing unresolved exceptions to the factory, it has moved a queue. How did the change affect delivery, rework and margin?

## Who owns the means of production?

The workshop can put every approval on one platform. A new employee can pick up where the last one left off. That can be an excellent bargain.

Now imagine the platform changes its terms. The workshop can export every order it ever placed. Can it take the rule that stops the next one?

A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.

When software carries out the work, control of that software confers economic power. We believe the enterprise should be able to inspect its rules, run them and decide when to retire them.

Arvelom is our attempt to give that conviction a practical form. We build a compiler that checks a formal description of how a company works and turns it into an application the company can keep. We retain the compiler. To judge the cost of that dependency, follow one rule through a change.

## What the next buyer inherits

The director and buyer settle on an exact-price rule to protect margins on fixed-price jobs. They record that reason and preserve a sanitized copy of the disputed order. The director writes two predictions.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and satisfy the other conditions. The order must go through.

A system that blocks everything would pass the first test.

The next buyer inherits the benefit of a mistake she never had to make. That is what we mean when we say intelligence should become capital. An hour spent settling a question can leave behind a capability that lasts for years.

There is a trap here. Suppliers begin making frequent small adjustments. Each delay costs the workshop more than the increase. A perfectly enforced rule now destroys value with every order it holds.

**An enterprise can automate a mistake for longer than anyone remembers making it.** Knowing the rule was meant to protect the margin gives the next buyer grounds to challenge it.

## One compiler, two legitimate answers

Spending authority raises the same question. Two manufacturers could agree on every fact in the workshop's story and choose different rules.

| Decision | A workshop buying to a fixed quote | A factory buying within a delegated limit |
| --- | --- | --- |
| What did the director authorize? | The exact quoted price | A maximum spend for this order |
| What if the price rises but the total stays within the factory's limit? | A price increase requires a fresh signature. | The factory buyer can proceed if the other conditions still hold. |
| What should a test demonstrate? | Release at the signed price when all conditions hold. Stop at a different price. | A buyer can act within the limit and must stop above it. |

These are illustrative policies. The people who bear the consequences must make the choice.

**A thousand independent enterprises should be able to use the same compiler and organize their businesses in a thousand different ways.**

## Why compile a process?

An engineering team can implement either rule in a shared library. The library can check any price it receives. It cannot tell whether every order reaches it.

Suppose a rejected order can be corrected and resubmitted. The ordinary release route calls the library. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

A strong team could make one release function the only way out. Put the check there. If that suffices, we would do it too.

Now the buyer asks which orders will wait, the director wants to change who can sign, and the engineer needs evidence that the exception route still obeys both decisions. How many places must they remember to change together?

That is the case for working from one specification. The company sets out its roles, reporting relationships, required evidence, delegated powers and routes for exceptions.

From one revision Arvelom deterministically generates coordination code, role interfaces, instructions and limits for AI steps, tests and a read-only process map. A mature workflow engine can also enforce approvals and preserve case history. Our reason to compile is to check modeled routes before deployment and hand the company a standalone application it can run after leaving us.

### What the specification can settle

Arvelom checks the modeled branches for ways to bypass required approvals, along with declared conditions, authority and numerical bounds. The guarantees end at the boundaries of the specification. Engineers still have to implement and test business calculations and integrations. A release entered through an external system outside the modeled process lies beyond the check.

An AI model reading a supplier's email can return a perfectly well-formed price from the wrong line. The buyer checks the proposed price and revision against the quote. If the buyer confirms the wrong figure, the software will enforce the rule against the wrong fact.

Under the exact-price rule, a recorded price change invalidates the earlier authorization. A release attempt is blocked and logged. Yesterday's signature remains evidence of yesterday's decision.

The process map shows the routes available in that version. The local case history shows the route taken, proposals, signing role and blocked attempts. Identifying the individual behind a signature also depends on access controls and host administrators. Outside conversations remain outside that history unless someone brings them in.

An owner needs both views. A route can exist for years without anyone taking it.

### What the seventeenth panel taught us

The director's two predictions matter because code and tests generated from one mistaken specification can agree perfectly. We have seen how much work it takes to say what a correct answer looks like.

In a [synthetic factory exercise](https://arvelom.com/watch/why-arvelom/?t=34), an agent was asked to move panels A and B to the back of a cutting queue. It wrote *A/B*. The factory software treated that as the name of a new panel.

There were now seventeen panels. The two that had to wait were still first.

A count would have caught that error. We also tried sixteen entries with one panel doubled and another missing. The count passed. The panels were different widths.

Suppose the manager authorizes moving only A and B. Here is what we would check before accepting a proposed queue.

- It contains exactly the sixteen panels on the original order, each once, with nothing added.
- A and B occupy the final two positions, in either order.
- The other fourteen retain their relative order.

The last condition is a management decision. Giving an agent permission to postpone two panels is a surprisingly easy way to give it permission to reschedule an entire factory.

## The Monday test

On Friday the workshop's new buyer makes her case. The director gives buyers discretion up to a ceiling on the total spend for each order. The engineer asks when the change takes effect.

*Monday.*

*On orders we open on Monday, or on every order on my desk on Monday?*

The director chooses new orders only and writes down two predictions before the engineer edits the specification. All other conditions are met.

| Order | Revised quote received Monday | Expected outcome |
| --- | --- | --- |
| Opened Friday | Revised total within the new ceiling | Stop for approval. The exact-price rule still applies. |
| Opened Monday after the change | Same revised total | The buyer may proceed under the new delegation. |

The team reviews the engineer's change to the text specification in Git alongside the code. During a pilot the team can replay sanitized cases in the compiler Arvelom operates.

The director compares the updated map and the two outcomes with the original predictions. The route check also covers branches neither example took. After human approval the two versions run side by side, with each order pinned to the version it started under.

The ceiling here applies per order. A shared budget would need a rule for counting purchases across versions. Applying the change to open orders would require a separate plan.

## Three ways to test independence

The workshop should be able to honor a commitment to another company while changing its internal rules, its AI provider or the tools it uses to build software. Each claim deserves a separate test.

### Ask the supplier to name the price

Give the supplier the two order numbers. Ask which revision the workshop accepted for each. Have the workshop answer from its own records. If they disagree, a perfect internal history of Monday's decisions is little comfort.

The supplier can keep using email today. The workshop builds the integration and remains responsible for checking the correspondence against its orders. Our ambition is for independent production systems to exchange verifiable commitments. Each party should know the accepted price. Only the workshop needs to know the buyer's ceiling.

### Give the same quotes to a different AI model

Keep the approval rules fixed. Run the task again with another local or cloud model. How often does it pick the wrong line, miss a qualification or refer an ordinary case to a person? A model that is cheaper per call can be expensive per completed order.

Changing who reads a document should leave the power to commit the company's money exactly where the director put it.

### Disconnect the workshop from Arvelom

Under our default pilot terms, confirmed in writing before the pilot, the company permanently keeps its specifications, records, applications and offline tests for its own business. It can finish Monday's orders, run its tests and maintain the exported code directly, with no proprietary Arvelom runtime or per-execution fee from us.

Now ask the engineer to change the spending limit on Tuesday.

We retain the compiler. If we ceased operating during a pilot, the company would lose the ability to verify a new specification and regenerate the application through Arvelom. Its engineers could still edit the code. They would take on the work of keeping the program, tests and process map in agreement.

Recompiling can overwrite hand edits to generated code unless they go back into the specification. Separate business logic and integration adapters survive normal recompilation. Interface changes still require updates and tests for every version serving open orders.

We plan to license the technology that many companies can use in common. That gives us economic power over Tuesday's change. A company that needs to recompile independently should decline the pilot.

## When to keep your existing system

Individual compiled processes handle real work in closed, founder-led pilots. No company yet runs this way end to end. Commercial licensing has yet to open. We have a hypothesis about the cost of changing a business and a way to test it.

For a rare exception that two people can settle in a short conversation, a formal specification may cost more than the problem.

We would test compilation where expensive commitments cross teams and the rules keep changing. Consider a sales team granting a discount that changes what delivery can afford to promise. Give the compiled system and the best realistic extension to the company's existing software the same policy change and acceptance cases. Then reverse the change. If the existing team can do both with equal confidence at lower total cost, keep the existing system.

Here is what the company takes on in an Arvelom pilot.

- The company supplies a process owner, an engineer and a host. The current application uses readable Python and a local SQLite store on a single server for departmental work. We have yet to publish high-concurrency benchmarks.
- Arvelom runs the pilot compiler in an isolated environment. The specification, including approval logic, and synthetic or sanitized examples go through it. We confirm access and deletion terms upfront. Live records are stored on company servers. A cloud AI provider receives the inputs assigned to its steps.

## A test for the next buyer

Try this with a colleague and an AI agent before choosing any software. The aim is to find a question that better information alone cannot settle.

Choose a costly decision. Give the agent and a colleague who was uninvolved the same sanitized policy and evidence available at the time. Hide the outcome. Ask each to say what was permitted and where the evidence runs out.

Then ask the person with authority to explain the intended rule. Finally reveal what happened. A team can follow a bad rule precisely or get a good result by ignoring one.

| Question | Evidence to look for |
| --- | --- |
| Did coordination fail? | A message received after release could explain the loss even if everyone applied the rule correctly. |
| Would the new rule help? | Pair the costly mistake with a legitimate order the stricter policy could delay. Count missed errors and needless stops. |
| What would a pilot have to prove? | Run the [Monday test](#the-monday-test) on the existing and compiled systems. Count integration, maintenance, model use, operator time and errors. Separate freed staff time from cash saved. |
| What survives a departure? | Give a successor the rules, reasons, application, tests and history. Record where outside help becomes necessary. |

Now let the original engineer sit out. Can a new buyer explain the two outcomes and challenge the limit with evidence? Can the director decide which orders the change should cover? Can another engineer make the change and show what stayed the same?

If only the engineer who left can answer, the workshop has simply moved the thirteenth job from one person's head to another's.

We want the next buyer to be able to say, *I know why we stopped that order. I can show you what would happen today. And I think it is time we changed the rule.*

---

[Short edition](../README.md) · [Explore Arvelom](https://arvelom.com/) · [Talk to the founders](mailto:founders@arvelom.com)
