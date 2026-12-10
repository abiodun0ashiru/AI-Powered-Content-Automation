# Security and governance

**Reported control:** The workflow includes human editorial review before publication through ChatGPT Pages. The available documentation describes the process. Evidence of enforcement, account permissions, and an approval audit trail is pending.

## Controls to verify before external orchestration or publishing

| Area | Control | Verification evidence |
| --- | --- | --- |
| Credentials | Store vendor keys and OAuth tokens in a managed credential store. Use separate credentials for testing and production and remove credentials that are no longer needed. | Redacted configuration showing storage and scoped access |
| Access | Restrict channel release permissions to authorized operators. Keep content preparation and rendering credentials separate from publishing credentials. | Redacted role and permission settings |
| Untrusted source content | Treat external articles, feeds, and model output as untrusted data. Keep retrieved material in a designated input field. Require review for factual claims and actions that affect external accounts. | A benign fixture with embedded directives and a review record |
| Media rights | Maintain a source and rights record for each visual, audio track, and voice. Confirm the voice holder's authorization and review applicable platform disclosures. | Redacted rights record and reviewer sign-off |
| Editorial approval | Bind approvals to a specific output revision. Hold release when approval is missing, rejected, or stale. | Recorded decisions and acceptance checks for each condition |
| Evidence privacy | Remove credentials, private URLs, account identifiers where unnecessary, and voice enrollment data from public evidence. | Sanitized capture reviewed before commit |

See [testing](testing.md) for control validation and [evidence](../evidence/README.md) for public evidence handling.
