---
name: zebra-movies-analysis
description: Discover raw zebra/movie experiments, load Suite2p ops/stat/meanImg, optionally interpret SpinesGUI hierarchies, and produce WavEn-style ROI detail plots from zebra movie clips. Use when the user asks to locate experiment roots, inspect Suite2p ROI geometry, resolve movie clips, or describe a synthetic demo that matches requested response characteristics. Do not assume sleep_dendrite_spine_cache.npz or a fixed output directory.
---

# Zebra Movies Analysis

Work from raw zebra/movie data, not from a prebuilt cache. Use this skill to resolve the experiment layout, inspect Suite2p outputs, interpret optional ROI hierarchy files, and reason about WavEn-style movie responses.

## Workflow

1. Start with `lab-data-access` to resolve the experiment root and identify the available files.
2. Inspect the raw experiment root, `recordings/`, `cut/`, and `suite2p/` trees before assuming any file exists.
3. Search for Suite2p `ops.npy` and `stat.npy` in the actual on-disk layout.
4. Load `meanImg` or `meanImgE` from `ops.npy` and ROI contours from `stat.npy`.
5. Treat `nchannels`, `functional_chan`, and plane structure as data-driven; do not assume one plane or one channel.
6. Use `spines-gui-data` only when a conversion file exists and the user needs dendrite/spine or axon hierarchy interpretation.
7. For movie sessions, resolve the clip folder referenced by the trial table, then compute or reuse Gabor-style summaries from the clip content.
8. Save outputs only to the user-specified destination.

## What to inspect

- `*_all_trials.csv`
- `suite2p/plane*/ops.npy`
- `suite2p/plane*/stat.npy`
- `suite2p/**/SpinesGUI/*.npy`
- movie clip folders under `all_movie_clips_bv_sets`

## Output and cache policy

- Do not assume `sleep_dendrite_spine_cache.npz` exists.
- If a cache is present, treat it as an optimization only.
- Do not choose an output directory for the user.
- Do not require a dendrite/spine hierarchy file for soma-only or mixed experiments.

## Demo guidance

If the repository already has a demo utility, use it. Otherwise describe a generic synthetic recipe:

- create zebra-like movie clips with motion and texture statistics similar to the real clips
- create a Suite2p-like `ops.npy` containing `meanImg` and a matching `stat.npy`
- choose ROI layouts for soma, dendrite, spine, axon, or mixed experiments
- plant responses that depend on either state labels or WavEn-style stimulus characteristics
- for stimulus demos, make the response peak around the requested zebra/WavEn characteristics and include matched controls that should not respond
- verify the planted response by checking that the WavEn-style detail plot recovers the intended tuning

## When answering the user

Prefer concrete file paths and conservative interpretation. If a hierarchy file is missing, say so and continue with the raw Suite2p data instead of blocking.
