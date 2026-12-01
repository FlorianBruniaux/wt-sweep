# Worktree Sweep overview: facts and provenance

[Asset index](README.md) · [English README](../../README.md)

The [overview image](wt-sweep-overview.jpg) describes the public source revision
[`ce89bf7`](https://github.com/FlorianBruniaux/wt-sweep/tree/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6).
It was generated on 2026-12-01. The image is an explanatory illustration, not a
product screenshot or a new runtime qualification.

## Public fact inventory

| Visible claim | Owning public source at the revision above |
| --- | --- |
| You choose a repository or explicit roots and confirm integration refs. | [README: scope to report](../../README.md#how-it-works), [CLI options](../cli.md). No integration branch is guessed. |
| The CLI discovers Git families and worktrees, retaining coverage gaps. | [Discovery contract](../contracts.md), [architecture](../architecture.md). A completed walk is not a machine snapshot. |
| The CLI collects Git history and local files, with optional disk measurements. | [Review options](../../src/main.rs), [bounded collection](../collection-performance.md). The arrows show the reading flow, not phase timings. |
| Retention reasons take priority. | [`keep_reasons` and `judge`](https://github.com/FlorianBruniaux/wt-sweep/blob/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6/src/review.rs#L2126), [triage policy](../contracts.md#triage-policy). Positive retention reasons remain decisive with incomplete evidence. |
| `keep` means a retention reason was found. `verify` means required evidence is unestablished. | [`judge`](https://github.com/FlorianBruniaux/wt-sweep/blob/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6/src/review.rs#L2180). Missing, incomplete or inconsistent evidence can leave conditions unestablished. |
| `cleanup_candidate` requires C1-C5, with usage still to confirm. | [C1-C5](../contracts.md#triage-policy), [`c1` through `c5`](https://github.com/FlorianBruniaux/wt-sweep/blob/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6/src/review.rs#L1987). It also requires no positive retention reason. |
| A matching HEAD with an untracked note remains `keep`. | [Disposable demo](../getting-started.md#disposable-demo), [`local_keep_reasons`](https://github.com/FlorianBruniaux/wt-sweep/blob/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6/src/review.rs#L2109). This documented example was not replayed for the illustration change. |
| You review HTML, text and JSON, read reasons and gaps, then choose checks. | [Read the result](../../README.md#read-the-result), [HTML report](../../README.md#html-report). The CLI computes verdicts, a human reviews them. |
| Logical and allocated sizes do not establish APFS savings. | [Disk measurement limits](../disk-usage.md). No recoverable-space figure is claimed. |
| Finite budgets preserve unknowns. The macOS CLI has no backup, restore or removal. | [Read-only boundaries](../../README.md#roadmap-and-validation), [`apply` refusal](https://github.com/FlorianBruniaux/wt-sweep/blob/ce89bf76dceee5f9e3ec0a9d56e00f2ea4ecbbc6/src/main.rs#L164). No future capability is shown as delivered. |

C1 requires a present linked worktree with current identity, protection and
operation checks. C2 requires verified integration into an explicit target.
C3 requires complete, clean local evidence. C4 requires private-history roots
covered by retained refs. C5 requires consistent current evidence and final
checks. The image summarizes these as C1-C5, leaving their full contract linked.

## Direction and review

The supplied DPR reference informed only the ivory paper, graphite sketches,
orange classification panel, strong condensed headings and offset card shadows.
Its functional content was not reused. Only this project's public facts and the
text art direction were sent to Gemini, without a reference-image upload.

The diagram has four directed edges: choose to discover, discover to collect,
collect to classify, and classify to review. Verdicts are alternatives, with no
arrows between them. The example and limit cards have no connectors.

Attempt 1 was rejected because miniature arrows and a folder loop inside its
pictograms violated the four-arrow inventory. Its [native JPEG](history/wt-sweep-overview-attempt-01.jpg)
and [original brief](prompts/wt-sweep-overview-attempt-01.en.txt) are retained.
The [second standalone brief](prompts/wt-sweep-overview.en.txt) explicitly forbids
arrows inside sketches. The second response passed assistant visual review at
native size and at 1000 px display width: all visible strings, C1-C5, verdicts,
example, boundaries and four arrow directions were checked. It has no extra
labels or loops. Graphite connectors with orange endpoints and monospace
secondary text are accepted cosmetic variations.

Both responses were JPEG bytes written by the CLI under a PNG extension. The
retained files use `.jpg` with their original bytes. Native dimensions are
1264 × 848. No crop, stretch, retouching or upscaling was applied. A resized copy
was used only for the readability check. The delivered JPEG was opened again
after integration. This is assistant self-review, not independent review.
Live GitHub browser rendering and product runtime were not validated here.

## Calls and cost

The [generation record](wt-sweep-overview.generation.json) contains the CLI,
prompt and image SHA-256 hashes. Two calls returned one final image each.
The automatic two-attempt ceiling is exhausted. No further call is planned.

Google's [official standard price](https://ai.google.dev/gemini-api/docs/pricing#gemini-3-pro-image),
checked on 2026-12-01 for `gemini-3-pro-image`, is $0.134 per 1K/2K image.
Incremental estimate for the accepted second response: $0.134. Cumulative estimate
for this replacement: $0.268. The four older responses recorded in this directory
add $0.536, for $0.804 of recorded image-output estimates across these assets.
Input, text/thinking, grounding and taxes are excluded. Actual billed usage is
unknown because the CLI does not expose provider usage metadata.

The French README keeps `storage-review.jpg`. No separate French infographic
existed for this design and none was generated. Earlier workflow images, editable
Mermaid sources, technical SVG and native HTML captures remain unchanged.
