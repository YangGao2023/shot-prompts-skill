# Readable text, light, sound and dialogue timing

## 1. Screens, signs, notes, any readable text

Why: video models cannot write reliable text in some languages. A screen facing the camera always produces garbled text. Text must be drawn into an image first and pinned; if the footage still garbles it, replace it. Do not overlay it in post as a flat sticker (it slides on clothing).

- For every clip ask: is there any text in frame? List each piece and the exact words.
- **Do not include small text on clothing such as name tags and badges:** do not draw them on the sheet, do not write them in the prompt (put names in a post-production title card), and remove them from attached images. Describe what is on the body: "plain red vest, only fabric on the chest". Do not write "clean" or "no name tag" (a negation grows a name tag).
- **For text the viewer must read (signs, screens, notes), draw it with an image model, enlarge and check the letters one by one, then attach.** If the footage still garbles it, replace it, do not overlay.
- **A screen facing the camera will produce garbled text** (writing "the screen is a blur of light" twice gave a keyboard and garbled text). If the screen need not be read, change the camera: film flat along the phone's edge, or from behind at the face. If it must be read, first draw it as an image and attach it.
- **Phone screen showing an avatar or short large text in an all-reference mode:** attach an isolated phone prop image on 18 percent grey with no hands and no scene, with the screen drawn correctly and checked stroke by stroke; in the same clip attach the character sheet and a clean empty scene plate. In the prompt: "the phone and screen look as in @ImageN, held at an angle by <character> with their own hand in the live light, the screen with real perspective and reflections, the camera medium close-up from behind the left shoulder at an angle." Never attach an image of a phone held by a stranger's hand with a blurred real background (the model pastes the hand and the background).
- **Special case: a screen whose text changes character by character** can be pinned with first and last frames from an angle behind the shoulder (check each letter) in a first-and-last-frame mode. Those frames contain a person and a scene; never reuse them in a prop slot. A phone screen should be a video with a story, not a still.
- **A phone lighting up in a trouser pocket: say which pocket** (a vague line lit the back pocket red).
- Text typed on a phone should be read aloud in sound (a script-level rule).

## 2. Light

Why: the model cannot draw light with no source. "Cinematic lighting" gives flat average grey. Write where light comes from and where it lands. A viewer judges "does this look like a real movie" mostly from light.

- **The lighting part lists visible real sources, which side they are on, which side of the face they light.**
- **Format:** "Key light is <the sun at that hour / the window on the left / the glowing sunset over the sea>, hitting from <behind the person's right> and drawing a bright rim along <hair and shoulders>; reflections from <sky and sand> lift the shadows, and the shadows carry a little teal; <water mist / dust> in the air is lit; highlights have a slight soft halo." Five qualities seen in well-lit film examples: (1) one key direction, usually from behind or side-back giving a rim; (2) shadows never pure black, lifted by sky, sand or water bounce, a little teal; (3) warm highlights, cool shadows (orange-teal), or one warm tone for a whole scene; (4) lit mist, dust or haze in the air for depth; (5) a soft halo at highlight edges.
- **Write light as "what time, which side of the frame the sun is on, where it falls on the person":** "three in the afternoon, the sun behind frame right, a rim on hair and shoulders". Do not write "cinematic lighting".
- **For dialogue scenes use a daytime exterior if you can:** night and fluorescent interiors are where models go grey. For trailers and epic battles pick dramatic light (storm clouds, dusk backlight, night rain with a streetlamp, a single hard light with deep shadow).
- **Night scenes still need one visible source** (street lamp, fridge, phone screen, neon outside the window) rimming from the side and back, not flat front lighting; in a night battle use fire or lightning to light face contours so they do not turn into black blobs.
- **Smoky scenes: write the warm and the bright separately:** "warm golden sunlight, highlights and shadows clearly separated".
- **The lighting sentence for several clips of the same place matches the plate and is identical across clips:** look at the plate first (a cold white image gets cold white), write it once in shared scene data, and reuse it; for a single close-up add one sentence about which row of shelves is behind. Identical wording applies only to the same scene and place; different scenes and moods get their own light.

## 3. Scene continuity

- **When returning to a place already shot, read that place's location notes first.** If something does not match, put it in the hand-off note.
- **Small marks on walls (scratches) change position every generation, like people and props:** do not put them in plates or prompts; if an older plate has them, make a new plate without them.
- **A state with no story use is written as the least obtrusive state, one per scene:** a rolling shutter that has no story use is fully open for a shop in daytime, and the plate shows none of it. Attaching a picture where the shutter is "pulled to the top" is not enough: a strip of shutter stayed in the picture and a low camera rendered it as half a shutter hanging down.
- **Say where things that must not move stay put** (see the lid example on the reference-images page).
- If the prompt says hard cut, the model sometimes still adds a half-second dissolve; cut it out when assembling.

## 4. Sound

1. **First fix at least one concrete continuous physical environment sound:** low fridge hum, weak fluorescent buzz, rain on concrete, traffic outside, night wind on clothing. Do not write "quiet ambience" or "night ambience".
2. **Second by second, one foley sound per action** with material: "sneakers on tile with clear footsteps", "noodle cup landing on the counter with a thud".
3. **Dialogue:** "at X seconds she says in Mandarin <how said>, lips matching @Audio1: '...'" (do not repeat the words elsewhere), and positively state "take only the dialogue voice from @Audio1; keep the live ambience, footsteps and action foley fully audible in the gaps between lines."
4. **End with a live-audio sentence**, for example: "Pure live on-set sound only: the film keeps only real continuous ambience, physical-action foley and the characters' dialogue; the picture is clean raw live action."
5. Observed in tests: with "quiet ambience" in the prompt plus a stack of negations, clips had long stretches of near-silence; with a concrete continuous source plus material foley there was no dead silence.
6. **A sound from off-screen: do not say who or what produces it, and preferably the shot has no face.** Write "a very faint voice comes up from under the water", not "a woman's voice"; "muffled gurgling inside the wall" instead of "pipes in the wall". If a voice is attached and only a face is on screen, the model will probably open the mouth; place the line on a close-up with no face. Writing "a mop sound off-frame left" grew a mop head in the lower left.
7. **Water sound:** one platform's official guidance says writing water sounds in the prompt produces noise; write puddles only in the picture, not the sound part (reported, from a community summary of an official guide).

## 5. Dialogue timing

- Per line: one person, one shot, one line; the speaker's face toward the camera; the listener in profile with lips closed; about 1 second after the line. For Chinese, about 3.5 to 4.6 characters per second; check your language and the voice.
- **When you cut away to a listener in the middle of a long line, the model keeps the voice running.** Split the voiceover at that point into two audio clips, and put the reaction in the gap between them.
- **Align audio seconds to cut points.** Before writing, measure the real length of the dry voice file: start second + voice length must be no later than the shot end minus 0.25 s. Lines in some tools start 1 to 2 seconds late; leave at least 1.0 s after the last line of each shot. Do not speak at normal rate during slow motion; time stamps must strictly increase; the action after a line starts no earlier than start + voice length.
- **Do not separate two voice clips with a silent wide shot in the same clip** (shot 1 audio 1, shot 2 silent wide, shot 3 audio 2): the model joins them into one sentence across shots. For a real pause split into two clips, or pad silence into one audio and use a close-up reaction with a clear small movement.
- **Small people in medium-wide, wide or through-window shots need a clearly visible large action** (turn, raise a hand, take something, walk two steps, hand over a cup) plus a slow push or slide. "Standing and talking, chin on hand, lips closed" with a fixed camera gave a still of two paper dolls (almost no frame-to-frame change). If you cannot do it, skip these breath shots and act with close-ups.
- **Prevent sitting down:** for a waist-high counter or railing write "keeps both legs straight standing, chest-up single close-up (the counter is below the frame bottom)". Include the counter only in waist-up medium shots. Do not write a "50mm close-up from head to counter edge"; fitting head and a waist-high desk into a close-up forced people to sit.
- **Actions that go down (pressing an object to the chest, bowing the head):** a close-up follows the hand down and the top of the head leaves the frame. Write "the camera is fixed" and place the target in the lower half ("both hands together a little above the bottom edge, head top to chin in frame"), or use a looser shot size.
- Same-clip dialogue and a hard cut: model-generated timing runs 0.2 to 1 second earlier than the prompt says for cut points and shouts. Time subtitles and edit points from the footage, not from the prompt.
