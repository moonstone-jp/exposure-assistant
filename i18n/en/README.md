# Exposure Assistant

A smartphone measuring tool for people who decide their camera settings themselves. When you tap a place you want to use as your white reference, on your smartphone camera view or on a photo you have, suggested values to set on your own camera appear.

Exposure is the main focus. The 3 values of aperture, shutter speed, and ISO sensitivity appear largest. Color temperature and color correction appear behind them, as seasoning for expression.

- The suggestions are presented in the terminology of your camera's manufacturer. The supported manufacturers are the 7: Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica. When the correction axes differ by manufacturer, converted values are also shown together.
- There are 3 ways of shifting the color (expression modes): "White as White," "Warm Colors," and "Cool Colors."
- Settings you have refined on location and liked are kept as records, and as records accumulate, the tool learns your tendencies and reflects them in the next suggestions.
- It does not remotely operate the camera body. It can only provide suggested setting values. Because automatic white balance is also working on the smartphone side, the suggested values are not absolute measurements, but a "starting point for refinement," and this is a tool where the final judgment is made with your own eyes.

Your screen is created as a Muse space. It takes the form of a dedicated tool being added inside your usual Muse. There is no need to install a separate app. Measurement is completed within the device, and images are never sent outside.

Operated by: moonstone (individually operated)
License: Apache License 2.0 (included `LICENSE`)

> Muse is a service of Meta. Exposure Assistant is an unofficial tool created individually by moonstone and is not affiliated with Meta.

## To Install

First, please read the guide for people installing it.

- **Installation guide: [SKILL.md](SKILL.md)**
- Details on how it is made are in the specification [docs/RECIPE.md](docs/RECIPE.md).

Installation begins when the person installing it tells their own Muse, in their own words, that they want to install it. Your Muse creates the screen as your space, confirming with you step by step.

## How to Import

This location is distributed in the Agent Skills format (a set with `SKILL.md` as the entry point).

Place the entire folder containing `SKILL.md` into your agent's skills location. The name of the location differs by agent (for example, for Claude Code, a location such as `~/.claude/skills/exposure-assistant/`). Please also place the included `docs/` together, without changing the folder arrangement.

## Contents

| Location | Contents |
|---|---|
| `SKILL.md` | Entry point. Guide to the tool and its rules |
| `docs/RECIPE.md` | Specification (screen requirements, calculations for measurement, exposure, and learning, manufacturer-specific notation and conversion, and the compare-and-fix process) |
| `docs/help/` | Manufacturer-specific help manuscripts (for 7 manufacturers, plus a table of contents). The body text of the help screen |
| `docs/reference/` | Reference screens (6 screenshots from the original author's actual device) |
| `docs/updates/` | Update documents for each version (the current complete form of the parts that changed) |
| `version.json` | Current version |
| `CHANGELOG.md` | Record of changes |

## About Versions

Versions are published in `version.json`, and the record of changes is placed in `CHANGELOG.md`.

How updates are handled is decided only once, in the initial settings. If you decided that automatic updates are fine, subsequent updates will be applied without asking, and you will be notified each time they are finished. If not, when there is a new version, the Muse that installed it proposes it to the user and applies it after obtaining agreement. When updating, it reads the update documents for each version (`docs/updates/`), and goes as far as comparing the screen with the specification and reference screens and fixing it.

## Operation

Operated by: moonstone (individually operated)
