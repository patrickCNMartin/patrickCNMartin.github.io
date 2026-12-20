---
title: "AckFinder"
excerpt: "AckFinder: finding publications that credit a core facility."
collection: software
date: 2026-11-01
---

AckFinder finds publications that credit a core facility in their acknowledgements, funding statement or methods. It checks each one against the paper's full text and writes one report per year (Markdown, Excel, CSV).

It is rule-based, with no language model: the same config and the same database contents give the same report. Everything specific to a facility lives in one config file, so any facility can use it.

It was built for the Clinical Proteomics Mass Spectrometry facility at Karolinska Institutet and SciLifeLab, and is also used by other facilities on SciLifeLab's proteomics platform.

## GitHub Page

[AckFinder](https://github.com/lehtiolab/AckFinder)
