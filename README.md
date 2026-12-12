# WHATSPOPPINGNOW | AI-Powered Content Automation

WHATSPOPPINGNOW is a short-form digital media project with a current editorial focus on technology, AI, cybersecurity, crypto, quantum computing, science, politics, U.S. national news, and international affairs. The scheduled workflow also covers pop culture, sports, celebrity and hip-hop news, business, and significant viral current events. Its content workflow uses AI to prepare research, scripts, and narration, with editorial checks and approval controls before publication. The goal is to reduce repetitive production work while keeping accuracy and release decisions with the editor.

**Status:** Active development. The project began in December 2026. This repository contains the portfolio documentation. Two scheduled editorial runs were verified against the Approval Hub. The original project record supplies additional implementation context.

## Editorial shift from general news to tech

WHATSPOPPINGNOW started with general news, current events, and entertainment. The Space Jam and Federal Reserve prototypes document that earlier phase. The channel now focuses on technology news, including AI, cybersecurity, crypto, quantum computing, and science. The current workflow also explicitly covers politics, U.S. national news, and international affairs. It uses official records and independent reporting to verify material claims.

The research workflow now prioritizes stories with a concrete viewer takeaway, such as a software change, a security update, or a research result whose practical significance can be explained. Earlier batches and previews document how the workflow developed.

## Workflow at a glance

1. Use recurring ChatGPT Automations to prepare editorial batches.
2. Use ChatGPT for topic research and script drafting.
3. Generate narration with a personalized ElevenLabs voice and assemble it with timed captions and topic-matched visuals.
4. Prepare the finished short for editorial review in ChatGPT Pages. The editor controls the publication decision.

**Proof of concept:** Space Jam (34 seconds) and Federal Reserve Rate Hike (31 seconds) reached final review preparation. Both are described as using AI narration, synchronized captions, and relevant visuals. The previews originated in a separate manual batch. Studio shows the Fed Short as Public and Published. The channel owner later deleted the Space Jam Short. See [Publishing](07-Publishing/README.md) for the evidence. Efficiency measurements remain pending. [Evidence and capture checklist](evidence/README.md)

| Component | Project status |
| --- | --- |
| ChatGPT research and script drafting | Reported implemented |
| ChatGPT Automations | Active schedule and two completed editorial runs verified |
| ElevenLabs narration and short-form assembly | Reported used in both proof-of-concept cases |
| ChatGPT Pages | Review queue and both prototype statuses verified |
| YouTube | Fed Short verified in Studio. Space Jam Short deleted. |
| Creatomate and n8n | Planned rendering integration and proposed orchestration |
| YouTube Data API | Automated publishing pending verification |

## Technical walkthrough

| Document | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Workflow diagram, handoffs, and release boundary |
| [Workflow](docs/workflow.md) | Scheduling, research, scripts, narration, assembly, and approval |
| [Evidence](evidence/README.md) | Proof-of-concept record and checklist for screenshots |
| [Security](docs/security.md) | Editorial controls, secrets, untrusted sources, and media rights |
| [Testing](docs/testing.md) | Validation cases and a plan to measure production time |
| [Roadmap](docs/roadmap.md) | Priorities and acceptance criteria for future integrations |

This project illustrates workflow design, generative AI prompt design, multimedia production, and editorial quality control.

[Original project record](https://github.com/abiodun0ashiru/AI-Powered-Content-Automation/blob/61430ec1cbfaef68a32c044cbf6e3e934cff83b2/README.md) · [Channel listed in the project record](https://www.youtube.com/@WHATSPOPPINGNOW)

## Repository directory structure

| Directory | Focus |
| --- | --- |
| [00-System-Architecture](00-System-Architecture/README.md) | System architecture |
| [01-Automated-Research](01-Automated-Research/README.md) | Automated research |
| [02-AI-Script-Generation](02-AI-Script-Generation/README.md) | AI script generation |
| [03-Voice-Synthesis](03-Voice-Synthesis/README.md) | Voice synthesis |
| [04-Multimedia-Production](04-Multimedia-Production/README.md) | Multimedia production |
| [05-Workflow-Orchestration](05-Workflow-Orchestration/README.md) | Workflow orchestration |
| [06-Human-Approval](06-Human-Approval/README.md) | Human approval |
| [07-Publishing](07-Publishing/README.md) | Publishing |
| [08-Security-and-Governance](08-Security-and-Governance/README.md) | Security and governance |
| [09-Testing-and-Validation](09-Testing-and-Validation/README.md) | Testing and validation |
| [10-Performance-Analytics](10-Performance-Analytics/README.md) | Performance analytics |
| [screenshots](screenshots/README.md) | Supporting technical evidence |
| [.gitignore](.gitignore) | Sensitive file exclusions |
