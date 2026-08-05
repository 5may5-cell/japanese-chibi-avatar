---
name: japanese-chibi-avatar
description: Create strict-template Japanese minimalist chibi portraits and expression stickers from user-uploaded photos. Use when a user asks to turn a selfie, portrait, or character photo into a Japanese small-person avatar, Japanese chibi avatar, cute flat sleepy avatar, or a matching emoji sticker / meme pack. The required output is the template base in assets/avatar-style-reference.jpg with only hairstyle, clothing, and accessories changed from the user's uploaded image; mouth, eyes, nose, face, blush, ears, body shape, pose, and expression must not change.
---

# Japanese Chibi Avatar

## Overview

Use this skill to convert a user's portrait into the exact template family shown in `assets/avatar-style-reference.jpg`, then extend the same character into a sticker expression similar to `assets/sticker-template.jpg` only when requested. Treat the reference template as the immutable base for face, mouth, eyes, nose, blush, ears, body, pose, and expression. Treat the user's photo as the source only for hair, accessories, and clothing.

## Reference Priority

Use references in this order:

1. `assets/avatar-style-reference.jpg`: mandatory immutable master template for avatar face layout, eye shape, mouth shape, nose, blush, ears, body shape, pose, flat drawing language, and white-background composition.
2. User uploaded portrait: mandatory source for hairstyle, hair color, glasses/accessories, clothing category, collar, tie, uniform, pajama, hoodie, colors, and visible simple patterns.
3. `assets/sticker-template.jpg`: mandatory master template for expression/sticker extensions.
4. `assets/base-template.jpg`: secondary guide for bare face proportions, blush, nose, mouth, and blank stare.
5. `references/style-spec.md`: reusable prompt blocks and QA rules.

If current chat images include newer template references, follow the user-provided template over bundled assets.

## Hard Template Lock

The avatar must look like one tile from `avatar-style-reference.jpg`, not like a generic cute portrait. The task is template customization, not full portrait reinterpretation.

Only these elements may change from the template:

- Hairstyle and hair color from the uploaded photo.
- Clothing category, color, collar, pattern, and visible clothing details from the uploaded photo.
- Accessories from the uploaded photo, such as glasses, hat, earrings, headband.

Everything else must remain template-locked: face outline, eye shape, eye position, under-eye marks, nose shape, mouth shape, mouth position, blush shape, ear shape, body shape, shoulder width, posture, and blank sleepy expression.

Keep these template constants:

- Composition: centered bust avatar, cropped around head and upper torso, white background, no scene, no hands, no arms, no gesture.
- Head: large round or softly oval face, wide cheeks, tiny neck, small narrow simple torso.
- Body: strictly copy the template body shape. Use a short narrow trapezoid or tiny pajama torso below the head. Shoulders must be much narrower than the head, about 45-60% of head width. No broad shoulders, no full chest, no visible arms, no hand near face.
- Eyes: black, flat, half-lidded sleepy marks. No round pupils, no iris, no eye highlight, no glossy anime eyes.
- Eye bags: soft gray-brown oval strokes under both eyes.
- Nose: tiny red or muted pink triangle.
- Mouth: immutable template mouth only. Use the same small muted red short flat line or slight downturned dash shown in the template. Do not make it a smile, open mouth, oval, long curve, thick lip, or different expression.
- Blush: large soft pink airbrushed cheeks, stronger than normal avatar blush.
- Eyebrows: short thick brown strokes, simple and slightly arched.
- Ears: simple peach side ovals, low detail.
- Line and texture: low-detail hand drawing, slightly imperfect flat fill, soft edges. Avoid polished watercolor portrait rendering.

Keep these photo-derived variables:

- Hair: follow the user's uploaded photo for hairstyle, length, parting, bangs, spikes, curls, volume, tied/loose state, and hair color. Translate it into the template's flat broad shapes with very few strands.
- Clothing: follow the user's uploaded photo for clothing category and visible cues, including pajamas, hoodies, T-shirts, shirts, suits, ties, uniforms, collars, accessories, colors, and simple patterns. Apply those cues onto the fixed narrow template torso; do not change the template body width or add arms/hands.
- Accessories: preserve visible glasses, headbands, earrings, hats, and similar items as simplified flat shapes.

Do not copy realistic face proportions or facial expression. The template owns the entire face and body; the photo owns only hair/clothing/accessory cues.

## Workflow

Mode boundary:

- Avatar mode: only hair, clothing, and accessories may change. Do not use sticker expressions. Do not change mouth, eyes, eyebrows, pose, or expression.
- Sticker mode: only when the user explicitly asks for a sticker, emoji, meme, or expression pack may facial expression change according to `assets/sticker-template.jpg`.

1. Identify the input portrait.
   - If no portrait is provided, ask for one.
   - If multiple people appear, ask which person to convert unless obvious.
   - Ignore source background, lighting, exact face geometry, and private details.

2. Extract only template-compatible traits.
   - Hair: color, length, bangs/parting, tied or loose, spikes/curls/volume if present, then flatten into the template silhouette.
   - Accessories: glasses, headband, earrings, hat; simplify into 1-3 flat shapes.
   - Clothing: preserve the user's clothing type and visible cues, then reduce them into simple low-detail shapes.
   - Face: use the template face exactly, including mouth. Do not use the source photo's expression. Use source only for broad skin tone range if needed.

3. Generate the avatar with strict reference transfer.
   - Use `assets/avatar-style-reference.jpg` as the primary style reference.
   - Use the user's photo for hair, accessories, and clothing.
   - Keep the avatar as a neutral bust only. Do not add hands, arms, fingers, props, or expressive gestures.
   - Keep shoulders narrow and template-like; do not widen the torso to match the uploaded photo.
   - Say explicitly in the prompt that the output should resemble a tile from the reference grid.
   - Generate a single character unless the user asks for a grid.

4. Generate the sticker/meme extension.
   - Use the accepted avatar as the character anchor when available.
   - Use `assets/sticker-template.jpg` for expression layout.
   - Enter this mode only if the user explicitly asks for a sticker, emoji, meme, or expression pack.
   - Match the sticker reference style: sparse body, oversized round face, minimal expression marks, white background.
   - Do not add hand/arm gestures unless the user explicitly requests a gesture-based sticker. For default stickers, change only facial expression and small expression marks.
   - Default to one sticker expression if no count is specified. For a pack, use 3x3 grid.

5. QA before returning.
   - Reject and regenerate if the result has a changed mouth, smile, open mouth, oval mouth, visible teeth, changed expression, hands, arms, fingers, a hand touching the mouth/face, broad shoulders, full upper body, shiny anime eyes, visible pupils, complex shading, heavy watercolor, a background scene, or a face/body shape that does not match the template.
   - Reject and regenerate if hairstyle, accessories, or clothing ignore the user's photo.
   - Reject and regenerate if user-derived hair or clothing is rendered realistically instead of being simplified into the template.

## Avatar Prompt Template

Adapt this prompt and keep the hard constraints:

```text
Use the uploaded portrait to extract only hairstyle, hair color, accessories, clothing type, clothing color, and visible clothing details. Keep the avatar-style-reference base unchanged for everything else. Redraw the person as strict template customization: one tile from the provided avatar-style-reference grid with only hair, clothing, and accessories replaced. Centered neutral bust on pure white background. No hands, no arms, no fingers, no gesture, no props. Large round soft face, wide cheeks, tiny neck, fixed narrow template torso with shoulders only 45-60% of head width. Keep the same template eyes: black flat half-lidded sleepy marks with no pupils, no iris, no highlights. Keep the same gray-brown under-eye ovals. Keep the same tiny muted red triangular nose. Keep the same template mouth exactly: small muted red short flat line or slight downturned dash, not smiling, not open, not oval, not a curve, not changed. Keep the same short thick brown eyebrows, large soft pink airbrushed blush, ears, head proportions, and blank sleepy expression. Hair must follow the user's photo, including spikes/curls/parting/length when present, but be simplified into flat broad template shapes with very few strands. Clothing must follow the user's photo, preserving visible category cues such as hoodie, pajama, T-shirt, suit, tie, collar, uniform, or pattern, but apply them only onto the fixed narrow low-detail template torso. Very low detail, flat digital hand drawing, slightly imperfect fills, soft edge, no background, no anime polish, no watercolor portrait.
```

## Sticker Prompt Template

Adapt this prompt for a single expression:

```text
Create a matching Japanese small-person expression sticker using the same character from the strict avatar template. It must look like the sticker-template reference: oversized round head, tiny narrow torso, pure white background, flat low-detail hand-drawn shapes, soft pink blush, tiny triangular nose, minimal black eyes, simple mouth, sparse expression marks. Expression: [blank stare / happy / angry / sweating panic / thinking / sparkle smug / crying laugh / annoyed]. Keep the same photo-derived flat hair silhouette, accessories, and clothing cues. Default to no hands, no arms, no fingers, no hand-to-face pose. Only add a hand or arm if the user explicitly requests that gesture. No pupils, no eye highlights, no detailed realistic hair, no realistic pose, no complex shading, no background objects.
```

## Full Sticker Pack Template

Use when the user asks for a pack/grid:

```text
Create a 3x3 white-background sticker sheet in the same Japanese small-person template style. All nine stickers use the same character identity from the avatar: same photo-derived flat hair silhouette, accessories, blush, tiny triangular nose, and clothing cues. Each sticker has one simple facial expression: happy, angry, sweating panic, blank stare, thinking, sparkle smug, crying laugh, annoyed, and embarrassed. Use oversized round heads, tiny narrow bodies, sparse marks, flat fills, soft pink cheeks, no pupils, no eye highlights, no hands or arms unless explicitly requested, no detailed background, no polished anime rendering.
```

## Negative Prompt

```text
generic chibi, Korean webtoon, polished anime avatar, changed mouth, smiling mouth, open mouth, oval mouth, curved smile, teeth, changed expression, glossy eyes, round pupils, iris, eye highlights, cute sparkling eyes, invented hairstyle not from the photo, invented clothing not from the photo, hand, hands, arms, fingers, hand touching mouth, shushing gesture, broad shoulders, wide torso, full upper body, detailed hair strands, realistic haircut rendering, over-detailed shirt folds, watercolor portrait, high-detail face, realistic anatomy, narrow face, pointed chin, dramatic lighting, cast shadow, textured background, scene background, 3D render, oil paint, thick painterly shading, exact photoreal likeness, watermark, text
```
