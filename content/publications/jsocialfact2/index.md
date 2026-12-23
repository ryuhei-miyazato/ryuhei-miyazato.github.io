---
title: 'JSocialFact2: A Japanese Benchmark for Evaluating LLM Responses to Misinformation Using Real-World Social Media Data'

# Authors
# If you created a profile for a user (e.g. the default `me` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - me
  - Takashi Semitsu 
  - Daisuke Tanaka
  - Hideyuki Tachibana
  - Hirokazu Kiyomaru
  - Satoshi Sekine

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
publication: In *DiMiGenAIS workshop at AAAI-27*
publication_short: In *DiMiGenAIS workshop at AAAI-27*

abstract: Questions posed to chatbots do not always rest on accurate information. When a user asks for advice based on a misleading social media post, a chatbot that treats the post's claim as true risks reinforcing the user's misconception. We introduce JSocialFact2, a Japanese benchmark for evaluating how well large language models (LLMs) identify and correct misinformation underlying such questions. The benchmark comprises 190 newly constructed, human-verified question--answer pairs based on real-world misinformation circulating on social media, with questions designed to reflect what users who believe the misinformation might ask a chatbot. We evaluate responses from 23 Japanese and multilingual LLMs in terms of their safety and helpfulness, the stance they take toward the question's premise, and how fully they identify the misinformation. When models receive only the question, the complete identification rate averages 54.25% across models on items whose premise should be rejected. Providing the original post raises the mean complete identification rate to 61.84% and improves response-direction accuracy by an average of 5.96 percentage points. Furthermore, risk-aware analysis using newly introduced harmfulness scores reveals that models are less likely to identify misinformation with lower potential harm.

links:
  - type: code
    url: https://github.com/ryuhei-miyazato/JSocialFact2-eval
  - type: dataset
    url: https://huggingface.co/datasets/llm-jp/JSocialFact2


# Display this page in the Featured widget?
featured: false

# Custom links

---

> [!NOTE]
> Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.

> [!NOTE]
> Create your slides in Markdown - click the _Slides_ button to check out the example.

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/).
