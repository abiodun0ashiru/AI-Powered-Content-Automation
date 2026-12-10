# Architecture

The diagram represents the workflow reported in the original project record. Arrows describe editorial handoffs. API transport, automatic triggers between tools, and deployment details require separate evidence.

```mermaid
flowchart TD
    A["ChatGPT Automations — recurring editorial preparation"] --> B["ChatGPT — topic research and script"]
    B --> C["ElevenLabs — narration"]
    B --> D["Select topic-matched visuals"]
    C --> E["Assemble short and align captions"]
    D --> E
    E --> F["ChatGPT Pages — final review"]
    F --> G{"Editorial decision"}
    G -->|Revise| B
    G -->|Approve| H["Eligible for channel release"]
```

The review decision is a reported editorial control. The revision arrow shows the expected review loop. GitHub has no run record demonstrating a rejection, an approval, or a release.

| Handoff | Data passed | Validation point |
| --- | --- | --- |
| Preparation to drafting | Candidate topic and research | Confirm that claims can be checked against sources |
| Drafting to production | Script text and visual cues | Confirm pronunciation, narration text, and sourcing |
| Production to review | Draft video with narration, captions, and visuals | Review the exact video revision and supporting notes |
| Review to distribution | Publication decision tied to a video revision | Confirm approval and record the resulting video URL separately |

The project record describes external services for scheduling, generation, and review. Keep credentials and private inputs within authorized service accounts. The public GitHub repository holds documentation and can hold sanitized evidence.

Planned additions include Creatomate rendering, possible n8n orchestration, and a verified YouTube Data API release step. See the [roadmap](roadmap.md) for delivery criteria and [workflow details](workflow.md) for the current process.
