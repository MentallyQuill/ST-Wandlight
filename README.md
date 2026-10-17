<div align="center"><img src="Images/wandlight-banner.jpg" width="800"></div>

# Wandlight

A featherweight preset for SillyTavern HP roleplay & fanfiction.

## Getting Started

### 1. Import the Preset

Pick the version that fits how you write, then import it via SillyTavern's **Presets** panel:

| Preset | How You Play |
|---|---|
| [**Wandlight 1.9**](Presets/Wandlight-1.9.json) | Write your character's words and actions. The model plays the other characters and the world. |
| [**Wandlight 1.9 — Coauthor**](Presets/Wandlight-1.9-Coauthor.json) | Supply a rough response, a few intentions, or a scene outline. The model turns it into finished prose and carries the scene forward in character. |

Both share the same Hogwarts foundations, character logic, and prose rules. Coauthor gives the model more room to write the passage with you.

> Reasoning effort is set to Medium by default. Adjust it to your model and scene; more thinking can mean a longer wait, without necessarily making an ordinary conversation better.

<div align="left"><img src="Images/reasoning-effort.jpg" width="400"></div>


### 2. Pick a Model

Wandlight is model-agnostic, though prose quality, character voice, and recall vary. Your chosen model does the writing; the preset gives it direction.

The exports include saved connection and model settings. After importing, check your API connection and select the model you intend to use. The export's saved choice is not a requirement.

### 3. Create a Story Card

Make a new character card — call it "Story," "Narrator," or "Hogwarts." Leave description, personality, and scenario **empty**.

> *Compatible with Character Cards, but designed for lightweight use without.*

A narrator card is the storyteller, not another person in the room. If the scene follows Hermione, the default viewpoint follows Hermione. Your character keeps their own name and place in the story.

### 4. Set Your Opening Scene

Pick an opener from [Openers/](Openers/Hermione_openers.md) and paste it into the card's **First Message** field, or write your own. If writing your own:

> *Create a SillyTavern story opener in the prose style of Harry Potter: [scene description] (3rd person limited)*

Give the opener a place, a fictional date or era, and someone to follow. Neither preset forces a starting scene, a player identity, or Hermione's presence.

<div align="center"><img src="Images/divider.jpg" width="800"></div>

### 5. (Optional) Add Canon Lore Anchoring

Into your Author's Note or a constant-triggered Lorebook at Depth 1 as System, add something like: *It is January 1997, during their sixth year. Align lore, secrets, knowledge, relationships, and events accordingly.*

If additional blacklisting is needed, try adding: *The characters are not yet aware of X, Y, or Z.*

Small note, fewer accidental spoilers. Established story events take precedence wherever your story diverges from canon.

## Features

### Coauthor: Your Intent, a Little More Ink

You know what your character means to do. You don't always want to write every sentence to get them there.

With **Wandlight 1.9 — Coauthor**, a response can be as rough as:

> Jenn raises her empty hands and introduces herself. She asks Hermione where they are. She's nervous and trying to keep things peaceful. Keep Hermione as the viewpoint.

The model writes Jenn's supplied actions and words into the scene, adds relevant detail, then develops Hermione's reaction. It can supply natural dialogue, thought, and small next choices within the scene. Your facts, intentions, decisions, and deliberate uncertainty still guide the passage.

Quoted dialogue stays intact by default. If you want it rewritten in the speaker's voice, ask for dialogue polishing. You can also ask for a rewrite only, a particular viewpoint, or a scene cut.

**Standard 1.9** treats your contribution as the turn you have already written and responds to it. **Coauthor** includes that contribution in the finished passage before continuing. Same story, a different division of the writing.

See the [preset guide](docs/Presets.md) for examples, exact wording, and Continue/Regenerate behavior.

### Toggleable Modules

<div align="center"><img src="Images/toggle-modules.jpg" width="600"></div>

Enable or disable modules in SillyTavern's Prompt Manager. Only one module per group (Length, Tense, Perspective) should be active at a time. The screenshot shows an earlier layout; these are the 1.9 defaults in both versions:

| Module | Default | What It Does |
|---|---|---|
| **Timestamp** | ON | Opens story replies with the fictional weekday, date, time, location, and weather. Carries the scene's clock forward. |
| **Journey Integrity** | OFF | Real-time pacing. No fast-travelling through the castle. |
| **Social Realism — Contextual** | ON | Boundaries, trust, and credible cooperation. Resistance needs a reason; ordinary kindness is allowed. |
| **Character Interiority** | ON | Thoughts, feelings, reasoning, and contradictions shaped by the viewpoint character and the moment. |
| **Introspective Fragments** | OFF | Rare, psychologically grounded flashes of memory, desire, or fear under emotional pressure. |
| **Length: Flexible** | ON | Matches length to what happens. Coauthor gives the supplied draft and its development more room. |
| **Length: Short** | OFF | 3–5 paragraphs. |
| **Length: Medium** | OFF | 5–10 paragraphs. |
| **Length: Long** | OFF | 12+ paragraphs. Chapter-length. |
| **Tense: Past** | ON | Narrates in past tense. |
| **Tense: Present** | OFF | Narrates in present tense. |
| **POV: 3rd Limited — Character** | ON | Follows the scene's focal character, including when you use an empty narrator card. |
| **POV: 3rd Limited — User** | OFF | Follows your character. Standard uses only interior experience you supply; Coauthor can develop it. |
| **POV: 3rd Omniscient** | OFF | Access to several characters' interiority. Standard still reserves your character's private experience and choices for you. |
| **POV: 1st Person** | OFF | Narrates as the established focal character using "I." |
| **Hermione — Molfar Foundation** | ON | A fuller Hermione profile, applied when she participates. Follows your established era, relationships, and alternate characterization. |
| **Hermione — Voice Examples** | ON | Examples of academic precision, ordinary conversation, disagreement, and shared uncertainty. |
| **Golden Trio — Legacy** | OFF | Earlier definitions for Harry, Ron, and Hermione, retained for older setups. |
| **Supporting Cast** | OFF | Definitions for Snape, Draco, Neville, Luna, Ginny, Fred & George, McGonagall, Lupin. |
| **Villains** | OFF | Definitions for Voldemort, Bellatrix, Umbridge, Lucius Malfoy, Pettigrew. |

Coauthor also enables **Expanded Prose — Coauthor Mode**, **Expanded Prose — Examples**, and **Latest Input — Draft To Render**. Keep all three enabled for the full coauthor behavior. Switch to the standard preset when you want ordinary roleplay ownership.

### Prose Enforcement

The Quill Standard, banned clichés, repetition controls, and example guidance live together in a post-history prompt at injection depth 0. Concrete prose, fewer stock gestures, less explaining what the dialogue already told you.

Standard starts with what happens next. Coauthor renders the newest draft once, then moves forward. Neither needs to retell the last chapter.

### Variable-Based Formatting

Length, Tense, and Perspective modules each set a `{{setvar}}` variable that the Formatting prompt reads via `{{getvar}}`. Switching tense, perspective, or length is a single toggle — no prompt editing required.

<div align="center"><img src="Images/divider.jpg" width="800"></div>

### Characters, Not Checklists

Hermione's new foundation, adapted from Molfar's profile, makes room for curiosity, warmth, humor, fear, loyalty, and the ability to change her mind. She can correct a mistake without correcting everyone in every conversation. Academic competence doesn't make her an expert in everything.

The foundation and voice examples are enabled by default, but apply when Hermione is part of the scene. Your cards, lore, era, and explicit alternate characterization still shape who she is.

<div align="center"><img src="Images/charset-trio.jpg" width="600"></div>

**Golden Trio — Legacy** (OFF by default) — the earlier Harry, Ron, and Hermione definitions. Leave this off when using the new Hermione foundation to avoid stacking two different portrayals.

<div align="center"><img src="Images/charset-supporting.jpg" width="600"></div>

**Supporting Cast** (OFF) — Snape, Draco, Neville, Luna, Ginny, Fred & George, McGonagall, Lupin. Toggle on when they appear.

<div align="center"><img src="Images/charset-villains.jpg" width="600"></div>

**Villains** (OFF) — Voldemort, Bellatrix, Umbridge, Lucius Malfoy, Pettigrew. For when the story darkens.

<div align="center"><img src="Images/divider.jpg" width="800"></div>

### Dynamic Canon

<div align="center"><img src="Images/dynamic-canon.jpg" width="600"></div>

The fictional date sets the canon boundary. Characters draw on what they could have learned by then, plus what your story has actually established. Chat history takes precedence where events diverge from the books. A short lore anchor helps keep the era clear.

Timestamps follow the story's calendar, not your computer clock. They preserve the scene's location, time, and conditions until something changes them.

### Fog of Hogwarts

Gossip mutates. Misreadings are natural. A character's guess stays a guess until the evidence supports it. Private thoughts don't become public knowledge because the reader saw them.

### Quill Standard

Cuts hollow atmosphere, epanorthosis, sentient architecture, convenient pathetic fallacy, and the usual suspects. Feelings and uncertainty can reach the page when they belong to the viewpoint. Something fills the silence — describe *that*.

### Fresh Ink Only

Standard begins with new content. Coauthor gives your latest rough contribution its finished telling. Earlier completed passages stay in the past; Continue picks up where the prose left off.

### Chapters That Follow Their Characters

Surprises need a cause. A quiet conversation can stay quiet, and a perfectly ordinary outcome can be the right one. Hogwarts doesn't need an emergency every time someone opens a book.

### Room to Think, Room to Change

Characters can act, hesitate, seek help, test an explanation, or revise it. Intelligence doesn't require permanent composure, and an inconclusive experiment doesn't prove someone wrong.

Friendship survives disagreement. Meaningful events leave consequences, even after the conversation finds its usual rhythm again.

### Character Driver

Characters pursue their own goals, share or withhold information for a reason, and come and go according to their commitments. A small answer or a shared task can carry a turn. No compulsory cliffhanger, no closing menu. The player directs when the scene ends.

For writing examples, viewpoint details, and changes from earlier versions, see [Using the 1.9 Presets](docs/Presets.md).

---

Enjoy!
