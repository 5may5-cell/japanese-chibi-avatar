# Style Specification

## Visual Goal

Create a cute Japanese minimalist chibi avatar from a user's photo and, when requested, a matching expression sticker. The output should resemble the strict flat white-background template sheet, not a realistic portrait or generic polished Q-version illustration. Default avatars must have no hands, no arms, no gesture, and a narrow template torso. Only hair, clothing, and accessories may change from the template.

## Global Parameters

- Line definition: 28/100
- Volume modeling: 32/100
- Realism: 12/100
- Stylized exaggeration: 82/100
- Edge hardness: 42/100
- Saturation: 52/100
- Contrast: 48/100
- Warmth: 62/100
- Character structure realism: 10/100
- Material detail density: 18/100
- 2D hand-drawn tendency: 88/100
- Photoreal tendency: 2/100
- 3D/CG tendency: 8/100
- NPR tendency: 92/100
- Texture grain: 10/100

## Identity Simplification

Translate the user's photo into broad avatar cues:

- Hair: shape, parting, bangs, color, length, spikes, curls, volume, tied or loose; preserve the photo cue and flatten it into broad template shapes.
- Face: do not derive face shape from the photo; keep the template face.
- Eyes: keep the template half-lidded eyes exactly.
- Nose: keep the template tiny triangle exactly.
- Mouth: keep the template mouth exactly; use the small muted red short flat/downturned dash only. Do not smile, open the mouth, curve it upward, thicken it, or change expression.
- Accessories: simplified glasses, headbands, earrings, hats.
- Clothing: preserve the visible photo category, including pajamas, hoodies, T-shirts, shirts, suits, ties, uniforms, collars, colors, and simple motifs; simplify onto the fixed narrow low-detail template torso.

Do not copy exact facial geometry, exact likeness, scars, private background details, logos, watermarks, or text from the source photo.

## Avatar Prompt Block

```text
Strict Japanese small-person avatar that looks like one tile from the avatar-style-reference grid, centered neutral bust portrait, clean white background, no hands, no arms, no gesture, no props, round soft face, tiny neck, narrow simple torso with shoulders about 45-60% of head width. Keep the template face unchanged: same half-lidded flat black eyes with no pupils or highlights, same gray-brown under-eye ovals, same tiny triangular nose, same small muted red short flat/downturned mouth, same blush, same ears, same blank sleepy expression. Use the uploaded photo only for hairstyle, hair color, accessories, and clothing category. Flatten those photo-derived cues into low-detail broad shapes. Flat 2D hand-drawn digital illustration, childlike doodle feeling, low-detail facial features, clear character-background separation, front-facing even soft light, no strong shadows.
```

## Sticker Prompt Block

```text
Matching Japanese minimalist chibi sticker based on the same avatar character, same photo-derived hairstyle, accessory cues, and clothing cues, white background, cute exaggerated facial expression, minimal linework, soft blush gradient, flat 2D hand-drawn style, low detail, front-facing soft light. Default to no hands or arms unless the user explicitly requests a gesture.
```

## Common Sticker Variations

Use these variations only for explicit sticker / emoji / meme-pack requests. Do not apply them to the normal avatar output; the normal avatar must keep the template mouth and blank sleepy expression unchanged.

- Happy: closed crescent eyes, small smile, soft blush.
- Angry: furrowed brows, wide complaining mouth, small stress mark.
- Panic: drooping brows, sweat drops, blue forehead tint.
- Blank stare: half-lidded eyes, flat mouth.
- Thinking: puckered mouth and small brow marks; no hand unless explicitly requested.
- Sparkle smug: wink or squint, tiny sparkle near face.
- Crying laugh: crescent eyes, open smiling mouth, single tear.
- Annoyed: side-eye, small frown, brow marks; no crossed arms unless explicitly requested.

## Negative Prompt Block

```text
photorealistic portrait, realistic human proportions, detailed skin pores, exact face reconstruction, changed mouth, smile, open mouth, oval mouth, upward mouth curve, changed expression, high-detail anatomy, broad shoulders, wide torso, hands, arms, fingers, hand-to-face gesture, complex background, heavy shadows, cinematic lighting, oil painting, glossy 3D, realistic hair strands, invented hairstyle not from the photo, invented clothing not from the photo, cluttered props, text, watermark, logo, harsh anime cel shading
```
