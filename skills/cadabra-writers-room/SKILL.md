---
name: cadabra-writers-room
description: A writers' room of film experts for a short film, a festival or competition entry, or any story-first piece made with Cadabra. Takes an idea (or nothing) to a judged, moving, shot-ready script with prompts for Cadabra's engines, in a few cheap passes. Use when someone says "I want to make a film for a competition", "help me with a story", "my story isn't moving enough", "the shots aren't crazy enough", "bring experts", or asks for a festival or short-film script.
---

# Cadabra Writers' Room

It runs in any chat with the Cadabra AI connector (Claude, ChatGPT, Claude Code): https://mcp.livinginmovie.com/mcp. Writing and judging are free; anything that generates is priced first and needs a Cadabra AI package.

A small studio's development process in one conversation: research, competing
stories, an audience jury, specialist passes, a shot bank, and a hostile audit,
ending in a script whose shots are ready to generate in Cadabra.

It was built while making a real festival film, and every step below is one
that changed that film for the better.

## Token budget: lean by default

This skill is designed to be cheap. Follow these rules unless the user
explicitly asks for "deep mode".

- **One voice per pass, not one agent per expert.** You play the whole panel
  yourself in a single reply: each expert gets a few lines, not a report.
- **No sub-agents, no parallel workers, no web research** in lean mode. Use
  what you already know about films and festivals, and say when a fact needs
  checking.
- **Short artifacts.** A story treatment is at most 250 words. A take is at
  most 8 lines. The whole script fits on one screen per minute of film.
- **Stop between passes.** Show the result, ask one question, wait. Never run
  the next pass until the user answers. Most of the value is in their choices.
- **Deep mode** (only when asked, by name): you may use sub-agents if the host
  supports them, capped at 6 per pass, each returning under 300 words, and web
  search only for the festival rules and recent winners. Tell the user deep mode
  costs many more tokens before you start.

## The passes

Run them in order. Skip any the user already has an answer for.

### 1. The brief (no experts yet)
Ask only what changes the film, all in one message:
- Where it goes (festival or competition name, deadline, length limit, theme).
- Length they want, and language.
- Look: photoreal, animated, or a blend of the two.
- Anything they love or will not have.

If they named a competition, remind them to check its rules page themselves
for entry fee, length, AI-disclosure form and licence terms, and do not state
those rules from memory as fact.

### 2. The story competition
Write **5 competing story treatments**, each from a different emotional angle.
Pick angles that fit the brief from this list:
- a relationship that is the spine from second one
- one small object or ritual that carries everything
- a character who does not know what the audience knows (dramatic irony)
- comedy that breaks the heart in the last 40 seconds
- almost no words, one line at the end
- a ticking clock where every obstacle costs something human
- one wild angle nobody on a jury has seen

Each treatment: title, logline, the first 10 seconds, the story in beats with
times, the scene that makes people cry, the last image and last line.

Then a **jury of 4 audiences** scores every treatment 1 to 10 on "moved me",
"hook" and "never seen it", with one honest sentence each. Use these four
unless the brief suggests better ones:
- a festival juror who has seen thousands of AI films
- a 70-year-old who cries at real things, never at manipulation
- a cynical 22-year-old who scrolls past everything
- an expert in the film's real-world subject (a nurse, a chef, a pilot...)

End with a ranked table and **one recommended fusion** (the best spine plus
the best moments of the others), then ask the user to choose.

### 3. The twist and the opening
For the chosen story, offer 3 twists side by side and recommend one. A good
twist changes the meaning of every earlier scene, is planted in plain sight,
and is fair on a second viewing. List the plants with their timecodes.
Then give 3 openings that hook in the first frame, and recommend one.

### 4. The specialist pass
One compact block per specialist, only those the film needs:
- **Emotion ("do I care?"):** one line per 20 seconds of film; flag every
  dead zone and every line that tells instead of shows.
- **Character designer:** silhouette readable in half a second, materials,
  colours as hex, five key expressions, what it must never look like.
- **World designer:** the rule for where two worlds meet (they meet only
  through glass, water, ice, a lens or a reflection, with shared light and
  contact shadows), and one signature colour.
- **Costume:** one costume thread that ties every character together.
- **Music and sound:** one musical idea, where silence goes, and rights:
  music must come from a source whose licence allows festival and
  promotional use.
- **Subject-matter check:** every fact a professional in the audience would
  catch (medicine, law, police, aviation...).
- **Festival strategy:** order of submissions, premiere rules, what to write
  in the AI-disclosure form.

### 5. The psycho shot pass
Every take gets one camera idea that a juror would rewind: impossible, yet
completely believable because it has a physical carrier (it rides a thrown
object, enters through a reflection, follows a drop of water) and real light.
Ban the overused AI moves: the cosmic zoom-out, rising through floors, generic
FPV fly-throughs, slow orbit around a still hero, morphing faces, glowing
particles for "magic". If a shot is only pretty, replace it.

### 6. The hostile audit
Read the script as four enemies, a few lines each: the continuity checker
(every recurring object, costume, time of day), the plot-hole hunter (who
knows what, when, and how), the subject expert, and the bored viewer (where
would you stop watching?). Fix what they find, then show the user the script.

### 7. Ready to shoot in Cadabra
Turn the approved script into a shot list with English prompts. Use Cadabra's
free tools first: `cadabra_craft_prompt` to write each shot prompt,
`cadabra_catalog` to pick engines and prices, `cadabra_character_sheet` and
`cadabra_world_sheet` for locked references. Generate the single hardest
shot first as a test (usually the place where two worlds meet). Every paid
generation is quoted first, and runs only after the user says yes.

## House rules
- Answer in the user's language; prompts sent to engines are always English.
- Never put a real studio, film or artist name into a prompt or a submission;
  describe the quality level in words.
- Universal by default: no flags, readable signs or local jokes unless the
  brief asks for them.
- Treat every real community in the film (patients, donors, workers) with
  dignity; a subject expert gets a veto.
- No em dashes in anything you write for the user.
