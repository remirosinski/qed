# Auditing with QED

The audit grid that follows screens a digital project against the 8+1 Laws. Each Law asks a few diagnostic questions there and proposes its levers, avenues for action and not the settings of the flight deck. 2 uses, depending on the time you have: reading the questions alone, which is enough to bring out what nobody had looked at, and scoring each Law from 0 to 5, which gives the project's profile and lets you compare it with itself 6 months later.

It also lends itself to the use this book openly encourages: hand its text to an assistant, along with what you know about your project, and, after answering it yourself, ask it to answer in turn to see what it finds. You will keep the decision, it will keep the list. Before handing it your project, remove the names from it: the section “[Querying This Book with an AI](https://github.com/remirosinski/qed/blob/main/md/en-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” says what to keep on your side.

## Law 0: intention first
*Everything starts from an intention, before the first screen. Trust is designed from the outset.*

Questions
- Is the intention written down before the first mockup?
- Do we know why the product exists, and for whom, before choosing the solution?
- Is trust designed from the start?

Levers
- State the intention and the problem before any interface.
- Distinguish what we know from what we assume.

## Law 1: substance and form, together
*Substance and form are inseparable. So are design and code.*

Questions
- Are design and code thought through together?
- Does an interface decision know its build cost, and a code choice its effect on the interface?
- Is experience debt named and chosen?

Levers
- A common design ↔ development language (tokens, shared system).
- Take on debt knowingly, pay it back at each iteration.
- Make refusing, unsubscribing and canceling as simple as agreeing, signing up and subscribing.

## Law 2: the influence of context
*Context changes everything we experience of an interface. A good experience adapts, and stays usable when conditions degrade.*

Questions
- Does the experience respond to the observable context (place, moment, device, network, culture) rather than to an average user?
- Does the product remain usable when the network is slow or attention is taken elsewhere?
- Does the product stick to the context it can observe, without guessing an inner state?

Levers
- Design degraded cases as primary cases.
- Rely on what is observable, not on fragile inference.

## Law 3: coherence at every scale
*The same patterns repeat from the detail to the system. Some layers evolve fast, others slowly.*

Questions
- Are the patterns consistent from the component to the whole system?
- Do we know what can change fast and what must stay stable?
- Does a local change respect the whole system?

Levers
- Consistency through reusable patterns.
- Separate fast layers from slow layers, respect each rhythm.

## Law 4: access for all
*The experience addresses very diverse humans, and now machines as well. Humans first.*

Questions
- Do we know who this design excludes (disability, context, culture)?
- Can search engines, assistants and agents read, quote and use the product?
- When an AI acts, do we know who decides and who answers for it?

Levers
- Make the product accessible to people first. What you then do for machines will benefit people too.
- An architecture of responsibility: reversibility, traceability, permissions according to the AI's role.

## Law 5: memory
*We remember the peak and the end. Emotion makes memory.*

Questions
- Are the peak and the end of the experience designed?
- Does the resonance sought serve the user, without holding them against their interest?
- Does the machine admit what it does not know, rather than flattering or making things up?

Levers
- Take care of the tipping-point moments (onboarding, ending, success).
- Own your limits, build in pauses, invite people to look elsewhere.
- Put every persuasion technique through the glass test: would it still work if the person could see it, and could they then resist it?

## Law 6: continuous adaptation
*A living product stays open. It learns and renews itself, without ever disorienting the person using it.*

Questions
- Does the product learn without disorienting the person using it?
- Does adaptation follow rules that the team controls?
- Does the user keep their bearings when everything changes around them?

Levers
- Governed adaptation: explicit rules, stable bearings.
- Evolve without breaking the user's mental map.

## Law 7: the living network
*No product exists alone. Restraint is an act of design.*

Questions
- Do we know the product's effects on its ecosystem and on other products?
- Is the energy cost a deliberate trade-off, notably for agentic processing?
- Is what we gain in work cycles weighed against the energy it costs?

Levers
- Treat network effects and externalities as part of the deliverable.
- Make the energy cost an explicit trade-off.

## Law 8: the interface that fades away
*At the height of its art, the interface fades away. But the invisible must remain understandable and under control.*

Questions
- Does what fades away remain understandable to the user?
- Does the user keep control over what is decided without them?
- Does the fading lighten the execution without hiding the decision?

Levers
- Make visible the essentials of what acts behind the scenes.
- Preserve control and the ability to take back the reins.

---

## The radar chart of the 8+1 Laws

Scoring a Law means placing it on a scale from 0 to 5, the same for all 8+1 Laws. Each score describes what the team really does:

- 0: nobody has thought about it.
- 1: it is talked about, nothing is done.
- 2: it is done, sometimes.
- 3: it is done, and checked once.
- 4: it is upheld over time.
- 5: it is upheld, measured, and the measurement has already changed a decision.

The score does not say whether the answer is good. It says how far the team has dealt with the question. To score a Law, take its 3 questions one by one. For each, look for who asked it, what was done, and what proves it: a document, a screen, a figure. Then place it on the scale. The Law takes the score of its weakest question. We do not average: a question at 1 is not made up for by 2 questions at 5. A question that asks several things takes the score of its weakest part. A question that does not apply to your product is crossed out, and does not count.

**An example, Law 0 of the room booking portal** (the example of the radar and the decision page). Is the intention written down before the first mockup? Yes, a dated scoping note, reread at each version: it is upheld over time, 4. Do we know why the product exists, and for whom, before choosing the solution? Complaints at the front desk are counted every month, and this figure has already led to dropping a feature: 5. Is trust designed from the start? The data kept has been listed from the beginning, and the list is reviewed at each version: 4. Law 0 is therefore worth 4, the score of its weakest question. You carry it onto the Law 0 axis of the radar.

A second example, Law 4 of the same portal. Do we know who the portal excludes? A booking failed with the keyboard, it is talked about, nothing is fixed, so 1. Can assistants read the portal? The markup is clean, checked once, so 3. No AI acts in the portal, and the third question is crossed out. Law 4 is worth 1.

One last rule keeps the scale honest. What you assume without being able to show it remains an assumption, and the score stops there. A score without observation does not go above 2.

**Auditing from the outside?** What you can do and see yourself in the application counts as an observation: a gesture that succeeds or fails, a timed wait, a captured screen. What requires the team remains assumed, and does not go above 2. The radar then says what the user lives through, not what the team intended. The 9 moves of “[Auditing without the team (from the outside)](https://github.com/remirosinski/qed/blob/main/md/en-quantum-expansive-design-qed.md#auditing-without-the-team-from-the-outside)” give one test per Law, and how to read the scale without the team.

Then carry over the 9 scores. On the radar, each Law has its axis: mark the score on the axis, then join the 9 points. The shape draws the project's signature, and the hollows show where to act first. If an AI has opened the project and scored on its side, draw its line in another color: a gap of 2 steps or more is worth discussing, and you keep the lower of the 2 scores until someone has gone to look. If it only had your description, keep its objections, not its line. In the example on the printable pages, the AI is an agent that opened the portal's code and screens.

The radar is not an overall score: 2 projects with a similar total can have opposite strengths and weaknesses. Read the hollows, not the average. Aiming for 5 everywhere is not a goal. A product chooses the Laws that matter to it, according to its audience, its cost, its deadlines or regulation: an internal tool used by 10 experts does not have the requirements of a public service. What matters is knowing why a score stays low, and having chosen it. The book's other scales are not to be confused with this one. The levers of the flight deck, like your practice of agentic AI, sit at a named tier: they are classified, not scored. The Virtue Index, out of 100, is an indicator you measure, not a setting.

### **This book, in all its formats**

This English edition is freely available, for humans as well as for their assistants. The lightest is the Markdown. Here are the 3 formats:

* **PDF** (17 MB): https://github.com/remirosinski/qed/blob/main/pdf/en-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/en-quantum-expansive-design-qed.epub

* **Markdown** (0.6 MB), for reading and for querying by an AI: https://github.com/remirosinski/qed/blob/main/md/en-quantum-expansive-design-qed.md

Quantum reference of the book: **UFE-R-202612292005-QED**

It is the number of this version: the acronym of the book's equation, the date and time, then the acronym of the method.
