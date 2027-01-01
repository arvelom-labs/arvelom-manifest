# The Arvelom Manifesto

*Full edition for people and their AI agents · January 2027*

[The Monday test](#the-monday-test) · [Three ways to test independence](#three-ways-to-test-independence) · [Try the exercise](#a-test-for-the-next-buyer)

## A precedent or an exception?

Imagine asking a buyer why she accepted a supplier's price increase without going back to the workshop director.

*The director said I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

**One remembers a precedent. The other remembers an exception.**

Now give both a perfect record of the conversation. Their AI agents can retrieve every message and every attachment. The workshop still has to decide whether the buyer can do it again tomorrow.

The person directing a dozen agents does what we call [the thirteenth job](../README.md). She tracks what the answers mean together, which promises still bind and who can change them.

When work crosses desks, a private instruction can acquire public consequences. The buyer tells an assistant to accept small increases. Production takes the assistant's reply as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

In the workshop we want to see, production requires a release tied to the current quote. A chat reply can propose a purchase. It cannot supply the missing authority.

## The hour and the minute

Suppose a manager spends an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a promise. An agent could draft the emails and another could summarize the replies.

Give purchasing and production a shared revision of the order and the hour can disappear. The minute is why we need her.

Both tasks occupied the same box on an organization chart. Replacing each employee with an agent in the same box would preserve the work we should have questioned first.

Follow the order to the customer. If purchasing clears its inbox twice as fast by passing unresolved exceptions to the factory, it has moved a queue. How did the change affect delivery, rework and margin?

## Who owns the means of production?

Put every approval on one platform and a new buyer can pick up where the last one left off. That can be an excellent bargain.

Now imagine the platform changes its terms. The workshop can export its history, but the rules behind those records run only there. A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.

When software does the work, control of that software confers economic power. The workshop should ask us the same question it asks any vendor. What can we take away?

Arvelom compiles a company's formal description of how it works into software it can keep. The workshop can leave with a working application. It will lose access to our compiler. To understand the cost of that dependency, we need to follow one rule through a change.

## Intelligence should become capital

The buyer and director settle on an exact-price rule to protect the margin on fixed-price jobs. They preserve the reason with the rule. Before an engineer touches the software, the director writes two predictions about a sanitized copy of the disputed order.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and meet all the other conditions. The order must go through.

A system that blocks everything would pass the first test.

The director's predictions matter because a program and a test generated from the same mistaken specification can agree perfectly. These examples give the engineer an independent standard.

That is what we mean by capital. A company can buy intelligence by the minute and use it to create a capability that lasts for years.

There is a trap here. Suppliers begin making frequent small adjustments. Each delay costs the workshop more than the increase. A perfectly enforced rule now destroys value with every order it holds.

**An enterprise can automate a mistake for longer than anyone remembers making it.**

The new buyer needs the director's reason as much as the test. Knowing the purpose was to protect the margin, the buyer can show that the rule now erodes it.

## What the seventeenth panel taught us

In a [synthetic factory exercise](https://arvelom.com/watch/why-arvelom/?t=34), an agent had a simple job. Move two of sixteen panels, A and B, to the back of the cutting queue. The agent wrote *A/B*. The factory software treated that as the name of a new panel.

The queue now contained seventeen panels. The two that had to wait were still first.

Checking the count would have caught that mistake. So we tried a queue of sixteen with one panel doubled and another missing. The count passed. The panels were different widths.

The rule was hiding in the verb *move*. Here is what we would require at the step that accepts a proposed cutting queue.

- The queue must contain exactly the sixteen panels on the order, each once, with nothing added. That rules out both the invented panel and the duplicate.
- A and B must occupy the last two positions, in either order. That rules out leaving the queue untouched.

This lesson still holds when the factory switches AI providers.

## One compiler, two legitimate answers

Spending authority brings us back to a question the compiler cannot settle. Two manufacturers could agree on every fact in the workshop's story and choose different rules.

| Decision | A workshop buying to a fixed quote | A factory buying within a delegated limit |
| --- | --- | --- |
| What did the director authorize? | The exact quoted price | A maximum spend for this order |
| What if the price rises but the total stays within the factory's limit? | A price increase requires a fresh signature. | The factory buyer can proceed if the other conditions still hold. |
| What should a test demonstrate? | Release at the signed price when all conditions hold. Stop at a different price. | A buyer can act within the limit and must stop above it. |

These are illustrative policies. The people who bear the consequences must make the choice.

**A thousand independent enterprises should be able to use the same compiler and organize their businesses in a thousand different ways.**

## Why compile a process?

An engineering team can implement either rule in a shared library. The library can answer a question about any price it receives. It has no way to tell whether every order that needs a check ever reaches it.

Suppose a rejected order can be corrected and resubmitted. The ordinary release route calls the library. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

That is the case for working from a description of the whole process. The company specifies roles, reporting relationships, decisions, required evidence, delegated powers and routes for exceptions. The director can ask whether there is *any* modeled way to release an order without the required approval.

Arvelom checks the formal process specification. From one revision the compiler deterministically generates the coordination code, role interfaces, instructions and limits for AI steps, automated tests and a read-only process map. The director can trace the exception route. An engineer can check the behavior of the running application against the disputed order.

A mature workflow engine can also start from a process description, enforce approvals and preserve a case history. If a company already runs one well, we would test that option first. What we want from compilation is the combination of checking modeled routes before deployment and handing the company a standalone application it can run after leaving us.

Engineers still write the company's own calculations and connect its existing systems. Matching an irregular supplier PDF to the right order or discovering whether a purchasing system received an instruction can take substantial work.

## What a formal model can settle

Return to the workshop. Its director has chosen the exact-price rule.

**Before an order runs**, the compiler examines the branches in the process model for routes that bypass required checks. It also checks declared conditions at each stage, authority and numerical bounds. Its guarantees are limited to the modeled properties and assumptions. Engineers still have to test their calculations and integrations. A release entered separately in a purchasing system outside the specification is beyond the check.

**When the price changes**, the workshop's integration brings in the supplier's email. An AI model proposes a price from the attachment. A perfectly well-formed number can come from the wrong line. Here the buyer checks the price and revision against the quote. If the buyer confirms the wrong figure, the software will compare the approved price with the wrong fact.

Once the revised price is recorded, the old signature remains evidence of yesterday's decision. Under the workshop's rule it can no longer authorize release. An attempt to proceed is blocked and recorded. The director can decide whether to sign the new terms.

**Afterward**, the process map shows which routes were available in that compiled version. The local case history shows the route taken, the proposals, the signing role and the failed attempt. Identifying the individual behind a signature also depends on the company's access controls and who administers the host. A conversation outside the application remains outside that history unless someone brings it in.

An owner needs both views. A route can exist for years without anyone taking it. An excellent record of yesterday's orders can tell us very little about whether that route is open tomorrow.

## The Monday test

On Friday the workshop's new buyer makes her case. The director agrees to give buyers the same discretion as the factory. The engineer asks when the change takes effect.

*Monday.*

*On orders we open on Monday, or on every order on my desk on Monday?*

The director chooses new orders only and writes down two predictions before the engineer edits the specification. All other conditions are met.

| Order | Revised quote received Monday | Expected outcome |
| --- | --- | --- |
| Opened Friday | Increase within the new ceiling | Stop for approval. The exact-price rule still applies. |
| Opened Monday after the change | Identical increase | The buyer may proceed under the new delegation. |

The engineer edits a readable text specification that the team can review in Git alongside the code. In a pilot, Arvelom runs the compiler in an isolated environment where the team can replay sanitized cases.

The director compares the updated map and the two outcomes with the original predictions. The route check also covers branches neither example took. After human approval the two versions run side by side, with each order pinned to the version it started under.

An immediate change to every open order would require a separate plan. These limits apply per order. A budget shared across old and new orders raises another policy question. Which purchases count against it during the transition?

## Three ways to test independence

The workshop depends on a parts supplier, an AI provider and a compiler vendor. Each relationship gives us a way to test where the workshop's authority ends.

### Ask the supplier to name the price

Give the supplier the two order numbers. Ask which revision the workshop accepted for each. Have the workshop answer from its own records. If they disagree, a perfect internal history of Monday's decisions is little comfort.

The supplier can keep using email today. The workshop builds the integration and remains responsible for checking the correspondence against its orders. Our ambition is for independent production systems to exchange verifiable commitments. Each party should know the accepted price. Only the workshop needs to know the buyer's ceiling.

### Give the same quotes to a different AI model

Keep the approval rules fixed. Run the task again with another local or cloud model. How often does it pick the wrong line, miss a qualification or refer an ordinary case to a person? A model that is cheaper per call can be expensive per completed order.

The company can replace the intelligence it uses to interpret a document without renegotiating who can commit the company's money.

### Disconnect the workshop from Arvelom

Under our default pilot terms, confirmed in writing before the pilot, the company permanently keeps its specifications, records, applications and offline tests for its own business. It can finish Monday's orders, run its tests and maintain the exported code directly, with no proprietary Arvelom runtime or per-execution fee from us.

Now ask the engineer to change the spending limit on Tuesday.

We retain the compiler. If we ceased operating during a pilot, the company would lose the ability to verify a new specification and regenerate the application through Arvelom. Its engineers could still edit the code. They would take on the work of keeping the program, tests and process map in agreement.

Recompiling can overwrite hand edits to generated code unless they go back into the specification. Separate business logic and integration adapters survive normal recompilation. Interface changes still require updates and tests for every version serving open orders.

We plan to earn our living licensing the technology that many companies can use in common. That gives us economic power over Tuesday's change. If the company cannot live with the cost of taking over the code, or needs to recompile independently, it should decline the pilot.

## What a pilot asks of a company

The company supplies a process owner and an engineer. They need to know what the pilot asks them to entrust to us.

- **What leaves our servers?** Arvelom receives the specification, including approval logic, and synthetic or sanitized cases for replay. We confirm access and deletion terms before the pilot. Live records are stored on company servers. A cloud AI provider receives the inputs to any step assigned to it.
- **What do we host?** A readable Python application with a local SQLite store. The single-host design serves departmental workflows. We have yet to publish high-concurrency benchmarks.
- **What works today?** Individual compiled processes handle real work in closed, founder-led pilots. No company yet runs this way end to end. Commercial licensing has yet to open.

## When to keep the existing system

Our case is strongest when several roles commit the business to expensive decisions under changing rules. A single process can qualify. Think of a sales team granting discounts that change what delivery can afford to promise. For a rare exception that two people can settle in a short conversation, a formal model may cost more than the problem.

Give the best realistic extension to the existing system and the compiled application the same policy change and acceptance cases. Then reverse the policy. If the existing team can do that with equal confidence at lower total cost, we would keep the existing system.

## A test for the next buyer

In [the Monday test](#the-monday-test), a policy change lets a workshop release one order while holding another. Compare how your existing system and a compiled process would handle a similar change.

Choose a costly decision. Give an uninvolved colleague and an AI agent the same sanitized policy and the evidence available at the time. Keep the outcome hidden. Ask each to say what was permitted and where the evidence runs out.

Then ask the person with authority to explain the intended rule. Finally reveal what happened. Keep those three answers separate. A team can follow a bad rule precisely or get a good result by ignoring one.

| Question | Evidence that could change the answer |
| --- | --- |
| Did coordination actually fail? | Reconstruct the terms each person could see at the time. A message that arrived after release may explain the loss even if everyone applied the rule correctly. |
| Would a different rule have helped? | Pair the disputed order with a legitimate order the new rule might delay. Count both missed errors and needless stops. |
| Is compilation worth the dependency? | Put the same sequence of policy changes through both approaches. Include integration, maintenance, operator time, model use and the cost of mistakes. Track freed staff time separately from cash saved. |
| What did the company keep? | Give a successor the specification, reasons behind the rules, application, tests and case history. Have the original engineer sit out. Record the first point at which the successor needs help or access to a vendor. |

Now try the Monday test without the original team. Can a new buyer explain the two outcomes and challenge the limit with evidence? Can the director decide which orders a change should cover? Can another engineer make the change and demonstrate what stayed the same?

If the only person who can answer is the engineer who left, the workshop has moved the original problem from one person's head to another's.

We want the next buyer to be able to say, *I know why we stopped that order. I can show you what would happen today. And I think it is time we changed the rule.*

---

[Explore Arvelom or talk to the founders](https://arvelom.com/)
