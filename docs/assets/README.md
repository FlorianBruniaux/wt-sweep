# README illustrations

[Documentation index](../README.md) · [Project overview](../../README.md)

## Current English README infographic

![Choose scope, collect evidence, classify conservatively, then review the report.](wt-sweep-overview.jpg)

Generated on 2026-12-01 with Gemini 3 Pro Image in an ivory, graphite and orange
paper style. The reviewed second response is a native 1264 × 848 JPEG. Only the
English README uses it. No crop, retouching or upscaling was applied.

The [source facts and provenance](wt-sweep-overview.md) connect each claim to the
public revision, explain the four arrows and record the rejected first response.
The [accepted prompt](prompts/wt-sweep-overview.en.txt) and
[generation record](wt-sweep-overview.generation.json) retain the closed text
inventory, hashes, review limits and cost estimate. This session used two image
calls, estimated at $0.268 for image output alone. Actual billed usage is unknown.

The French README keeps the previous image below. Existing Mermaid diagrams,
the technical SVG and HTML screenshots are retained.

## French README and previous English infographic

![Find worktrees, measure their size, check Git and local files, then read the review.](storage-review.jpg)

The French README retains this Gemini illustration, generated on 2026-10-09.
The English README used it before the replacement above. It follows the dark technical graphics in the locally inspected
yt-insights and Paper Insights READMEs. Agent Router informed the short product
promise, command examples and separation between workflow and evidence.
Only the text brief was sent to Gemini, without private repository data.

The four stages describe the user journey: find, measure, check and review.
They do not represent collection timings. The three current verdicts are
`keep`, `verify` and `cleanup_candidate`; usage remains to confirm for candidates.
The footer distinguishes measured size from recoverable space. The
[disk contract](../disk-usage.md) and [triage policy](../contracts.md#triage-policy)
remain the source of those claims. This is an illustration, not a screenshot.

- [Generation prompt](storage-review.prompt.md): 18 visible strings, four stages
  and three directed arrows.
- [Generation and QA record](storage-review.generation.json): model, hashes,
  native dimensions, accepted deviations and cost estimate.
- [Delivered JPEG](storage-review.jpg): 1376 × 768 pixels, 522,433 bytes,
  byte-identical to the native response. No crop, retouching or upscaling.

One image request succeeded. An earlier local launch could not find Node and
made no provider request. Text and arrows were inspected at native size and at
960px width. The footer is side by side rather than stacked, and the background
is lighter charcoal; both are accepted layout variations. Live GitHub rendering
and independent review have not been checked. The old images below are retained.

The incremental and cumulative image-output estimate for this visual is $0.134,
using the [official standard 1K/2K rate](https://ai.google.dev/gemini-api/docs/pricing)
checked on 2026-10-09. Including the three historical responses below gives an
estimated $0.536 for recorded image output. Input, text/thinking, grounding and
taxes are excluded. Actual billed usage is unknown.

## Current HTML report

The English and French READMEs retain expandable captures of the native HTML report in
[light](report-light.png) and [dark](report-dark.png) BoldGuy themes.
They show a disposable synthetic Git family, not private worktrees.
The report was captured on 2026-10-08. The presentation changes were merged by
[PR #18](https://github.com/FlorianBruniaux/wt-sweep/pull/18); #16 is closed.
These dated captures retain their original provenance. They do not demonstrate
the later targeted disk selection or discovery checkpoints.

The demo contains four worktrees: the main checkout, a clean linked worktree at
the target commit, an untracked note and a branch with unmerged work. The CLI
reports three `keep` and one `cleanup_candidate`. It still requires a usage
check; the report does not authorize removal.

The fixture builds on `HistoryFixture` in `tests/inventory_support.py`.
The command shape is `review --repo FIXTURE --target refs/heads/main --disk-usage --summary --html --run-dir OUTPUT`. The before/after filesystem manifest is
identical, HTML verdicts match JSON, and every published artifact matches its
receipt size and SHA-256. The screenshots are native Chromium captures, without
image generation or changes to the report contents. The [capture record](report-captures.json)
names the viewport, dimensions, binary/report hashes and image hashes. Overview
images show a 1440 × 800 viewport; detail images capture the full family section
(1136 × 1427). Both themes were inspected at native size. All four rows remain
in the source report; the overview screenshot only shows its summary.

Workflow and classification remain editable Mermaid diagrams in both READMEs.
Older SVG and Gemini images stay below as historical records; their earlier
classification labels do not describe the current triage policy.

## Historical Git integration illustration

The project README previously used this example to show why a Git integration
observation does not establish preservation of local files. The
[disposable demo](../getting-started.md#disposable-demo) creates both observations:
the worktree HEAD matches `refs/heads/main`, while `notes.txt` is untracked.
`scan --local` records its hash and metadata without copying its contents.

![The same commit is referenced by main and the worktree HEAD, while notes.txt remains an untracked local file.](git-and-local-work.svg)

[Editable SVG](git-and-local-work.svg), 1600 × 944. It uses the dark navy panels,
monospace text and mint/amber accents of the Agent Router examples supplied in
the conversation. Text and shapes are authored directly in SVG, with no external
fonts, scripts, images or image-generation call. The SVG includes a title and
description; the README also provides descriptive alt text.

The text describes the demo and the [manifest contract](../contracts.md#inventory-and-local-manifests).
The lower banner states the current [preservation limits](../decisions/apply-readiness.md).
The SVG retains the historical `integration_observed` label. Current
`triage/1` instead retains a worktree with observed untracked work as `keep`.
It is archived here rather than used to describe the current interface.

Reviewed on 2026-10-05 at native size and at 860px README width. All 21 text
elements fit the canvas and their panels. Replaying the disposable demo
reproduced `identical_commit` against `refs/heads/main` and the `untracked`
35-byte note; its recorded SHA-256 matched the file on disk.

## Previous workflow infographic

Generated with Gemini 3 Pro Image and reviewed on 2026-10-05. The third response
was accepted and used in the project README before the SVG above replaced it.
The two earlier drafts remain recorded with their defects.

![Worktree Sweep workflow: explicit scope, inventory, Git checks and review; a matching HEAD can coexist with local notes that need preservation.](worktree-sweep-workflow.jpg)

### Intent and source claims

Explain the read-only journey from explicit scope to inventory, Git relationship
checks and review. The separate example shows a HEAD matching an integration
branch while an untracked local note remains. This follows the
[disposable demo](../getting-started.md#disposable-demo).

The optional forge input is a captured export. Files and index are optional
inventory evidence. Unknowns remain visible, and backup, restore and removal
remain unavailable. The [CLI](../cli.md) and [evidence contracts](../contracts.md)
define these limits; the illustration does not replace them.

The visual references were the workflow graphic in
[yt-insights](https://github.com/FlorianBruniaux/youtube-video-insights) and the
terminal presentation in Agent Router, a private repository inspected locally.
The yt-insights reference was also inspected locally. Only the text brief was
sent to Gemini. The accepted render uses a navy header and white content area,
a cosmetic departure from the fully dark brief that preserves clear contrast.

### Editable sources and provenance

- [Accepted generation brief](worktree-sweep-workflow-v2.prompt.md): closed text
  inventory, layout, four directed edges and product boundaries.
- [Requested dark-theme brief](worktree-sweep-workflow-v3.prompt.md): AgentSec-style
  revision prepared on 2026-10-05 and not executed. The project README now uses
  native HTML captures; the historical image here remains the third response.
- [Original brief](worktree-sweep-workflow.prompt.md): retained for attempts 1–2.
- [Mermaid source](worktree-sweep-workflow.mmd): editable logical content and the
  separate local-preservation example.
- [Generation record](generation.json): model and CLI hash, prompt hashes, call
  authorization, native hashes, outcomes, metadata, QA and final image hash.
- [Delivered JPEG](worktree-sweep-workflow.jpg): 1376 × 768 pixels, byte-identical
  to the accepted native response. No crop, stretch, upscale or retouching.

### Observed review

The accepted image contains the 23 specified labels once, with no added textual
annotations. Classification labels sit below the empty report pictogram. The
four arrows have the specified direction and endpoints; the local example has
no connector to the workflow. All text was checked at native size and at 960px
README width. This is an assistant visual check, not an independent review or a
runtime validation of the product.

The request specified 16:9; the provider returned 1376 × 768. Native dimensions
are retained. A smaller copy was used only for the readability check.

### Attempt history and cost

| Attempt | Native output | Outcome | Estimated image output |
| --- | --- | --- | --- |
| 1 | [JPEG, 1376 × 768](history/workflow-attempt-01.jpg) | Rejected: added HEAD and commit annotations in the example icon. | $0.134 |
| 2 | [JPEG, 1376 × 768](history/workflow-attempt-02.jpg) | Rejected: duplicated classification labels inside the icon; Active missing from the main rows. | $0.134 |
| 3 | [JPEG, 1376 × 768](history/workflow-attempt-03.jpg) | Accepted after an explicitly authorized extra call and a revised standalone brief. | $0.134 |

Attempt 1 was renamed from .png to .jpg to match its actual MIME; its bytes were
unchanged. Both original briefs and all three native responses are preserved.
No further attempt for this historical visual is planned.

Google lists standard image output at $0.134 for 1K/2K on the
[official pricing page](https://ai.google.dev/gemini-api/docs/pricing), checked on
2026-10-05. The latest response adds an estimated $0.134; cumulative image output
is estimated at $0.402. Input, text/thinking, grounding and taxes are excluded.
Actual billed usage is unknown because the CLI does not expose provider usage
metadata. Three final image responses are observed; that count is not a bill.
