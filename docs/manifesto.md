# The Arvelom Manifesto

*Full edition for people and their AI agents · January 2027*

[The Monday test](#the-monday-test) · [Three ways to test independence](#three-ways-to-test-independence) · [Try the exercise](#a-test-for-the-next-buyer)

## A precedent or an exception?

Ask a buyer why she accepted a supplier's price increase without going back to the workshop director.

*She told me I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

**One remembers a precedent. The other remembers an exception.**

Imagine both have a perfect record of the conversation. Their AI agents can retrieve every message and every attachment. The workshop still has to decide whether the buyer can do it again tomorrow.

The [short manifesto](../README.md) opens with a person directing a dozen agents. Her thirteenth job is keeping track of what the answers mean together, which promises still bind and who can change them.

When work crosses desks, a private instruction can acquire public consequences. The buyer tells an assistant to accept small increases. Production takes the assistant's reply as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

There is a practical difference between giving an agent a better prompt and changing the organization. In the workshop we want to see, production requires a release tied to the current quote. A chat reply can propose a purchase. It cannot supply the missing authority.

## The hour and the minute

Suppose a manager spends an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a promise. An agent could draft the emails and another could summarize the replies.

Give purchasing and production a shared revision of the order and the hour can disappear. The minute is why we need her.

Both tasks occupied the same box on an organization chart. Replacing each employee with an agent in the same box would preserve the work we should have questioned first. And a purchasing team that clears its inbox twice as fast by passing unresolved exceptions to the factory has simply moved a queue.

Follow the order all the way to the customer. What happened to delivery, rework, margin and the time everyone spent resolving exceptions? That question tells us which work to remove. It also tells us which decisions are worth preserving.

## Who owns the means of production?

The workshop could put every approval on one platform. Give it the rules and enough history to handle exceptions and a new buyer can pick up where the last one left off. That can be an excellent bargain.

Now imagine the platform changes its terms. The workshop can export its history, but the rules behind those records run only on that platform. A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.

When software carries out the work of a business, control of the software confers economic power. We would start with the decisions that distinguish a company, bind it to someone else or expose it to losses it cannot undo. For each one, what would the company have to rebuild to change suppliers?

We owe the workshop the same accounting. Arvelom checks the routes through a formal specification of the work and compiles it into an application the workshop can take away. It would lose access to our compiler. We will come back to what that costs.

## Intelligence should become capital

Suppose the buyer and the director settle on an exact-price rule. They record the reason alongside the rule and keep a sanitized copy of the disputed order. The director wants to protect the margin on fixed-price jobs. Before an engineer touches the software, the director writes two predictions.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and meet all the other conditions. The order must go through.

A system that blocks everything would pass the first test.

There is another reason to put the predictions in the director's hands. A program and a test generated from the same mistaken specification can agree perfectly. The director's predictions give the engineer an independent standard to test against.

That is what we mean by capital. The company can buy intelligence by the minute and use it to create a capability that lasts for years. A rule people understand, an application that enforces it and evidence that it still works can survive the departure of the original buyer, engineer or model provider.

There is a trap here. Suppose a supplier begins making frequent small adjustments. Each delay costs the workshop more than the increase. A perfectly enforced rule now destroys value with every order it holds.

The new buyer needs the director's reason as much as she needs the test. Knowing the purpose was to protect the margin, the buyer can show that the rule now erodes it. She compares the cost of waiting with the cost of accepting each proposed increase.

**An enterprise can automate a mistake for longer than anyone remembers making it.** The capacity to reconsider a decision is part of what the next generation should inherit.

## One compiler, two legitimate answers

Two manufacturers could agree on every fact in our opening story and choose different rules.

| Decision | A workshop buying to a fixed quote | A factory buying within a delegated limit |
| --- | --- | --- |
| What did the director authorize? | The exact quoted price | A maximum spend for this order |
| What if the price rises but the total stays within the factory's limit? | A price increase requires a fresh signature. | The factory buyer can proceed if the other conditions still hold. |
| What should a test demonstrate? | Release at the signed price when all conditions hold. Stop at a different price. | A buyer can act within the limit and must stop above it. |

These are illustrative policies. A compiler has no business choosing between them. The people who bear the consequences must make that choice.

**A thousand independent enterprises should be able to use the same compiler and organize their businesses in a thousand different ways.**

An engineering team can implement either rule in a shared library. The library can answer a question about any price it receives. It has no way to tell whether every order that needs a check ever reaches it.

Suppose a rejected order can be corrected and resubmitted. The ordinary release route calls the library. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

That is the case for working from a description of the whole process. The company specifies roles, reporting relationships, decisions, required evidence, delegated powers and routes for exceptions. The director can ask whether there is *any* modeled way to release an order without the required approval.

Arvelom checks the formal process specification. From one revision the compiler deterministically generates the coordination code, role interfaces, instructions and limits for AI steps, automated tests and a read-only process map. The director can trace the exception route. An engineer can check the behavior of the running application against the disputed order.

Engineers still write the company's own calculations and connect its existing systems. Matching an irregular supplier PDF to the right order or discovering whether a purchasing system received an instruction can take substantial work.

## What a formal model can settle

Return to the workshop. Its director has chosen the exact-price rule.

**Before an order runs**, the compiler examines the branches in the process model for routes that bypass required checks. It also checks declared conditions at each stage, authority and numerical bounds. Its guarantees are limited to the modeled properties and assumptions. Engineers still have to test their calculations and integrations. A release entered separately in a purchasing system outside the specification is beyond the check.

**When the price changes**, the workshop's integration brings in the supplier's email. An AI model proposes a price from the attachment. A perfectly well-formed number can come from the wrong line. Here the buyer checks the price and revision against the quote. If the buyer confirms the wrong figure, the software will compare the approved price with the wrong fact.

Once the revised price is recorded, the old signature remains evidence of yesterday's decision. Under the workshop's rule it can no longer authorize release. An attempt to proceed is blocked and recorded. The director can decide whether to sign the new terms.

**Afterward**, the process map shows which routes were available in that compiled version. The local case history shows the route taken, the proposals, the signing role and the failed attempt. Identifying the individual behind a signature also depends on the company's access controls and who administers the host. A conversation outside the application remains outside that history unless someone brings it in.

An owner needs both views. A route can exist for years without anyone taking it. An excellent record of yesterday's orders can tell us very little about whether that route is open tomorrow.

## What the seventeenth panel taught us

In a [synthetic factory exercise](https://arvelom.com/watch/why-arvelom/?t=34), an agent had a simple job. Move two of sixteen panels, A and B, to the back of the cutting queue. The agent wrote *A/B*. The factory software treated that as the name of a new panel.

The queue now contained seventeen panels. The two that had to wait were still first.

Checking the count would have caught that mistake. So we tried a queue of sixteen with one panel doubled and another missing. The count passed. The panels were different widths.

The useful rule was hiding in the verb *move*. Every panel on the original order must appear exactly once, and A and B must end up behind the others. The first condition rejects both bad queues. The second rejects a particularly easy way to satisfy the first one, leaving the queue untouched.

That rule is worth keeping even if the factory changes the model, the software reading its answer or the language people use on the shop floor. It is a small instance of what we mean by turning intelligence into capital.

## The Monday test

On Friday the workshop's new buyer makes her case. The director agrees to give buyers the same discretion as the factory. The engineer asks when the change takes effect.

*Monday.*

*On orders we open on Monday, or on every order on my desk on Monday?*

The director chooses new orders only and writes down two predictions before the engineer edits the specification. All other conditions are met.

| Order | Revised quote received Monday | Expected outcome |
| --- | --- | --- |
| Opened Friday | Increase within the new ceiling | Stop for approval. The exact-price rule still applies. |
| Opened Monday after the change | Identical increase | The buyer may proceed under the new delegation. |

The engineer edits a readable text specification. The team can review the change in Git alongside the code. During a pilot, Arvelom runs the compiler in an isolated environment where the team can replay sanitized cases.

The director can inspect the updated map and check the outcome against her predictions. People approve the rollout. With the two versions running side by side, each order stays on the version it started under. The director can now see her decision reflected in the two outcomes. The separate route check covers branches neither example took.

If the director meant every open order, the team would need a separate plan. These limits apply per order. A budget shared across old and new orders raises another policy question. Which purchases count against it during the transition?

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

Direct changes to generated code can disappear on a later compilation unless reflected in the specification. Separately maintained business logic and integration adapters survive normal recompilation. A changed interface calls for updating and retesting the adapter, including any version serving open orders.

We plan to earn our living licensing the technology that many companies can use in common. That gives us economic power over Tuesday's change. If the company cannot live with the cost of taking over the code, or needs to recompile independently, it should decline the pilot.

## What a pilot asks of a company

The company supplies a process owner and engineering capacity. Three practical questions determine whether a pilot fits.

- **What leaves our servers?** Arvelom receives the specification, including approval logic, and synthetic or sanitized cases for replay. We confirm access and deletion terms before the pilot. Live records are stored on company servers. A cloud AI provider receives the inputs to any step assigned to it.
- **What do we host?** A readable Python application with a local SQLite store. The single-host design serves departmental workflows. We have yet to publish high-concurrency benchmarks.
- **What works today?** Individual compiled processes handle real work in closed, founder-led pilots. No company yet runs this way end to end. Commercial licensing has yet to open.

## Where the argument could fail

Our wager is strongest when several roles commit the business to expensive decisions and the rules keep changing. That could mean approving a discount, releasing a revised drawing to a factory or accepting new supplier terms. One such process may be enough. For a small team that handles a rare exception in a short conversation, maintaining a formal model could cost more than the problem.

The strongest alternative may be a modest extension to software the company already owns. Give both approaches the Monday change and the same acceptance cases. Then reverse the policy. Count how many people have to get involved, how much they have to touch and what it costs to demonstrate that the old and new orders still obey the right rules.

If the existing team can do that with equal confidence at lower total cost, we would keep the existing system.

## A test for the next buyer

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
