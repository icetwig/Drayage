# LA/LB Drayage Visibility and Appointment Platform

**Status:** Proposed implementation plan  
**Scope:** A multi-tenant web application and authorized automation service for two pilot motor carriers serving the Ports of Los Angeles and Long Beach (San Pedro Bay).  
**Objective:** Build a carrier-controlled alternative to DrayDog for container visibility, holds and Last Free Day (LFD) monitoring, terminal appointment workflows, and TMS synchronization.

This plan turns the supplied engineering blueprint into staged implementation work. Terminal capabilities, portal names, operating rules, release times, rates, commercial claims, and API availability below are **discovery inputs, not verified facts**. Validate them with each carrier and the relevant official provider before relying on or implementing them.

## 0. Product objective and principles

The first release should support the terminals each pilot carrier actually uses. It should provide a shared operational picture and human-approved appointment workflows before enabling unattended booking.

1. **Start with observed workflows.** Rank terminals and DrayDog feature use from each carrier’s recent moves.
2. **Separate visibility from appointment actions.** Prefer authorized APIs, webhooks, or contracted visibility providers for status; keep portal automation narrowly scoped to approved appointment work.
3. **Start in assisted mode.** Dispatch reviews and approves each booking. Any later automation needs explicit carrier approval, per-terminal limits, and a kill switch.
4. **Make uncertainty visible.** Every external status or rule needs a source, observation time, and freshness indicator. Unknown or stale is not clear.
5. **Use carrier-authorized access only.** Respect terms and published limits. Do not evade CAPTCHA/MFA, access controls, or rate limits; do not use stealth plugins, fingerprint spoofing, or proxy rotation. Pause for an authorized person when a portal requires human verification.
6. **Isolate tenants.** Carrier A must not see Carrier B’s loads, credentials, rules, or audit evidence.
7. **Keep dispatch accountable in the pilot.** Dispatch remains responsible for final gate readiness and appointment decisions until the carriers approve a different operating model in writing.

## 1. San Pedro Bay terminal and portal discovery matrix

The following matrix is transcribed from the supplied blueprint to guide discovery. Confirm current portal ownership, terminal coverage, login requirements, booking methods, and data access directly with the carriers and terminal operators.

### Port of Los Angeles (POLA; UN/LOCODE USLAX)

| Terminal | Area / berths (planning input) | Appointment portal (planning input) | Visibility source / notes to verify |
|---|---|---|---|
| APM Terminals Pacific | Pier 400, Berths 401–406 | TermPoint | APM Track & Trace reportedly requires login; verify query limits and authorized integrations. |
| Everport Terminal Services | Berths 226–236 | eModal | Confirm appointment requirements and available data feeds. |
| Fenix Marine Services | Pier 300, Berths 302–305 | Voyage Control | Confirm booking and track-and-trace paths. |
| TraPac Los Angeles | Berths 134–147 | eModal | TraPac Quick Check is described as a public status form; verify current behavior and allowed use. |
| Yusen Terminals (YTI) | Berths 212–225 | Voyage Control | Yusen Lynx is described as a separate, login-based visibility tool; verify access and query limits. |
| West Basin Container Terminal (WBCT) | China Shipping / LA TiL | Voyager Track (Ports America) | Confirm exact terminal coverage and whether the same portal family applies. |

The supplied blueprint identifies Port Optimizer Track & Trace as a POLA-wide aggregator that may expose availability, LFD, and holds after registration. Validate access, coverage, event meaning, freshness, commercial terms, and API/webhook availability.

### Port of Long Beach (POLB; UN/LOCODE USLGB)

| Terminal | Area / identifier (planning input) | Appointment portal (planning input) | Notes to verify |
|---|---|---|---|
| Long Beach Container Terminal (LBCT) | Pier E, Berths E22–E26; FIRMS WAC8 | LBCT Trucker Portal | Verify timeslot workflow, release schedule, empty-in controls, and line/operator validation. |
| Total Terminals International (TTI) | Pier T | Voyager Track System (VTS) | Confirm whether it shares the WBCT portal family and account model. |
| International Transportation Service (ITS) | Pier G | GeModal / Forecast-style | Verify dated gate schedules, empty matrix format, steamship-line rules, and dual-transaction restrictions. |
| Pacific Container Terminal (PCT) | Pier J | eModal / SSA platform | Verify current portal and terminal-specific empty-return rules. |
| SSA Terminals (Pier A) | Pier A | Forecast / eModal | Verify rules and distinguish them from PCT. |
| Pier C (C60) | Pier C | C60 / Matson portal | Include only if pilot-carrier volume justifies it, particularly for domestic/Matson moves. |

The source describes LBCT appointment releases at noon Pacific for the next two shifts and strict empty-in throttling. Treat both as volatile, unverified rules. Confirm them with LBCT and carrier dispatch before encoding them.

**Connector-family hypothesis:** eModal, Voyager Track, Voyage Control, TermPoint, and LBCT’s proprietary portal may cover much of the initial scope. Shared branding does not prove that portals share an API, account, workflow, or permissions. Start with the carriers’ top two or three terminals.

## 2. Differentiation and operational capabilities

Prioritize these capabilities after validating carrier workflows and approved data sources:

1. **Empty-return preflight:** Compare terminal, steamship line, equipment size/type, date, and shift against the latest acceptance rules. Block a booking if rules are missing, stale, or reject the move. Require a paired import for a verified dual-only rule.
2. **Dual-transaction suggestions:** Match eligible empty returns with import pickups at the same terminal and compatible window. Show the rationale and let dispatch accept or reject. Measure actual turn-time impact before claiming savings.
3. **Appointment risk alerts:** If the carrier provides an authorized ELD/GPS feed, estimate arrival risk against the appointment window and notify dispatch. Start with alerts and dispatcher-controlled cancellation; automatic cancellation requires explicit approval and verified portal cutoff behavior.
4. **Availability monitoring:** Notify dispatch about useful open slots or cancellations only through approved interfaces and within published limits. Treat release times as configurable and verify them with authorized sources.
5. **Pre-booking readiness:** Display known customs, freight, terminal, PierPass/TMF, delivery-order, and other hold information with source and last-checked time. Missing data stays unknown.
6. **Audit evidence:** Keep timestamped records of checks, approvals, booking attempts, responses, and confirmations. Store screenshots only when allowed and redact unrelated data. Evidence can support a dispute but cannot guarantee its outcome.

## 3. Proposed system architecture

Use a modular monolith for the API and dispatcher app, with isolated workers for external integrations. Avoid microservices until measured scale or reliability needs justify them.

### Proposed stack

- **Dispatcher interface:** Next.js, React, TypeScript, Tailwind CSS, and TanStack Table for dense dispatch boards. Add real-time updates only where they improve operations.
- **API and orchestration:** Node.js/TypeScript with Fastify or NestJS. Select one framework before implementation.
- **Database:** PostgreSQL. Supabase is an option if its deployment, authorization, backup, and residency requirements fit. Enforce tenant scoping in both API and database policies.
- **Jobs:** Redis and BullMQ for delayed jobs, bounded retries, per-tenant/per-portal concurrency, and dead-letter handling. One carrier’s portal failure must not stop another carrier’s work.
- **Connectors:** Official APIs/webhooks first. Use Playwright only for carrier-authorized portal operations after terms and permissions are confirmed. Isolate and observe browser workers.
- **Secrets:** Managed KMS-backed envelope encryption or an equivalent secret store. Never log passwords, cookies, tokens, or authorization headers.
- **Notifications:** Evaluate Twilio SMS, Slack/Teams webhooks, and a transactional email provider after pilot needs are known.
- **Observability:** Structured logs with secret redaction, error tracking, metrics/tracing, and access-controlled object storage for permitted evidence.

### High-level data flow

1. **Ingest:** Accept loads through an authorized TMS API/webhook, validated CSV, or dispatcher-reviewed delivery-order intake. OCR/LLM extraction creates a reviewable draft, never an executable booking.
2. **Normalize:** Store containers, moves, holds, LFDs, terminal observations, source timestamps, and external IDs in a common model.
3. **Update visibility:** Ingest approved provider APIs/webhooks or authorized portal observations. Emit normalized events such as ContainerDischarged, HoldChanged, LfdUpdated, and EmptyReturnRuleChanged.
4. **Evaluate readiness:** Show whether required facts are known and current, with source and blockers. Unknown or stale status cannot pass booking guards.
5. **Queue work:** Create a tenant-scoped job with terminal limits, bounded attempts, an idempotency key, and cancellation support.
6. **Execute assisted action:** Check current state, present a proposal, require dispatcher approval, then perform the authorized action and capture its result.
7. **Sync results:** Write appointment details through an approved TMS interface, or provide reviewed exports and driver notifications until integration is confirmed.
8. **Audit:** Record transitions, external results, user decisions, actors, timestamps, and evidence references.

## 4. Foundational data model

Use migrations and explicit tenant ownership for all carrier data. These entities are a starting point; confirm cardinality, retention, and uniqueness rules during discovery.

| Entity | Purpose and key fields |
|---|---|
| tenants | Carrier organization, SCAC/DOT identifiers where applicable, timezone, lifecycle, and configuration. Do not assume SCAC alone is globally unique for every business record. |
| users / tenant_memberships | User identity, tenant membership, roles, and authorization history. |
| portal_credentials | Tenant, portal family, encrypted secret reference, status, last validation, and renewal state. Limit decryption to the relevant worker. |
| containers | Tenant, normalized container number, B/L, steamship line, equipment type, terminal, move type, lifecycle state, source timestamps, and external IDs. Define uniqueness from real data. |
| container_observations | Append-only status/hold/LFD records with source, observed/effective time, confidence, and permitted raw-response reference. |
| empty_return_rules | Terminal, line, equipment type, effective date/shift, acceptance state, source, observation time, and freshness. |
| appointment_requests | Tenant, container(s), transaction type, requested window, priority, mode, status, idempotency key, attempts, and approval actor/time. |
| appointments | Request, terminal confirmation, slot window, driver/vehicle assignment, status, source, and evidence reference. |
| automation_audit_logs | Tenant, container, terminal, action, result, actor/job, source, structured-response reference, evidence reference, and timestamp. Keep operational events append-only. |
| integration_connections | TMS/visibility provider, tenant, authorization reference, scopes, status, last sync, and error state. |

**Data rules:** Store instants in UTC and render terminal operations in America/Los_Angeles. Represent operational dates and shifts explicitly. Preserve source and freshness. Use tenant-scoped foreign keys or equivalent controls. Keep credentials, cookies, PII, and raw portal payloads out of general logs and analytics.

## 5. Connector pattern and worker isolation

Define a stable interface around normalized outcomes. Each connector reports its capabilities and authorization requirements. Unsupported portal capabilities return an explicit unsupported result rather than a guessed value.

~~~ts
export type PortalFamily =
  | "EMODAL"
  | "VOYAGER_TRACK"
  | "VOYAGE_CONTROL"
  | "LBCT"
  | "TERMPOINT";

export interface TerminalAdapter {
  readonly portalFamily: PortalFamily;
  readonly supportedTerminals: readonly string[];

  authenticate(credentials: DecryptedCredentials): Promise<SessionContext>;

  fetchContainerStatus(
    session: SessionContext,
    containerNumber: string,
    terminal: string
  ): Promise<NormalizedContainerStatus>;

  fetchAvailableSlots(
    session: SessionContext,
    query: SlotQuery
  ): Promise<NormalizedSlot[]>;

  bookAppointment(
    session: SessionContext,
    booking: BookingPayload
  ): Promise<BookingResult>;

  cancelAppointment(
    session: SessionContext,
    appointmentNumber: string
  ): Promise<CancelResult>;
}
~~~

The interface does not grant permission to automate a portal. Before enabling an operation, document carrier authorization, allowed method, rate limits, supported fields, and stop conditions.

### Worker controls

- Partition jobs at least by tenant and portal family; add terminal-level limits as required.
- Enforce published limits, back off on transient errors, honor Retry-After, and stop on repeated denial, lockout, changed UI, or stale credentials.
- Make booking requests idempotent and re-check current appointment state before uncertain retries.
- Pause a tenant/portal queue for human login, MFA, CAPTCHA, or changed terms. Do not solve or bypass these controls.
- Use auditable service identities or carrier-provided sub-accounts where supported; avoid shared dispatcher sessions.
- Provide per-terminal, per-tenant, and global pause controls.

## 6. Technical workarounds and edge cases

1. **Avoid broad status scraping.** Evaluate Terminal49, Port Optimizer, and carrier/TMS feeds for coverage, freshness, cost, and permission. Use terminal portals for visibility only when access is allowed and no suitable feed exists.
2. **No-API portals.** Confirm written authorization and applicable terms before browser automation. Prefer a supported API or manual dispatcher workflow. Approved browser automation must be conservative and observable; stop for human verification, denial, or unexpected changes.
3. **MFA, CAPTCHA, and session expiry.** Pause the queue, notify the tenant administrator, and let an authorized human refresh access through the normal portal flow. Never bypass MFA/CAPTCHA or use solving services.
4. **Release windows and rate limits.** Keep schedules configurable and sourced. Perform preflight only if allowed. Do not use sub-second polling or request bursts; follow published limits.
5. **Empty-return restrictions.** Refresh rules from official/authorized sources on their published cadence. Apply freshness thresholds. If data is absent or stale, block automated preflight and route the decision to dispatch.
6. **TMS limitations.** Prefer carrier-authorized APIs/webhooks or EDI; use reviewed CSV import/export as an MVP fallback; use narrowly scoped RPA only with written authorization. OCR/LLM output must be reviewed before use.
7. **Missed-appointment risk.** With an authorized ELD/routing source, calculate a transparent ETA-risk signal and show inputs. Start with alerts; automatic cancellation needs explicit carrier approval, verified cutoff behavior, and rollback/escalation.

## 7. Security, legal, and operational controls

- **Credential protection:** Use managed encryption keys; restrict decryption to the relevant worker; rotate/revoke credentials; never expose plaintext.
- **Tenant isolation:** Enforce authorization on every query and mutation. Verify cross-tenant denial before loading pilot data.
- **Booking caps:** Configure daily/shift caps, duplicate prevention, and one active appointment per move/container where appropriate. Require user approval initially.
- **Kill switches:** Carrier-wide and terminal-specific pause controls stop queued and future work without deleting audit history.
- **Retention:** Define periods for credentials, raw responses, screenshots, and personal data with carriers. Redact unnecessary details and restrict evidence access.
- **Portal terms:** Keep a per-portal record of approved access method, terms review date, limits, and account owner. Pause when permission is uncertain or denied.
- **Pilot agreement:** Have carriers and counsel define responsibilities, service limits, incidents, data handling, and liability. Dispatch remains responsible for final readiness and gate decisions in the pilot.
- **Incident response:** Alert on anomalous booking volume, repeated denials, stale LFD data, unexpected cancellations, or credential misuse. Preserve evidence and pause affected queues.

## 8. Phased 12-week delivery roadmap

These are relative estimates. Re-sequence for carrier access, provider approvals, and actual terminal mix. Do not cut carriers over merely because a calendar phase ends.

### Phase 0 — Discovery and portal audit (Weeks 1–2)

- Shadow dispatch at both carriers and document real workflows.
- Analyze the prior 90 days of moves to rank terminals and identify the first two or three.
- Record DrayDog functions used, actual costs/renewal terms, TMS, driver app, and success measures.
- Obtain carrier-approved sub-accounts and confirm permitted data and automation methods.
- Document access, MFA behavior, published limits, terminal rules, and visibility options.
- Agree on pilot terms, metrics, escalation contacts, and data retention.

**Gate:** Do not build a terminal connector until its priority, approved access method, and test procedure are documented.

### Phase 1 — Core platform and shadow visibility (Weeks 3–5)

- Create the authenticated dispatcher board, tenant model, authorization controls, and audit trail.
- Implement migrations for validated entities.
- Integrate selected visibility provider(s) through approved APIs/webhooks.
- Add a reviewed carrier-load import path.
- Build empty-return rule ingestion for the first terminal only if the source is approved.
- Run read-only side-by-side comparison with DrayDog.

**Gate:** Define an accuracy target and how discrepancies, staleness, and unknown states are counted before using the blueprint’s proposed 99%+ threshold.

### Phase 2 — Assisted booking for first terminals (Weeks 6–8)

- Implement adapters for the first two or three terminals selected in discovery.
- Start with slot lookup and dispatcher-confirmed booking.
- Add readiness checks, empty-return preflight, bounded retries, pause controls, and audit evidence.
- Sync confirmations through an approved TMS interface; otherwise use reviewed exports and driver notifications.
- Test with portal sandboxes where offered or controlled carrier-supervised moves.

**Gate:** Dispatch signs off on booking accuracy, duplicate prevention, evidence, and recovery from uncertain results.

### Phase 3 — Matching, cancellation monitoring, and deeper sync (Weeks 9–10)

- Pilot dual-transaction suggestions and record decisions.
- Add approved cancellation monitoring within provider limits.
- Add authorized ELD/routing ETA-risk alerts.
- Expand TMS sync through API/EDI or reviewed CSV/email bridge.
- Consider limited auto-booking only after separate risk review, caps, kill switch, and written carrier authorization.

**Gate:** Unattended actions remain disabled by default. Require a carrier-specific flag and rollback procedure.

### Phase 4 — Controlled cutover and remaining terminals (Weeks 11–12)

- Run supported moves alongside DrayDog for at least two full business weeks or the agreed sample.
- Verify missed LFD alerts, duplicate/dropped appointments, and access failures.
- Cut over only supported terminals after both carriers approve measured results.
- Add remaining connector families based on volume and approved access.
- Set pricing, support hours, incident response, and SLA terms.
- Estimate ongoing portal maintenance from pilot observations; the supplied 4–8 hours/month figure is unverified.

**Gate:** Require documented carrier sign-off and tested rollback before decommissioning DrayDog.

## 9. Pre-build discovery checklist

Complete separately for both carriers:

- [ ] Which three LA/LB terminals account for most weekly moves?
- [ ] Which DrayDog functions are used: appointments, visibility, holds/LFD, TMS sync, alerts, or other?
- [ ] What are DrayDog costs, terms, and renewal/cancellation dates?
- [ ] Which TMS, driver app, ELD, and dispatch tools are in use?
- [ ] How are delivery orders received and appointment numbers sent to drivers?
- [ ] Can the carrier create dedicated authorized sub-accounts for each portal?
- [ ] Which visibility-provider integrations does the carrier already have permission to use?
- [ ] Which chassis pools, PierPass/TMF workflows, and line procedures affect readiness?
- [ ] Which empty-return matrices are used, where are they published, and how quickly do they change?
- [ ] Which terminals enforce dual-only rules, and what source confirms them?
- [ ] What are the exact appointment release/cancellation cutoffs and published limits?
- [ ] What data can the carrier share, for what purpose, and for how long?
- [ ] What 30-day pilot result would justify expansion or replacing DrayDog?
- [ ] Who can pause automation and receive after-hours alerts?

## 10. Initial implementation backlog and open decisions

### First backlog

1. Complete Phase 0 interviews and terminal-volume analysis.
2. Select the first visibility source and confirm its authorized data contract/API.
3. Confirm the first terminal and approved appointment workflow.
4. Finalize tenant roles, retention, and audit requirements.
5. Create the read-only core application and comparison workflow.
6. Validate container/status/hold/LFD semantics with dispatchers.
7. Implement assisted slot lookup and booking behind per-tenant flags.
8. Add coverage for tenant isolation, stale/unknown status, idempotency, rate limits, queue pause, and audit completeness.
9. Measure the pilot against agreed criteria and record expansion/pause decisions.

### Decisions still open

- Backend framework (Fastify or NestJS) and hosting.
- Supabase versus managed PostgreSQL.
- Visibility provider and commercial costs.
- Initial terminal adapters.
- User roles, MFA policy, and secret-management service.
- TMS integration per carrier.
- Pilot metrics, accuracy target, minimum sample size, and cutover authority.
- Any action that may eventually run without dispatcher approval.

## Source and verification note

This plan is based on the user-supplied “Engineering Blueprint: LA/LB Drayage Visibility & Terminal Appointment Platform (DrayDog Replacement).” Acquisition history, portal mappings, feature coverage, release times, rates/penalties, API capabilities, polling/capture percentages, and vendor pricing claims have not been independently verified here. Confirm current facts with carriers and official providers before relying on them.
