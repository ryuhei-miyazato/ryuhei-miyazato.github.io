---
title: 'Detecting Hallucinations on the Fly with Ensembles of Linear Probes'

# Authors
# If you created a profile for a user (e.g. the default `me` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - me
  - Shunsuke Kitada
  - Satoshi Hara

# Author notes (optional)
author_notes:

date: '2026-12-01T00:00:00Z'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-12-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: preprint
publication_short: preprint

abstract: Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI. Existing internal-representation-based detectors achieve strong accuracy but often require costly post-generation processing. We propose \textbf{FLEET}, a hallucination detection method that selectively ensembles linear probes trained on diverse internal representations and applies them on the fly during generation. By combining informative probes, FLEET achieves high detection accuracy without relying on large nonlinear classifiers. Crucially, FLEET exploits probe linearity to accumulate scalar scores during generation without storing high-dimensional activations, preserving the predictions of its offline counterpart. Experiments across three benchmarks and three LLMs show that FLEET matches or outperforms existing internal-representation-based baseline in all nine settings. FLEET introduces only 0.9\% generation-time overhead on average, with no measurable increase in peak GPU memory. These findings demonstrate that accurate hallucination detection can be achieved during LLM generation with negligible computational overhead.


# Display this page in the Featured widget?
featured: false

links:
  - type: pdf
    url: https://arxiv.org/pdf/2612.34542
  - type: code
    url: https://github.com/ryuhei-miyazato/FLEET
---

> [!NOTE]
> Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.

> [!NOTE]
> Create your slides in Markdown - click the _Slides_ button to check out the example.

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/).
