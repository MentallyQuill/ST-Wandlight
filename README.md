# Wandlight

<div align="center"><img src="Images/wandlight-cover-banner-transparent.webp" alt="Gold-tooled book cover with a castle, lake, and school grounds" width="900"></div>

Wandlight 2.3 Coauthor is a roleplay and fanfiction preset for SillyTavern and the [Molfar-Vertep](https://github.com/MolfarWav/Molfar.Vertep) frontend. Write a few notes about your character’s part in a scene. Wandlight asks the model to work those notes into prose, give the other characters room to react, and leave your next choice to you.

How closely a reply follows the instructions depends on the model and the story details it can see. You can edit a reply or try another take when it misses something that matters to you.

## Getting started

1. **Import the preset.** Download [Wandlight-2.3-Coauthor.json](Presets/Wandlight-2.3-Coauthor.json). In SillyTavern, use **Import preset** under **Chat Completion Presets**, then select **Wandlight-2.3-Coauthor**.
2. **Choose your model.** Use your usual Chat Completion connection. The file saves Medium reasoning, a 128,000-token context limit, and an 8,192-token reply limit. Adjust them to what your model supports.
3. **Set up your story.** Bring your own cast, setting, and opening. Tell the model which character you play and whose point of view you want to follow. Put any preferences for tense, language, or style in `Narrative guidance: edit for this story` or in an Author’s Note. For a Hogwarts story, you can start with one of the [Hermione openers](Openers/Hermione_openers.md).
4. **Choose how to write your turn.** In **Prompt Manager**, turn on one Input prompt and one Length prompt. **Coauthor** and **Flexible** are on by default. [See the available choices](#input-modes-and-reply-lengths).

## Features

Select an open spread to read it at full size.

### Coauthoring from rough notes

Write what your character does, wants to say, or is thinking. A turn can start with a note like this.

> Mara shows her seal and asks to enter. She worries the watchkeeper will ask about the parcel. Follow the watchkeeper’s point of view.

The preset asks the model to work Mara’s action and request into the scene. The watchkeeper can respond to what he sees or hears. Mara’s worry stays private, and her next choice is yours. If you want a line kept exactly as written, mark it **verbatim**.

<div align="center"><a href="Images/wandlight-2.3-coauthor-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-coauthor-gilt-cover-transparent.webp" alt="Open Tallowbee’s Notes on the Proper Enlargement of a Scribble" width="380"></a></div>

<div align="center"><a href="Images/wandlight-2.3-coauthor-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-coauthor-illustrated-spread-transparent.webp" alt="Open Tallowbee lesson showing a rough note, draft dialogue, and the player’s next choice" width="850"></a></div>

### Character voices and independent choices

Two characters can agree to the same invitation and still sound like different people. The preset asks the model to draw on each character’s habits, motives, and circumstances. If your notes say “she agrees,” her agreement is treated as one possible response.

<div align="center"><a href="Images/wandlight-2.3-character-voices-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-character-voices-illustrated-cover-transparent.webp" alt="Open Dame Brittle’s Rules for Speaking in Nobody Else’s Voice" width="650"></a></div>

<div align="center"><a href="Images/wandlight-2.3-character-voices-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-character-voices-illustrated-spread-transparent.webp" alt="Open Dame Brittle lesson comparing character voices, private thoughts, and possible replies" width="850"></a></div>

### What characters know and how they learn

Seeing a key fall and hearing a clink from behind a wall give two characters different clues. The preset asks the model to keep track of what each person saw, heard, or guessed. It also gives learning room to happen in stages. Following directions with a teacher nearby can be one step toward using a compass alone.

<div align="center"><a href="Images/wandlight-2.3-character-knowledge-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-character-knowledge-illustrated-cover-transparent.webp" alt="Open Rumour, Reckoning, and the Use of a Compass" width="352"></a></div>

<div align="center"><a href="Images/wandlight-2.3-character-knowledge-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-character-knowledge-illustrated-spread-transparent.webp" alt="Open Rumour and Reckoning lesson with a sightline diagram and a compass exercise" width="850"></a></div>

### Quiet prose revision

This prompt asks the model to look over the passage as it prepares the reply. It draws attention to repeated details, awkward wording, what the viewpoint character could know, and where to stop. If you want to revise an existing reply, give the model a specific direction, such as `((OOC: Rewrite the last reply in past tense. Keep the events the same.))`.

<div align="center"><a href="Images/wandlight-2.3-quiet-prose-revision-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-quiet-prose-revision-illustrated-cover-transparent.webp" alt="Open Grell’s Corrections to Grell" width="455"></a></div>

<div align="center"><a href="Images/wandlight-2.3-quiet-prose-revision-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-quiet-prose-revision-illustrated-spread-transparent.webp" alt="Open Grell lesson with a candle engraving, an edited line, and a viewpoint diagram" width="850"></a></div>

### Input modes and reply lengths

Choose how the model should read your contribution.

| Input | What the prompt asks for |
|---|---|
| **Coauthor** (default) | Work your rough narration, dialogue, actions, or supplied thoughts into the scene. |
| **Inner thoughts** | Treat ordinary input as private thoughts or feelings. Say explicitly when your character speaks aloud. |
| **Player character** | Expand the words, actions, and thoughts you give for the character you play. |

Choose one **Length** prompt as well. **Flexible** (default) gives the moment as much room as it needs. **Short** suggests one to three paragraphs, **Medium** four to seven, and **Long** often eight to twelve for a substantial scene.

<div align="center"><a href="Images/wandlight-2.3-prompt-choices-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-prompt-choices-full-title-cover-transparent.webp" alt="Open Short, Long, and Astonishingly Long Accounts" width="352"></a></div>

<div align="center"><a href="Images/wandlight-2.3-prompt-choices-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-prompt-choices-illustrated-spread-transparent.webp" alt="Open Accounts lesson showing the input modes, length choices, and their defaults" width="850"></a></div>

### Regenerating, continuing, and keeping story time

Use **Regenerate** to ask for another take on the same contribution. Use **Continue** to pick up at the end of the current reply. The preset asks the model to carry the scene forward and pause before your next choice.

**Scene header** is on by default. Give the scene a fictional date, time, and place in your setup. Wandlight asks for a bold line like this on each new story reply, using the story’s calendar and a 24-hour clock.

> **Friday, 11 April 1902 | 18:40 | East Gate, Bellwick**

**Continue** adds to the reply under its existing header. You can turn the header off in **Prompt Manager**.

<div align="center"><a href="Images/wandlight-2.3-continuation-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-continuation-handlettered-cover-transparent.webp" alt="Open A Fool’s Guide to Losing One’s Place in Time" width="550"></a></div>

<div align="center"><a href="Images/wandlight-2.3-continuation-illustrated-spread-transparent.webp"><img src="Images/wandlight-2.3-continuation-illustrated-spread-transparent.webp" alt="Open Fool’s Guide lesson showing Regenerate, Continue, and the fictional scene header" width="850"></a></div>

For more examples and ways to give the model direction, see the [Coauthor guide](docs/Presets.md).
