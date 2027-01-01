# The Arvelom Manifesto

*Full edition · January 2027 · For people and their AI agents*

Two revised quotes arrive at the same desk on Monday. The supplier has raised the price by the same amount on two otherwise identical orders. The buyer must stop one and may release the other. The difference between the two is a decision the director made on Friday.

## A precedent or an exception?

To see how the workshop got here, go back to an earlier order. A buyer accepts a price increase without going back to the director. Ask her why.

*She told me I could. We did exactly this on the last order.*

Ask the director about the last order.

*I let that one through. We were about to lose a customer.*

One remembers a precedent. The other remembers an exception.

Now give them a perfect record of that conversation. Their AI agents can retrieve every message and every attachment. The workshop still has to decide whether the buyer can do it again tomorrow.

A single person directing a dozen agents does a thirteenth job. She keeps track of what the answers mean together, which promises still bind and who can change them.

Once work crosses desks, a private instruction can acquire public consequences. The buyer tells her assistant to accept small increases. Production takes the resulting confirmation as permission to begin. By the time the director sees the invoice, everyone may have followed their instructions to the letter.

## The hour and the minute

Suppose a manager spends an hour reconciling two copies of an order and a minute deciding whether to accept a lower margin to keep a promise. An agent could draft the emails and another could summarize the replies.

Give purchasing and production a shared revision of the order and the hour can disappear. The minute is why we need her.

Both tasks occupied the same box on an organization chart. Replacing each employee with an agent in the same box would preserve the work we should have questioned first. And a purchasing team that clears its inbox twice as fast by passing unresolved exceptions to the factory has simply moved a queue.

Follow the order all the way to the customer. What happened to delivery, rework, margin and the time everyone spent resolving exceptions? That question tells us which work to remove. It also tells us which decisions are worth preserving.

## Who owns the means of production?

The workshop could put every approval on one platform. Give it the rules, records and tools to handle exceptions and a new buyer can pick up where the last one left off. That can be an excellent bargain.

Now imagine the platform changes its terms. The workshop can export its history, but the rules that gave the records meaning run only on that platform. A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.

When software carries out the work of a business, control of the software confers economic power. We would start with the decisions that distinguish a company, bind it to someone else or expose it to losses it cannot undo. For each one, what would the company have to rebuild to change suppliers?

We owe the workshop the same accounting. With Arvelom it can leave with a working application. It would lose the use of our compiler. Whether that is a good trade depends on what it takes to change a rule. Monday's two orders give us a way to ask that question.

## Intelligence should become capital

Suppose the buyer and the director settle on an exact-price rule. They write down why and keep a sanitized copy of the disputed order. Before an engineer touches the software, the director writes two predictions.

- Raise the price after approval. The order must stop.
- Leave the approved price alone and meet all the other conditions. The order must go through.

A system that blocks everything would pass the first test.

There is another reason to put the predictions in the director's hands. A program and a test generated from the same mistaken specification can agree perfectly. The two cases express what the business expects independently of how an engineer expressed the rule.

These two small cases tell a successor something a record of a thousand successful purchases might never reveal. They tell her where the company meant to draw the line.

That is what we mean by capital. The company can buy intelligence by the minute and use it to create a capability that lasts for years. A rule people understand, an application that enforces it and evidence that it still works can survive the departure of the original buyer, engineer or model provider.

There is a trap here. Suppose a supplier begins making frequent small adjustments. Each delay costs the workshop more than the increase. A perfectly enforced rule now destroys value with every order it holds.

The successor needs the director's reason as much as she needs the test. If the purpose was to protect a narrow margin, she can bring evidence that the delays are eroding it. The company has to give someone the authority to hear that case and change the rule.

**An enterprise can automate a mistake for longer than anyone remembers making it.** The capacity to reconsider a decision is part of what the next generation should inherit.

## One compiler, two legitimate answers

Two manufacturers could agree on every fact in our opening story and choose different rules.

| Decision | A workshop buying to a fixed quote | A factory buying within a delegated limit |
| --- | --- | --- |
| What did the director authorize? | The exact quoted price | A maximum spend for this order |
| What if the price rises but the total stays within the factory's limit? | A price increase requires a fresh signature. | The factory buyer can proceed if the other conditions still hold. |
| What should a test demonstrate? | An old signature cannot release a revised price. | A buyer can act within the limit and must stop above it. |

These are illustrative policies. A compiler has no business choosing between them. The people who bear the consequences must make that choice.

An engineering team can implement either rule in a shared library.

Suppose a rejected order can be corrected and resubmitted. The ordinary release route calls the library. The resubmission route goes straight to release.

**The check is correct. The failure is the place where nobody thought to call it.**

That is the case for working from a description of the whole process. The company specifies roles, reporting relationships, decisions, required evidence, delegated powers and routes for exceptions. The director can ask whether there is *any* modeled way to release an order without the required approval.

Arvelom checks the model. From one revision the compiler deterministically generates the coordination code, role interfaces, instructions and limits for AI steps, automated tests and a read-only process map. The director can trace the exception route. An engineer can check the behavior of the running application against the disputed order.

The company still needs engineers for its own calculations and for connections to existing systems. Matching an irregular supplier PDF to the right order or discovering whether a purchasing system received an instruction can take substantial work.

## What a formal model can settle

Return to the workshop. Its director has chosen the exact-price rule.

**Before an order runs**, the compiler examines the branches in the model for routes that bypass required checks, including the route back from an exception. It also checks declared conditions at each stage, authority and numerical bounds. This argument covers the modeled process under its stated assumptions. It cannot cover a release entered separately in a purchasing system outside the model. The generated program still needs tests against the director's examples.

**When the price changes**, the workshop's integration brings in the supplier's email. A model proposes a price from the attachment. A perfectly well-formed number can come from the wrong line. In this example the buyer checks the price and revision against the supplier's quote.

Once the revised price is recorded, the old signature remains evidence of yesterday's decision. Under the workshop's rule it can no longer authorize release. An attempt to proceed is blocked and recorded. The director can decide whether to sign the new terms.

**Afterward**, the process map shows which routes were available in that compiled version. The local case history shows the route taken, the proposals, the signing role and the failed attempt. Identifying the individual behind a signature also depends on the company's access controls and who administers the host. A conversation outside the application remains outside that history unless someone brings it in.

An owner needs both views. A route can exist for years without anyone taking it. An excellent record of yesterday's orders can tell us very little about whether that route is open tomorrow.

## The Monday test

On Friday the workshop's new buyer makes her case. The director agrees to give buyers the same discretion as the factory. The engineer asks when the change takes effect.

*Monday.*

*On orders we open on Monday, or on every order on my desk on Monday?*

The answer changes the software. The director chooses new orders only. Before anyone edits the specification she makes a fresh pair of predictions. All other conditions are met.

| Order | Revised quote received Monday | Expected outcome |
| --- | --- | --- |
| Opened Friday | Increase within the new ceiling | Stop for approval. The exact-price rule still applies. |
| Opened Monday after the change | Identical increase | The buyer may proceed under the new delegation. |

The engineer edits a readable text specification. The team can review the change in Git alongside the code and replay sanitized cases in the compiler.

The director can inspect the updated map and check the outcome against her predictions. People approve the rollout. With the two versions running side by side, each order stays on the version it started under. Seeing one stop and the other proceed may be the best evidence that the change worked.

Had the director meant every open order, the team would need a separate plan to apply the change to existing work.

Changing an AI model is a different decision. A company can try another local or cloud model on the same task while retaining its approval rules. The replacement still has to earn the job. How often does it read the wrong line, miss a qualification or refer an ordinary case to a person? A model that is cheaper per call can be expensive per completed order.

## What the supplier can rely on

Now look at those same orders from the other side. Both quotes left the supplier's inbox on Monday. A record inside the workshop that one order stopped and one went through tells the supplier nothing until the workshop communicates which revision it accepts.

This is where we want enterprises to be independent and their production systems to interoperate. They should share the commitment. Each should own the rules by which it makes one. The supplier needs to know which price the workshop accepted. It has no need to know the buyer's spending ceiling.

Today a supplier can keep using email. The workshop builds the integration and checks which revision each party accepted. The test at this boundary is whether the two businesses, working from their own records, would name the same price for the same order.

## What if the company wants to replace us?

There are two useful ways to test our position. Disconnect the workshop from Arvelom and ask it to finish the current order. Then ask it to change the policy for the next one.

**Finish the order.** Under our default pilot terms, confirmed in writing before the pilot begins, the company keeps its specifications, records, applications and offline tests permanently for its own business.

The exported Python application runs on company infrastructure with its own local SQLite store. It needs no proprietary Arvelom runtime and carries no per-execution fee from us. The company still operates its integrations and pays for any models it uses.

We designed the current single-host deployment for departmental workflows. We have yet to publish high-concurrency benchmarks.

**Change the policy.** The company's engineers can edit the exported code directly and run the bundled tests. To verify a revised specification and generate a new application, it needs our compiler. If we ceased operating during a pilot, the company would lose that route to regeneration.

Why retain the compiler? Our business is improving the part that many companies can use in common. We plan to license that technology. The rules that distinguish one company from the next belong to that company.

That gives us economic power over the cost of its next change. We believe a company should accept the dependency only if it can maintain the exported code and the work saved across successive changes justifies the cost of compiler access. If independent recompilation is essential, our current pilot cannot meet that requirement.

There is a price to taking over the code. When an engineer edits generated coordination code by hand, the original map and checks still describe the earlier version. A later compilation can overwrite those edits unless the change goes back into the specification. Designated custom code and integration adapters survive normal recompilation. If a supplier adapter must now return both a price and a revision, an engineer has to update and retest that interface.

**Know what leaves the company.** During a pilot, Arvelom runs the compiler in an isolated environment. It receives the process specification, including approval logic, and synthetic or sanitized cases for replay. We confirm access and deletion terms with the company before the pilot. Live case records stay on company servers. If a team uses a cloud model, the provider receives the input for the step assigned to it.

## Where the argument could fail

Our wager is strongest when several roles commit the business to expensive decisions and the rules keep changing. One such process may be enough. For a small team that handles a rare exception in a short conversation, maintaining a formal model could cost more than the problem.

The strongest alternative may be a modest extension to software the company already owns. Give both approaches the Monday change and the same acceptance cases. Then reverse the policy. Count how many people have to get involved, how much they have to touch and what it costs to demonstrate that the old and new orders still obey the right rules.

If the existing team can do that with equal confidence at lower total cost, we would keep the existing system.

Arvelom is in closed, founder-led pilots. Individual compiled processes handle real work in select companies. No company yet runs this way end to end. Commercial licensing has yet to open. The savings from repeated changes are a hypothesis to measure in each business.

## A test for the next buyer

Here is an exercise for an owner and an AI agent. Pick a costly decision. Reconstruct a sanitized version with the outcome hidden. Give the agent only the policy and the evidence available at the time. Have the process owner and the agent predict the permitted action separately, then reveal what happened. A disagreement is a place to look for missing information or contested authority.

| Question | Evidence that could change the answer |
| --- | --- |
| Did coordination actually fail? | Reconstruct the terms each person could see at the time. A message that arrived after release may explain the loss even if everyone applied the rule correctly. |
| Would a different rule have helped? | Pair the disputed order with a legitimate order the new rule might delay. Count both missed errors and needless stops. |
| Is compilation worth the dependency? | Put the same sequence of policy changes through both approaches. Include integration, maintenance, operator time, model use and the cost of mistakes. Track freed staff time separately from cash saved. |
| What did the company keep? | Give a successor the specification, application, tests and case history. Have the original engineer sit out. Record the first point at which the successor needs help or access to a vendor. |

Then give that successor the two orders on either side of the policy change. Can she explain why one stopped and the other went through? Can she change the limit, demonstrate which cases should now behave differently and check that the rest still work?

If the only person who can answer is the engineer who left, the workshop has moved the original problem from one person's head to another's.

We want the next buyer to be able to say, *I know why we stopped that order. I can show you what would happen today. And I think it is time we changed the rule.*

---

[The short manifesto](../README.md) · [Explore Arvelom or talk to the founders](https://arvelom.com/)
