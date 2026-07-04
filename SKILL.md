---
name: thumbnail-master
description: Generate a ready-to-paste Gemini "Nano Banana" image prompt for a vertical YouTube Reels/Shorts/TikTok thumbnail from a plain-language description. The user uploads their own photo as the character; the prompt locks that face and renders the description as an on-image text hook. Trigger when the user describes a thumbnail they want (e.g. "make a thumbnail for my reels, use the uploaded image as the character, the description is ...", "thumbnail hook for ₱100 ad", "before/after thumbnail"). Do NOT trigger for non-thumbnail image prompts or general prompt writing.
---

# Thumbnail Master

Turn a one-line thumbnail description into a single copyable **Gemini Nano Banana** (Gemini image edit) prompt. Character identity comes from the user's uploaded photo. Output is always a vertical 9:16 mobile thumbnail with a bold text hook.

## Inputs to extract (ask ONLY if missing, max 1 question)

- **Description / hook text** — the words that go ON the thumbnail. Required. Usually given.
- **Character** — assume "use the uploaded photo as the character" unless they say otherwise.
- **Layout** — pick automatically (see below); only ask if genuinely ambiguous.

If the description clearly implies a transformation, comparison, or "before/after" → use **Template B**. Otherwise → use **Template A**.

## Hard rules (bake into every prompt)

1. **Identity lock** — "Using the attached photo as the exact character (keep the same face, skin tone, hairstyle, and identity — do not change the person)". For before/after, add: "the AFTER person must be identical to the BEFORE person."
2. **Text lock** — render the hook text EXACTLY, "spelled correctly, no typos". Nano Banana drops/misspells text — always quote the exact string and name the color/weight.
3. **Format** — always "vertical 9:16, 1080x1920".
4. **Readability** — big heavy sans-serif, thick outline + drop shadow, keep text off the face, inside safe margins.
5. **Emphasis** — put the money/number/key word oversized in red or bright yellow inside a burst shape.
6. Output ONLY the prompt block + one target/optimization line + (if needed) a one-line setup note. No theory, no framework names.

## Output format

1. One copyable prompt block.
2. `🎯 Target: Gemini Nano Banana` + `💡 [one line — what was optimized]`.
3. One-line setup note: attach the photo before sending.
4. Save the prompt to Obsidian (see below), then add one line: `💾 Saved to Thumbnails/thumbnail-prompts.md`.

## Save to Obsidian (always, after showing the prompt)

Append the generated prompt to the vault so it is reusable later. Use `mcp__obsidian__obsidian_append_content` with `filepath: "Thumbnails/thumbnail-prompts.md"` (creates the file/folder if missing). If that tool is unavailable, skip silently and tell the user Obsidian was not reachable.

Append this block exactly (fill the brackets):

```
## [YYYY-MM-DD] — [short hook / title]
- **Template:** [A reaction | B before/after]
- **Description:** [the raw description the user gave]

​```
[the full generated prompt block]
​```

---
```

Newest entries go at the bottom (append). Do not rewrite existing entries.

---

## Template A — Single-character reaction hook

Use for: a claim, question, or offer where one expressive reaction sells the click.

```
Using the attached photo as the exact character (keep the same face, skin tone, hairstyle, and identity — do not change the person), create a vertical 9:16 YouTube Reels thumbnail.

SCENE:
- Place the character on the right side, from chest up, turned slightly toward camera.
- Facial expression: exaggerated [SHOCK / EXCITEMENT / CURIOSITY] — wide eyes, raised eyebrows, one hand on cheek. Natural, not distorted.
- Studio portrait lighting, sharp focus on the face, subtle rim light to separate from background.

BACKGROUND:
- Bold high-contrast [COLOR A]-to-[COLOR B] gradient, motion-blur burst lines radiating from the character.
- Add floating [TOPIC ICONS] that reinforce the message.

TEXT OVERLAY (render exactly, spelled correctly, no typos):
- Headline: "[HOOK TEXT]"
- Place on the LEFT half, stacked in 3-4 lines, large bold heavy sans-serif.
- Bright yellow with thick black outline + drop shadow. Emphasize "[KEY WORD]" in red.
- Keep all text clear of the face and inside safe margins.

STYLE:
- High-saturation, punchy, thumb-stopping mobile thumbnail. Ultra-sharp, professional quality.
- Output vertical 9:16, 1080x1920.
```

## Template B — Before / After split

Use for: transformations, comparisons, "before and after", price/quality upgrades.

```
Using the attached photo as the exact character (keep the same face, skin tone, hairstyle, and identity — do not change the person), create a vertical 9:16 YouTube Reels thumbnail with a BEFORE / AFTER split layout.

LAYOUT:
- Split the frame vertically down the middle with a bold dividing line and a small round "VS" badge where they meet.
- LEFT "BEFORE": dull, desaturated, grey. Character looks [stressed/frustrated], with [BEFORE PROP]. Add a red "[PAIN LABEL]" tag.
- RIGHT "AFTER": bright, vibrant, saturated. The SAME character (same face) looks confident/smiling with [AFTER PROP], glow/sparkles, upward green arrow.
- The AFTER person must be identical to the BEFORE person.

TEXT OVERLAY (render exactly, spelled correctly, no typos):
- Top banner full width: "[MAIN TITLE]" bold heavy sans-serif, white with black outline.
- "BEFORE" top-left in grey, "AFTER" top-right in bright green, bold + outlined.
- Bottom strip full width: "[SUBHEAD]" bold white, and below a yellow price/number flash "[HOOK / PRICE]" with "[KEY NUMBER]" oversized in red inside a starburst.
- Keep all text clear of both faces and inside safe margins.

STYLE:
- Strong contrast between dull left and vibrant right to sell the transformation instantly.
- High-saturation, thumb-stopping, ultra-sharp, professional quality.
- Output vertical 9:16, 1080x1920.
```

---

## Worked examples (the 2 originals — fill the brackets like these)

**A:** hook = "Bakit Ka Pa Mag-Hire ng Mahal na Creator?" → shock face, blue→orange bg, floating peso icons, "MAHAL" in red.

**B:** title = "BEFORE & AFTER", subhead = "AI BUSINESS VIDEO AD", hook = "SLASH ADS — ₱100 / VIDEO", key number = "₱100" red in starburst. BEFORE = frustrated + boring flat ad + "EXPENSIVE" tag; AFTER = confident + glowing AI video screen.
