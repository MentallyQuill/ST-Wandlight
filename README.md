<div align="center"><img src="Images/wandlight-banner.jpg" width="800"></div>

# Wandlight

A featherweight preset for character-driven roleplay & fanfiction, from Hogwarts to your own setting.

**[Wandlight 2.0 — Coauthor](Presets/Wandlight-2.0-Coauthor.json)** turns your rough contribution into finished prose, then lets the other characters respond independently. You supply your character's choices; the model gives them expression and develops the immediate scene.

## Getting Started

### 1. Import the Preset

Pick the version that fits how you write, then import it via SillyTavern's **Presets** panel:

| Preset | How You Play |
|---|---|
| [**Wandlight 2.0 — Coauthor**](Presets/Wandlight-2.0-Coauthor.json) | Supply rough narration, dialogue intentions, actions, or private thoughts for your character. The model renders the supplied beat and the world's response, stopping before your next unsupplied choice. |
| [Wandlight 1.9](Presets/Wandlight-1.9.json) | Write your character's finished words and actions. The model plays the other characters and the world, with bundled Hogwarts foundations. |
| [Wandlight 1.9 — Coauthor](Presets/Wandlight-1.9-Coauthor.json) | The earlier Hogwarts-focused Coauthor, with broader permission to develop the focal character's next choices. |

The rest of this README describes **2.0 Coauthor**. For the older modules and behavior, see the [1.9 guide](docs/Presets-1.9.md).

### 2. Pick a Model

Your chosen model does the writing; the preset gives it direction. After importing, check your API connection and select the model you intend to use. The export's saved OpenRouter/Gemini choice is not a requirement.

Reasoning effort is saved as Medium, with a 128,000-token context setting and an 8,192-token output limit. Adjust these to your model and scene. The output limit is a ceiling, not a target length.

<div align="left"><img src="Images/reasoning-effort.jpg" width="400"></div>

### 3. Supply Your Story

2.0 supplies no cast, setting, opening, or predetermined plot. Add your character cards, persona, lore, and opening scene, or keep a lightweight Story/Narrator card and establish that context in its setup, your Author's Note, or the chat. Make clear which character you control.

For Hogwarts stories, the [Hermione openers](Openers/Hermione_openers.md) are still available. Supply the era, relevant character information, and any canon boundaries yourself; 2.0 does not include the 1.9 Hermione, Golden Trio, Supporting Cast, or Villains modules.

Establish the fictional date, time, and location for the enabled scene header. For an ongoing story, keep its existing context and continuity.

### 4. Choose Input and Length

In the Prompt Manager, enable **exactly one Input prompt** and **exactly one Length prompt**. The defaults are **Input: Coauthor** and **Length: Flexible**.

| Input Mode | How It Reads Your Contribution |
|---|---|
| **Coauthor** (default) | Rough narration, dialogue intentions, actions, and explicitly supplied thoughts become a finished scene beat. |
| **Inner thoughts** | Ordinary input is your character's private thought or feeling. Quotation marks alone do not make it spoken; explicitly supplied speech and actions keep their form. |
| **Player character** | Expands your character's supplied words, actions, and explicitly given thoughts or feelings within your stated intent. |

All three modes reserve your next unsupplied voluntary action, dialogue, decision, and private feeling for you. Switching modes preserves the scene. Viewpoint is separate from control: the story can follow Hermione while you play Jenn.

## Coauthor: Your Intent, a Little More Ink

A response can be as rough as:

> Jenn raises her empty hands and introduces herself. She asks Hermione where they are. She's nervous and trying to keep things peaceful. Keep Hermione as the viewpoint.

The model renders Jenn's supplied actions and words, then develops Hermione's immediate response from her own knowledge and motives. Jenn's nervousness guides her portrayal without giving Hermione access to her thoughts. The passage stops before Jenn's next unsupplied choice.

**Ordinary quoted dialogue is draft material in 2.0.** It can be rephrased in the speaker's voice. Mark wording **exact**, **verbatim**, or **unchanged** when you want to preserve it, including punctuation:

> Jenn raises her hands. Keep this line verbatim: "I'm Jenn. Where are we?"

For examples, editing directions, and migration details, see the [preset guide](docs/Presets.md).

<div align="center"><img src="Images/divider.jpg" width="800"></div>

## Features

### Characters With Their Own Reasons

NPCs have their own priorities, relationships, knowledge, and boundaries. A supplied invitation can be accepted, declined, or met with uncertainty according to the scene. Writing “she agrees” in ordinary draft prose proposes an outcome; it does not establish her agreement.

Routine, unopposed actions can proceed naturally. Independence does not require hostility, an arbitrary obstacle, or a rejection every turn. Warmth, humor, quiet cooperation, and a small answer all have room.

Explicit `((OOC: ...))` setup, corrections, and retcons edit the fiction within their stated scope. A writing direction can also request a rewrite only, a viewpoint, or a stopping point.

### Prose and Individual Voices

Dialogue follows each character's vocabulary, temperament, relationship, and immediate purpose. Concrete detail and varied rhythm develop your shorthand without making every speaker sound like the narrator.

The prose guidance discourages stock gestures, decorative silence, repeated rhetorical corrections, and an extra anecdote or reflection after an exchange has already done its work. A brief reaction or one apt spoken line can complete a turn.

### Knowledge Stays With Its Owner

Private thoughts, unseen actions, lore, and author notes do not become shared character knowledge. Hearing a term does not grant expertise. A character's claim establishes what they said; its truth still depends on the fiction.

When canon is your baseline, established choices can cause proportionate divergence. The preset does not force a canonical ending or erase unrelated events because one thing changed.

### Prompt Manager Defaults

2.0 replaces the older toggle layout. The [1.9 guide](docs/Presets-1.9.md) covers the earlier modules.

| Prompt | Default | What It Does |
|---|---|---|
| **Input: Coauthor** | ON | Renders your supplied contribution before the immediate response. |
| **Input: Inner thoughts** | OFF | Treats ordinary input as private thought and feeling. |
| **Input: Player character** | OFF | Expands supplied character words, actions, and private experience. |
| **Length: Flexible** | ON | Matches the beat with no paragraph minimum. |
| **Length: Short** | OFF | Usually 1–3 developed paragraphs. |
| **Length: Medium** | OFF | Usually 4–7 developed paragraphs. |
| **Length: Long** | OFF | Often 8–12 paragraphs for a substantial supplied scene, when warranted. |
| **Narrative guidance: edit for this story** | ON, empty | Space for your story's viewpoint, tense, language, or style. An Author's Note can also supply these. |
| **Scene header: day, date, time, location** | ON | Begins new story replies with the fictional weekday, date, 24-hour time, and location. |

Keep the core rendering, voice, interiority, knowledge, ownership, examples, and scene-development prompts enabled. Tense and viewpoint follow your chat; with no established convention, the fallback is past tense and close third person through the principal story character. There are no separate Tense or POV toggles in 2.0.

### The Scene's Clock

The enabled header uses one bold line, followed by a blank line:

```text
**Weekday, D Month YYYY | HH:MM | Specific location, broader place**
```

It follows the fictional calendar and advances only as events warrant. Weather is no longer a required header field. Pure OOC answers have no story header; Continue appends without inserting another header into the same message.

### Fresh Ink, Room to Respond

A new contribution is rendered once. Regenerate offers an alternative from that contribution; Continue extends the finished passage without replaying it. An empty continuation can develop a small NPC or environmental beat, while still stopping before your next unsupplied choice.

No compulsory cliffhanger, crisis, closing menu, or OOC handover question. Quiet moments can rest until you supply the next beat.

## Updating From 1.9

Import 2.0 as its own preset and check its new Prompt Manager layout. Reapply story-specific guidance in **Narrative guidance: edit for this story**, your cards, lore, or Author's Note. The older `{{setvar}}` Length/Tense/Perspective system and bundled Hogwarts character modules are absent.

The main behavior changes are stricter player ownership, independent NPC outcomes, dialogue rephrasing unless marked exact, shorter flexible turns, and the four-field scene header. **Input: Player character** still expands your supplied beat; choose [standard 1.9](Presets/Wandlight-1.9.json) if you want your finished turn treated as already written.

See [Using the Presets](docs/Presets.md) for the full 2.0 guide and saved settings, or [Using the 1.9 Presets](docs/Presets-1.9.md) for the retained legacy versions.

---

Enjoy!
