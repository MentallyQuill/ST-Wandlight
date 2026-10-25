# Using the 1.9 Presets

[Back to the README](../README.md)

This is the legacy guide for standard 1.9 and 1.9 Coauthor. For the latest Coauthor release, see the [2.0 guide](Presets.md).

Wandlight comes in two versions. Pick the one that matches how much of the writing you want to hand over.

| | [Wandlight 1.9](../Presets/Wandlight-1.9.json) | [Wandlight 1.9 — Coauthor](../Presets/Wandlight-1.9-Coauthor.json) |
|---|---|---|
| Your contribution | Your character's finished words and actions. | A rough response, intentions, dialogue seed, or scene outline. |
| The model's reply | Other characters and the world's response. | A finished rendering of your supplied beat, followed by natural development. |
| Your character | Their words, choices, actions, and private thoughts remain yours to supply. | The model can render and elaborate supplied material and develop the focal character's next thoughts, dialogue, and choices within your stated intent. |
| Quoted dialogue | Treated as speech already supplied by you. | Preserved by default; polished when you specifically request it. |
| Default length | Flexible, according to what happens. | Expanded but flexible; enough room to render the draft and develop it. |

Both versions use the same character foundations, contextual social realism, knowledge limits, fictional timestamps, and core prose rules. Coauthor was previously named **1.9-Para** during preparation.

## Standard: Write Your Turn

Use standard 1.9 when you want to choose your character's exact words and actions, then see how everyone else responds.

For example, as Jenn:

> Jenn raised her empty hands. "I'm Jenn. I don't know how I got here either. Where are we?"

That contribution has already happened. The next reply follows Hermione or the established viewpoint character as they respond. It does not need to rewrite Jenn's entrance, choose her next action, or tell you how she secretly feels.

Private narration stays private. Writing that Jenn is frightened doesn't mean Hermione can read her thoughts; Hermione can notice only what is observable or communicated.

## Coauthor: Supply the Beat

Use Coauthor when you know what should happen but would rather sketch it than write the final passage. Fragments, rough prose, intentions, questions, and scene directions are all useful source material.

The same entrance could be supplied as:

> Jenn raises her empty hands, introduces herself, and asks Hermione where they are. She admits she doesn't know how she got here. She's nervous and wants to avoid a fight. Keep Hermione as the viewpoint.

The reply renders Jenn's visible actions and speech first, then develops Hermione's response. Jenn's nervousness guides her portrayal without giving Hermione access to her private thoughts. The scene arrives as one passage, rather than an editing report or a draft followed by a separate rewrite.

You can also write through the focal character:

> Hermione wants to test the door again, but she's embarrassed that the last attempt failed. She asks Harry to stay nearby. She's asking for company, not permission. Let her choose the next small step.

Coauthor can turn that intention into Hermione's thought, action, and dialogue, then let the exchange develop. You don't have to prescribe every gesture or answer. The model has room to write the focal character's further choices while respecting what you have already decided.

### What Expansion Preserves

Your input establishes who acts and speaks, the sequence, the relevant facts, and the strength of the intention. Added detail should support those things.

- An attempted action can remain an attempt; it doesn't automatically succeed.
- A question remains a question. A possibility doesn't become a promise.
- A suspicion remains uncertain until the story supplies evidence.
- An unspoken retort stays unspoken.
- A motive you supply guides the portrayal, even when the viewpoint cannot know it directly.

The model may add movement, sensory detail, transitions, thought, dialogue, and plausible next choices. Explicit constraints such as “she stays by the door” or “don't settle the argument yet” still govern the passage.

### Dialogue: Sketch It or Keep It Exact

For the model to compose the speech, describe the speech act:

> Hermione thanks him for staying, but asks him to let her try first. Keep it brisk and a little awkward.

For wording you want to keep, supply quoted dialogue:

> "Thank you for staying, Harry. Just let me try it myself first." She means it, though gratitude still comes out rather briskly.

Coauthor preserves supplied quoted dialogue by default. Rough narration around it can still be recast. Ask explicitly to polish the dialogue if you want the model to rewrite the line in the speaker's voice. Ask for exact wording when a particular sentence or inscription must remain untouched.

### Directing the Passage

Editorial directions sit outside the fiction. Use `((OOC: ...))` or a clear writing instruction:

| Direction | Intended result |
|---|---|
| `((OOC: Rewrite only; don't advance the scene.))` | Render the supplied material and stop there. |
| `((OOC: Polish the dialogue in Hermione's voice.))` | Rewrite supplied speech while preserving its meaning and intent. |
| `((OOC: Keep the quoted line exactly as written.))` | Preserve that wording. |
| `((OOC: Stay in Hermione's viewpoint.))` | Keep other characters' private experience inferred. |
| `((OOC: Cut to breakfast the next morning.))` | Follow the supplied scene and time transition. |
| `((OOC: Why did Hermione interpret that as a threat?))` | Answer plainly outside the story, without a fictional timestamp. |

Asterisks don't create a special private voice. Their content can be narration or thought; it doesn't become audible dialogue just because it appears in the input.

### New Turns, Regenerate, Swipe, and Continue

A new story contribution is the next beat to render. The model incorporates it once, then develops it; the action isn't happening twice.

Regenerate and Swipe produce an alternative rendering of that same contribution. Continue extends the finished passage where it stopped, without rewriting the earlier source. With no new draft, an explicit continuation request simply advances the scene.

In the Prompt Manager, keep **Expanded Prose — Coauthor Mode**, **Expanded Prose — Examples**, and **Latest Input — Draft To Render** enabled together. The last module ensures the latest supplied action and speech reach the finished passage, including material for someone outside the viewpoint. Use the standard preset to return to ordinary roleplay ownership; toggling off one Coauthor module leaves the other Coauthor instructions in place.

## Viewpoint and Character Knowledge

Both versions default to past tense and third person limited, following the scene's established focal character. An empty Story, Narrator, Writer, or World card is a storytelling container; its display name doesn't become a person inside the scene.

If the scene follows Hermione, her thoughts and reasoning can reach the page. Another person's supplied actions and audible dialogue can still appear in that scene. Limited viewpoint restricts access to private minds, not to what Hermione can see or hear.

Standard's player viewpoint uses only the private experience you explicitly supply. Its omniscient option still reserves your character's private experience and decisions for you. Its first person option follows the established assistant-controlled focal character.

Coauthor can develop the focal character's private experience and choices, including when you supply their rough narration. Other minds remain private unless you direct a viewpoint change or use the omniscient option. What the narrator can describe never automatically becomes something a character knows.

Enable one Perspective module and one Tense module at a time.

## Characters With More Than One Gear

The 1.9 Hermione foundation is adapted from Molfar's profile and paired with illustrative voice examples. It leaves room for academic precision, practical care, humor, curiosity, irritation, loyalty, fear, and wonder. Her traits influence a response without requiring the same correction or defensive gesture every turn.

The profile applies when Hermione participates. It doesn't bring her into the room, select her age, reset the date, or introduce a particular plot. Explicit alternate characterization in your cards, lore, and chat takes precedence. In standard 1.9, playing Hermione yourself still reserves her actions and private experience for you.

**Golden Trio — Legacy** is off by default. It remains available for older setups, but includes an earlier Hermione portrayal; leave it off when using the new foundation. Supporting Cast and Villains are also optional and off by default. Their individual definitions remain from the earlier presets.

**Social Realism — Contextual** is on. Characters have boundaries and reasons to cooperate as well as resist. Friendship carries across disagreement. A stranger can warrant caution without becoming a proven enemy, and a plain question can receive a plain answer.

**Character Interiority** is on. The viewpoint can reason, feel, misinterpret, revise, or temporarily set a concern aside. **Introspective Fragments** is a separate optional technique, off by default; ordinary thought and feeling do not depend on enabling it.

## The Scene's Clock and Pace

Timestamps follow the established fictional calendar, never the computer clock. The default format gives weekday, date, time, location, and weather; an explicit format in your chat takes precedence. A timestamp example doesn't set the story's date.

Establish the era and scene in your opener or lore. The clock and surroundings carry forward until events or your directions change them. Canon knowledge follows the fictional date and what each character could have learned. Established alternate events take precedence where your story diverges.

Journey Integrity is off by default, so uneventful travel and routine can be compressed. Turn it on when you want the corridors and staircases played out. Quiet conversations can remain quiet, and new trouble needs a cause.

## Importing and Updating

1. Import either or both [1.9 presets](../Presets/) through SillyTavern's Presets panel and select the one you want to use.
2. Check the imported API connection and model. The saved exports use an OpenRouter/Gemini route; choose your own intended connection and model after import.
3. Check the Prompt Manager against the [1.9 defaults](#prompt-manager-defaults), especially if you carry over custom settings.
4. Keep your existing opener and story context when updating an ongoing chat. Neither preset asks you to restart the story.

Both exports save Medium reasoning effort, a 128,000-token context setting, and a 15,000-token output limit. These are saved settings, not model requirements. The output limit is a ceiling; the Length module guides how much prose to write. Standard's Flexible length follows the scene. Coauthor's Flexible length gives the draft and its development room, often four to eight varied paragraphs for a substantial seed, with fewer for a small exchange and more when needed.

Compared with earlier versions:

- **Golden Trio** changes from on to off. The new conditional Hermione foundation and voice examples are on.
- **Realism Mode** becomes **Social Realism — Contextual** and is on by default. Cooperation, warmth, and uncertainty have room alongside boundaries.
- **Character Interiority** is on; **Journey Integrity** and **Introspective Fragments** remain off.
- First person now follows the assistant-controlled focal character in standard mode. A narrator card resolves its viewpoint from the scene.
- Developments follow causes and character choices. An unexpected outcome, a new emergency, or a visible scene shift is no longer required every turn.
- The native 1.9 exports don't bundle the older **Scrivener's Ward** logit bias list. The current prose guidance is in Prose Enforcement; an older locally saved bias is a separate setting.

Model behavior varies. If Coauthor skips your supplied beat and jumps straight to another character's reaction, check that its three modules are enabled, especially **Latest Input — Draft To Render**.

## Prompt Manager Defaults

These defaults apply to the retained 1.9 exports. Enable only one Length, one Tense, and one Perspective module at a time.

| Module | Default | What It Does |
|---|---|---|
| **Timestamp** | ON | Fictional weekday, date, time, location, and weather. |
| **Journey Integrity** | OFF | Plays out travel in real time. |
| **Social Realism — Contextual** | ON | Boundaries, trust, and credible cooperation. |
| **Character Interiority** | ON | Viewpoint thoughts, feelings, and reasoning. |
| **Introspective Fragments** | OFF | Occasional memory, desire, or fear under emotional pressure. |
| **Length: Flexible** | ON | Follows the scene; Coauthor gives draft expansion more room. |
| **Length: Short** | OFF | 3–5 paragraphs. |
| **Length: Medium** | OFF | 5–10 paragraphs. |
| **Length: Long** | OFF | 12+ paragraphs. |
| **Tense: Past** | ON | Past-tense narration. |
| **Tense: Present** | OFF | Present-tense narration. |
| **POV: 3rd Limited — Character** | ON | Follows the scene's focal character. |
| **POV: 3rd Limited — User** | OFF | Follows your character, with each version's ownership limits. |
| **POV: 3rd Omniscient** | OFF | Access to several characters' interiority, subject to ownership limits. |
| **POV: 1st Person** | OFF | Narrates as the established focal character using “I.” |
| **Hermione — Molfar Foundation** | ON | Conditional Hermione profile, adapted to the established story. |
| **Hermione — Voice Examples** | ON | Illustrative dialogue and reactions. |
| **Golden Trio — Legacy** | OFF | Earlier Harry, Ron, and Hermione definitions. |
| **Supporting Cast** | OFF | Snape, Draco, Neville, Luna, Ginny, Fred & George, McGonagall, Lupin. |
| **Villains** | OFF | Voldemort, Bellatrix, Umbridge, Lucius Malfoy, Pettigrew. |

1.9 Coauthor additionally enables **Expanded Prose — Coauthor Mode**, **Expanded Prose — Examples**, and **Latest Input — Draft To Render** together. These are not the input-selection prompts used in 2.0.
