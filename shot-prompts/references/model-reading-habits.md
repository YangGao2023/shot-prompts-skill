# How a reference-image video model reads your words

Observed on Seedance-class models in test footage, with a few points from published model reports. Before each shot, predict what the model will draw from each sentence, write the prediction in your notes, then compare with the frames. Wrong guesses are the lesson.

## 1. Why it reads text this way (reported)

- Training clips were paired with captions written by a captioning model, not by humans (reported in the Seedance 1.0 technical report, arXiv 2506.09113; 2.x versions have no public report, so treat this as inferred). The model therefore understands what a video-captioning model would write: moving things in great detail (action, change, camera move), still things briefly (look, scene, style), one event after another, and multi-shot clips as one paragraph per shot.
- Practical reading: write like a dense description of what a camera sees. Visible things, who is on which side, who is in front, who blocks whom, actions in order, how the camera moves. Distances in metres, "must not", logic reasons, metaphors and numbered locks are learned poorly.
- Platform's own advice: "express spatial relationships through reference images and reduce complicated text descriptions" (provider documentation for Seedance 2.0, as reported).

## 2. Situation table (with evidence level)

| Situation | How to write | Evidence |
|---|---|---|
| Where things are, whose side (constant across the clip) | Fix it with the plate; do not redescribe the layout in text; text says only who moves in this shot | Official guides; conflict tests |
| Left and right of frame | Do not rely on words alone: most video models cannot tell left from right. Place people relative to fixed objects (door, wall), not just left/right | Published benchmark on compositional video generation (T2V-CompBench); official advice not to rely only on screen-left/right |
| Distance numbers (metres) | Do not use them as a control; no source says the model follows them | None found |
| Counting | Keep the number of countable things in a shot to three or fewer | Benchmarks |
| "Never X" | Negations may be drawn as content; rewrite as what is in the picture | Image-model papers; video not verified |
| Two creatures of the same kind | One image and one name each; descriptions must be distinguishable; state the total | Official prompt guides |
| Very similar subjects in one shot | Reduce them if possible; papers admit this is not solved | Paper limitations |
| Two subjects doing different actions; things changing over time | The weakest area of video models; splitting shots helps in practice, no paper proves it | Benchmarks |
| Reference image numbering | Number by order of appearance; one line per image saying which part it is used for; say which images do not take part | Official guides |

## 3. Habits observed in test footage

1. **It draws what it has seen, not what you mean.** Writing an abstract concept ("a cozy atmosphere") gave a generic result; writing the physical look ("a cushion with a dent in it, a blanket pulled half off, steam still rising from a cup") worked. Write physical looks (sunken, pulled, wet, cracked), not concept names.
2. **Anything mentioned grows and enlarges; anything not mentioned is dropped.** "A chest-high stack of boxes" became a big wall hiding a kiosk; a kiosk left out disappeared. Write everything the frame needs; do not mention what is only backstory.
3. **Things near the subject stay; far ones are lost.** Two people talking 8 to 10 m from a kiosk left the kiosk visible for 2 seconds of 24; talking 1 to 2 m from it kept it in every frame. To keep an object in every shot, let people work next to it.
4. **When two lines in a prompt disagree, it picks one, usually the shot line.** An opening line said "the whole clip faces the kiosk" while shots said pan left or side view; the kiosk left the frame in those shots. Check each shot's camera against the opening.
5. **Images are stronger than words; draw what words cannot say.** A specific object shape that text alone could not produce appeared when an image was attached.
6. **It fills in from the image and also brings along what is in the image.** Check what is in a plate before attaching.
7. **The same place generated twice has a different layout.** Two clips cut together had the kiosk on the left, then on the right. Shoot one scene of a place in one generation.
8. **Too many "hold still" words hold the person still.** A prompt stuffed with hold-type words made people stare blank (a lighter prompt did not). Write what the person is doing, not where they stand.
9. **A new object next to a lookalike merges with it.** "A cloth heaves under a cat" looked like the cat crawling out of the cloth. Write two similar things apart: place one to the side, a few metres away from the other.
10. **To pin something, the shot must contain that something.** Framing only "the roof edge" made the model place the character on the nearest similar edge (a low wall); the fix was "tilt from her feet up past the grey door to the roof edge, three things in one frame".
11. **Wide and long shots lose objects and invent objects; close and medium shots are stable.** At most one wide shot per clip, only to say where we are; keep the scene in medium and close shots, alternating fast and slow.
12. **Placement and distance follow the attached plate, not the metres in the text.** The prompt said the table is 1 m from the wall and she shows only head and shoulders; the plate had it 2 to 3 m away and she was out of frame for 2 to 6 seconds. Change the plate, not the number. Give a person who must show a rising motion ("from sitting to kneeling up").
13. **What you mention as "next" it does early.** A final shot said only that the cat on the roof leans forward; by 0.2 s before the end it had already fallen into frame. State where everyone is at the end of the shot; do not mention the next shot's action; for off-screen people write "stays on ..."; check the last half second at all four sides.
14. **A close-up with no continuity image places people itself:** switches sides and stares at the camera. Attach a same-size frame of the previous shot as a reference (see caution in the reference-images page), or write the position of each size into the prompt.
15. **Upside-down or hanging poses cannot be written; use an image.** "Head first" gave a face-up close-up; attaching an image with the inverted face worked first time.
16. **Writing "hang in the air", "slow", "grab" makes people hover.** A "real speed, never slows" line still stopped her for over a second mid-motion; it was sped up in the edit. Keep air actions short and leave room to speed up in the edit.
17. **"A piece of string" comes out short and detached.** "One thin piece" gave a broken strand; "one unbroken length running out of frame" connected. Write "continuous to the source".
18. **Closed eyes get opened.** A sleeper's eyes opened at 5.05 s; "eyes closed in every frame" in later clips held. Write it each shot for sleepers and check the last frame.
19. **Small objects get drawn glowing.** A small fuzzy object glowed; a non-glowing image plus "matte, has no light of its own" fixed it.
20. **Soil and mud colour is not stable from text:** "dark wet soil" gave yellow-brown like cake; the colour followed the plate. Fix the ground colour in the plate from the first shot.
21. **Object size follows the picture, not the words.** A round table added during retouching was wider than a crouching person and every shot copied it. Compare a plate against the people first.
22. **Repetitive actions need seconds:** climbing three storeys in 6 seconds looked like sliding; 12 seconds with "at least three limbs on the wall each time" worked. Use the time a real person needs.
23. **Dialogue and cut points land earlier than written:** a cut written at 3.0 s came at 2.7; a shout written at 9.3 s at about 8.7. Cut subtitles and joins to the footage.
24. **When the camera moves, things outside the plate come in.** "An illuminated window is behind the camera and never enters frame" still showed a lit window when the camera rose. Keep unwanted things out with a fixed camera and tight framing; words cannot block them.
25. **Re-submitting the same prompt changes composition and acting a lot** (foot direction, face, landing spot; sometimes better). The cheap trial is to change the image.
26. **When words and the image disagree it draws both.** The text said a tattoo only on the left forearm, but the plate had a tattoo and a torn sleeve on the right; both forearms had tattoos. Fix the image, do not add words.
27. **An effect given as a reference image is copied, frame and all.** An effect image with an outer frame became a framed transparent shell. Do not attach images of moves; write only what the move pushes.
28. **A low, close camera on someone standing up loses the head.** Place the camera farther away for stand-ups and jumps, or write that the head stays in frame.
29. **When a shot is longer than its action, the model finishes and waits, or leaves the start empty.** Raised arms were held for 2 seconds; an action written at 1.2 s began at 2.3 s with the first 1.8 s still. Give seconds by the real action length; end on the start of the next action.
30. **A face written to its extreme freezes there.** "Eyes snap open wide" stayed wide for 1.3 seconds. Write the recovery or write the process.
31. **A plate with people in it is copied as a whole: positions and poses, frozen on that instant.** In one test a strike image was copied for several seconds and a character hovered; in another, two people stood three or four metres apart despite "close" in the text. Attach plates as places only.
32. **A damage state attached as an image appears only when the camera sees it.** A damage-state plate showed only a crack in the wide shot; the full damage appeared only in the last shot. For damage to be visible in every shot name it in every wide shot, or keep only one kind of damage per clip.
33. **A plate composed as a whole hall makes medium shots into wide shots.** For fights use close plates; do not attach big hall compositions.
34. **If the sound switch is off and the clip has no audio track, the model may print dialogue as subtitles on the picture.** Turn sound on; check the returned file has an audio track.
35. **If you set a shorter duration than the prompt, the model squeezes lines and drops the later shots.** A four-shot prompt written for 17 seconds but generated at 10 seconds gave all the lines and only the first two shots. Match the duration to the prompt's total seconds before submitting.
36. **An attached voice track is re-spoken, not copied second by second.** A voice clip slightly longer than the video still had both lines finished. The audio decides words and voice; the line start follows the shot timing in the prompt, not the silence padded in the clip.
37. **For an insert inside already-shot dialogue, attach the previous shot's frame as a reference to keep position and shoulder direction,** and say it is for light, background and position only; faces come from the sheets; the shot size differs from the previous one; do not attach close-up frames with a face.

## 4. Community writing patterns (to verify on your own footage)

- Speed is shown by background and camera: the camera keeps pace, a wall streaks upward, motion blur, wind; do not write that the person is "fast".
- Rain: write what it touches (reflections on the ground, wet surfaces, drops on a face or glass); rain lines show only when a lamp lights them.
- Slow motion binds to one thing; write three items: where it starts, how slow, how it returns to normal; state that nothing else is slowed.
- Growth or spreading things: four items: where it starts, which way it spreads, the material look, what triggers it.
- Light: name the lamp, its direction, what it lights; write only the lamp this shot uses; do not write "the only light source".
- Camera: write "passing which objects in turn plus speed changes (slow, fast, slow, stop)", not metres or degrees; state focal length once per shot. (A prompt that asked for a specific push-in distance did not hit that distance when measured.)
- Begin each shot with its size or "cut to", so cut points land (an official example packed several cuts into a very short time).
- Blocking: left/right plus next to whom or what; not percentage coordinates (reported by some community authors; unverified).
- Windows inside and outside, falling: give each camera position a named place ("from the building opposite", "cut to inside the room").
- "Do not cross the axis" negations do not hold (a pillar in frame made left and right swap).
- Dialogue: who + says + one or two words about how + colon + quotes; put a small action between two lines; write the whole prompt in Chinese if the dialogue is Chinese.
- One speaker per shot; the others keep their lips closed because of the framing; cut when the speaker changes.
- When continuing from a previous clip, do not repeat the previous clip's spoken words in quotes (the model says them again).
- Fear or stalling: first write one sentence of "what they are doing on the surface / why really", then an unfinished action.
- Hand-held camera: some successful examples used it and the clips were not blurry.
