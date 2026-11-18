# MycoLoop Monitor: live website

This repo is the **published website** for MycoLoop, our FIRST LEGO League Innovation Project: a mycelium (oyster mushroom) food-waste composter that measures nitrogen retention.

**Live site:** https://adityajaindxb.github.io/mycoloop/

## ⚠️ Don't put code here
Everything in this repo (`index.html`, `assets/…`) is **generated automatically** from the website source by `web/scripts/deploy-gh-pages.sh`. Any manual edits are **overwritten** on the next deploy.

**All real code lives in the private source repo [`mycoloop-source`](https://github.com/AdityaJainDXB/mycoloop-source):** firmware, Arduino sketches, website source, iOS app, server and docs.

## For the ESP32 / hardware coder
You have write access to **both** repos. **Push all your work to `mycoloop-source`** yourself (not this one), organised into its folders:
- `firmware/` for the final PlatformIO firmware;
- `arduino/<SketchName>/<SketchName>.ino` for Arduino IDE sketches, one folder each;
- `docs/hardware/` for wiring photos, schematics and calibration notes.

Start with `docs/ESP32_HANDOFF.md` and `docs/CODE_MAP.md` in that repo. Never commit `secrets.h`, Wi-Fi passwords or device keys.

> **FLL evidence of work.** Both repos' commit histories are the team's record for **FIRST LEGO League** judging. They show who built what, when, and how the design changed. Push often, with clear commit messages, and include work-in-progress: test sketches, calibration attempts, failed experiments, fixes and wiring photos.

## Problems or questions
Open an issue on [`mycoloop-source`](https://github.com/AdityaJainDXB/mycoloop-source/issues/new) (preferred), or text or email the project owner.
