# Optional processing steps

Two steps, both off by default, each living at the seam its coordinate space demands: **colour
correction** in the page domain (before scale, so it can be excluded per page) and **text/bubble
overlays** in the strip domain (after assembly, so an overlay can span a slice boundary).

A project using neither renders byte-identically to a build without them. That is not a courtesy — it
is what lets the steps be added to a released pipeline without invalidating anyone's output.

![Render flow](https://raw.githubusercontent.com/wiki/ShadobaDev/PlateMaker/diagrams/activity-render-flow.svg)

---

### `ColourCorrection` *(optional processing step — page domain)*
```
iccToSRGB         : bool             // convert to sRGB via the embedded ICC profile (P3→sRGB gamut fix)
curves            : ColourCurves     // per-channel master + R/G/B tone curves (empty = identity)
brightness        : float            // additive lift, ~[-1,1]; 0 = no change
contrast          : float            // multiplicative around mid-grey; 1 = no change
saturation        : float            // chroma scale; 1 = no change, 0 = greyscale
excludedInputUids : string[]         // input uids this grade skips (e.g. a title/end page)
```
`ColourCurves` holds four `CurvePoint[]` (`master`, `r`, `g`, `b`); a `CurvePoint` is `{ x, y }` in
normalised [0,1]. The effective map is `channelCurve(masterCurve(v))`. Point operations, so a
project-wide grade equals a per-page one — which is what lets it be project-wide yet allow exclusions.

**There is no master toggle: a neutral grade is no grade.** `isNeutral(cc)` — every knob within a
millionth (`k_neutralTolerance`, too little to move a 16-bit pixel) of its no-change value and no curve
points — is the single test the pipeline gates on, the staleness
signature gates on, and a consumer previewing the grade gates on, so none of them can answer "is this
project graded" differently. It is what keeps an ungraded project byte-identical to a build without
this step. A stored flag beside the values could disagree with them, and a consumer would then have
two answers and no rule for which wins; switching a grade off is resetting it. `excludedInputUids` is
not consulted — excluding pages from a grade that changes nothing excludes them from nothing.

### `StripOverlay` *(optional processing step — strip domain)*
```
uid        : uid        // "ovl-…", minted by ProjectItem::addOverlay()
assetPath  : string     // absolute path to the consumer's artwork — PNG or SVG (lib never copies it)
sha256     : string     // content hash — feeds dedup + staleness
x, y       : int        // top-left placement, in the pixels the overlay was authored at
enabled    : bool       // per-overlay toggle
blend      : BlendMode  // Over (default) | Multiply | Screen | Overlay | Darken | Lighten
role       : OverlayRole // Overlay (default, drawn) | Mask (hides the overlays below it) | Censor (obscures what is below it)
censor     : CensorEffect // a censor's: Pixelate | Blur
censorSizeFrac : double // a censor's block or sigma, as a fraction of the target width
groupUid   : uid        // the OverlayGroup it is in; empty for none
content    : string     // the consumer's own description of the asset, a JSON object; empty for none
```
Positioned in the continuous strip's coordinates, so one overlay can straddle a slice cut and lands on
both slices (§7). Treated as a resource inventory parallel to input files (see `ProjectItem`).

**The content is the consumer's, and the library never reads it.** It is what the consumer needs to edit
the asset again (a bubble's shape, line and words), kept in the workspace file beside the placement it
belongs to, so the asset can be derived from it and the two are saved, packed and restored together. The
file embeds it as a JSON object under `content`; text that is not one is not written, and a value that is
not one is not read, so a consumer gets back an object or nothing. It takes no part in staleness or in the
processing signature: the asset's `sha256` is what a render depends on.

**A mask hides the overlays below it.** An overlay whose `role` is `Mask` is never drawn: its asset's alpha
is how much it hides of every overlay **before** it in composite order, where their boxes meet (wholly where
it is opaque, partly where it is partly so). The pages and the overlays after it are untouched, and a disabled
mask hides nothing. `rasterizeOverlays()` applies it once, to the rasterised overlays (each keeps its alpha
times one less the mask's), so the slice loop never sees it and a mask across a slice cut needs nothing more.
An SVG mask may draw what it covers hidden, in a group of class `platemaker-coverage`
(`Models::k_maskCoverageClass`) with `opacity="0"`: the library rasterises a mask with a CSS rule that shows
that class, added to the text it read (the file is not changed, and must be uncompressed), so it sees the
coverage, while a viewer or a library that does not know masks sees a transparent image rather than a black
shape. A raster mask's alpha is read as it is. The role is written to the file, and enters the processing signature, only for a mask, so a workspace with none is unchanged.

**What cannot be drawn is said.** An overlay that cannot be loaded (its file missing, or broken) or a mask or
censor that cannot be applied does not stop the render: the slices are made without it, and `onLog` gets a warning
with the overlay's uid, its file and the reason, as for an overlay whose page is not in the render. A consumer that
can tell before rendering that a file is missing should say so there, a censor's above all.

**A censor obscures what is below it.** An overlay whose `role` is `Censor` is not drawn either: in its place in
composite order it draws a **patch**, what is below it (the strip and the overlays before it) obscured by its
effect where its asset covers it, wholly where the asset is opaque and partly where it is partly so. *Pixelate*
makes blocks `censorSizeFrac` of the target width across, each the mean of its pixels, on a grid laid from the
strip's top-left, so a censor moved by a pixel does not shift its blocks; *Blur* is a Gaussian of that sigma. A
size under a pixel obscures nothing, and the censor is skipped, as one off the strip is. Its asset covers as a mask's does (the coverage
class), so a library or a viewer that does not know censors sees nothing there. The patch is made in
`rasterizeOverlays()`, before slicing, while every page is still held: it reads the strip round the censor's box
(`ScaledStrip::span()`) as far as the effect reaches, the strip's edge rows and columns repeated past its edges,
composites the overlays before it onto that, applies the effect and keeps the result as one more rasterised
overlay. So a censor across a slice cut lands on both slices as any overlay does, a censor above another sees the
first's patch, and a mask after it cuts it as any overlay (what is below it then shows as it is). A consumer
showing a censor applies the same effect to its own pixels through `obscureRgba()`, giving it the strip position
of its image for Pixelate's grid. The effect and its size are written to the file, and enter the processing
signature, only for a censor.

**A group gathers overlays, and is the reach of the masks in it.** `ProjectItem` keeps a list of
`OverlayGroup`s (`uid` minted by `addOverlayGroup()`, `name`, `enabled`, `collapsed`), and an overlay names the
one it is in (`groupUid`). A mask in a group cuts only the overlays of that group before it; a mask in no group
cuts every overlay before it, those in groups included: a group limits a mask's reach outwards, not inwards. A
censor obscures what is below it whatever the groups, and a mask cuts a censor only as it cuts any overlay. A muted
group's overlays are not composited; each keeps its own `enabled`, so unmuting the group gives back what was muted
before. An overlay naming a group the project does not have is in no group, and the uid is kept, as an anchor to a
missing page is. The library does not require a group's overlays to stand together in composite order. `name` and
`collapsed` are the consumer's, never read. `resolveOverlayAnchors()` reads the groups once, through
`groupOf()`, as the processing signature does, so the two cannot disagree; the groups reach the render as
`RenderRequest::overlayGroups`. The groups and an overlay's `groupUid` are written to the file, and an overlay's
group enters the signature, only when there are any, so a workspace with none is unchanged.

**Raster or vector.** libvips dispatches on content, so a PNG loads through its own loader and an SVG
through librsvg; neither the compositor nor its caller has to know which arrived. A vector asset is the
better choice for authored text and bubbles, because it answers a re-profiled chapter with a genuine
re-render rather than a resample — and an SVG carries only resolved geometry, so this does not put a
text engine in the library.

**Re-profiling is a no-op on the record.** Placement and artwork width are stored as fractions of the
render's target width (`xFrac`, `yFrac`, `wFrac`), so `0.42` means the same place at 800 px and at
1600 px and there is no authored width to record, carry or lose. `resolveOverlayAnchors()` turns the
fractions into absolute strip pixels against the width in hand and returns `PlacedOverlay`, which the
compositor draws — one conversion, one call, so size and placement cannot be derived from two different
scales. `wFrac == 0` means "the asset's own pixel size", which is what artwork placed without a stated
size wants.

### Optional processing steps (two seams)

Two optional, non-destructive steps hook into the pipeline at **two distinct seams**, in two different
coordinate spaces (mirroring DaVinci Resolve's Color page vs Fusion). Both are **opt-in / default-off**,
so a project that uses neither renders byte-identically to a build without them, and both are passed to
the pipeline as `RenderRequest` fields (`colourCorrection`, `stripOverlays`, `overlayGroups`).

- **Page domain — colour correction.** Between `scale` and `strip.append`, for each input **not** in
  `colourCorrection.excludedInputUids`: `ImageIO::decode(convertToSRGB = iccToSRGB)` then
  `ColourCorrector::applyToBuffer(buffer, cc)`. The CC-off path is exactly the historical load/scale, untouched.
  Being point operations, per-page grading equals grading the whole strip, so the grade is project-wide
  while exclusions and per-source ICC still work.
- **Strip domain — text/bubble overlays.** Inside the slice loop, before each slice is saved:
  `StripOverlayCompositor::composite(slice.image, slice.stripTopY, overlays)`. Overlays are positioned in
  strip coordinates; the compositor draws each onto every slice its box intersects (clipped by libvips),
  so an overlay straddling a cut appears on **both** adjacent slices. A slice no overlay intersects is
  returned unchanged.

**Staleness (a fourth axis).** Editing the grade or an overlay changes output bytes but touches no input
or output file, so — like the output-profile signature — a stored fingerprint is what catches it.
`Models::processingConfigSignature(colourCorrection, overlays)` produces that fingerprint (empty when
nothing is configured, so a pre-feature project is never falsely invalidated); it is stored as
`ProjectItem::processingSignature` and folded into the consumer's "config changed → full re-render"
decision, alongside the output-profile / canvas / input-composition axes (§7.5.3).

**Extensibility.** The two steps are described by a compile-time table `Models::k_processingStepDefs`
(id, name, kind, domain) — the enumerable contract a GUI renders a step stack from. A future step is a
new config struct + a stateless Core applier at one of the two seams + one table row + a signature
contribution, with no change to the existing steps.

---

**See also:** [[Home]] &middot; [[Workspace]] &middot; [[Project]] &middot; [[Render]] &middot; [[Preview]] &middot; [[Canvas-Profiles]] &middot; [[Processing-Steps]] &middot; [[Components]] &middot; [[CLI]] &middot; [[Platform]] &middot; [[Roadmap]] &middot; [[Diagrams]]
