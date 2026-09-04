# OpenStation taste review

This records the earlier nine-capture candidate. The later publishing workflow, contrast/alignment fixes, refreshed asset hashes and ten-image set are recorded in [Publishing visual review](Taste-Review-Publishing).

## Decision

- Verdict: **ship for release-candidate documentation**, not general-availability certification.
- Winner: current native Fleet windows, tightly framed for single-window illustrations; full-desktop composition for two-site work.
- Intended context: an agency desktop and the consumer README, including narrow README previews.
- Confidence: medium. Actual runtime evidence and accessibility checks are available; no new human approval or independent design panel is claimed.

## Why this wins

The site name stays prominent above the work, and OpenStation owns the title bar, tabs, forms, tables, and controls. The interface reads as part of one desktop instead of a second dashboard inside it. Restrained borders, aligned filter controls, and a single accent keep the operational content in front. Tighter screenshot framing makes that hierarchy survive a README thumbnail without changing the UI or hiding reported errors.

## Protect

Independent, bounded, clearly named site windows. Keep the real native components and theme tokens, source-editor disclosure, and separate explicit save action. Do not replace working controls or health findings with marketing mockups.

## Refine

1. Before public launch, repeat the captures on a verified public hosting pair. The local demo honestly shows Core's authenticated loopback timeout; do not paint it green for a promotional image.
2. Future copy polish can turn remaining raw Core status labels (`future`, `publish`, `hold`) into familiar publishing labels without changing the underlying values.

## Panel evidence

These are separate review lenses used by the implementing agent, not a claim of independent reviewers.

- First impression: site identity, selected work tab, and primary action establish the hierarchy quickly. The first full-desktop single-window captures had too much empty space.
- Blind pairwise comparison: a randomized neutral-labelled contact sheet compared the previous committed hub capture and the initial new capture. Option A was preferred for framing and readability; revealing the key identified it as the baseline. Because the reviewer knew the implementation, this is not independent blinded evidence. The new captures were reframed in response rather than treating newer as automatically better.
- System coherence: hub, inbox, client workspace, search, connection, content, source editor, Explorer, and two-site views share the shell's native controls and theme palette.
- Adversarial critique: repeated reported health warnings can look like broken connections even when authentication works. The source editor is technical, not a visual block editor. Neither limitation is hidden in the README.
- Context proof: real Chromium captures inspected at native size and as a nine-image thumbnail contact sheet. Final single-window images retain the complete native frame; the two-site example shows both windows and the desktop. Collection control bottoms differed by no more than two pixels in the browser test. The ten-test suite included axe WCAG A/AA checks for hub and managed windows.
- Meaningful disagreement: the older capture initially beat the new one on framing. The current interface wins after tightening the capture, but a healthy real-host capture remains preferable for a launch hero.

## Objective blockers

No accessibility violations or blocking control clipping were observed in the tested views. Longer editors and narrow tab bars scroll normally; this is not a claim that all hosting/theme/viewport combinations were checked. Production hosting compatibility, dependency distribution, and recovery remain [launch gates](Launch-Checklist).

## Evidence and provenance

- Fleet `0.9.0-rc.1`, locally installed from the candidate ZIP; no public release asserted.
- Fresh OpenStation trunk `9bac9176b26a6228e3e57c9a7c8f11f586063afd`; no upstream source changes or PR.
- Loaded CSS SHA-256: `d34dd59dae04a53055c8d374822af4c785c487849317a50e5a3cd14d7c167889`.
- Loaded JavaScript SHA-256: `f7feac0a865fa19357bdac1690e446782b94b942eb89cd891d98279288357958`.
- `tests/e2e/screenshots.js` compares each fetched asset hash with the working tree before reporting success.
- Nine fresh captures in Fleet's `assets/screenshots/`: hub, inbox, search, client workspaces, connection, content list, source editor, Explorer, and multiple sites. The README now includes the source-editor capture.
- Demo names: Cedar Street Studio, Harbor Arts Center, and Harbor Arts Journal. Source content and comment examples are local fixture material; authorization screens, credentials, and callback URLs are excluded.
- Screenshots are actual browser captures, not generated or composited interfaces. Window geometry and screenshot cropping use the public framework/browser APIs.

## Calibration record

- Human choice: none supplied for this candidate.
- Human reason: prior requests emphasized OpenStation-native windows, no full-width window, and aligned buttons.
- Rejected alternatives: classic wp-admin framing, full-width Fleet, empty-desktop-heavy single-window captures, and artificially green health indicators.
- Agent recommendation: use the revised candidate captures now; obtain human approval and real-host launch evidence before promotion.
- Override: no new human override.
- Reference examples to add or retire: retain native multi-window identity and the compact baseline framing as references; retire stale screenshots after candidate publication.
