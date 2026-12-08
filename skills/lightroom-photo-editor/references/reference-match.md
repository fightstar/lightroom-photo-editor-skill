# Reference Match

Match the visual style of a user-provided reference on the target photo(s).

## Inputs
- Default reference: an attached image explicitly supplied as the style reference. Inspect it using the available conversation image input. It is not a target. If multiple references are provided and the user hasn't specified their roles, use a clearly specified combination or ask which one governs.
- Optional: a uniquely identified Lightroom reference photo explicitly supplied by the user. Resolve it read-only via available MCP lookup/metadata and preview. Exclude its ID from targets even if selected. If it is ambiguous, ask for its exact identity. If it is the only selected target, ask for a different target.
- Never infer exact Develop slider values from a JPEG or screenshot. A rendered reference shows appearance, not its unique edit recipe. If the Lightroom reference exposes actual Develop settings, use them as a read-only clue to the style, not a blind copy.

## Analyze before editing
- Identify luminance distribution, midtones, highlight roll-off, black point, contrast, tone curve character, apparent white balance and color palette, HSL relationships, saturation/vibrance, color grading, texture, clarity, haze, grain and vignette if visible.
- For portraits assess skin color, subject/background brightness and local lighting character. For landscapes consider the scene's tonal layers, greenery, sky and water.
- Determine what can transfer to the target, what needs adaptation due to different light, camera, composition, or subject. Keep geometry, identity and content of target unchanged. Do not hallucinate source settings or lighting information.

## Apply
- Use the reference as the artistic priority, adapting actual Develop values to initial target previews. Apply Exposure, tonal settings, Tone Curve, White Balance, HSL/Color Mixer, Vibrance, Saturation, Color Grading and appropriate texture, clarity, dehaze, grain, vignette and detail only when supported and relevant to the reference.
- Use local masks wherever needed to recreate the light distribution (particularly underexposed main subjects, faces, bright backgrounds, sky, snow or water). Follow the shared mandatory mask and batch policy. Match the intent rather than copying the position of reference masks.
- For a series, use the same reference for each compatible group; one individually edited anchor per group and synchronization of compatible global values. Adapt to the group's initial conditions and masks. Do not apply a different preset/style simply because the content differs; do not promise an exact pixel match across different scenes.
- Do not use `match_photo_style` as a mandatory shortcut: an external image may not be a catalog photo, and the tool's constraints may not fit the requested adjustments. Use normal supported Develop and mask tools. No snapshots or virtual copies are required by this workflow.
- After writing, finish with the factual report in SKILL.md. Mention which style elements were targeted and any actual technical limitations. No post-edit comparison or aesthetic evaluation; the user decides whether the match is satisfactory.
