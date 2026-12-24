# Character sheet prompt template

Generate the sheet before the video, with prompt enhancement / beautification turned off. Make two versions and keep the one whose age actually matches the character; image models skew young. Cost should be well under one cent per sheet.

## Layout that works

One 16:9 photograph on a seamless mid-grey studio backdrop, four views of the same person side by side:

1. A tight head-and-shoulders portrait facing the camera. This is the identity anchor.
2. Full length facing the camera, hair to feet in frame.
3. Full length in profile.
4. Full length from the back.

The three full-length views share one scale. Arms relaxed, standing straight, neutral expression. The outfit on the sheet is the outfit in the video, including socks and small jewelry.

## Fill-in template

```text
Character reference sheet: one photograph on a seamless mid-grey studio
backdrop, 16:9. Four views of the same [woman/man] side by side. LEFT: a
head-and-shoulders close-up portrait facing the camera. Then three
full-length views at the same scale, whole body from hair to feet in frame:
facing the camera, in profile, and from the back. Arms relaxed at the
sides, standing straight, soft neutral expression.

THE PERSON: [age] years old, [nationality/look], [build] and
ordinary-looking, [skin tone and undertones], [specific skin details:
redness, moles and where, freckles], [eye color], [eyebrows, note any
asymmetry], [nose shape], [jaw shape], [lips]. [Hair: length, color, how
it is worn, flyaways]. Wearing [the exact video outfit, with wear details:
pilling, faded fabric, sleeves pulled over hands]. [Small details: chipped
nail polish, a thin ring, yesterday's smudged mascara]. No makeup beyond
[what little there is].

PHOTOGRAPHY: medium-format look, 85mm at f/5.6 for the portrait, 50mm at
f/8 for the full-length views; soft even light from a large softbox, soft
natural shadow under the feet. Real skin: visible pores, fine facial hair,
small marks, natural redness; never airbrushed, never waxy, never plastic.
Fabric with real creases, pilling and wear. Natural colour, restrained
saturation. No text, no labels, no logos, no watermark.
```

## Writing the person

- Describe someone you could sit next to on the subway, not an influencer.
- Name the flaws on purpose: moles, slightly uneven eyebrows, redness around the nose, the exact nose and jaw shape.
- Ban the words beautiful, stunning, model, flawless from the description.
- Worn beats new: a pilling sweater, chipped polish, strands escaping a clip, yesterday's mascara. New and clean reads fake; worn reads real.

## Referencing the sheet in the video prompt

Say explicitly that the sheet is identity only, or the model may reproduce the grey backdrop or duplicate the person:

```text
[Name], [age], is the person in @Image4: same face, eyes, skin, hair and
[outfit] (ignore the grey studio backdrop and the several views, it is
only her reference).
```

Swap `@Image4` for whatever reference syntax your platform uses.
