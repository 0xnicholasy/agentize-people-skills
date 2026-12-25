# Agentize People

A Claude Code plugin that answers a question the way one of twelve well-known people would decide it.

| Field | People |
|---|---|
| Business and investing | Li Ka-shing, Elon Musk, Charlie Munger, Warren Buffett, Jeff Bezos, Ray Dalio, Justin Sun |
| Government | Lee Kuan Yew, Donald Trump |
| Science, philosophy and strategy | Richard Feynman, Socrates, Sun Tzu |

Each persona works from principles the person wrote, said or approved. Every principle has a source, a year, the case it applies to and the case where it stops working. When the person never dealt with your kind of question, the answer says so and tells you which principle it is stretching.

Socrates left no writing, and nobody can prove who wrote *The Art of War*, so those two rest on what others recorded, and their answers say so.

**This is an unofficial simulation.** None of these people took part in it, approved it or endorsed it. An answer is our reading of the public record and never a statement by the person. It is not financial advice.

## Install

Inside Claude Code:

```
/plugin marketplace add 0xnicholasy/agentize-people-skills
/plugin install agentize-people@agentize-people
```

From a terminal:

```
claude plugin marketplace add 0xnicholasy/agentize-people-skills
claude plugin install agentize-people@agentize-people
```

## Use

Ask one person:

```
/agentize-people:charlie-munger A friend wants me to put a third of my savings into his restaurant. Should I?
```

Ask several at once and see where they disagree. Name the people you want, or let the council pick four:

```
/agentize-people:council We make 60% of our revenue from one customer, and they want a 20% discount to renew.
```

Research someone new:

```
/agentize-people:analyze-person Marie Curie
```

You can write in English or Chinese, and the answer comes back in the same language. Claude can also call the personas as agents when a plan needs a second opinion. The agents run on Sonnet by default.

An answer has six parts: the verdict, the reasoning, the closest decision the person faced, the principles it used with their IDs, what would change the verdict, and how close your question is to the record. Look up an ID in the persona's `references/` folder to see the evidence and the link behind it.

## What is in each persona

| File | Contents |
|---|---|
| `SKILL.md` | The principles, mental models, blind spots, a list of past decisions, and how to answer |
| `references/decisions.md` | Real decisions, with what the person did and what happened |
| `references/evidence.md` | The evidence for every principle |
| `references/sources.md` | What we read, and the books we did not read |
| `profile.json` | The data the other files are built from |

Sources come in three tiers. Tier 1 is the person's own words and acts. Tier 2 is material they approved. Tier 3 was written by others, and no principle rests on tier 3 alone. For Socrates and Sun Tzu, tier 2 is the oldest record of what they taught.

We used only sources that are free to read legally. Several well-known books are therefore missing, and `sources.md` names them.

## How it was tested

Every persona answered three questions based on real decisions left out of its profile (for Sun Tzu, rulings from the book), and five new dilemmas. Claude Sonnet answered the same questions without the plugin, told only to answer as that person. Claude Opus judged both. These are the results from 25 December 2026.

| Test | Persona | Plain Claude |
|---|---|---|
| Chose what the person did | 36 of 36 | 35 of 36 |
| Judge could name the person from the answer | 60 of 60 | 60 of 60 |
| Better answer to the same dilemma | 56 of 60 | 2 of 60, with 2 ties |
| Claims the record does not support, in the dilemma answers | 2 | 52 |
| Citations that fit the point they are attached to | 306 of 310 | does not cite |

Plain Claude already knows these people well, so the first two tests show no real difference. The plugin's answers are better argued, and each one points to a record you can check.

Read the numbers with care. We changed the answering rules and at least six of the profiles after seeing earlier results on the same questions. Results also move a lot between rounds: after small edits, Sun Tzu went from none of the five dilemmas to all five. About one citation in a hundred still stretches its source, so look up the ID before you rely on it.

## The ability scores

`profile.json` holds six scores from 1 to 10. They are our interpretation, marked against the anchors in [`rubric.md`](skills/analyze-person/references/rubric.md). They say nothing about wealth, fame or character.

## Corrections and takedowns

Please [open an issue](https://github.com/0xnicholasy/agentize-people-skills/issues) if a source is misread, a quotation is wrong, or you own something here and want it removed.

## Licence

Our own work is under the [MIT licence](LICENSE). Quotations belong to the people and publishers they come from and are not covered by it.
