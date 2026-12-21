# SigmaOS-at

Manages assistive-technology settings: screen-reader speech (rate/pitch/volume), screen magnifier zoom, high-contrast and colorblind display filters, sticky/repeat/bounce keys, reduced motion, keyboard navigation. Renders AT-SPI/GSettings-style config. JSON persistence.

## Overview

`SigmaOS-at` — Manages assistive-technology settings: screen-reader speech (rate/pitch/volume), screen magnifier zoom, high-contrast and colorblind display filters, sticky/repeat/bounce keys, reduced motion, keyboard navigation. Renders AT-SPI/GSettings-style config. JSON persistence. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
