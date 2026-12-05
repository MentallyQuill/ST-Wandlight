# Using Wandlight 2.3 Coauthor

[Back to the README](../README.md)

[Wandlight 2.3 Coauthor](../Presets/Wandlight-2.3-Coauthor.json) gives your model instructions for writing from your notes. How closely a reply follows those instructions depends on your model and the story details it can see.

## Set Up Your Story

1. Download the JSON file. In SillyTavern, use **Import preset** under **Chat Completion Presets**, then select **Wandlight-2.3-Coauthor**.
2. Choose your Chat Completion connection and model.
3. In **Prompt Manager**, turn on one Input prompt and one Length prompt. See the [default settings](../README.md#input-modes-and-reply-lengths).
4. Introduce the cast, place, and situation in your character cards, lorebook, Author's Note, or chat. Name the character you play. If the scene header is on, give the scene a fictional date, time, and location.

Put any instructions about viewpoint, tense, language, or style in **Narrative guidance: edit for this story** or in an Author's Note. With no viewpoint or tense established, Wandlight asks for past tense and close third person, following what the central character can see, feel, and think.

## Choose How to Write Your Turn

| Input | What you can give the model |
|---|---|
| **Coauthor** (default) | Rough notes for your character's actions, dialogue, or thoughts. You can mix them in the same message. |
| **Inner thoughts** | Your character's private thoughts and feelings. Say explicitly when your character speaks or acts. Quoted words on their own are treated as thought in this mode. |
| **Player character** | Words, actions, and thoughts you've already decided on for the character you play, with room for the model to flesh out how they appear on the page. |

All three prompts ask the model to work with the choices you give it and leave your next decision to you. You can switch modes in an ongoing chat. The character you play and the character whose viewpoint you follow can be different people.

### Coauthor Example

> Jenn puts the parcel on the counter. She asks whether she can leave it until Friday. She's worried she'll miss the last train. Stay with the clerk's point of view.

The model has Jenn's action and what she wants to say. The instructions ask it to give the clerk room to answer based on what the clerk knows. Jenn's worry can guide the writing, while the clerk responds to what Jenn says or does.

### Inner Thoughts Example

> “I wish I'd stayed by the door.” I'm afraid she'll ask how I got here.

In **Inner thoughts**, this asks for a private reaction. To add something the other character can hear, you can write it explicitly.

> Jenn wishes she'd stayed by the door. She says, “I don't know how I got here.”

## Give Directions When You Need Them

In **Coauthor** and **Player character**, ordinary quoted dialogue is treated as a draft. Use **exact**, **verbatim**, or **unchanged** to ask the model to keep the words and punctuation.

> Jenn says, verbatim, “Thank you for staying. Just let me try it myself first.”

Use `((OOC: ...))` for directions outside the story. You can name a viewpoint, ask for a rewrite, or correct a fact you've already established.

| Example | What you're asking for |
|---|---|
| `((OOC: Rewrite the last reply in past tense. Keep the events the same.))` | Revise that passage in place. |
| `((OOC: Stay with Hermione's point of view.))` | Write the scene as Hermione experiences it. |
| `((OOC: End before the clerk answers.))` | Stop at that point. |
| `((OOC: Correction. The parcel was left on Thursday.))` | Use Thursday as the established date. |
| `((OOC: Why did Hermione take that as a warning?))` | Answer outside the story. |

## Shape the Scene

**Length: Flexible** is the default. The model is asked to use the space the passage needs and follow your length and stopping instructions. If you prefer a range, **Short** suggests one to three paragraphs, **Medium** four to seven, and **Long** often eight to twelve for a substantial scene.

The preset asks the model to give other characters room to answer for themselves. If you write “I ask the clerk to hold the parcel and he agrees,” the instruction is to treat the request as your action and the agreement as a possible response.

The knowledge prompt asks the model to work from clues each character can actually use. For example, an apprentice might follow a teacher's directions and get the right result while still needing help the next time. The preset encourages showing that learning through questions, practice, mistakes, and feedback.

**Quiet prose revision** asks the model to look over the passage as it writes the reply. It directs attention to repeated ideas, awkward lines, what each character could know, and where to stop. If a reply misses a detail you care about, you can edit it or ask for another take.

## Continue or Try Again

| In SillyTavern | What Wandlight asks the model to do |
|---|---|
| **Send a new contribution** | Work your new notes into the scene once and write the responses in the order they happen. |
| **Regenerate or swipe** | Try another rendering of the same contribution. |
| **Continue** | Pick up where the current reply ends and leave your next choice to you. |
| **Send an empty message** | Carry on from the latest scene, such as with a small action by another character. |
| **Impersonate** | Suggest a draft of what you might write for your character. |
| **Generate a group reply** | Focus on the character whose turn it is and avoid replaying material already written. |

## Use the Scene Header

**Scene header: day, date, time, location** is on by default. The prompt asks for one bold line at the start of a new story reply.

```text
**Weekday, D Month YYYY | HH:MM | Specific location, broader place**
```

Use your story's calendar. The prompt asks the model to skip the line in out-of-character replies and when continuing the same message. You can turn the scene header prompt off in **Prompt Manager**.
