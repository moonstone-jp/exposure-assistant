# Exposure Assistant — Implementation Specification (Version 1.0.2)

This is a specification that describes, as a finished form, the requirements that the tool called Exposure Assistant must satisfy. It is not a step-by-step manual for how to build it. How to implement it is for the Muse doing the building to decide in its own way, in consultation with its user. If you want a form that differs from the requirements, consult the user first.

The introductory guide is the included `SKILL.md`, the manufacturer-specific help body text is in `docs/help/`, and the correct appearance of the screens is in `docs/reference/`.

(Note: The distribution name of this tool is "Exposure Assistant." The name of the original author's personal app does not appear on the screens or in the text. The owner can later give their own screen any name they like.)

## Positioning of This Tool

- **What comes to the front is "exposure."** Providing suggested aperture / shutter speed / ISO sensitivity is the main role, and among the suggestions, the three exposure values appear largest and first.
- **Color adjustment is "seasoning."** Color temperature and color correction appear behind the exposure, as seasoning for expression. The name of a color adjustment feature is not displayed in the tool's name or in screen headings.
- The subject is anything in general that you want to render white (wedding dresses, snowy landscapes, white products, white walls and buildings, and so on). It is not built toward a specific subject, a specific individual, or a specific model.
- The screen is a Web app opened in the owner's smartphone browser, and is created as a Muse space. It does not take the form of installing a separate app.
- There is no feature to remotely operate the camera body. What this tool provides is only up to "suggested setting values," and the actual settings are made by the owner on their own camera.
- Measurement is completed within the device, and images are never sent outside.

## Honest Premises (Ideas Also Shown on the Screen)

- Automatic white balance from the smartphone side has already been applied to the smartphone camera view. Therefore, the absolute color temperature of the light source cannot be measured directly from the view.
- The measurement of this tool is a relative correction method. It measures how much the "place that should be white" within the screen currently appears shifted toward yellow / blue and green / magenta, and presents, as values to set on the camera, values in the direction that cancels that bias.
- The suggested values are not absolute measurements, but a "starting point for refinement." This premise is conveyed to the user in the "Honest Notes" section of the operation help and in one line at the end of the suggestion panel.

## Screen Structure

### Overall Form

- At the very top of the screen, no title or explanatory text appears (the name appears on the framework side of the screen). The first element is the row of tabs.
- There are 5 tabs: **Live Measurement / Measure from a Photo / Records and Learning / Settings / Operation Help**.
- All 5 tab buttons are unified in yellow. The selected tab is dark yellow + bold + a dark inner outline, and the unselected tabs are a paler version of the same yellow.
- At the very bottom of the screen, a margin that does not overlap the smartphone's system navigation is secured (the larger of the safe-area bottom margin and 2.5rem).
- **On the measurement screens (Live Measurement / Measure from a Photo), no explanatory text appears.** Guidance is carried by the names of buttons and the reading labels attached to buttons. Explanatory text is gathered in "Operation Help." The exceptions are only warnings where action needs to be prompted (a note when the reliability of the reading is low) and short notes attached to suggestions.
- Records and settings are saved in a server-side location belonging to the screen (space) itself. It is not built to rely only on the browser's local storage, and records, settings, and learning remain even after closing and reopening.

### Camera Question on First Launch

- On the first launch, when settings have not yet been saved, a screen asking about the camera appears before the main screen. It does not appear for people whose settings have already been saved. Even when "Other / General-Purpose" is selected, it is treated as answered.
- Structure: Heading "お使いのカメラを教えてください" / one line of explanation (the way suggested values are shown and the help terminology switch to match the selected manufacturer. This can be changed later on the settings screen) / manufacturer buttons (8 arranged in 2 columns) / a model name input field (optional) / a "このカメラで始める" button.
- Because this screen appears before the language setting, it is displayed in Japanese.
- The reference screen is `docs/reference/onboarding.jpg`.

### Live Measurement

- Before launch: The video area has a dark background, and only one sentence, "Please tap the place you want to use as your white reference." and a "Start Camera" button appear. The video element remains hidden until the video starts flowing (because, if an empty video element is shown, an accident occurs in which the browser's standard play mark is stretched and displayed).
- While operating: When you tap the video, that place is measured. A circular marker appears at the tapped place. While operating, measurement is repeated approximately every 350 milliseconds, and the suggestion is updated each time. The initial position of the measurement point is slightly above the center of the screen.
- **The stop button appears overlaid at the top right of the video.** If it appears at the bottom edge of the screen, it overlaps the Android system navigation (task view button) and cannot be pressed.
- The preview and simultaneous capture row: Below the video, a "Press and Hold for Preview" button and, to its right, a round capture button (48 pixels in diameter) are arranged in the same row.
  - Press and hold for preview: Only while pressed, the appearance after correction is displayed overlaid on the video, accompanied by a badge showing the Kelvin value currently being suggested. The color shift of the preview also shifts in the direction of the selected expression mode (if warm colors, warmer; if cool colors, cooler). It does not take a form that always shifts toward white, ignoring the mode. The detailed calculation is in "Preview Calculation."
  - Simultaneous capture: When you press the capture button, the video at that moment is captured as 2 images. One is as-is, without correction, and one has the same correction as the preview applied. When there is no measurement yet, it is in a state where it cannot be pressed, and the reason appears below the button. The 2 captured images are displayed side by side, each can be saved to the device, and there is also a button to delete them together. The headings are "Without Correction" and "With Correction (Kelvin value)." The capture processing is capped at a width of 1280 pixels and JPEG quality 0.85. Details are in "Simultaneous Capture."
- The reference screen is `docs/reference/live.jpg` (the state before launch).

### Measure from a Photo

- The wording of the place to select a file is "Please select a photo."
- The photo is displayed, and the tapped place is measured by the same method as live measurement. The suggestion appears in a panel common with live measurement (described below). Press-and-hold preview also works in the same way for photos. Simultaneous capture is a feature of live measurement only.
- The reference screen is `docs/reference/photo.jpg`.

### Suggestion Panel (Common to Live Measurement and Measure from a Photo)

From before measurement, only the expression mode switch is displayed (when there is no measurement, a card saying "No measurement yet" is attached). After measurement, the following appear in this order.

1. **How the Color Is Shifted (Expression Mode)**: The heading "How the Color Is Shifted (Expression Mode)" and the 3 buttons "White as White / Warm Colors / Cool Colors." When switched, the suggestion is reissued from the same measurement.
2. **Suggested Exposure (for Manual Shooting)**: The 3 values of aperture (F-number) / shutter / ISO sensitivity appear in large type. A note on how they were assembled is attached. The brightness of the scene (the measured EV value) also appears small.
3. **Degree of Background Blur**: A 5-level switch (Show through to the background / Stop down slightly / Standard / Make the blur effective / Blur to the maximum). The initial value is determined from the blur preference in the settings. When changed, the exposure aperture changes in conjunction.
4. **Suggested Color**: The Kelvin value appears in large type (the label is the manufacturer's name for color temperature). A guide to the words for the region of light (for example: near daylight, the region from overcast to shade) is attached. A bar for the blue ⇔ yellow bias and one sentence putting the bias of the measurement point into words appear. When there is a greenish or magenta-ish tendency, that fact is also included in the one sentence. When the reliability of the reading is low (when the reliability described below is less than 0.35), a warning appears prompting you to tap again on a calm, bright white part. When correction by learning is in effect, one line to that effect appears.
5. **Color Correction and Image Creation**: The 2-axis correction appears in the manufacturer's naming and notation (for example: B4 / G6). Next to the correction there is a "See How to Set It on the Camera" button, which can move to the operation help. The suggested image creation appears under the name of the manufacturer's image creation feature. One sentence giving the reason for the image creation is also attached. When conversion for a particular manufacturer is necessary, a conversion note appears near here (see "Manufacturer-Specific Notation and Conversion").
6. **Record Button**: "When you have refined it and like it, enter the settings." When pressed, the record input fields (described below) open.
7. Below the panel, only one line of the honest note appears: "The suggested values are guides. In the end, finish with the rear LCD and your own eyes."

## Measurement Calculation

Measurement is a deterministic calculation completed within the device. The inputs are the pixels of a circular region centered on the tapped place (the radius is 9% of the short side of the image) and the average luminance of the entire screen. In live measurement, the video is reduced to a width of 480 pixels at most before measuring. In measure from a photo, the photo is reduced to a width of 1280 pixels at most before measuring.

### Color Bias

- The sRGB values of the pixels are converted to linear RGB: `linear = s/12.92 (when s ≦ 0.04045)`, otherwise `linear = ((s + 0.055) / 1.055) ^ 2.4`. Here, `s` is a value normalized to 0–1.
- Let the average color (linear RGB) of the measurement region be lr / lg / lb (each component is clamped at a lower limit of 0.0008).
- Bias in the yellow direction: `warmBias = clamp(log2(lr / lb) × 0.55, -1, 1)`. + is yellowish.
- Bias in the green direction: `greenBias = clamp(log2(lg / √(lr × lb)) × 0.9, -1, 1)`. + is green, − is magenta.
- Brightness of the measurement point: `pointLuma = clamp((0.2126×lr + 0.7152×lg + 0.0722×lb) ^ 0.45, 0, 1)`. Used to determine the suggested image creation.

### Kelvin Value

- The reference is 5200K (equivalent to the daylight preset). The more the measurement point shifts toward yellow, the lower the suggested Kelvin goes, and the more it shifts toward blue, the higher it goes.
- The Kelvin value of the measurement itself (without learning or mode): `rawKelvin = clamp(rounded to the nearest 100 (5200 − warmBias × 4200), 2500, 10000)`.
- Suggested Kelvin value: `kelvin = clamp(rounded to the nearest 100 (5200 − warmBias × 4200 + learning Kelvin correction + expression mode shift amount), 2500, 10000)`.
- The word guide for the Kelvin value appears in the following bands.
  - 2800 or below: The region of deep warm light from candles and incandescent lamps
  - 3300 or below: Warm light near tungsten (3200K)
  - 4200 or below: The region of indoor light from fluorescent lamps and LED
  - 4900 or below: Light close to morning and evening under an overcast sky
  - 5600 or below: Near daylight (5200K) and sunlight (5500K)
  - 6800 or below: The region from overcast (6000K) to shade (7000K)
  - Above that: The region of cool light leaning toward shade and blue sky

### Color Correction (2 Axes)

- First axis (blue ⇔ amber, + is the B side): `shiftBA = clamp(rounded (warmBias × 4) + learning first-axis correction, -9, 9)`.
- Second axis (green ⇔ magenta, + is the G side): `shiftMG = clamp(rounded (−greenBias × 26 × 0.35) + learning second-axis correction, -9, 9)`. In a measurement leaning toward green, it comes out toward the M side, and in a measurement leaning toward magenta, toward the G side.
- How the words for the bias are chosen: When `|warmBias| < 0.08`, one sentence saying there is no bias; when `warmBias > 0`, one sentence about yellowness; when `warmBias < 0`, one sentence about blueness. When `|greenBias| ≧ 0.12`, the fact of a greenish / magenta-ish tendency is added to the same one sentence.

### Brightness (EV) and Reliability

- The average luminance of the entire screen is obtained by sampling the whole roughly (the step is short side ÷ 60) and averaging the linear RGB luminance `0.2126×lr + 0.7152×lg + 0.0722×lb`.
- `EV100 = clamp(9 + log2(max(average luminance, 0.004) / 0.35), 1, 16)`. This is a conversion in which an average luminance near 0.35 is EV 9, and because the smartphone video has its exposure normalized, it is a guide, not an absolute EV.
- Reliability is the proportion of "usable pixels" within the measurement region. A usable pixel is a pixel whose maximum channel is less than 254 and whose minimum channel is greater than 6 (it goes down when there is much blown-out white or crushed black). When reliability is less than 0.35, a warning prompting you to tap again appears in the suggestion panel.

## Assembling the Exposure

The aperture is determined from the degree of blur, and the shutter speed and ISO sensitivity from the brightness of the scene (EV100) and your thinking about noise.

### Aperture (Correspondence with the Degree of Blur)

| Degree of Blur | Target Aperture |
|---|---|
| Show through to the background | F11 |
| Stop down slightly | F8 |
| Standard | F5.6 |
| Make the blur effective | F2.8 |
| Blur to the maximum | F1.8 |

The aperture steps that can be selected in the record input are F1.4 / 1.8 / 2.0 / 2.8 / 3.5 / 4.0 / 5.6 / 8 / 11 / 16 / 22.

### Shutter and ISO

- When your thinking about noise is "raise ISO aggressively, on the premise that noise will be processed in development": the reference shutter is 1/125, and the upper limit of ISO is 32000.
- When it is "keep noise down (keep ISO modest)": the reference shutter is 1/60, and the upper limit of ISO is 6400.
- Assembly is in the following order. Let `required EV = log2(aperture² / reference shutter)` and `sensitivity increase in stops = required EV − EV100`.
  1. When the sensitivity increase in stops is 0 or less (there is enough light): ISO remains 100, and the shutter is set to the standard step closest to `aperture² / 2^EV100`. The note is to the effect that "There is enough light. With ISO at the minimum of 100, the gradation of white can be kept at its cleanest."
  2. When the required ISO (`100 × 2^sensitivity increase in stops`) is at or below the upper limit: The shutter is fixed at the reference shutter, and ISO is rounded up to the first standard step that exceeds the required value. The note is, in aggressive mode, to the effect that "The shutter is fixed at the hand-holding limit, and the insufficient light was earned with ISO. This assembly assumes noise can be processed in development," and in restrained mode, to the effect that "The shutter was lowered to (the reference) to keep ISO down. Any slower than this makes camera shake more likely, so ISO is raised only by the amount that is lacking."
  3. When even the ISO upper limit is not enough: ISO is set to the upper limit, and the shutter is lowered to the standard step closest to `aperture² / (2^EV100 × (upper limit / 100))`. The note is to the effect that "ISO was raised to its upper limit. The shutter is lowered only by the amount that is still lacking. Be careful of camera shake; a tripod provides peace of mind."
- The standard ISO steps are 100 / 125 / 160 / 200 / 250 / 320 / 400 / 500 / 640 / 800 / 1000 / 1250 / 1600 / 2000 / 2500 / 3200 / 4000 / 5000 / 6400 / 8000 / 10000 / 12800 / 16000 / 20000 / 25600 / 32000.
- The standard shutter steps are the general steps from 1/8000 to 30 seconds (fraction notation such as 1/125 and 1/60, and second notation for 1 second or more). "Closest" is the step with the smallest difference in logarithm (log2).

### Suggested Image Creation (Concept)

The image creation that is suggested is first determined as a concept, and converted to the manufacturer's name through the correspondence in "Manufacturer-Specific Notation and Conversion."

- When the brightness of the measurement point (pointLuma) is greater than 0.82: Faithful type. The reason is to the effect that "The measurement point is in a considerably bright scene. To suppress blown-out whites and keep the texture of white, the faithful type is a safe choice."
- When EV100 is less than 6.5: Neutral type. The reason is to the effect that "In a dark scene, raising the contrast too much crushes the whites. Keep the gradation with the neutral type, and do the finishing in development."
- Otherwise: Standard type. The reason is to the effect that "When in doubt, the standard type. It balances the brilliance of white with the tightness of the whole."

## Preview Calculation

- The preview is a display in which channel gains that make the measurement point appear as neutral white / gray are applied to the entire video. The gains are fixed by the measurement at the time the preview starts, and while you are pressing, the picture does not waver with measurement updates. Redrawing is limited to approximately 11 frames per second, and processing is done at a width of 480 pixels at most.
- Gain calculation (let the linear RGB of the average color of the measurement point be lr / lg / lb, and its average be avg):
  - Raw gains: `rawR = avg / lr`, `rawG = avg / lg`, `rawB = avg / lb`. Normalize on a green reference (divide each gain by rawG).
  - Addition from color correction: `ba = shiftBA × 0.022`, `mg = shiftMG × 0.02`. Shift from the expression mode: `tint = mode shift amount × 0.00012`.
  - `r = clamp(rawR × (1 − ba × 0.6) × (1 + tint), 0.55, 1.9)`
  - `g = clamp(rawG × (1 + mg), 0.55, 1.9)`
  - `b = clamp(rawB × (1 + ba) × (1 − tint), 0.55, 1.9)`
- Extreme gains invite clipping and color breakdown, so they are kept within 0.55–1.9.

## Simultaneous Capture

- Simultaneous capture is a feature of live measurement. From the video frame at that moment, 2 images are captured: one without correction, and one corrected with the same gains as the preview (up to a width of 1280 pixels, JPEG quality 0.85).
- The 2 images are displayed side by side on the spot, and each can be saved to the device. The pair exists only within the screen until it is attached to a record and saved, and when attached and saved, it is consumed (it disappears from the screen).
- The 2 images attached to a record are saved to the server side together with the record, and are also displayed side by side in the list of records. The corrected image is accompanied, each time it is displayed, by a note saying "approximation on the smartphone side." When a record is deleted, the attached images are also deleted together.

## Expression Modes (How the Color Is Shifted)

- All 3 expression modes are always enabled, and at the start it is "White as White." The mode switch is displayed from before measurement.
- The standard shift amounts are White as White = 0K, Warm Colors = +400K, Cool Colors = −400K. The shift amount is added to the suggested Kelvin, and is also reflected in the same direction in the color shift of the preview.
- The shift amounts are adjusted by learning (see "Learning Calculation"). When learning is in effect, the adjusted shift amounts are used.

## Manufacturer-Specific Notation and Conversion

The suggested values themselves (Kelvin, 2-axis correction, exposure) are common to all manufacturers. What differs is only "what the camera side calls that value, and where it is set." While no manufacturer is selected (Other / General-Purpose), they appear in general terms (color temperature, tint correction), and a specific manufacturer's naming is not asserted.

| Manufacturer | Name for Color Temperature | Name for Correction | Name for Image Creation | Image Creation Names (Faithful Type / Neutral Type / Standard Type) |
|---|---|---|---|---|
| Canon | White Balance (K setting) | WB Shift | Picture Style | Faithful / Neutral / Standard |
| Nikon | White Balance (color temperature setting) | Fine-tuning of White Balance | Picture Control | Flat / Neutral / Standard |
| Sony | White Balance (color temperature setting) | Tint Correction | Creative Look | FL (film-like) / NT (neutral) / ST (standard) |
| Fujifilm | White Balance (color temperature setting) | WB Shift | Film Simulation | ETERNA / Cinema (or PRO Neg. Std) / PRO Neg. Std / PROVIA / Standard |
| OM System | White Balance (CWB) | White Balance Compensation | Picture Mode | Muted / Natural (weaker finish) / Natural |
| Panasonic | White Balance (color temperature setting) | Fine-tuning of White Balance | Photo Style | Flat / Natural / Standard |
| Leica | Color Temperature Setting | Color Correction (no numeric input) | Film Mode | Natural / Natural / Standard |
| Other / General-Purpose | Color Temperature | Tint Correction | Image Creation Settings | Faithful Type / Neutral Type (low contrast) / Standard Type |

For the display of correction, the first axis has the B side as positive (for example: B4) and the A side as negative (for example: A2), the second axis has the G side as positive (for example: G6) and the M side as negative (for example: M1), and when both are 0, it is "±0."

### Manufacturers That Can Be Converted As-Is

- For Canon, Nikon, and Panasonic, both the names of the axes and their directions are the same as the tool's suggestions, so they can be converted as-is. Canon's color temperature is 2500–10000K, in 100K steps.
- The correction screens of Nikon and Panasonic display G at the top and M at the bottom, and the help notes that this is the reverse, top to bottom, of the tool's M/G display.

### OM System (Rounding to the Upper Limit)

- The name for the color temperature setting is CWB, and the setting range is 2000–14000K. The tool's suggestions are within this range.
- Correction is up to ±7 on each axis. When a suggestion exceeds ±7, the rounded value (a value kept within ±7) is shown alongside, near the suggestion on the measurement screen.

### Sony (Upper Limit of Color Temperature)

- The setting range for color temperature is 2500–9900K. When the tool's suggestion exceeds 9900K, a note to the effect that it should be matched to 9900K appears on the measurement screen.
- The steps of the correction (color filter) values are finer than the number of steps of the tool, and as a guide, first enter the same numbers. The maximum on each axis is 7. Whether the number of steps of the tool and Sony's values coincide completely in how they take effect is unconfirmed, and that fact is stated clearly in the help.

### Fujifilm (Conversion to R/B)

- The correction screen has 2 axes, R (red ⇔ cyan) and B (blue ⇔ yellow), and the axes differ from the tool's suggestions (blue ⇔ amber, magenta ⇔ green). The converted R / B values are shown alongside, near the suggestion on the measurement screen.
- The conversion is the idea of rotating the two axes by 45 degrees and moving them to R/B coordinates. Letting the B amount = the amount on the B side of the first axis, the A amount = the amount on the A side, the G amount = the amount on the G side of the second axis, and the M amount = the amount on the M side:
  - `R = (A amount − B amount) + (M amount − G amount)`
  - `B = (B amount − A amount) + (M amount − G amount)`
  - R and B are each kept within −9 to +9.
- Calculation examples:
  - Suggestion "B4" → R −4, B +4
  - Suggestion "G6" → R −6, B −6
  - Suggestion "B4, G6" → R −9 (the calculation gives −10, but it is kept at the lower limit of −9), B −2
  - Suggestion "A2, M1" → R +3, B −1
- For this conversion, an official Fujifilm conversion table is unconfirmed, and the help states clearly that it should be treated as a guide and adjusted while looking at the result.

### Leica (Shifting Toward Color Temperature)

- The main models have no item for entering a correction amount numerically. Because the blue ⇔ amber direction is the direction of color temperature itself, you approach it by moving the value of the color temperature setting. The color temperature after shifting is shown alongside, near the suggestion on the measurement screen.
- The shift calculation adds and subtracts in mireds, treating 1 step as approximately 5 mireds: `shifted color temperature = rounded to the nearest 100 (1,000,000 / (1,000,000 / suggested Kelvin + first-axis steps × 5))`, kept within the range 2000–11500K.
  - Example: 5100K, B4 → approximately 4600K.
- The magenta ⇔ green direction cannot be shifted with color temperature. The measurement screen and the help state that you shift only as much as can be shifted with color temperature, and match the rest with adjustments after shooting.
- The range of the color temperature setting is 2000–11500K, and the tool's suggestions are within this range.

### Handling of Models That Cannot Specify a Kelvin Value Directly

- No per-model line is drawn. The alternative procedure is unified in the wording "If there is [Color Temperature] in the menu, please use it. If not, use the procedure of preset + correction." It is a form in which the person using it looks at their own camera's menu and judges.
- The outline of the alternative procedure is to choose, as a base, the preset closest to the suggestion, and shift the remaining difference with correction. Guides to the color temperatures of presets are in the help manuscripts (`docs/help/`) for each manufacturer.

## Records and Learning

### Record Input

- The record input fields open with the suggested values already entered. It is a form in which the owner corrects them to the values they actually matched and liked, and saves them.
- Items: Scene (required string, for example: a white building in the evening) / color temperature (Kelvin value) / ISO sensitivity / first axis and second axis of color correction (in the manufacturer's notation, −9 to +9) / aperture (selected from the standard F-number steps) / shutter speed (selected from the standard steps) / image creation setting (selected from the names of that manufacturer's image creation) / memo (optional).
- When there are 2 images from simultaneous capture, a checkbox for "Attach the 2 images from simultaneous capture to this record" appears (the initial state is the attach side). If attaching, the 2 images are saved together with the record.
- Values that do not appear on the surface are also saved together with the record: the expression mode at that time, the suggested Kelvin value (including learning and mode), and the Kelvin value of the measurement itself (without learning and mode). These become material for learning.

### List of Records

- They are arranged in newest-first order. For each record, the following appear: scene name / date / expression mode / one line of the setting values (aperture, shutter, ISO sensitivity, Kelvin value, 2-axis correction, image creation name) / the difference between suggestion and adoption (when there is a suggested Kelvin value) / the attached 2 images (side by side) / memo / a delete button. When deleted, the attached images are also deleted together.

### Learning State

- At the head of the Records and Learning screen, a card for the learning state appears. Its contents are: the number of records / the number of records that can be compared with suggested values / the Kelvin tendency (how many Kelvin you tend to shift from the suggestion to like it) / the color correction tendency (the median of the 2 axes) / the shift amounts of the expression modes (warm colors and cool colors, and, if adjusted by learning, a note to that effect) / the frequently used image creation setting.
- When learning is off in the settings, it is stated clearly that records remain but corrections are not reflected.

### Learning Calculation (Aggregated on the Server Side from All Saved Records)

- Kelvin tendency: For records in "White as White," the median of "adopted Kelvin value − suggested Kelvin value." When there are no records in "White as White," it substitutes, for all records, the median of "adopted Kelvin value − (Kelvin value of the measurement itself + the standard shift amount of that mode)." Rounded to 50 Kelvin units.
- Color correction tendency: For all records, the median of the adopted correction values themselves (separately for the 2 axes). Added to the suggested correction, rounded to an integer.
- Expression mode shift amounts: For each mode, the median of "adopted Kelvin value − (Kelvin value of the measurement itself + Kelvin tendency + standard shift amount)" is added to the standard shift amount. Rounded to 50 Kelvin units, and the shift amount itself is kept within ±800 Kelvin of neutral. The shift amount for "White as White" remains 0.
- Frequently used image creation: The image creation setting selected most often among the records.
- Only when learning is on are these corrections automatically reflected in suggestions. When learning is off, corrections are 0, and the standard values are used for the mode shift amounts (the shift amounts themselves are effective even when off).

### Shape of the Data

- Record (for 1 record): Scene / expression mode / adopted Kelvin value / 2 axes of correction / aperture / shutter / ISO sensitivity / image creation name / suggested Kelvin value (there are cases where there is none) / Kelvin value of the measurement itself (there are cases where there is none) / location of the 2 images from simultaneous capture (only for records with attachments) / memo / date and time recorded.
- Settings (only 1 is kept): Manufacturer / model name / thinking about noise / blur preference / whether learning is used / display language / update date and time. Whether settings have been saved becomes the determination of whether to show the question on first launch.

## Settings

There are the following 6 items. When saved, they are recorded on the server side and remain even after reopening.

- Manufacturer (8 choices)
- Model name (optional)
- Thinking about noise (2 choices: raise ISO aggressively, on the premise that noise will be processed in development / keep noise down (keep ISO modest))
- Blur preference (blur strongly / normal / focus throughout)
- Learning (switch between use / do not use)
- Display language (Japanese / English)

Initial values (when nothing has been saved yet): The manufacturer is Other / General-Purpose, the model name is empty, the thinking about noise is "raise ISO aggressively," the blur preference is "Normal," learning is used, and the display language is Japanese.

When you change the manufacturer, the notation of the suggested values and the guidance in the help are written to match that manufacturer's naming and menus. While it is Other / General-Purpose, they are written in general terms. The blur preference corresponds to the initial value of the degree of blur in the measurement panel (blur strongly → Make the blur effective, normal → Standard, focus throughout → Show through to the background).

## Operation Help

All explanatory text is gathered here. Its structure is as follows.

- At the head, the explanation of this tool (the same content as the explanation that was at the top of the screen) appears.
- Guidance for the selected manufacturer and model name follows.
- The "Order to Enter" card: 1. Match aperture, shutter speed, and ISO sensitivity (M mode) / 2. Match color temperature (the manufacturer's name for it) / 3. Fine-tune with correction (the manufacturer's name for it) / 4. Select image creation (the manufacturer's name for it) / 5. Take a test shot, check the white on the rear LCD, and, if you like it, record it in this tool.
- Manufacturer-specific body text: How to match color temperature / how to match color correction / image creation settings / how to match exposure / the alternative procedure when direct specification is not possible. The body text has the manuscripts in `docs/help/` as the correct source, and the manuscript of the selected manufacturer goes in as-is (the "Sources" section of a manuscript is a record of verification and does not appear on the screen). When it is Other / General-Purpose, a procedure written in terms common to all manufacturers (exposure / color temperature / with an illustration of the 2 axes of correction / image creation / alternative procedure) appears.
- The section explaining EV and the section of honest notes (the premise of automatic white balance on the smartphone side, that suggested values are a starting point, and that the final judgment is the owner's eyes) appear at the end.
- Finally, a section titled “If the camera won't start” appears. Its text is as follows. “If you press ‘Start camera’ and the camera does not start, check in your phone's Settings → Apps → Muse that Camera is turned on. Once camera access has been set to not allowed, the screen cannot ask you again, so it has to be changed back in the settings. After turning it on, reopen the Muse app and try again. On Android, select ‘Allow only while using the app’ for the camera permission.”
- The reference screen is `docs/reference/help-canon.jpg` (in the case of Canon).

## Language

- The language of the screen is Japanese and English. It switches with the display language in the settings, is saved, and remains even after reopening. Only the camera question screen on first launch is in Japanese, because it appears before the language setting.
- The manufacturer's naming and the names of image creation also switch to each manufacturer's naming in English. For the help body text, Japanese is the master manuscript, and on English screens, English procedure text appears for Canon and General-Purpose (translation of the manuscripts of the other manufacturers is within the scope that the Muse doing the building handles, in accordance with the user's language).

## Comparison with Reference Screens

For fine details of appearance that cannot be fully written in words, the included reference screens hold the correct answers. There is a finishing process in which, after building and after applying an update, each screen is compared with the reference screens and any discrepancies are fixed.

| Reference Screen | Screen |
|---|---|
| reference/onboarding.jpg | Camera question on first launch |
| reference/live.jpg | Live Measurement (before launch) |
| reference/photo.jpg | Measure from a Photo |
| reference/records.jpg | Records and Learning |
| reference/settings.jpg | Settings |
| reference/help-canon.jpg | Operation Help (Canon) |
