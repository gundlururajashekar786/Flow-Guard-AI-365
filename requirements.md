# FlowGuard 365: Requirements

## Hackathon fit
The organisation explicitly excludes ordinary email drafting, email or meeting summarisation, rephrasing, slide generation and generic Q&A. **FlowGuard 365 does none of these.** It proposes proactive process-exception management and an approval-aware workflow assistant.

## Business problem
Business requests can stall among different departments. Missing evidence, ambiguous ownership and near-expired service-level targets are discovered late. A process-risk and resolution centre could highlight exceptions, prioritise work and measure time spent on rework.

## Personas and scenarios
- Operations coordinator: monitors request queues and routes tasks.
- Request owner: supplies missing context.
- Authorised reviewer: approves or rejects a consequential action.
- Process owner: examines bottlenecks and measures outcomes.

## Implemented prototype requirements
- Responsive premium dashboard, including dark/light theme.
- Fictional multi-department work queue with search and filters.
- Transparent on-device score: +65 if age >= SLA; +35 if age >= 75% of SLA; +30 if evidence missing; +10 if awaiting review; capped at 100. Closed cases score zero. Thresholds: high >= 60, medium >= 30.
- Case detail: risk reasons, recommended next steps, and stage progression.
- Intake form with validation, sample event injection and demo reset.
- Simulated deterministic stage transitions: New → Review → Approved → Resolved. Stop review when evidence is missing. Approval requires reviewer stage. **No real approval or security boundary exists in this frontend demo.**
- Deterministic task briefing generated from actual queue state with Start/Stop Narration using browser speech synthesis. Speech can depend on browser capabilities.
- Adjustable time/cost projections with clear illustrative labels.
- Workstream risk bars and keyboard-focusable actions.

## Proposed enterprise expansion, not implemented
1. Connect authorised organisational case records, for example through Microsoft 365 compatible services or an approved data store.
2. Use approved Copilot Studio agent/workflow tools to contextualise exceptions and suggest next steps.
3. Use rule-based gates for important transition paths, with independently verified human authorisation; don't trust frontend status flags for real approvals.
4. Log evidence, rationale, approvals, ownership changes, timestamps and outcomes to auditable storage.
5. Compare baseline intervention time and quality against a governed pilot, then extend by department.

## Non-functional and security
- Four files only; one offline HTML with embedded CSS/JS, plus three Markdown files.
- No network calls, credentials, real tenant connection or external dependencies.
- Demo records are fictional; do not input corporate or personal confidential data.
- Production must have Microsoft identity, least-privilege access, consent, tenant and procurement approval, server-side policy enforcement, retention and audit logging.

## Measurement plan
Pilot metric definitions: median time to detect exception, SLA misses per 100 requests, manual minutes per case, rework rate, false-positive risk alerts and human-review time. Compare matched processes before vs after. Formula: estimated hours difference = monthly case count × (manual minutes − assisted minutes) ÷ 60. Financial figure is labour-value equivalent, **not realised profit or cash savings**.

## Acceptance criteria
- Key controls respond; no Microsoft services are falsely represented as integrated.
- User cannot route a missing-evidence request or resolve one without simulated prior review approval.
- Risk counts update when cases change.
- Narration briefing reflects current tasks and has working Start/Stop controls where supported.
- Numeric inputs reject invalid/out-of-range entries.
- Presentation clearly identifies synthetic data and hypothetical impact.

## Microsoft's reference design sources
- Microsoft Copilot Studio workflows and review gates: https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-human-in-the-loop
- Microsoft 365 Copilot agent extensibility: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview
