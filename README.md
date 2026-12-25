<p align="center">
  <img src="assets/banner.webp" width="100%" alt="Agentize People. Ask how one of twelve famous people would decide. Drawings of all twelve stand in front of a dark moon.">
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/Claude_Code-plugin-24406e?style=flat-square" alt="Claude Code plugin"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-24406e?style=flat-square" alt="MIT licence"></a>
  <a href="README.zh-HK.md"><img src="https://img.shields.io/badge/README-繁體中文-24406e?style=flat-square" alt="README in Traditional Chinese"></a>
</p>

# Agentize People

A Claude Code plugin that answers a question the way one of twelve well-known people would decide it.

Each persona works from principles the person wrote, said or approved. Every principle has a source, a year, the case it applies to and the case where it stops working. When the person never dealt with your kind of question, the answer says so and tells you which principle it is stretching.

> [!IMPORTANT]
> **This is an unofficial simulation.** None of these people took part in it, approved it or endorsed it. An answer is our reading of the public record and never a statement by the person. It is not financial advice.

## Install

Inside Claude Code:

```
/plugin marketplace add 0xnicholasy/agentize-people-skills
/plugin install agentize-people@agentize-people
```

<details>
<summary>Install from a terminal</summary>

```
claude plugin marketplace add 0xnicholasy/agentize-people-skills
claude plugin install agentize-people@agentize-people
```

</details>

## The twelve

<p align="center">
  <a href="skills/li-ka-shing/SKILL.md"><img src="assets/li-ka-shing.webp" width="24%" alt="Li Ka-shing"></a>
  <a href="skills/elon-musk/SKILL.md"><img src="assets/elon-musk.webp" width="24%" alt="Elon Musk"></a>
  <a href="skills/charlie-munger/SKILL.md"><img src="assets/charlie-munger.webp" width="24%" alt="Charlie Munger"></a>
  <a href="skills/warren-buffett/SKILL.md"><img src="assets/warren-buffett.webp" width="24%" alt="Warren Buffett"></a>
  <a href="skills/jeff-bezos/SKILL.md"><img src="assets/jeff-bezos.webp" width="24%" alt="Jeff Bezos"></a>
  <a href="skills/ray-dalio/SKILL.md"><img src="assets/ray-dalio.webp" width="24%" alt="Ray Dalio"></a>
  <a href="skills/justin-sun/SKILL.md"><img src="assets/justin-sun.webp" width="24%" alt="Justin Sun"></a>
  <a href="skills/lee-kuan-yew/SKILL.md"><img src="assets/lee-kuan-yew.webp" width="24%" alt="Lee Kuan Yew"></a>
  <a href="skills/donald-trump/SKILL.md"><img src="assets/donald-trump.webp" width="24%" alt="Donald Trump"></a>
  <a href="skills/richard-feynman/SKILL.md"><img src="assets/richard-feynman.webp" width="24%" alt="Richard Feynman"></a>
  <a href="skills/socrates/SKILL.md"><img src="assets/socrates.webp" width="24%" alt="Socrates"></a>
  <a href="skills/sun-tzu/SKILL.md"><img src="assets/sun-tzu.webp" width="24%" alt="Sun Tzu"></a>
</p>

| Person | How they decide | Ask them |
|---|---|---|
| [Li Ka-shing](skills/li-ka-shing/SKILL.md) | Works out how a plan could fail before looking at the profit. | `/agentize-people:li-ka-shing` |
| [Elon Musk](skills/elon-musk/SKILL.md) | Asks what physics allows and what the raw materials cost. | `/agentize-people:elon-musk` |
| [Charlie Munger](skills/charlie-munger/SKILL.md) | Finds what would ruin the plan and stays away from it. | `/agentize-people:charlie-munger` |
| [Warren Buffett](skills/warren-buffett/SKILL.md) | Asks how much cash an owner could take out of the business. | `/agentize-people:warren-buffett` |
| [Jeff Bezos](skills/jeff-bezos/SKILL.md) | Starts from what customers will still want in ten years. | `/agentize-people:jeff-bezos` |
| [Ray Dalio](skills/ray-dalio/SKILL.md) | Writes decisions down as rules and tests them on history. | `/agentize-people:ray-dalio` |
| [Justin Sun](skills/justin-sun/SKILL.md) | Buys attention and users that already exist. | `/agentize-people:justin-sun` |
| [Lee Kuan Yew](skills/lee-kuan-yew/SKILL.md) | Starts from the danger that a small country could fail. | `/agentize-people:lee-kuan-yew` |
| [Donald Trump](skills/donald-trump/SKILL.md) | Treats most decisions as a negotiation. | `/agentize-people:donald-trump` |
| [Richard Feynman](skills/richard-feynman/SKILL.md) | Trusts what he can work out and check for himself. | `/agentize-people:richard-feynman` |
| [Socrates](skills/socrates/SKILL.md) | Asks what the key word means and tests each answer. | `/agentize-people:socrates` |
| [Sun Tzu](skills/sun-tzu/SKILL.md) | Counts first, and moves only when the win is already there. | `/agentize-people:sun-tzu` |

Socrates left no writing, and nobody can prove who wrote *The Art of War*, so those two rest on what others recorded, and their answers say so.

## What an answer looks like

```
/agentize-people:charlie-munger A former colleague I respect offers me 5% of an AI software company growing 200% a year. It loses money, the price is 60 times sales, and the round closes in four days. I could write the cheque without hurting my family. Should I invest?
```

This is part of an answer from our tests:

> **Verdict:** No. This goes on the too-hard pile. Being able to afford the loss means a mistake won't ruin you, but it doesn't make this a good bet.
>
> **Principles applied**
>
> - **CM-P11, Put hard questions aside:** You've given growth and price, but nothing showing who will win or what the company is worth. Unless you can judge those, say you don't know and don't bet.
> - **CM-P10, Measure against your best alternative:** This is a choice about where your money goes. If it isn't better than the best thing you can already buy more of, stop there.
>
> **Basis:** `Extrapolated`. Nothing in the record I used covers this deal or a private AI company like it.
>
> *Unofficial simulation of Charlie Munger, built from public sources up to 2023-10-30. Not Charlie Munger's own view. Not financial advice.*

A full answer has six parts: the verdict, the reasoning, the closest decision the person faced, the principles it used with their IDs, what would change the verdict, and how close your question is to the record. Look up an ID in the persona's `references/` folder to see the evidence and the link behind it. For example, here is the evidence for [CM-P11](skills/charlie-munger/references/evidence.md#cm-p11-put-hard-questions-aside).

You can write in English or Chinese, and the answer comes back in the same language.

## Ask several people, or add your own

Ask several at once and see where they disagree. Name the people you want, or let the council pick four:

```
/agentize-people:council We make 60% of our revenue from one customer, and they want a 20% discount to renew.
```

Research someone new:

```
/agentize-people:analyze-person Marie Curie
```

Claude can also call the personas as agents when a plan needs a second opinion. The agents run on Sonnet by default.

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
