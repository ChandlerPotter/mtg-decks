# Commander deck-building workflow

Use this guide to build a new deck or tune an existing one. Start with the
player's intended experience. Every card choice should help explain how the
deck delivers it.

| File in the deck folder | What belongs here |
| --- | --- |
| `spec.md` | Goals, constraints, play patterns, win conditions, and tests |
| `deck.md` | The current decklist |
| `notes.md` | Test results, game observations, and changes worth trying |

## Where to start

Read the available files in the target deck folder. For a new deck, begin
at step 1. For an existing deck, identify the first unanswered question or
failed test and resume there. If the player only wants recommendations,
present proposed changes and leave the decklist intact.

```mermaid
flowchart TD
    A[Deck concept] --> B[Write the spec]
    B --> C[Identify card roles]
    C --> D[Research candidates]
    D --> E[Build and validate the list]
    E --> F[Goldfish and playtest]
    F --> G[Record observations]
    G --> H{Meets the spec?}
    H -->|Yes| I[Keep the current list]
    H -->|No| C
    H -->|Need more evidence| F
    G -->|Player changed the goals| B
```

## 1. Write the spec

Use the [Commander spec template](./spec-template.md) for a new or empty
`spec.md`. Preserve any existing decisions. Describe a satisfying turn,
how the deck gets there, and how it wins from that position.

Separate hard limits from ranked preferences. If a missing decision would
change the strategy or rule out a large group of cards, ask the player.
Record smaller assumptions under open decisions. Treat an existing list as
evidence of what the player has tried, and confirm any inferred goals.

## 2. Identify card roles

Walk through the opening hand, setup, typical turn, finishing turn, and
recovery plan. For each stage, identify what a card needs to do and when.
Use the card selection table in the spec to capture those requirements.

For example, if the plan needs three creatures in play before the commander
attacks, cheap creatures that produce mana can help with both setup and
board presence. A mana rock can help cast the commander but leaves the
creature requirement to other cards.

## 3. Research candidates

- Check current card text, color identity, and Commander legality. Check
  prices against the player's budget method when relevant.
- Eliminate candidates that violate hard limits. Compare the rest using
  the player's ranked preferences and the situations from step 2.
- For a close choice, explain what each option gives up. For a swap,
  identify the role lost with the cut and how the deck will cover it.

## 4. Build and validate the list

Follow the existing `deck.md` format. Check the total including commanders,
copy restrictions, color identity, legality, and the spec's hard limits.
Review the mana curve and colored sources against the intended sequence
of plays. A card can cover several roles but occupies only one slot.

Trace the primary win condition from setup through the last opponent.
Check what happens if a key piece is removed. Flag unresolved gaps and
any checks you couldn't perform.

## 5. Goldfish and playtest

Use the checks in `spec.md`. For solo tests, record the sample size,
mulligan assumptions, and how often the deck reached each milestone.
Use multiplayer games to assess interaction, recovery, and whether the
deck felt right at the table. Keep predictions separate from observed results.

## 6. Record observations and decide what changes

Append results to `notes.md`. Preserve earlier observations so the next
builder can see what changed and why.

| Date / list version | Test or game | Expected | Observed | Next action |
| --- | --- | --- | --- | --- |
| [Date or revision] | [Scenario and sample size] | [Spec target] | [Result] | [Keep, change, or retest] |

- **Missed target** — Identify the role that fell short, make a focused
  change, and repeat the same test.
- **Insufficient evidence** — Name the next test and leave the outcome open.
- **Goals changed** — Revise the spec when the player changes the goal.
  Never loosen a constraint just to fit a preferred card.
- **Targets met** — Keep the list and summarize the evidence.

When handing off to the player or another agent, report what changed or
was proposed, which spec goals it serves, what was verified, and what
still needs testing.
