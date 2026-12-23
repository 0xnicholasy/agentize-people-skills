# profile.json

`scripts/profile.py validate` is the authority. Limits are characters, English / Chinese. "Both" means `{"en": "...", "zh": "..."}`. All fields are required unless marked optional. Unknown fields fail.

## Top level

| Field | Value |
|---|---|
| `schema` | `1` |
| `slug` | `charlie-munger`; also the folder and skill name |
| `code` | 2 or 3 capitals, starts every id: `CM` |
| `name` | both, 40 / 12 |
| `build` | both, 32 / 10. A role-playing class that fits how they win, such as "Patient Compounder" |
| `summary` | both, 320 / 170. How this person decides, in plain words |
| `status` | `living`, `born` (year), `died` (null or date), `role` 120 / 60, `era` 60 / 30, `domain` 80 / 40, `checked` (YYYY-MM-DD), `sources` (ids), optional `about`: `born` or `both`, for years that are estimates |
| `horizon` | date of the latest source from the person |
| `record` | optional, only when no writing by the person survives beyond doubt. `by` both, 70 / 30: who wrote the words down, completes "recorded by ...". `tier2` both, 48 / 16: label for tier 2 sources. `note` both, 260 / 130: how far the record can be trusted |
| `sources` | 20 or more, 12 or more of tier 1 or 2. With `record`: 8 or more, 1 or more of tier 2 |
| `notRead` | `[{"title", "why"}]` |
| `principles` | 8 to 20 |
| `decisions` | 5 to 16. With `record`: 4 to 16 |
| `models` | 4 to 10 |
| `blindSpots` | 3 to 6 |
| `changes` | 1 to 6 changes of mind |
| `asksFirst`, `stopsWhen` | 2 to 5, both, 200 / 100 |
| `procedure` | 3 to 7 steps in order, both, 200 / 100 |
| `voice` | 3 to 6, both, 200 / 100 |
| `competence` | `inside`, `outside`: both, 280 / 140 |
| `scores` | `null` until scoring |

## Years and dates

A year is a number: `1994`, or `-399` for 399 BC. A date is text: `"1994"`, `"1994-04"`, `"1994-04-14"` or `"-399"`. There is no year 0.

## Source

`{"id": "CM-S01", "title", "by", "date": "1994" or "1994-04-14", "kind", "tier": 1, "url", "read": "full" or "part", "approval", "note"}`

`kind` is one of writing, interview, talk, filing, decision, biography. `approval` is required for tier 2 and optional otherwise. `note` is optional. Use `part` when only a section was read.

## Evidence

`{"ref": "CM-E01", "source": "CM-S01", "locator": "Talk Two, section on models", "paraphrase": "15 to 400 characters, your words", "quote": {"text", "lang": "en" or "zh", "translation"}}`

`quote` is optional: word for word, at most 40 words or 80 Chinese characters, 300 words in total per source. `translation` is ours, in the other language. Refs are unique across the file, and each needs an entry in `anchors.json`.

## Principle

`{"id": "CM-P01", "title" 60 / 20, "statement" 260 / 130, "when" 200 / 100, "limits" 220 / 110, "from": 1986, "to": null, "revised": null or both 240 / 120, "evidence": 2 or more of tier 1 or 2, "decision": "CM-D01" (or null with `record`), "contradiction": null or {"text": both 260 / 130, "sources": [ids]}}`

## Decision

`{"id": "CM-D01", "year": 1972, "title" 70 / 24, "situation" 280 / 140, "choice" 280 / 140, "outcome" 280 / 140, "principles": [ids], "evidence": 1 or more, any tier}`

## Model, blind spot, change

`{"id": "CM-M01", "title" 60 / 20, "text" 280 / 140, "evidence": 1 or more, any tier}`. Ids use `M`, `B` and `C`. `year` is optional. Prefer the person's own admissions for blind spots.

## Scores

`{"vision": {"score": 8, "why": both 200 / 100, "evidence": [2 or more principle, decision, model, blind spot or change ids]}, "judgement", "risk", "execution", "learning", "people"}`
