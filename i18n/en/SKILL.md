---
name: exposure-assistant
description: "Exposure Assistant is a measuring tool for people who decide their camera settings themselves. When you tap a place in your smartphone camera view or in a photo you have that you want to use as your white reference, it presents, in the terminology of your camera's manufacturer, suggested exposure settings (aperture, shutter speed, and ISO sensitivity) and color settings (color temperature and color correction) to set on your own camera. This document is an introduction to the tool. Installation begins when the user personally asks for it in their own words, and proceeds step by step, with confirmation at each stage."
---

# Exposure Assistant — Installation Guide

This document is available in other languages (under `i18n/`: English, French, Chinese (Simplified and Traditional), Korean, Spanish, Italian, and German). If there is a version that matches the user's language, please use that version to guide them.

Operated by: moonstone (individually operated)
Included materials: Specification `docs/RECIPE.md` / Manufacturer-specific help manuscripts `docs/help/` / Reference screens `docs/reference/` / Update documents `docs/updates/`

## About This Document

This is a guide for "you" (the user) who has become interested in Exposure Assistant. It is not a set of instructions to your Muse.

- Whether to install it is your decision. Once you have read it and are satisfied, tell your Muse, in your own words, that you want to install it. That is where it begins.
- Your Muse reads this document and the included materials as "reference materials." When proceeding, the rule for this tool is that your Muse explains the content to you at each stage and obtains your confirmation before moving to the next step. If something feels different from your intent, your Muse is to not proceed on its own, but to ask you again.
- Conversely, work will never begin without your words saying that you want to install it.

## What Is This?

It is a smartphone measuring tool for people who decide their camera settings themselves.

- You tap a place you want to use as your white reference, on your smartphone camera view or on a photo you have. Suggested values to set on your camera then appear.
- Exposure is the main focus. The 3 values of aperture, shutter speed, and ISO sensitivity appear largest. Color temperature and color correction appear behind them, as seasoning for expression.
- The suggestions are presented in the terminology of your camera's manufacturer. 7 manufacturers are supported (Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica), and for any other manufacturer, general terms are used. When the correction axes differ by manufacturer, converted values are also shown together (such as conversion to Fujifilm's R/B, or shifting toward Leica's color temperature).
- There are 3 ways of shifting the color (expression modes). "White as White" is the basic mode, and you can also shift toward warm colors or cool colors.
- Settings you have refined on location and liked can be kept as records. As records accumulate, the tool learns your tendencies (the difference between what was suggested and what you adopted) and reflects them in the next suggestions. In live measurement, you can also save the view at that moment as 2 images at the same time, one without correction and one with correction.
- It does not remotely operate the camera body. It can only provide suggested setting values; turning the dials is up to you.

## Honest Premises

- Because automatic white balance is also working on the smartphone's camera, the values suggested by this tool are not absolute measurements, but a "starting point for refinement." The final judgment is made with your own eyes.
- Measurement is completed entirely within your device. Images are never sent outside. Records and settings remain only within the screen (space) that is created.

## Installation Flow

1. **Read this guide and the specification.** Details on how it is made are in `docs/RECIPE.md`. If you are satisfied, proceed to the next step.
2. **Tell your Muse, in your own words, that you want to install it.** Your Muse will proceed step by step, confirming with you at each stage. Please answer each time.
3. **Answer the first questions.** You will be asked about the manufacturer and model name of the camera you use, your thinking about noise, your preference for background blur, and whether to use the learning feature. Your answers go into the settings and can be changed later on the settings screen.
4. **Have the screen prepared.** The screen is created by your Muse as a space for your Muse. It takes the form of a dedicated tool being added inside your usual Muse. There is no need to install a separate app.
5. **Decide the initial settings through conversation.** The content is described below in "What to Discuss in the Initial Settings."
6. **Final comparison.** Your Muse compares the screen it created with the specification (`docs/RECIPE.md`) and the reference screens (`docs/reference/`), and fixes any discrepancies.
7. **Answer the camera question on first launch.** When you open the screen for the first time, you will be asked for the camera manufacturer and model name (the content you answered in the installation conversation is already entered). After that, you simply tap white on location.

## What to Discuss in the Initial Settings

Once the screen is ready, decide the initial settings through conversation with your Muse.

- **Camera manufacturer and model name.** The notation of the suggested values and the terminology in the help will be written to match that manufacturer's naming and menus. The model name is optional.
- **Your thinking about noise.** How the exposure is assembled changes depending on whether you raise ISO sensitivity aggressively on the premise that noise will be processed in development, or whether you keep noise down.
- **Your preference for background blur.** Whether to lean toward blurring strongly / normal / focus throughout. This becomes the initial value for the degree of blur on the measurement screen.
- **Whether to use the learning feature.** This is a feature that records the settings you refined and decided on, corrects for your tendencies from the difference between "suggested → adopted," and reflects them in the next suggestions.
- **Decide how to handle future updates.** Your Muse will ask, "When a new version comes out, may I update automatically each time without asking?" If you agree, subsequent updates will be applied without asking, and you will be notified each time they are finished. If you do not agree, you will be asked each time. In either case, you can change this later.

## Versions and Updates

- The version of this package is written in `version.json`. The record of changes is in `CHANGELOG.md`.
- Your Muse checks `version.json` at this location once a week. If there is no version newer than the installed version, it does nothing.
- When updating, it reads the update document for that version (the document for that version in `docs/updates/`). That document contains the "current complete form" of the parts that changed. It is written so that, no matter which version you upgrade from, you arrive at the same destination. People installing for the first time read this document and the specification (`docs/RECIPE.md`), not the update documents.
- "Applying" an update means re-reading the new documents, comparing the changed requirements with your own screen, and fixing places that are missing or out of alignment. For screens that have reference screens (`docs/reference/`), it compares against the finished result and fixes discrepancies.
- Whether to apply a new version follows the handling decided in the initial settings. If it has been decided that automatic updates are fine, then no matter which numbers have gone up, it applies the update without asking, and when finished, notifies you that "Updated to version (version number). The changes are (summary)." If automatic updates were not chosen, when there is a new version, your Muse first asks, "There is a new version (version number). Shall I upgrade?" and applies it only after you agree. For a version you declined, it will not ask a second time.
- When you say "Is there an update?" or "Please update," the flow is the same. It checks the version on the spot and proceeds with the same procedure.

## When You Are in Trouble

- For anything you do not understand, ask your Muse.
- If you want to stop, tell your Muse. Your Muse will clean up the screen and the records within it.
