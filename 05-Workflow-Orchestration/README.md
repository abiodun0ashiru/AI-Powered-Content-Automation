# Workflow orchestration

## Objective

Prepare recurring editorial batches and verify that runs save their output.

## Implementation

The active Prepare Shorts for Review task is configured for 5:30 a.m. daily in America/New_York starting December 18, 2026. It previously ran at 4 a.m., 8 a.m., noon, 3 p.m., and 6 p.m. Eastern. The first run under the new schedule completed on December 18. It saves drafts and holds in the Approval Hub, skips a slot if its batch already exists, and preserves previous review decisions.

The current schedule can mark eligible drafts **Approved to render** after editorial checks and route material issues to **Hold**. Its configuration allows further production through authorized, verified integrations. The December 11 and 12 Hub records document that unattended access to the authorized narration voice remained unavailable for some runs. Their saved scripts are evidence of editorial preparation.

## Technical skills

Scheduling, duplicate prevention, and cross-checking run records against persisted output.

## Validation results

Two completed run records on December 10, 2026 match dated Hub batches. See the run table below.

## Supporting screenshots

See the [screenshot index](../screenshots/README.md) for capture status and the [technical reference](../docs/workflow.md) for details.

## First run on the daily schedule

The December 18, 2026 run was scheduled for 5:30 a.m. Eastern. Task history records a 5:28:25 a.m. start and a 5:39:35 a.m. completion. The matching Approval Hub batch contained three scripts marked **Approved to render** and one long-form outline. Production stopped at script approval because the authorized narration voice was unavailable to the unattended run.

## Verified scheduled runs

![Prepare Shorts for Review run history showing the latest result and previous run](../screenshots/scheduled-run-history.png)

This historical Scheduled dashboard capture shows two December 10 runs under the previous schedule. The table below records their exact times from the task history.

Scheduled labels use Eastern Time. Start and completion times are taken from task history and converted to Eastern Time. The 8 a.m. record started before its scheduled label. The reason was not established.

| December 10 slot | Start | Finish | Recorded state | Matching Hub output |
| --- | --- | --- | --- | --- |
| 8:00 a.m. | 7:56:16 a.m. | 7:58:29 a.m. | Completed | Two v1 cards covering Mase and the National Film Registry |
| Noon | 12:02:14 p.m. | 12:05:01 p.m. | Completed | One v1 card with a 39-second draft, marked Needs review |

The Hub also shows a separate 7:30 a.m. manual batch containing the two proof-of-concept cards. The scheduled run records verify the editorial preparation stage.
