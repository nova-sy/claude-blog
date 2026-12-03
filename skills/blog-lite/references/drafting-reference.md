# Blog Write: Drafting Reference (trimmed fork)

Detail moved out of `blog-lite/SKILL.md` to keep the entrypoint short. Load it
when drafting.

Removed in this fork: the image/chart/video/internal-link markers, the stages
that resolved them, and section 5f (Internal Linking Zones).

## Outline skeleton (Phase 3)

Create a structured outline before writing. If a template was loaded in Phase 1.5,
adapt this skeleton to match the template's section structure:

```
# [Title as Question - Include Primary Keyword]

## Introduction
- Open with the reader's problem, a useful finding, a concrete example, or an
  optional verified statistic when evidence makes that the strongest hook
- Problem/opportunity statement
- What the reader will learn

> **Key Takeaways**
> - [Core finding with statistic and source]
> - [Second key insight or recommendation]
> - [Third actionable takeaway]
> (Concise bullets sized to the material when a summary helps this content type)

## H2: [Intent-Matched Heading]
- Clear section point with verified support where needed
- Supporting evidence
- Practical advice
- [EVIDENCE-BACKED EXPLANATION placeholder]

## H2: [Intent-Matched Heading]
- Answer-first paragraph
- Analysis and implications
- [EVIDENCE-BACKED EXPLANATION placeholder]

## H2: [Intent-Matched Heading]
- Answer-first paragraph
- Real-world example or case study
- [EVIDENCE-BACKED EXPLANATION placeholder]

## H2: [Intent-Matched Heading]
- Answer-first paragraph
- Step-by-step guidance
- [EVIDENCE-BACKED EXPLANATION placeholder]

## H2: [Intent-Matched Heading]
- Answer-first paragraph
- Forward-looking analysis

## [CTA Section or Inline Placement]
- Place CTA after value delivery, not at arbitrary positions
- Single focused CTA per post (a focused CTA is a design choice, not a measured uplift)
- [CTA: contextual call-to-action matching article topic]

## Optional FAQ Section (only when real reader questions warrant it)

## Conclusion
- Key takeaways (bulleted)
- Call to action
```

Present the outline to the user for approval before writing.


## 5d. Information Gain Markers

Use information-gain markers as optional drafting annotations when the article
contains genuinely original data, transparent first-hand evidence, or
distinctive sourced synthesis. The evidence itself helps readers; the marker is
not a search-engine signal and earns no points by its presence.

Tag each with a comment or visible marker:

- `[ORIGINAL DATA]` - Proprietary surveys, experiments, A/B test results, case
  study metrics the author collected first-hand
- `[PERSONAL EXPERIENCE]` - First-hand observations, lessons learned from direct
  involvement, "when we tried X, Y happened" narratives
- `[UNIQUE INSIGHT]` - Analysis others haven't made, contrarian perspectives
  backed by data, novel connections between existing research

Placement:
- Weave into the body text naturally
- Use as inline comments: `<!-- [ORIGINAL DATA] -->` before the relevant paragraph
- Or as visible callouts if the format supports it:
  ```markdown
  > **Our finding:** [original observation backed by specific data]
  ```
- Use only as many as the supported original material warrants.

## 5e. Evidence-Backed Explanations

For important reusable claims, create a self-contained, evidence-backed
explanation sized to the material.

Guidance:
- Self-contained and understandable in isolation
- Contains a specific claim plus verified support when the claim needs it
- Written in a declarative, quotable style
- Placed within the H2 section body (not as a separate block)

Example:
```markdown
[Verified source title], a [method or sample description] published on [date],
found [specific metric] for [audience or market] ([Source name], retrieved
YYYY-MM-DD). In practical terms, connect the evidence to one action the reader
should take before making a claim or changing a workflow.
```

Do not pad explanations to a fixed length or add them solely to earn readiness
points.
