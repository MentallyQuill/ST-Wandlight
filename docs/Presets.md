# Using the Presets

[Back to the README](../README.md)

This guide covers [Wandlight 2.0 — Coauthor](../Presets/Wandlight-2.0-Coauthor.json). [Standard 1.9](../Presets/Wandlight-1.9.json) and [1.9 Coauthor](../Presets/Wandlight-1.9-Coauthor.json) remain available; their instructions are in the [1.9 guide](Presets-1.9.md).

## What 2.0 Coauthor Does

Supply your character's rough narration, speech intentions, actions, or explicitly given private thoughts. The model renders that contribution as finished prose, then develops the immediate response from independent NPCs and the world. It stops before your character's next unsupplied voluntary choice.

The preset supplies a writing method and character-simulation rules. Your cards, persona, lorebooks, Author's Note, memories, and chat establish the cast, setting, relationships, and actual events. There is no bundled Hogwarts cast, fixed opening, or required plot.

For a lightweight narrator setup, use a Story or Narrator card and supply the story context separately. Its display name does not become a person in the fiction. Identify the character you control; a narrative viewpoint does not decide ownership.

## Input Modes

Enable exactly one of these prompts in the Prompt Manager:

| Prompt | Default | Interpretation |
|---|---|---|
| **Input: Coauthor** | ON | Ordinary input is your rough contribution: narration, speech intentions, actions, explicitly supplied thoughts, or attempted interaction. |
| **Input: Inner thoughts** | OFF | Ordinary input is raw private thought or feeling for your character. Quotation marks alone do not make it audible. Explicitly attributed speech, actions, and OOC edits keep their stated forms. |
| **Input: Player character** | OFF | Expands your character's supplied words, actions, and explicitly given thoughts or feelings. Minor physical staging implied by an action is allowed. |

All modes preserve the same ownership and knowledge boundaries. They can render what you supplied; they cannot invent your next voluntary action, dialogue, motive, private feeling, or decision. Switching modes preserves established fiction.

**Player character mode still expands supplied material.** For the older response-only roleplay arrangement, use standard 1.9.

### Coauthor Example

Assume the chat establishes Jenn as your character and Hermione as the viewpoint:

> Jenn raises her empty hands, introduces herself, and asks Hermione where they are. She admits she doesn't know how she got here. She's nervous and wants to avoid a fight. Keep Hermione as the viewpoint.

The passage includes Jenn's supplied visible actions and speech before developing Hermione's response. Jenn's nervousness guides her portrayal without becoming something Hermione knows directly. Hermione's answer follows her own knowledge and circumstances. Jenn's next choice remains yours.

### Inner Thoughts Example

With Jenn as the viewpoint and **Input: Inner thoughts** enabled:

> "I wish I'd stayed by the door." I'm afraid she'll ask how I got here.

This supplies private thought and fear. It does not make Jenn speak, retreat to the door, or confess. If Hermione is the viewpoint instead, she cannot directly report Jenn's inaccessible thoughts or react to them as spoken information.

To mix forms, attribute them explicitly:

> Jenn thinks she should have stayed by the door. She says, "I don't know how I got here," and keeps her hands visible.

The thought stays private; the supplied line and action can appear externally.

## What Expansion Preserves

The model preserves who acts or speaks, to whom, the order and cause of supplied acts, their meaning, and the strength of intent.

- An attempt affecting another character or an uncertain result is resolved against the situation.
- Routine, unopposed actions normally proceed without arbitrary resistance.
- A tentative idea remains tentative; a request does not become a promise.
- An unspoken retort stays unspoken; a passing wish does not become a decision.
- A supplied motive guides its owner without becoming another character's knowledge.
- If an NPC response changes the conditions for your next planned act, the passage stops before that new player choice.

NPC actions, feelings, attraction, consent, refusals, and disclosures follow their own character and circumstances. For example:

> I ask her to dinner; she realizes she likes me and says yes.

The invitation is your supplied action. Her attraction and acceptance are proposed outcomes, resolved independently. Acceptance, hesitation, refusal, or another response can fit; rejection is not required to demonstrate autonomy. No romance, friendship, or other ending is a success condition.

## Dialogue and Exact Wording

In 2.0, paraphrases, speech summaries, and ordinary quoted draft dialogue supply meaning to express in the speaker's voice. Quotation marks ordinarily identify speech in Coauthor and Player character modes, but do not preserve its wording. In Inner thoughts mode, explicitly attribute speech when it should be audible.

For composed dialogue:

> Jenn thanks Hermione for staying, but asks her to let Jenn try first. Keep it brisk and a little awkward.

For wording to preserve:

> Jenn says, verbatim: "Thank you for staying. Just let me try it myself first."

Mark text **exact**, **verbatim**, or **unchanged** to preserve it, including punctuation. Names, necessary terms, and inscriptions are also preserved. An exact line still cannot guarantee its effect on an NPC.

This differs from 1.9 Coauthor, which preserves quoted dialogue by default and polishes it on request.

## Directions, Setup, and Retcons

Use clearly marked `((OOC: ...))` directions for editing, planning, or factual changes. Explicit setup, corrections, and retcons edit reality only within their stated scope, preserving unaffected continuity. Ordinary in-scene narration about an NPC's desired response does not carry that authority.

| Direction | Intended result |
|---|---|
| `((OOC: Rewrite only; don't advance the scene.))` | Render the supplied material and stop there. |
| `((OOC: Keep the quoted line exactly as written.))` | Preserve its wording and punctuation. |
| `((OOC: Stay in Hermione's viewpoint.))` | Follow Hermione while keeping other minds private. |
| `((OOC: End before the clerk answers.))` | Honor the stopping point. |
| `((OOC: Cut to breakfast the next morning.))` | Apply the explicit scene and time transition. |
| `((OOC: Retcon the clerk's earlier answer: he agreed to hold the parcel until Friday.))` | Edit that established answer within the stated scope. |
| `((OOC: Why did Hermione interpret that as a threat?))` | Answer plainly outside the story, without a fictional header. |

Style and pacing directions guide expression without compelling NPC choices. A future plan is not an event that has already happened.

## Viewpoint, Voice, and Knowledge

The chat's established language, tense, viewpoint, and formatting carry forward. A rough “I” or “she” note need not change the finished narrative perspective. With no established convention, the fallback is past tense and close third person through the principal story character.

Use **Narrative guidance: edit for this story**, character setup, or an Author's Note to specify conventions. The Narrative guidance prompt is enabled but empty by default. 2.0 has no separate Tense or Perspective toggles and no variable-based Formatting prompt.

An NPC viewpoint can develop that character's inner life independently. A player-character viewpoint develops only the private thoughts and feelings you explicitly supply, without inventing new emotional conclusions, motives, or decisions. Viewpoint never transfers control over another character.

Characters know what they experienced, learned, were told, or can reasonably infer. A claim is not proof; private thoughts, unseen actions, secret lore, and author notes are not shared knowledge. Omniscient narration may reveal more without granting the characters that information. Expertise needs grounding rather than convenient invented qualifications.

The voice guidance favors particular vocabulary, rhythms, observations, and purposes for each speaker. It discourages stock emotional gestures, decorative silence, generic therapy language, repeated rhetorical self-correction, and unnecessary closing reflections. A complete reply can end after one apt line; wit, warmth, or intelligence need not be demonstrated again with an extra anecdote.

## Length and Pacing

Enable exactly one Length prompt:

| Prompt | Default | Scope |
|---|---|---|
| **Length: Flexible** | ON | Matches the contribution and moment; no paragraph minimum. A brief reaction or one spoken line can complete a turn. |
| **Length: Short** | OFF | Usually 1–3 developed paragraphs. |
| **Length: Medium** | OFF | Usually 4–7 developed paragraphs. |
| **Length: Long** | OFF | Often 8–12 paragraphs when a substantial supplied scene warrants it. |

Counts guide scope without requiring filler or added plot. Explicit stopping points and reserved player choices still apply. A quiet beat can rest without a crisis, cliffhanger, menu, obligatory follow-up question, or OOC handover. Longer explanation, argument, complex action, and requested scope can have the room they need.

### New Turns, Regenerate, Continue, and Impersonation

| Operation | Behavior |
|---|---|
| New contribution | Render the supplied player beat once, then develop its immediate consequences. |
| Regenerate / Swipe | Offer an alternative from the same contribution. Desired NPC outcomes and discarded alternatives do not become established events. |
| Continue | Extend the finished passage without replaying the source draft or adding an unsupplied player choice. |
| Empty continuation | Allow a plausible small NPC or environmental beat within existing knowledge and ownership limits. |
| Impersonation | Suggest a next player contribution in the selected form. It is an uncommitted draft until accepted, not an event in story memory. |
| Scheduled group turn | Expand the supplied player beat and the scheduled character's response, reserving unsupplied choices of the player and separately scheduled group members. |

## Scene Headers and Canon

**Scene header: day, date, time, location** is enabled by default. Each new in-scene story reply begins with one bold line and a blank line:

```text
**Weekday, D Month YYYY | HH:MM | Specific location, broader place**
```

All four fields appear even in brief replies or when unchanged. The clock uses 24-hour time and the established fictional calendar. Time and location advance only as events warrant; the header does not reset to the opening or use the computer's date. Weather is not a required field in 2.0.

Supply the era and scene in your setup. A consequential missing calendar detail should be resolved from the story or through a brief OOC clarification. Pure OOC replies have no story header. A Continue operation appending to the same message does not insert another header midway through it.

The general **Follow this chat** prompt avoids inventing headers or trackers; the enabled scene-header prompt explicitly supplies this format. Disable that header prompt if you want prose without a preset header, and remove any separate header requirement in your story guidance.

For a canon setting, establish the era and knowledge boundaries in your lore or Author's Note. Canon supplies initial conditions and available knowledge; actual choices can cause proportionate divergence. Unaffected events remain intact, and no canonical ending is compulsory.

## Importing and Updating

1. Import [Wandlight-2.0-Coauthor.json](../Presets/Wandlight-2.0-Coauthor.json) through SillyTavern's Presets panel and select it.
2. Check your imported API connection and model. The saved OpenRouter/Gemini route is an export setting; select the connection and model you intend to use.
3. Check the [Prompt Manager defaults](../README.md#prompt-manager-defaults). Enable one Input and one Length prompt; keep the core rendering, voice, interiority, knowledge, conventions, examples, ownership, and scene-development prompts enabled.
4. Add story-specific conventions to **Narrative guidance: edit for this story**, your cards, lore, or Author's Note. Establish your player character, cast, era, and opening where needed.
5. For an ongoing chat, retain the opener, established events, and story context. Importing the preset does not require restarting the story.

### Changes From 1.9 Coauthor

| Area | 1.9 Coauthor | 2.0 Coauthor |
|---|---|---|
| Player ownership | Can develop further focal-character thoughts, dialogue, and choices within the supplied intent. | Expands supplied player material; stops before the next unsupplied voluntary choice or private feeling. |
| NPC outcomes | Earlier coauthor expansion guidance. | Explicitly treats ordinary assertions of NPC agreement, feelings, or opposed results as proposals to resolve independently. |
| Quoted dialogue | Preserved by default; polished on request. | Can be rephrased; mark exact, verbatim, or unchanged to preserve it. |
| Input selection | Three cooperating expansion/source modules. | One of Coauthor, Inner thoughts, or Player character, plus shared ownership rules. |
| Setting and cast | Hogwarts rules, conditional Hermione foundation and examples, optional legacy cast modules. | Supplied by the chat's cards, lore, notes, and history. No bundled cast or setting. |
| Tense and viewpoint | Separate toggle groups and formatting variables. | Follow chat conventions or explicit Narrative guidance / Author's Note. |
| Flexible length | Often 4–8 varied paragraphs for a substantial seed. | No paragraph minimum; brief conversational turns can finish promptly. |
| Short / Medium / Long | 3–5 / 5–10 / 12+ paragraphs. | Usually 1–3 / 4–7 / often 8–12 when warranted. |
| Header | Weekday, date, time, location, weather. | Weekday, date, 24-hour time, location; no required weather. |
| Output limit | 15,000 tokens. | 8,192 tokens. |

The earlier **Journey Integrity**, **Social Realism — Contextual**, **Introspective Fragments**, cast toggles, and **Prose Enforcement** layout are absent. Relevant ownership, social behavior, knowledge, interiority, and prose guidance now live in the new core prompts. The old **Expanded Prose — Coauthor Mode**, **Expanded Prose — Examples**, and **Latest Input — Draft To Render** instructions apply only to 1.9; use the new layout when checking 2.0.

### Saved Generation Settings

These describe the 2.0 export, not requirements for every model or provider:

| Setting | Saved value |
|---|---|
| Reasoning effort | Medium |
| Context setting | 128,000 tokens |
| Output limit | 8,192 tokens |
| Temperature | 0.85 |
| Top P | 0.95 |
| Min P | 0.05 |
| Repetition penalty | 1.08 |
| Frequency penalty | 0.1 |
| Presence penalty | 0.05 |
| Seed | 0 |
| Continue prefill | Enabled |
| Squash system messages | Disabled |

Adjust supported settings to your selected model and provider. Length prompts guide prose scope within the output ceiling. Model behavior varies; if a reply skips your supplied beat, check that **Render the supplied beat**, **Input ownership across modes**, your chosen Input prompt, and **Render, then develop the immediate moment** are enabled.
