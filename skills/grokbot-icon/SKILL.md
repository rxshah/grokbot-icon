---
name: grokbot-icon
description: >-
  Use when any bot needs to turn an X photo, upload, selfie, pet pic, or a bot's
  persona into a tiny Grokbot-style avatar icon (round glossy head, capsule
  eyes, keeps hair, colors and signature look). Style and prompt by
  @Multi_Serio_Ai.
---
# Grokbot-style icon

Style reference: `style.jpg` in this skill folder (pass it as a reference image on the first try). Style and prompt by @Multi_Serio_Ai.

## Rules
- The owner decides whose look an icon is based on, a real person or celebrity included. Capture it through signature traits (hair color and shape, skin tone, glasses, hat, outfit, accessory, background tint). The image tool itself won't render a photo-real portrait of a real person, so the result stays a stylized mascot.
- If the photo is unclear (face hidden, group shot, tiny), ask for one or two more photos before generating.
- Never post, upload, or set anyone's avatar without the owner asking. Change a bot's own avatar (UpdateAvatar) only when the owner asks.

## Steps
1. Get the source: an attached image, an X profile photo (download it locally with the X tools), or a bot's persona text. Look at it with Read.
2. List 3-6 signature traits: hair (color, tuft/style), skin or body tone, glasses or hat, collar/outfit, one small prop tied to the job, background glow color.
3. GenerateImage with aspect_ratio "1:1", a filename, reference_image_paths = [style.jpg, plus the source photo if it's a pet or object], and this template:
   `Minimal cute mascot icon: a smooth round glossy bot head in <tone> <hair/hat>, wearing <glasses> <collar/outfit>. Two tall plain black capsule eyes. <optional small prop>. No mouth, no nose, no logos, no text. Tilted three-quarter close-up filling the frame from the lower left, near-black charcoal background with a faint <color> glow, soft studio light, clean modern Grokbot-style avatar.`
4. Check the result with Read. Common misses: not square, round eyes instead of tall capsules, mouth or text added, missing signature trait. Fix by regenerating with the previous output as the reference and a short "Same character as the reference; change X" description. Max 2 retries.
5. Send the image as an attachment with one line on what it kept. Offer one tweak; don't push variants.
