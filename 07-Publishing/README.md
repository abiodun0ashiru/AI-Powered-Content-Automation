# Publishing

## Objective

Record channel releases against their approved assets.

## Implementation

The Hub describes publishing or scheduling through YouTube Studio after owner approval, followed by recording the URL and publication time. The Hub also records owner-approved delivery through vidIQ. Direct YouTube Data API publishing remains pending verification.

## Technical skills

Release controls, publication receipts, and traceability.

## Validation results

The Fed Short is the original proof-of-concept release documented here. The channel owner reported deleting the Space Jam Short after its YouTube link had been verified on December 10, 2026.

| Short | Verification |
| --- | --- |
| The Space Jam Jordan 11s Return Saturday | Previously verified by direct playback. Deleted by the channel owner. The [proof-of-concept preview frame](../screenshots/space-jam-preview.png) remains in the repository. |
| [The Fed Just Raised Rates. Here’s What Changed](https://www.youtube.com/shorts/uZckJS_dNOU) | Listed on the channel’s Shorts tab. YouTube Studio shows Public and Published on December 10, 2026. |

### Verified publishing handoff

The Approval Hub records a December 11, 2026 release for [Keyonte George Stuns the Lakers With 0.2 Seconds Left](https://www.youtube.com/watch?v=ckH1wy7YT3A). The Hub records an Olo-narrated export, owner approval of the exact draft, and a vidIQ publication confirmation. Independent public playback could not be confirmed during this check. The record establishes a completed approval and delivery handoff. Unattended rendering remains dependent on access to the authorized voice integration.

### Publishing fallback and duplicate checks

The Approval Hub records two versions of the federal funding story released on December 12, 2026. It logs the [Senate-passage update](https://www.youtube.com/watch?v=Uf4bzDTJ0ZY) as delivered through vidIQ after owner approval. It logs the [signed-bill update](https://www.youtube.com/shorts/mz4sqQdrCD0) as published through YouTube Studio after exact-draft approval and vidIQ reached its daily limit. Independent public playback was unavailable during this check.

The Hub tracks the Studio upload separately from the unpublished vidIQ draft. Check the existing YouTube upload before retrying a draft for the same version. A separate Studio upload was still processing in the Hub record. Confirm public visibility before marking a processing upload as published.

### Corrected export and release

On December 13, the Approval Hub records owner approval of the exact draft for the corrected Ledger explainer. vidIQ reached its daily limit before submission. The Hub logs a [YouTube Studio release](https://youtube.com/shorts/XJAHI2Ckw9M) and records the unused vidIQ draft as superseded. The earlier v1 export was also superseded. This is the Hub’s release record. Independent public playback was unavailable during this check.

### Long-form release

The Approval Hub records owner approval of the exact draft for [When Could U.S.–India Tariffs Actually Change?](https://www.youtube.com/watch?v=7qNhScoFkdA) and vidIQ confirmation of public release on December 15, 2026, Eastern Time. Independent playback was unavailable during this check.

### Mixed-format batch release

The Approval Hub records owner approval of four exact saved drafts from December 23, covering Shorts and a long-form video. It records three verified vidIQ deliveries before the daily limit and a confirmed YouTube Studio release for the fourth. The fourth vidIQ draft was never submitted. The Hub retained its record so a retry would not create another upload.

## Supporting screenshots

![YouTube Studio showing the Fed Short as Public and Published](../screenshots/youtube-studio-publishing.png)

The screenshot shows the Fed Short’s Studio row. The Space Jam preview frame documents the earlier proof of concept.

See the [screenshot index](../screenshots/README.md) for capture status and the [technical reference](../docs/roadmap.md) for details.
