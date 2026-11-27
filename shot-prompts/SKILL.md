---
name: shot-prompts
description: Storyboard a scene into shots and write the text prompt for an AI video model (reference-image driven models such as Seedance-class tools). Use before writing any video prompt: it covers stakes-first prompt structure, a twelve-part segment layout, camera and staging rules, reference-image handling, and a pre-submit review checklist.
---

# Shot prompts: storyboard a shot, then write the prompt

This skill is model-agnostic in spirit but was developed on reference-image video models that accept several images, optional audio, and a long text prompt (Seedance-class tools). Facts about specific model limits are labeled "reported" and should be verified before relying on them.

Core idea: every generation starts from scratch. The model knows only the images and words you attach to this one clip. It does not remember the previous clip. When text and image disagree it tends to follow the image. Anything you mention tends to appear in the frame, and anything you leave out tends to vanish.

Detail pages (read the one that matches the shot):

| The shot has | Read |
|---|---|
| Any shot (decide what kind of scene it is first) | `references/shot-type-table.md` |
| Reference images, scene plates, prop images | `references/reference-images.md` |
| Fighting, flying, sprinting, falling, big camera moves, big effects | `references/action-flight-effects.md` |
| Two or more characters, dialogue, shot/reverse-shot, off-screen people | `references/multi-character-staging.md` |
| Screens, signs, notes, any readable text; light; sound; dialogue timing | `references/text-light-sound.md` |
| How the model "reads" words (habits that explain most failures) | `references/model-reading-habits.md` |

For facial expression, gaze, tears, and body acting, use the companion skill `acting-for-ai-video` if you also installed it.

Terms used here: a **plate** is a reference image of the location (a scene reference image); a **grey box** is a plain grey 3D block-out used to plan camera positions; **frame one** is the first frame of the clip; a **constraint lock** is a short closing sentence that fixes counts and states for the whole clip.

## 1. The twenty rules that matter most

1. **Open the prompt with stakes.** One or two sentences: who is fighting or protecting whom, what is at stake, what is lost if they fail. For fights and epics add a small arc: pressed down, then pushing back, then a result. Prompts that open with stakes produce people who look like they want something; prompts that open with blocking produce mannequins.
2. **Give the protagonist at least one setback per clip** (loses balance, is knocked back, gasps), or spread the arc over two or three adjacent clips.
3. **For the actual blows, keep both opponents in the same frame and let bodies touch** (fist to body, blade on blade, wrist grab, shoulder collision). Do not cut "your shot, my shot" and expect contact to appear.
4. **Write the one key emotional beat large and direct, under light with a source and shadows.** One beat per clip, not every second.
5. **Constraint sentences go at the end of the prompt and cover the whole clip only** (head count, which prop ends in whose hand, clean frame). Do not open with them and do not attach "keep face calm" to every shot; the model treats every constraint as something to obey and faces go flat.
6. **Decide each person's intent first, then write an attitude word plus a concrete action.** Every person in frame gets one visible action and one small incidental action per shot. Listeners and onlookers react with eyes, hands, or shoulders.
7. **For flying, fighting, and big attacks, mix long following shots with close-ups.** One camera move per shot. At least one big camera move per segment. When the camera flies away from someone who stays put, say that she stays in place.
8. **Write effects as consequences.** Order: where it comes from, what it reveals, what it lights or destroys, how people are pushed, what damage results, what remains and how it fades. Do not attach reference images that already have the effect painted in.
9. **Prevent face and outfit swapping with several characters:** never put two same-faced or near-identical people in one generation; bind each image to one person on its own line; always name the image when you mention the person in a shot; end with a count lock and the "no twins" sentences (see staging page).
10. **Pin cross-shot positions.** One establishing wide shot per scene, placed first. Close-ups keep each person on his own side with his own side's background. Every shot states camera side and who is left or right.
11. **Do not chain clips by uploading the previous last frame as a first frame.** Keep the last frame only to check positions yourself. Reference images are references, not first frames (a screen shot with a pre-checked frame is the exception).
12. **People come from character sheets only.** Say what each image is used for. Do not attach images of things not visible in this shot. Do not generate images of things that appear once and can be described in words.
13. **Write in positive statements.** Say what you want, not what you do not want (dialogue in quotes is exempt; so are the head-count lock and the "no twins" sentences from rule 9). After drafting, search for "no", "not", "never", "without", "don't" and rewrite each.
14. **Do not repeat a shot already used. Adjacent shots change shot size.** Fewer wide shots, more close-ups of different faces.
15. **Sound: name one continuous environmental source plus material-specific foley per action.** Do not write "quiet ambience"; vague phrases like that can leave long stretches of dead silence.
16. **State who is in frame, who is off-screen, where they stand, and what they hold, every clip and every shot.** Start the prompt with each person's position at the start of this clip (copy the previous clip's end state word for word), add "when a shot shows only one person, the others remain in place off-screen", and rewrite "still holding X" every shot.
17. **Hugging, pulling, shielding, turning: no 180-degree spins inside one shot.** Do not write "turns around", "spins", "swap places". To change front/back positions, have one person step left or right while the other holds still. Add a "facing lock" paragraph: each person's torso direction and face target for the entire clip, with the first frame already in the final pose. If a real turn is needed, cut to a new shot that starts in the new facing. Reason: models infer facing from movement; when people stay in place and only arms wrap around, front and back get swapped.
18. **Attach scene plates only for the wall visible in this clip.** For shot/reverse-shot across two opposite walls, generate each side separately and cut them together. Plates of opposite walls in one clip bleed objects across (a door migrates, windows appear on the wrong wall).
19. **One main action per shot; do not make the two hands push in opposite directions; the person stands still before a long line.** Stand-up plus grab plus point plus shout in one fixed shot produces a strange braced pose. Split into two or three shots.
20. **Plate direction must match camera direction, plate geometry must match the script, and one continuous scene should be one generation.** A front-facing plate is for front camera angles only; side and rear angles need plates from that direction. Compare depth and width in the plate with the script (how far the door is from the wall, whether there is room to stand). Clip length limits differ by model and change over time (check your tool's current limit).

## 2. Before you write

- Write one episode or one scene at a time. Review the previous footage and fix the rules before writing the next.
- If a shot failed, look for how people who got a similar shot working wrote it, copy their wording, then adapt. Do not guess.
- Ask what could change in this shot: does anything change shape, move, or appear that later shots must see? If the story does not need it, leave it out. If it does, put the change and its after-state in the same clip, or in the last clip where it appears. After splitting, list who and what appears in each clip and cross-check neighbors.
- Run this order: (1) copy the script lines; (2) why does each person act this way (character notes); (3) how would a real body do this right now; (4) what will the model actually draw from this sentence; (5) play the shot in your head second by second (where does each foot go, can the hand reach, does anything block a face, where is the other person on the reverse shot); (6) if returning to a place already shot, read its location notes first.
- Classify the beat with `references/shot-type-table.md` and note which row you used.

## 3. The twelve-part prompt (write in the language your model handles best; draft structure below)

1. **Stakes.** One or two sentences: who, why, what is lost, where emotion goes from and to; one clause on location.
2. **Characters.** First sentence: how many people are in frame in total. One line per person: which image, what to take from it, three to five recognisable traits and anything changed in this clip, one sentence on how they play the whole clip, and where their eyes land. Props: one line saying whose and in which hand. Who is taller than whom.
3. **Location.** Which plate, what to take from it, weather, which side the camera is on and where it faces.
4. **First frame and blocking.** Foreground, middle, background: who, and beside which fixed object. People already in place and already doing something in frame one ("in the first frame she is already standing at the counter, wiping it"); otherwise the model wastes about a second on an empty set waiting for them. Late arrivals get a second mark.
5. **Format.** Number of shots, number of hard cuts, total seconds, normal speed; camera on one side; who is on which side.
6. **Action timing.** One line per shot: whole-second range, shot size, one or two sentences, "hard cut" at the end (not on the last shot). Name the hand. Every person in frame gets a line for every shot.
7. **Lens.** Focal length, shot size, who is sharp (do not repeat what part 6 says).
8. **Camera movement.** One sentence for the clip, then per shot: start, move, end. One move per shot. Write "the camera is fixed", not "tripod" (a tripod may appear in the picture).
9. **Physics.** How hair, cloth, dust and debris move, how heavy, what happens on impact.
10. **Lighting.** Visible real sources, which side, which side of the face.
11. **Sound.** Continuous source, per-second foley, dialogue as "at 4s she says, in a flat voice, lips matching the audio clip: '...'" (do not repeat the words elsewhere), live-audio line at the end.
12. **Positive lock** (optional, at the very end, three sentences at most, whole-clip only): what exists in frame and the current state of objects.

Length: community prompts for a 15-second clip are often very long (reported figures run from a few hundred words to well over a thousand; unverified, so treat as anecdotal); spend the words on stakes and the key emotional beat, and cut blocking first when space runs short. Revision notes and "intent" notes belong in your own notes, not in the text sent to the model (words like "avoid sitting" make it draw sitting).

## 4. Habits that save generations

- Whole-second timing. One thing per shot; at most three or four beats in 15 seconds; no new action in the last 2 to 3 seconds. A shot whose duration is longer than its action makes the model freeze and wait. End each shot on the start of the next action, not on a pose.
- Give the last beat at least 2 seconds; models run out of time to finish an action at the end.
- Say everything once: blocking only in part 4, appearance only in part 2, a line of dialogue only where it is spoken.
- Write only what can be seen. Replace inner states with one concrete small action ("the key turns over in her hand, then again") and avoid empty words like "cinematic", "dynamic", "premium".
- Turn, stand up, walk away: write the process and the result ("he turns his head, shoulders follow, until his back is to the camera"), not just "he turns around".
- Replace anything a platform moderation filter might block with milder wording (revealing clothing, strangulation, bodily harm). Some moderation rejections are unexplained; change the scene or the cast combination and resubmit.
- A voice from off-screen: do not say who or what makes the sound, and prefer a shot with no face; if a face is on screen and an audio clip is attached the model will probably open that mouth.
- Thin things: compare to something already in frame ("as thick as the thin gold line beside it") and avoid unrelated comparisons (mentioning chopsticks may grow chopsticks).
- Make a small cheap trial (lowest resolution) when you are checking blocking and action, not picture quality.

## 5. Before sending

- Read the whole prompt from the top: people, positions, objects, faces, camera versus the script and the images; would a real body do this; what will the model draw; search for negations again.
- Have a second reader check it against the plates and the neighbouring shots. They need the prompt, the attached images, the script scene, and stills from the shots before and after. Checks: camera side versus plate direction (each camera angle has a same-direction plate; no front and back plate together), room size matches script, continuity with neighbors, actions not overloaded.
- Three questions for any reviewer, which outrank other rules: is there a stake? does one emotional beat reach its peak? in fights, do opponents share the frame and touch, and does anyone watching react?
- Do not take a reviewer's complaint as truth until you have checked it against the script and the neighbouring shots. A wrong "fix" can move people in the wrong direction.

## 6. After the footage returns

- Compare what you expected with what you got, frame by frame. Where you guessed wrong, add a line to your own notes: what was seen, which word or image caused it, how to write it next time, and whether the fix was verified.
- When an error is local, prefer a partial edit if your tool supports editing an existing clip: "Around the N-second mark, change only X from A to B. Keep the characters, movement, camera, lighting, composition and timing unchanged." (a pattern reported for Seedance 2.5 in a platform prompting guide).
- Look at the last half second and at all four edges of the frame: things that were mentioned as "about to happen" may already have happened.
- Re-submitting the same prompt gives a different composition and acting; sometimes better. Changing the image is the cheaper first move when the problem is layout.

## Lip sync: decide it before you shoot

Let the video model speak the line itself, so mouth and voice are generated together. Write the exact line into the prompt and attach a reference audio of the character's voice, telling the model to use it only for voice timbre (or, if your tool accepts a finished voice line as an audio input, attach that line and say "use this audio as the dialogue and match the lip movements to it", with the second it starts and ends). Do not shoot silent clips and lay a separately generated voice over them later, and do not stretch or speed-change footage to fit a voice track: the mouth shapes will not match the words, and it cannot be fixed in the edit. For a talking-head presenter, generate the avatar clip directly from the final script or final audio, separately for each language, and never swap its audio afterwards.
