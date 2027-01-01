# The Arvelom Manifesto for AI Agents

*The extended argument behind [The Arvelom Manifesto](../README.md), for people and the agents they ask to think it through with them.*

## Suppose every agent gets the answer right

Imagine a manufacturer about to place an order. Purchasing asks its AI assistant whether the director signed yesterday. Yes. Production asks its own assistant whether the order shows the supplier's latest price. Yes.

Both answers are accurate. The supplier raised the price this morning.

**Did the director agree to pay the price the company is about to pay?**

That depends on what a signature means in this company. Perhaps the director approved an exact price. Perhaps she authorized the buyer to spend up to a ceiling. Perhaps the two departments have been working from different understandings of that authority for years.

A capable person working alone with several agents does a second job almost invisibly. She knows which conversation supersedes which, what she promised a customer, and where her authority ends. She notices when two correct answers belong to different versions of the world.

Give every employee the same tools and that second job still needs doing. Each person can finish more work while colleagues spend more time reconciling the results. A prompt on one laptop can quietly become company policy for everyone downstream.

This is the organizational problem of AI. As intelligence becomes easier to obtain, **the ability to organize it becomes scarce**. Even a model that understood every word of the supplier's email would still need someone to decide what the buyer has the authority to do.

## Who owns the means of production?

There is an attractive answer to the coordination problem. Put everyone on one platform. Give it the rules, the records, the tools and enough history to handle the exceptions. The next employee can pick up where the last one left off.

For a business whose needs fit the platform, that can be an excellent bargain. The harder question comes ten years later, when the business wants to leave.

Suppose the manufacturer can export every order it has ever placed. Can it also take with it the rule that would stop the next order going out at an unauthorized price? Can a new engineer run that rule against an old case, see why it fired and change it under the director's authority?

A company can possess a complete history of its decisions and still have to buy back the ability to make the next one.

When software carries out a growing share of production, control over that software becomes an economic question. Who can change the terms on which work continues? Who can choose a different supplier of intelligence? Who keeps the benefit of a decade spent learning how the business works?

We want an economy of independent enterprises. Within each business, people need a shared understanding of what binds them. Across businesses, we want the freedom to reach very different answers.

The supplier and the manufacturer need to agree on which quote is current and which terms each has accepted. They can do that while keeping their margins, approval chains and choice of AI private. We want their systems to be able to exchange commitments even when the companies have designed them differently.

## Intelligence should become capital

Consider what happens after the first expensive mistake.

Someone discovers the price change. An experienced buyer explains how to catch it. A manager writes a better instruction. The next person who encounters the problem may be lucky enough to find it.

Now imagine that the buyer and the director settle exactly what the signature covers. They preserve the disputed order as a test case, express the rule in a form the business can inspect, and put it to work on every relevant order. The next buyer inherits the benefit of a mistake she never had to make.

That is what we mean by capital. The effort spent solving a problem leaves behind a capability the enterprise can use again. Its value depends in part on how readily a successor can challenge it when circumstances change.

Some knowledge belongs in a conversation. A supplier may deserve a second chance for reasons that have never arisen before. We want people to have time for that judgment. They should be able to rely on ordinary code to check arithmetic and enforce a settled spending limit each time an order moves.

## Which work should disappear?

Imagine the buyer forwards every revised quote to a manager, who compares it with the signed order and emails the result to production. An agent could do the forwarding. A second agent could summarize the reply.

Why does the message have to travel at all?

If the manager is compensating for two departments looking at different versions of an order, a shared revision and a reliable check may remove the handoff. If the manager is deciding whether a lower margin is worth accepting to keep a customer promise, removing that decision changes who controls the company's money.

The same box on an organization chart can conceal both jobs.

We would start with the outcome the customer is paying for. Trace a real case backward, including the work people did outside the official process. For each handoff, ask what becomes known, who gains authority to act and what loss the step is supposed to prevent. A step with no convincing answer is a candidate for removal.

This changes how we judge automation. A purchasing team that clears its inbox twice as fast by passing unresolved exceptions to the factory has moved a queue. What happened to delivery, rework, margin and the time everyone spent resolving the exceptions?

## A thousand enterprises, a thousand ways to work

Two manufacturers could agree on every fact in our opening story and choose different rules.

| Decision | A workshop buying to a fixed quote | A factory buying within a delegated limit |
| --- | --- | --- |
| What did the director authorize? | The exact quoted price | A maximum spend for this order |
| What if the price rises but the total stays within the factory's limit? | A price increase requires a fresh signature. | The factory buyer can proceed if the other conditions still hold. |
| What should a test demonstrate? | An old signature cannot release a revised price. | A buyer can act within the limit and must stop above it. |

These are illustrative policies. A compiler has no business choosing between them. The people who bear the consequences must make that choice.

Yet both companies need a way to connect a decision to its terms, enforce a limit, show the right work to the right person and preserve what happened. Why ask an engineering team or a coding agent to reconstruct those mechanisms for every new process? Why spend model calls generating another version of the same machinery each time a rule changes?

**A thousand independent enterprises should be able to use the same compiler and organize their businesses in a thousand different ways.**

That conviction led us to build Arvelom as a compiler. The enterprise supplies a formal description of its own operating model, including processes, roles, reporting relationships, delegated powers, required evidence and routes for exceptions.

From that description the compiler deterministically generates the code that coordinates the work, role interfaces, instructions and limits for AI steps, tests and a read-only process map. A point where a person must decide becomes an explicit step. The person still makes the decision.

Engineers write the calculations peculiar to the business and connect the application to existing systems. Getting an irregular supplier PDF into the right order, or finding out whether an existing purchasing system received an instruction, can take substantial engineering work.

## What a formal model can settle

Return to the workshop. Its director has chosen the exact-price rule.

**Before an order runs**, the question is whether any modeled route can reach release without the required approval. This includes the route back from an exception. Arvelom checks modeled paths, the conditions attached to each stage, and declared authority and numerical limits. These checks reach only as far as the properties and assumptions in the model. We test the generated software separately because checking a specification alone cannot establish that the program follows it.

**When the price changes**, the workshop needs a way to learn about it. A supplier can keep using email. The workshop's own integration brings the message into the process. A model can propose a price from the attachment. A perfectly well-formed number can still be the price from the wrong line. Where that risk matters, the process needs an independent check against the source.

Once the revised price is recorded, the old signature remains evidence of yesterday's decision. Under the workshop's rule it can no longer authorize release. An attempt to proceed is blocked and recorded. The director can decide whether to sign the new terms.

**Afterward**, the process map shows which routes were available in that compiled version. The local case history shows which route people and agents took, what they proposed, who signed and which attempt failed. A conversation outside the application remains outside that history unless someone brings it in.

An owner needs both views. A route can exist for years without anyone taking it. An excellent record of yesterday's orders can tell us very little about whether that route is open tomorrow.

## The cost of changing your mind

So far, the supplier has changed a price. Now let the workshop change its policy.

The director wants to delegate limited discretion to buyers. Which orders will the new authority cover? What happens to a signed order still awaiting release? Can a buyer exceed the limit by taking the exception route?

A good internal engineering team can implement either policy. The case for compilation rests on what happens over a succession of changes. How much work does it take to keep the rules people read, the options they see, the tests engineers run and the behavior of the application in agreement?

In a pilot, the company works with us to edit its specification. We run the compiler in an isolated environment where the team can check the revised rules, inspect the updated map and replay sanitized cases before deployment. People approve the rollout. With versions running side by side, an open order finishes under the version it started on. New orders use the new version. A new policy that must also apply to open orders requires a separate plan.

Changing an AI model is a different decision. A company can try another local or cloud model on the same task while retaining its approval rules. The replacement still has to earn the job. How often does it read the wrong line, miss a qualification or refer an ordinary case to a person? A model that is cheaper per call can be expensive per completed order.

## Independence has to include the freedom to leave us

Our argument about platform dependence applies to Arvelom.

Under our default pilot terms, confirmed in writing before the pilot begins, the company keeps its specifications, operational records, compiled applications and offline tests permanently for its own business. The application is readable Python with a local SQLite store. It runs on company infrastructure without a proprietary Arvelom runtime or a fee to Arvelom for each execution.

**Arvelom retains the compiler.** Verifying an edited specification and generating a new application from it require compiler access. An engineer can maintain the exported code directly after leaving. Once that code diverges from the specification, the old map and checks describe the earlier version. A later regeneration can overwrite changes that were never carried back into the specification.

There is a data boundary here too. In a pilot, the specification, including process structure and approval logic, goes through Arvelom's isolated compiler. Live case records stay on the company's servers. If the company chooses a cloud model for a step, the input for that step goes to the chosen provider.

We want a company to keep working with us because the next change is worth making with our tools. The company should be able to test that proposition while it still has a choice.

## Where the argument could fail

Formalizing an unstable practice can give a bad rule extraordinary reach. A small team that resolves a rare exception in a short conversation may spend more maintaining a specification than it ever spent on the problem. An existing system may already handle the costly cases well.

The strongest comparison is with the best alternative the company could actually deploy. For some teams that means extending software they already own, backed by good tests and engineers who understand the business.

Arvelom is in closed, founder-led pilots. Individual compiled processes handle real work in select companies. No entire company has made this transition end to end. Commercial licensing has yet to open. Our wider claim about the economics of changing an enterprise remains a hypothesis.

Here is a way for a business owner and an AI agent to examine it together. Choose one recurring decision where a mistake hurts. Use a sanitized case, the policy in force at the time and the strongest competing explanation for what went wrong.

| Question for the discussion | Evidence that could change the answer |
| --- | --- |
| Did coordination actually fail? | The handoff, the terms each person saw and the point at which their accounts diverged. A late supplier message may explain the loss even if everyone followed the rule. |
| Would the proposed rule have helped? | The original case and a similar legitimate order that the stricter policy might delay. Count both missed errors and needless stops. |
| Is a compiler worth the dependency? | The same sequence of policy edits on both approaches. Include integration, maintenance, model use, operator time and the cost of mistakes. Track freed staff time separately from cash saved. |
| What would survive an exit? | A successor running the application and its tests without the vendor, explaining a blocked decision and making a change. Record where outside help or compiler access becomes necessary. |

The most revealing person in this exercise may be the next buyer. She was absent when the director set the rule, when the engineer wrote the integration and when the supplier first challenged the price.

Can she see what was agreed? Can she explain why the order stopped? If the rule now costs more than the risk it controls, can she bring evidence to someone with the authority to change it?

That is the enterprise we want her to inherit.

[The short manifesto](../README.md) · [Arvelom and the people building it](https://arvelom.com/)
