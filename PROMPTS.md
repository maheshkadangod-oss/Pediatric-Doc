# Image and video prompts

> Update: the site is now for Dr. Roshan Snehith (male). IMG-01, IMG-02 and VID-02 showed a woman doctor and were removed. Don't generate AI images of him. Use real photos of him, or images with no doctor's face (hands, wards, toys).

Save each file in an `assets/` folder next to `index.html`, with the exact filename below. Images now load as .webp (same name, .webp ending). The site swaps the placeholder for your file on its own. No code changes needed.

Works in Google AI Studio (Imagen / Veo), Midjourney, or any image/video tool.

**Style line to paste at the end of every image prompt, so the set looks like one shoot.** This is what makes the site read premium. Skip it and the photos will look like stock.

> Soft natural window light, muted ivory, warm stone and deep navy palette with one small terracotta accent, shot on medium format 80mm lens, shallow depth of field, fine film grain, quiet luxury editorial photography in the style of a premium hospitality magazine, calm and reassuring, generous negative space, no bright primary colours, no text, no logos.

---

## IMG-01 · Hero portrait
`assets/img-01-hero.jpg` · portrait 4:5 · at least 1600 × 2000 px

> A South Indian female paediatric surgeon in her early 40s, wearing navy blue scrubs and a stethoscope, kneeling down to eye level with a 5-year-old child sitting on a clinic bed. The child holds a small plush toy and is smiling slightly. The doctor is mid-conversation, warm and attentive, not posing at the camera. Bright paediatric consultation room, soft blurred background with pastel wall art.

## IMG-02 · About portrait
`assets/img-02-portrait.jpg` · portrait 4:5 · 1600 × 2000 px

> Waist-up portrait of the same South Indian female paediatric surgeon, early 40s, in a crisp white coat over navy scrubs, arms relaxed, a calm half smile, looking into the camera. Plain warm ivory wall behind her, slight window light from the left. Confident, kind, approachable. Clean negative space on the right.

## IMG-03 · Clinic interior
`assets/img-03-clinic.jpg` · square 1:1 · 1200 × 1200 px

> A calm, high-end children's clinic waiting area. Low rounded seating in ivory boucle, a small play corner with natural wooden toys, a single arched alcove in warm stone, one terracotta cushion, large window with soft daylight. Clean, premium, not cluttered. No people.

## IMG-04 · Recovery moment (also the video poster)
`assets/img-04-recovery.jpg` · landscape 16:9 · 1920 × 1080 px

> A parent's hand gently holding a small child's hand on a hospital bed, the child's wrist has a colourful patient band. Soft focus on the hands, a pastel blanket and a teddy bear in the background. Tender, hopeful, quiet. No faces visible.

## IMG-05 · Hands and teddy (feature card)
`assets/img-05-hands.jpg` · landscape 4:3 · 1600 × 1200 px

> Close-up of a surgeon's hands in blue surgical gloves carefully placing a tiny round plaster on a soft brown teddy bear's tummy. Clean white surface, soft side light, coral and cream tones. Symbolic, gentle, a little playful.

---

## Videos

### VID-01 · Hero background loop (optional, for a later version)
`assets/vid-01-loop.mp4` · 16:9 · 6 to 8 seconds · seamless loop · no sound

> Slow cinematic dolly through a bright paediatric ward at morning. Sunlight through tall windows, pastel curtains moving slightly, a nurse walking past in soft focus, a child's drawing pinned to a wall. Calm, warm, gentle motion, no faces in sharp focus. Seamless loop.

### VID-02 · Meet the doctor (the main film)
`assets/vid-02-meet.mp4` · 16:9 · 60 seconds

Shoot this one for real with the doctor. AI video of a real doctor talking will look fake, and parents will notice. Use AI only for the B-roll shots.

**Storyboard**

| Time | Shot | What she says |
|---|---|---|
| 0 to 6s | Close-up, she looks up from a child's drawing and smiles | "The night before surgery, parents usually ask me the same thing." |
| 6 to 18s | Medium shot, seated in the consult room | "Will my child be in pain. Will they be scared. Will I be allowed in." |
| 18 to 34s | B-roll: corridor, toy on a bed, hands holding hands | "Here's what I tell them. You'll stay until they fall asleep. I'll come to you the moment we're done." |
| 34 to 50s | Back to her, direct to camera | "Most children are home the same day or the next. The scar is smaller than you're picturing." |
| 50 to 60s | Wide shot, she walks down the corridor, title card | "If you have questions, bring them. I'd rather answer ten than leave one." |

**B-roll prompt (AI)**

> Slow handheld shot down a bright children's hospital corridor, pastel walls with hand-drawn animal murals, soft daylight, a small wheelchair with a teddy bear in it, shallow depth of field, calm cinematic mood, 24fps.

### VID-03 · "Your child's surgery day" explainer (for Instagram or WhatsApp)
9:16 · 30 seconds · animation

> Soft 2D paper-cut animation in cream, coral, sky blue and mustard. A small child character with a teddy walks through four scenes: a doctor's room with drawings on the wall, a bedtime scene with a storybook, a calm operating room with a friendly masked doctor waving, and home on a sofa with a parent and a blanket. Gentle camera pans between scenes, warm and reassuring, no text.

---

## Two rules for the photos

1. The hero image must sit inside an arch. Keep the doctor's head in the top third, centred, with space above.
2. Use the same person for IMG-01 and IMG-02. In AI tools, generate IMG-01 first, then upload it as a reference for IMG-02.

---

## Scroll effects

### Already built into `index.html` (no work needed)

| Where | What happens as you scroll |
|---|---|
| Whole page | Smooth, weighted scrolling on desktop (Lenis). Phones keep normal scroll. |
| Opening | Short loader draws a ring, then slides up. Hero headline rises in line by line. |
| Top menu | Hides when you scroll down, comes back when you scroll up. |
| Every heading | Lines slide up from behind a mask as they enter the screen. |
| Every photo | Starts slightly zoomed in, settles to normal size as it appears. |
| Philosophy paragraph | Words light up one by one as you scroll through it. |
| Numbers | Count up from zero when they come into view. |
| Surgery day section | Steps highlight one at a time, a progress bar fills along the top. |
| Right edge | A dotted "stitch" line draws down the page as you read. |
| Buttons (mouse only) | Pull slightly towards the cursor. |

Anyone with "reduce motion" switched on in their phone or computer settings gets a still version. Keep it that way. Some parents reading this site are anxious, and motion can make that worse.

### Three upgrades worth adding later

Paste each one into Claude Code with the site open. Do them one at a time and check the result before the next.

**1. Hero photo drifts inside the arch**

> In index.html, make the hero image inside the arch move up slightly slower than the page as I scroll, a gentle parallax of about 60px over the first screen. Desktop only, off when prefers-reduced-motion is set. Don't add a new library.

**2. Ward video plays with the scroll** (needs VID-01)

> In index.html, add a full-width section after the philosophy paragraph that stays pinned for about one and a half screens of scrolling. Inside it, play assets/vid-01-loop.mp4 so the video's frames move forward and back with the scroll, like scrubbing. Fade in one line of text over it: "The ward is quiet by 9 pm. I still check in." Use the existing image slot placeholder if the video file is missing. Desktop only, phones get the poster image.

**3. Treatments slide sideways**

> In index.html, turn the "What I treat" list into a horizontal row of cards that slides left as I scroll down, while the section stays pinned. Each card uses one image slot. Phones keep the normal vertical list.

### What not to add

Spinning 3D objects, cursor trails, sound, or anything that hides the phone number. A parent at 11 pm with a child in pain wants the number and the hospital name in two seconds. Every effect has to pass that test.
