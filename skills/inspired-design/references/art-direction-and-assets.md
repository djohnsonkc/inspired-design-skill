# Art direction and assets

How to make imagery, illustration, video and 3D carry one visual idea, and how to source and ship them honestly. Use it to diagnose and find alternatives, not as treatments to copy. Under Strict or Controlled extension, `system-fidelity.md` decides what may be applied, and the product's imagery guidelines come first.

A surface without imagery is a valid answer when type, color and composition carry the idea.

## One visual idea
- **Purpose:** let imagery, type, color and motion state the same concept.
- **Helps:** any surface where imagery carries meaning or identity.
- **Hurts:** images chosen one at a time, each fine alone, together saying nothing; a treatment unrelated to the concept.
- **Alternatives:** imagery as protagonist with type in support; type as protagonist with imagery as evidence; no imagery at all.
- **Execution:** name the idea in one line, then derive subject, crop, light, color treatment and motion from it. Apply one consistent treatment (grade, framing, edges, texture) so images read as a set.
- **Verify:** view every image side by side at thumbnail size; they should read as one family that belongs to this subject.

## Sequencing and pacing
- **Purpose:** order images so a page builds instead of repeating.
- **Helps:** long pages, stories, galleries, product narratives.
- **Hurts:** one size and crop throughout; a peak in every section.
- **Alternatives:** a steady sequence with matching crop and scale for comparison; a punctuated sequence for story, such as a wide establishing image, close details, then a pause.
- **Execution:** change scale and crop where the content changes; let one image lead each stretch.
- **Verify:** zoom out on the full-length render; the sequence should have a shape.

## Cropping and scale
- **Purpose:** decide what each image says through how much of the subject it shows. Depth and overlap are covered in `composition.md`.
- **Helps:** detail and emotion through tight crops; context through wide ones; importance through scale contrast between images.
- **Hurts:** one crop shrunk to every width until the subject is lost; crops that cut through faces or the product's defining feature.
- **Alternatives:** a single crop that survives every width; art-directed crops per width.
- **Execution:** crop to the subject's story, then check each width keeps the focal point.
- **Verify:** compare narrow, medium and wide renders; the subject is clear in each.

## Type with imagery
- **Purpose:** pair type and image so they share one voice.
- **Helps:** heroes, editorial spreads, product stories.
- **Hurts:** type whose personality fights the image; text over busy areas; text beside a picture when the brief warrants a scene.
- **Alternatives:** text beside the image in its own space; text over a quiet area; type and image composed as one scene, with type behind, around or interlocking with the subject, when the brief warrants it.
- **Execution:** text over imagery stays legible in every crop and theme. Choose or crop images with quiet areas, or add a scrim or surface, and measure contrast against the busiest part behind the text. Keep it real text.
- **Verify:** measure contrast at every width and theme, and with the image still loading or failed.

## Sourcing (requirement)

In this order:
1. Supplied assets.
2. What you can create well: vector illustration, styled shapes and gradients, procedural or generative graphics, 3D built in code (Web: SVG, CSS, canvas or WebGL). Choose these when the concept suits a made image, not as a substitute for photography.
3. Openly licensed assets, with each one's source, author and license recorded in the hand-off or a credits file.

Never imply that real products, brands or people belong to a fictional one. Never stand in for photography with weak illustration. When the brief needs photography and none is available, say so, and use clearly labeled art-directed placeholders that describe subject, crop and light at the final aspect ratio, so real assets drop in without layout changes.

Captions, credits and other facts about assets (dates, names, places, attributions, specifications) come from supplied sources. When written from memory, mark them unverified in the hand-off or leave them out; never present them as checked.

## Media craft
- Serve sizes that fit each layout and pixel density, in modern formats with a fallback (Web: `srcset` and `sizes`; `picture` for art-directed crops).
- Set dimensions or aspect ratio so nothing shifts on load.
- Prioritize the largest image above the fold and never lazy-load it (Web: `fetchpriority="high"`); lazy-load the rest.
- Video is muted when it plays on its own, has a poster and a visible pause control, and never autoplays sound. Respect reduced motion and data-saving preferences. Speech gets captions.
- Meaningful images get alt text that says what they contribute; decorative images get empty alt (Web: `alt=""`).
- **Verify:** load on a throttled profile; check layout shift, the poster before video plays, and the accessibility tree for every image.
