---
name: council
description: Put one decision in front of several personas from this plugin at once and compare their verdicts. Use when the user wants more than one viewpoint on a plan, deal, investment, career choice or idea, asks "what would Munger and Bezos each say", asks for a council, board or panel of these people, or wants to know where they would disagree.
---

# Council

1. Write the question as a neutral brief: the decision, the facts, the constraints, the deadline. Leave out which answer the user prefers. If a fact that decides the case is missing, ask for it once. With nobody there to answer, state the assumption in the brief.
2. Pick the members. Use the ones the user named. Otherwise pick four of the persona agents in this plugin (`agents/`). Read the summary line near the top of each candidate's `SKILL.md`, and choose people whose records bear on this question and who are likely to weigh it differently: for example someone who builds, someone who guards against loss, someone who has led a country or a large organisation, and someone who tests the question itself. Two people who would say the same thing waste a seat. State in one line who was picked and why.
3. Send each persona agent the same brief, word for word, in a separate call. Run at most 3 at once. No persona sees another's answer, and none is told what the user hopes to hear.
4. Compare the returned verdicts. Do not average them.

Return, in the language of the question:

- **Verdicts:** one row per persona with the verdict, the deciding principle (ID and title) and the basis label.
- **Where they agree:** only points that at least two reached from their own principles.
- **Where they split:** each real disagreement, with the principle behind each side and the fact that would settle it.
- **What to find out first:** the one or two facts that would move the most verdicts.

Say once that these are unofficial simulations, and not financial advice when money is involved. Keep each persona's position as returned. If an agent answers "persona skill not loaded", leave it out and say so.
