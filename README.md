# Frozen Koi Pond

**[Play in your browser](https://lalitshahi.github.io/frozen-koi-pond/)**

This is an original scene in the Painted World style of [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2137226519349281210): a frosted Japanese garden pond where a swipe reveals koi swimming in clear water.

Built with **Claude Opus 5.6** as a single self-contained WebGL2 page. Requires a browser with WebGL2 support.

## How to interact

Click and drag your mouse, or drag a finger on a touchscreen, across the frozen pond to melt the frost and reveal the koi. Release to let the frost form again.

If you don't interact, the page plays a looping 20-second demonstration. Sound starts only after your first interaction. Reload the page to return to the demonstration.

You can also download `index.html` and open it directly in Chrome. Add `?demo=1` to the URL to play the demonstration.

## Credits

The Painted World style prompt and concept come from [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2137226519349281210).

## Prompts

### Initial prompt

~~~~text
Create a **Painted World**: a small patch of a living place, painted in real 3D brushstrokes on bare cream paper. One hand gesture changes it, and the change is the wonder.

## YOUR SCENE

- **Place:** a quiet Japanese garden pond glazed with pale winter frost in crisp morning sunlight, ringed by flat mossy stepping stones, weathered grey-violet garden rocks, dry pale winter reeds, and a crooked dark pine branch overhanging one corner on bare cream paper.
- **Gesture:** drag a fingertip in one slow, graceful sweeping arc across the frosted ice surface of the pond.
- **Reveal:** where the fingertip passes, the milky pale-blue frost melts and parts cleanly into deep, clear dark-jade water with drifting sunlit ripples, revealing submerged warm river pebbles and three luminous vermilion-orange and white koi gliding calmly beneath the surface (with one larger hero koi turning smoothly into the sunlit opening).
- **Return:** when the hand lets go, after holding the clear pond long enough to watch the koi glide, cool blue-violet frost feathers back inward from the stone banks across the ripples, the koi slip quietly into the deeper shaded water, and the pond settles back into its calm winter glaze.

## THE LOOK

**Paint, not a filter**
- Build the picture from hundreds of thousands of separate brushstrokes laid on 3D forms. Never render a normal scene and put a paint effect over it.
- Each stroke is one flat, mixed colour, chosen at its middle from the light, the shadow and the material there. No gradients inside a stroke.
- Strokes follow the form: down a wall, along a trunk, with the flow of water, the way grass leans.
- Strokes stay fixed to their surface as it moves. They never swim, flicker or pop. They fade in and out.
- Put a solid underpainting beneath them in the same colours, so no dark gaps show.
- Use broad strokes for big calm areas and small ones only where the eye should rest. Show fine bristle marks and slightly raised paint that catches the light.

**Paper and edge**
- The background is empty warm cream paper, about #F1EADB, with a faint grain. No sky, no backdrop, no frame.
- The scene is one island of paint, filling about 90% of the width.
- Its edge is ragged, made by the ends of real strokes. Never a clean cut, a soft blur or a vignette.
- Tall things, such as a tree trunk, dissolve into loose strokes before they reach the edge of the picture.

**Light**
- One clear sun direction. Light does most of the storytelling.
- Split every surface into two families: warm, clean light and cool, coloured shade (blue, violet or blue-green).
- Shadows are long and soft-edged, and they describe the ground they fall on. Shade is never black or grey.
- Avoid the default orange sunset, glow, lens effects and floating dust.

**Colour**
- Natural colours, just lively enough to feel alive. Not dull, not vibrant, never neon.
- If the picture looks flat, lift the muted colours a little and leave the strong ones alone. Never tint the paper.
- Vary the hue inside each mass. Lit grass leans yellow-green, shaded grass leans blue-green.
- Hold greens and oranges back, because they turn garish first.
- Keep a few small accents, such as some flowers or one red cloth, and place each one on purpose.

**Composition**
- Look down at the scene from a raised, fixed camera, as if at a small world on a table, but never like a toy or a plastic model.
- One clear hero. Everything else supports it.
- Make it full, with a foreground, a middle, a background and small things to find on a second look.
- Leave large quiet areas beside the detailed ones. If in doubt, take something away.
- It must read in one second, even at thumbnail size.

**Shapes**
- Give every main form a silhouette you chose. No potato rocks, plain boxes, perfect circles or repeated copies.
- Rock has flat faces, straight layers and deep shaded cracks. Holes look dug and worn. Walls are uneven.
- Plants grow as one big mass with a few stragglers, in mixed heights, leans and ages. No equal tufts, no even scatter.
- Animals are real, calm and well observed. No cartoon faces, mascots or jokes.

## THE MOVEMENT

- One gesture, shown by a small, soft, pale circle where the fingertip touches.
- The hand moves the world, and the material answers with its own weight: turf folds, snow crumbles, stems bend from the foot, water finds its bed.
- The reveal arrives in stages, never all at once. For example: bare ground, then grass, then flowers.
- On release, the world returns by itself for a natural reason, then settles with a small follow-through.
- Everything flows. No sudden starts, dead stops, choppy steps or rushing.
- Something is always gently alive: breathing, a breeze, drifting shade, moving water.
- Hold the reveal long enough to enjoy it.

## THE SOUND

- Only quiet, close, natural sounds that belong to the scene and follow what happens in it. No music.
- Let the sound change with the reveal, as when the birds go quiet once the ground opens.

## WHAT TO MAKE (HEADLESS BUILD INSTRUCTIONS)

Build the complete, self-contained **playable offline HTML page** as `index.html` in the current directory, using pure **WebGL2** (no external CDN scripts, no stock images, no downloaded models, no build step required — just a single `index.html` that opens directly in Chrome).

Requirements for `index.html`:
1. **Canvas & framing**: Square 1:1 composition centered cleanly on the warm cream paper background (`#F1EADB`) with faint paper grain, filling ~88-90% of the 1080x1080 frame with ragged dry-brush stroke ends dissolving naturally onto the cream paper (no circular mask, no vignette, no UI chrome, no buttons, no text overlays, no HUD).
2. **Real 3D brushstrokes in WebGL2 (gallery-grade gouache/oil craft)**:
   - Render 150,000-250,000+ instanced 3D brushstrokes laid on true 3D forms: uneven flat-faced mossy stepping stones, layered weathered garden rocks with deep shaded cracks, crooked overhanging pine bough with clusters of needles, dry winter reeds with mixed heights/leans, submerged pebble bed, frosted ice crust, rippling clear jade water, and real, calm, well-observed koi (built from true tapering fish bodies with gentle S-wave swimming motion and flowing pectoral/tail fins — never cartoon faces or flat ovals!).
   - Include a solid underpainting beneath the strokes in matching warm-lit / cool-shaded colours so zero dark gaps show.
   - Strong light-and-dark value contrast: crisp warm morning sunlight from one clear direction (warm cream-gold lit stones, warm lit pine needles, pale sunlit frost) vs cool coloured shade (slate-blue/violet stone shadows, deep blue-green pond depth). Shade is never plain black or grey.
   - Restrained natural palette with **one purposeful vivid accent**: the vermilion-orange and ivory-white koi against the deep dark jade-teal water and pale cream-blue frost!
   - Broad confident strokes on the calm frost, water, and flat stones; finer purposeful strokes on the koi markings, pine needles, ripples, and moss.
   - Ensure WebGL2 shaders compile cleanly and run smoothly in Chromium (including software WebGL2 / SwiftShader).
3. **Interactive + Seamless 20s Auto-Demo Loop**:
   - **Auto-demo mode**: When loaded with `?demo=1` (or automatically after 1.0s of no user input), play a seamless, looping **20-second** choreography:
     - `0.0s-1.5s`: Calm frost-glazed winter pond ringed by mossy stones, dry reeds, and overhanging pine; subtle morning breeze swaying the reeds and pine needles, faint shadowed koi hint barely visible under deep frost.
     - `1.5s-7.0s`: A small, soft, pale fingertip circle enters from the upper-left water edge and sweeps in a slow, graceful crescent arc across the pond. Behind the fingertip, the pale frost melts in stages — thin slushy edge, then clear dark-jade water with delicate sunlit ripple rings, uncovering the submerged pebbles and the gliding vermilion-and-white koi turning gracefully into the clear water.
     - `7.0s-13.5s`: Fingertip lifts gently; hold the open living pond while the hero koi and two smaller koi glide calmly through the sunlit ripples and cast soft shadows onto the pebble bed below.
     - `13.5s-18.8s`: Delicate pale-blue frost needles and crystalline brushstrokes feather back inward from the edges, gradually veiling the ripples and koi back beneath the quiet winter ice.
     - `18.8s-20.0s`: Pond settles seamlessly back to the exact opening state so the 20s loop joins invisibly.
   - **Interactive mode**: On any mouse or touch pointerdown/move/up, immediately take over from auto-demo so the user can melt their own path across the frost anywhere on the pond with the soft pale fingertip circle, watching the koi glide toward the clear sunlit water and frost gently reclaim it after release.
   - **Time handling**: Drive all animation from `performance.now()` inside `requestAnimationFrame` (advancing cleanly on fixed 33.33ms virtual-time steps) for smooth, flicker-free deterministic frame-by-frame capture.
   - **Sound**: Synthesize quiet, close, natural Web Audio ambience (soft winter breeze, faint delicate ice-crackle when melting, gentle water lapping) that stays muted until the user's first pointer/key interaction.

Do not stop after stills — build the full working `index.html` now, verify zero JS or WebGL shader errors, and aim for genuine scroll-stopping painted craft.

## CHECK YOUR OWN WORK

Look at every picture whole, at thumbnail size and cropped close. Fix it if any answer is no:

- Can a stranger say what it is, and what changes, in one sentence?
- Does the reveal show something the opening did not promise?
- Does any close crop still look painted on purpose?
- Are light and shade two clear colour families, with no black, mud or neon?
- Is there a calm place for the eye to rest?
- Does the edge look like brush ends on paper?
- Does the movement flow from start to finish, with no pops or flicker?

Expect many rounds on the stills. The aim is the highest level of craft, without chaos or clutter.
~~~~

### Refinement prompt

~~~~text
You are refining the existing `index.html` (Painted World: Frozen Koi Pond) in this directory. Round 0 already works cleanly with zero errors, fast WebGL2 rendering, real 3D brushstrokes on cream paper, and a smooth 20s frost-melt/refreeze loop with three koi.

Now elevate the art direction from "charming prototype" to **gallery-grade Painted World mastery** that stops the scroll at thumbnail size. Fix these 5 specific visual weaknesses while keeping zero errors, pure WebGL2, 20s `?demo=1` auto-demo loop + interactive mouse/touch melting, and `performance.now()` virtual-time compatibility:

1. **Break the Circular Ring — Asymmetric Japanese Garden Composition**:
   - Right now the pond is a neat oval surrounded by an even ring of similar round stepping stones and a uniform spiky grass fringe.
   - Redesign the perimeter into an **asymmetric, organic garden vignette** with strong focal composition:
     - Upper-right & upper-back: a monumental cluster of **weathered, flat-faced slate-violet garden boulders** with deep shaded cracks and lush olive-moss cushions, anchored by a **larger, more expressive crooked Japanese black pine** whose layered sunlit-olive / cool-blue-green needle pads overhang the upper-right pond and cast a long morning shadow across the frost.
     - Lower-left bank: **3-4 irregular flat weathered flagstones** stepping down to the water's edge (varied sizes and angles, never equal ovals), plus one small weathered stone lantern (yukimi-doro) tucked quietly in the mossy rocks on the upper-left for authentic scale.
     - Replace the uniform spiky grass ring around the outside with **broad, loose, sweeping dry-brush strokes** of warm winter ochre, mossy earth, and cool mauve-blue shadow dissolving raggedly onto the `#F1EADB` cream paper.

2. **Liquid, Glassy Jade Water (Not Stippled Dark Carpet)**:
   - Right now the melted water looks like noisy dark-green stipple.
   - Paint the open water with **broader, flowing, horizontal/curved brushstrokes**:
     - Deep rich blue-jade (`#11323A`, `#1B4952`) in the central depth, lightening to translucent warm olive-teal near the shallow stone banks.
     - Clearly visible **submerged warm ochre, terracotta, and slate river pebbles** resting on the pond bed beneath the clear water.
     - **Luminous pale sky-cream ripple sweeps and expanding concentric ripple rings** trailing behind the swimming koi and along the sunlit water surface, plus a subtle broken reflection of the overhanging pine.

3. **Hero Koi Craft, Scale & 3D Depth**:
   - Make the **hero koi ~35% larger** so it reads instantly as the unmistakable vivid accent at thumbnail size (rich vermilion-orange `#E04A24` and crisp ivory-white `#F7F2E8` calico markings, painted in clean form-following strokes, with graceful flowing translucent tail and pectoral fins).
   - Cast a **soft, offset dark-teal shadow from each koi onto the pebble bed below** so the fish visibly float in real 3D water depth instead of sitting flat on the surface.
   - Give all three koi smooth, unhurried S-wave body undulation as they glide into the melted opening.

4. **Wider, More Dramatic Reveal & Crystalline Frost Edge**:
   - Let the fingertip sweep melt a **broader, more generous crescent** (~65-75% of the pond surface) between 1.5s and 7.0s so the contrast between the frozen opening (0.5s) and full reveal (10.5s) feels truly dramatic.
   - Give the melting frost rim a **delicate, layered pale-ice/ivory shelf** (`#E8F1F4`, `#C8DCE4`) with subtle cracked frost brushstrokes catching the warm morning light, rather than a flat binary mask.
   - Ensure the refreeze (13.5s-18.8s) feathers crystalline pale-blue frost strokes smoothly back inward from the banks until the pond returns seamlessly to its exact opening state at 20.0s.

5. **Check Paper & Light**:
   - Keep the background pure warm cream paper (`#F1EADB`) with subtle paper grain, zero UI/HUD, and crisp two-family morning lighting (warm cream-gold sunlit faces vs cool blue-violet shade, never black or grey).

Verify zero JS/WebGL2 errors and smooth 1080x1080 rendering.
~~~~
