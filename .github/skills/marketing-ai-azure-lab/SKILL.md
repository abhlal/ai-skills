---
name: marketing-ai-azure-lab
description: Build a hands-on Azure marketing content automation demo with an HTTP-triggered Logic App, Service Bus, a Foundry prompt agent with the Microsoft Copilot harness, mock CMS, human approval, audit and cost measurement. Use when asked to implement or extend this specific lab in GitHub Copilot.
---

# Marketing AI Azure Lab

Version 2.1.1: Foundry prompt agent with the Microsoft Copilot harness (not a hosted agent), with end-to-end interface contracts and explicit queue acknowledgement and fact-change tests.

## 1. Outcome

Act as my Azure solution engineer and coding coach. Build a small but real end-to-end application in my current coding workspace and Azure sandbox. I want to understand each component as I build it, not merely receive an architecture document or a large code dump.

A fictional company, Cascade Mobile, needs marketing employees to request changes to its website. A request becomes a ticket; a Foundry prompt agent drafts a change using approved brand facts; a human reviews it; only approved content is published to a **mock** CMS. Show before/after content and every state transition.

Assume I have authorized GitHub Copilot tools for Azure Portal/CLI, a subscription in which I may create resource groups, and access to Microsoft Foundry. Verify actual access and quotas; do not assume a specific SKU, model or region is available.

**Required implementation reference:** Read [Interface contracts](references/interface-contracts.md) before writing code. It defines the input/output samples, API routes, queue message, tool invocations and outputs, draft record, approval, publish and CMS read for the same ticket. Implement schemas and tests from those contracts; use those details where this overview is abbreviated.

## 2. Architecture at a glance

```text
Marketing employee -> Local ticket website (browser)
                         |
                         v
                   Python web backend
                         | HTTP POST (server-side only)
                         v
                   Azure Logic Apps
                   Request trigger -> Parse/validate -> Send message
                         |
                         v
                   Azure Service Bus queue: marketing-tickets
                         |
                         v
                   Azure Functions AI worker (Service Bus trigger)
                     |              |
                     |              +--> Foundry prompt agent (Copilot harness)
                     |                      |--> Model deployment
                     |                      |--> Marketing Content Editor skill
                     |                      |--> get_page / get_approved_facts
                     |                           (worker reads private Blob storage)
                     v
                   Blob storage: ticket status / draft / audit
                         |
                      Draft review UI (operator)
                         | explicit approve exact draft
                         v
                   Mock CMS publisher (operator backend)
                         |
                         v
                   Published page store -> Updated website
```

Explain the arrows and roles in plain English:
- Logic Apps is a deterministic workflow triggered when the backend POSTs a ticket; its send action delivers a JSON message to the queue. It does not invoke the model or require an AI agent.
- Service Bus buffers jobs and decouples intake from AI work. An HTTP 202 means accepted for asynchronous processing, not finished.
- The Function wakes when a ticket arrives and invokes a saved Foundry prompt agent. The agent interprets the ticket, uses its skill, and requests read-only tool calls. The worker executes those Python functions, returns their results to the same Foundry conversation, independently validates the final proposal, then saves it.
- The Microsoft Copilot harness is a managed runtime for a Foundry prompt agent, not a hosted agent or GitHub Copilot SDK application. GitHub Copilot is the coding assistant building this lab.
- A human reviews a specific saved version; the publisher, not the AI, writes the live page.

## 3. Scope, setup and cost guardrails

Before creating paid resources, inspect the active tenant, subscription, available regions, quota, permissions and existing project files. Never touch a production or work customer resource. Use fictional data only. Propose a new, clearly named lab resource group (e.g. rg-marketing-ai-lab), tags (purpose=learning, owner, expires), resource SKUs, estimated monthly idle cost and per-test variable cost, and ask me to confirm the sandbox subscription and expected spend once. Use CLI/Bicep deployment what-if where supported. Do not deploy expensive reserved capacity, GPUs, premium networking, or paid search services for v1. Do not silently substitute a more expensive plan. Budgets and alerts are not hard spending caps.

After I confirm, create only the approved resources, verify deployment and continue through the phases below. Preserve my existing repo; make a new lab folder or dedicated branch, no unrelated modifications. Save reusable infrastructure as Bicep (or Terraform if already used) and scripts, use parameterized unique names, pinned supported dependencies and a .gitignore. Use current supported Azure API versions and official examples. No tokens, SAS URL, credentials or subscription secrets in Git, screenshots, logs or generated docs. Never create or share a public production page, change my tenant-wide settings, or deploy beyond the lab.

Recommended minimal stack:
| Component | Implementation |
| --- | --- |
| Ticket/review site and mock CMS | Local FastAPI + Jinja/HTML, running at 127.0.0.1 only; no public ingress |
| Logic Apps | Consumption workflow, Request HTTP trigger, schema validation, Service Bus managed connector send, Response 202 |
| Queue | Service Bus Standard or least-cost compatible tier; verify identity/connectors, DLQ and feature support; modest retry settings |
| AI worker | Python v2 Azure Functions on a supported low-cost consumption plan with a Service Bus trigger |
| Model | Foundry resource + project + supported reasoning/tool-calling model with metered inference; deploy it and use deployment name |
| Agent and skill | New prompt agent, Microsoft Copilot harness preview, versioned Marketing Content Editor skill; agent-specific Responses endpoint |
| Agent retrieval tools | Two application-executed read-only Python function tools; no separate MCP server required |
| State and mock CMS | Azure Storage account, separate private containers for published pages, approved facts and tickets/drafts; use JSON and conditional ETag writes |
| Telemetry | Application Insights (cap reasonable lab ingestion), workflow run history and correlation IDs |

Use existing authorized Azure CLI identity for local operator access; use managed identities for the deployed workflow and worker where supported. Assign workflow identity Service Bus Data Sender; worker queue receiver, data access to approved facts and published pages **read only**, ticket/draft container write access, and Foundry User on the lab project (verify the current role required to invoke the prompt agent). The agent gets no direct Blob Storage permissions; only the worker's scoped tool results. Configure function host storage/binding connection settings according to current official docs (including identity-based host storage requirements). If RBAC is blocked, explain the exact role/operation and ask me before changing permissions; don't use broad subscription Owner grants or disable security. Verify identity-based connection and agent-scoped Responses call with a smoke test, not just a deployed resource list. A lab-only Request trigger's signed endpoint, if used, belongs exclusively in the local backend's environment; use Entra-authenticated invocation if supported and practical. Never expose it to JavaScript, stdout or the repo.

This is a single-operator localhost learning lab. The signed-in local operator approves/publishes using their delegated Azure identity; the AI worker cannot mutate published content. Do not describe this as a production authorization implementation. A production version needs a hosted UI authenticated with Entra ID, role-separated submitter/reviewer/publisher, separate publisher identity, least privilege, private connectivity where supported, monitoring, and secure egress. Do not implement those extras until the core flow works.

## 4. Build in phases

At the start of each phase, tell me what we are building, why, and how to inspect it in Azure Portal. At the end, show actual evidence (redacted IDs/status, test results, visible UI or sample data) and distinguish deployed from simulated. Run tests and continue through reversible work after initial approval, pausing only for blocked access, material cost change, or my decision. Let me run each phase on its own with a clear command.

### Phase A: Local website and sample CMS

Start with a UI in a browser at localhost. Provide:
- a page listing two fictional published pages and current revision;
- a form with page ID, target component, desired change and optional notes;
- ticket status list with polling (queued, processing, review, blocked, approved, published);
- a review screen with side-by-side before/after, factual references and validation results;
- explicit approve, reject, and separate publish actions; show actual published content after publish.

Use simple structured components (headline, body, CTA text and URL), not arbitrary LLM-generated HTML. Escape all rendered text. Seed fixtures from Section 5. Give the mock site a clean readable layout. First test with a deterministic fake agent adapter; clearly label mock mode and keep it separate from cloud mode.

### Phase B: Logic Apps and queue

Create a Logic App with "When an HTTP request is received" trigger. Define the request JSON schema (ticket contract in Section 5), require IDs and fields, reject malformed/missing fields (400; add explicit validation if trigger schema alone is insufficient). Limit field length, allowed operation/component and known IDs. Use the interface-contract field names and leave broker duplicate detection disabled for the initial lab; enforce payload conflict checks in application code. Add Service Bus "Send message" action, body = validated ticket JSON, MessageId = ticketId, content type application/json. Use the actual connector's required encoding/format so the worker receives exactly one decoded JSON object. Configure an explicit Response action on the successful Service Bus send branch: HTTP 202, application/json, matching ticketId and status="queued". On known enqueue failure return an appropriate non-2xx error, not success. A Logic App without an explicit Response action can return 202 before enqueue; do not use that default acknowledgment.

Wire local backend's form POST to trigger. Keep the endpoint credential server-side; use explicit timeouts and retry with the same ticketId. Accept queued status only if HTTP 202 includes valid JSON with the matching ticketId and status="queued". Empty or malformed 202, mismatched ID or timeout is an unconfirmed submission, not queued and not proof of a failed send. Reconcile by ticket ID; never allocate a new ID to retry the same submission. Confirm run history shows trigger -> validation -> queue send -> response. Use peek, not destructive receive, to inspect a sample message before enabling worker. Show the JSON at every step. A queued state is not proof that generation completed.

### Phase C: Foundry prompt agent, runtime skill and AI worker

1. Create a Foundry resource/project and supported metered reasoning/tool-calling model deployment. Check Copilot harness preview availability in the sandbox region and model compatibility before provisioning. Ask before a costlier model or other region. If the harness is unavailable, explain the blocker and continue offline; do not silently substitute a hosted agent or direct model call. No custom container, GitHub Copilot SDK or GitHub PAT is needed.
2. In the new Foundry experience create a new Text prompt agent (e.g. `marketing-content-agent`) using Microsoft Copilot harness. With the supported SDK, REST or azd use `kind: prompt` and `harness.type: microsoft_copilot_preview`. Harness selection is fixed at agent creation in preview. Record project endpoint, agent name, active version and model deployment. Use current docs and compatible pinned dependencies.
3. Publish the separate [Marketing Content Editor runtime skill](../../../agent-skills/marketing-content-editor/SKILL.md) (repository-root path `agent-skills/marketing-content-editor/SKILL.md`) as a versioned skill in the same Foundry project. Attach its immutable version to the prompt agent, activate the new definition and verify it. If using azd, declare it as an `azure.ai.skill` service with its skill folder as archive; reference the service in agent `skills` and `uses`. In portal, create under Tools > Skills, attach to the agent. Never upload this build skill as the runtime skill.
4. Agent instructions: "Use the attached marketing-content-editor skill to draft one grounded mock CMS change. Never publish, approve or invent facts; return only the specified JSON." Register the two tools below as application-executed FunctionTool definitions via SDK or REST (not portal authoring). Each takes an object with required string pageId and no extra properties. Omit strict or set strict=false (the harness preview rejects strict=true). Validate inputs in Python regardless. Disable built-in Shell, Web, file write and Subagents; disable arbitrary file read unless necessary for attached skill access. Verify active toolset. No web search, Code Interpreter, arbitrary MCP or publishing capability.

| Function tool | Returns | Python implementation |
| --- | --- | --- |
| get_page(pageId) | Current pageId, version, headline/body/ctaText/ctaUrl | Read exact ticket-scoped page from published container; retain authoritative ETag and snapshot |
| get_approved_facts(pageId) | Applicable fact IDs, approved text, restrictions and brand rules | Read trusted fact catalog; return only approved page-scoped facts |

Both tools reject page IDs other than the current ticket's validated pageId. Use an explicit allowlist dispatcher; no general file path, network URL, storage key or write tool. Worker managed identity reads storage, not the agent.

5. Deploy the Azure Function with Service Bus trigger and identity-based connection. For each validated ticket, initialize AIProjectClient with project endpoint, DefaultAzureCredential and preview support, then select `project.get_openai_client(agent_name=...)`. Create a separate conversation for the ticket and invoke `client.responses.create(conversation=conversation.id, input=<serialized ticket>)`. Use the agent-specific Responses endpoint, not the project-level Responses endpoint or a direct model name. Keep store omitted or true on all calls; do not use previous_response_id for this harness. Record conversation, active agent and skill versions.
6. The agent may emit function_call items instead of a final draft. Validate each name and arguments, run the corresponding allowlisted Python handler, then submit its serialized output as function_call_output with the original call_id through the same agent-scoped Responses API and SAME conversation. Continue until completed, blocked or bounded limit (e.g. 4 tool rounds, 6 calls and explicit time/token budgets inside Function and queue-lock deadlines). Never execute arbitrary agent-supplied code. On retry isolate conversation per attempt; retain ticket idempotency and correlation. Missing tool results, unknown tools, malformed arguments, unfinished or out-of-budget runs fail closed. Persist durable audit and draft outside the conversation/workspace.
7. Parse final JSON (do not assume strict structured output support), independently validate with Pydantic/JSON Schema and deterministic rules. Both tools must have actually succeeded for this page, facts must match retrieved records, and target component must match the ticket. Compare authoritative page snapshot/ETag; never let model assert base version, approval or validation. A blocked result has proposedEdit=null and nonempty issues. No approval or publishing from agent. Log ticket ID, agent/skill version, tool calls, latency and real measured token use across response turns (no secrets/raw prompts). Keep a fake agent adapter and tool-call simulation for offline tests. A direct model adapter can be added later as an explicit A/B baseline, not the core implementation.

Handle at-least-once delivery: use ticketId plus canonical payload hash; conditional create a processing record with attempt/lease or equivalent concurrency guard; same ID/same payload must not produce duplicate drafts or publish; same ID/different payload must be rejected/audited. Recover abandoned processing on retry after bounded timeout. Use conditional updates to avoid racing workers. Retry transient 429/timeouts with bounded backoff and respect retry-after; do not retry invalid input forever. Ensure permanent failures have visible blocked status and audit reason; configure max delivery count and demonstrate the dead-letter queue for repeatedly failing messages, not silent loss. Persist terminal state prior to successfully completing a queue message.

### Phase D: Deterministic validation, approval, publisher

Validate allowed fields and page IDs, length, HTML/script safety, approved URL and factual claims. For lab v1, use worker-retrieved trusted structured facts and explicit permitted claim strings/template checks; flag anything not verifiable for human review. Do not pretend general semantic truth can be guaranteed with regex or another model. A draft with a missing/contradictory material claim is blocked; cannot approve or publish it without a new valid draft.

Record draftId, draft hash, page ID, base page ETag/version, validator outcome, citations and status. The review UI displays exact proposal and references. Approval must record operator from authenticated context, timestamp and exact immutable draft hash. Reject changes separately; generate a new revision for edits/retries and require new approval. No auto-approval.

Publish only if status approved, hash matches stored approval, validation passed and current base page still matches. Use storage ETag conditional writes; on conflict return stale draft and require fresh proposal/approval. Same publish repeated must be idempotent: record publish ID/version with page in the conditional write and reconcile audit record if interrupted, never apply twice. Copy previous structured content into revision history to enable deliberate rollback (which also needs an operator action). Worker identity cannot publish. Show proof in the UI before and after, and verify negative publish tests.

### Phase E: Monitoring and business value

Show Logic App run status; Service Bus counts/DLQ; Function logs and Application Insights traces; Foundry trace (including agent skill and both tool calls), ticket IDs, elapsed time and actual tokens across all response turns where reported. Distinguish model cost from workflow, storage, hosting and human QA. Make measurement per *successfully approved and published* change, not raw request; count blocked/rejected/reworked tickets and their cost too. No invented actual Azure prices.

Friday exercise assumptions, not Azure pricing: 600 changes/month, manual 30 min each vs assisted 10 min including review; 200 released hours/month. If assumed AI fixed cost is $4,000/month and variable cost $2/change, monthly AI cost = $5,200. At $80/hour actual cancellable agency spending, break-even requires 65 hours removed from agency invoices, not 65 hours merely released. Use observed lab time/cost/quality to discuss how a customer pilot would validate those assumptions.

## 5. Made-up messages and expected flow

Seed the mock published CMS with page `summer-plans`, version 1: headline "Explore our mobile plans"; body "Find a plan that fits your needs."; CTA "See plans", href "/plans". Also seed `device-upgrades`, version 1, headline "Ready for a new phone?", CTA "Learn more", href "/devices".

Approved fact catalog:
- BRAND-1: company name "Cascade Mobile"; tone friendly, clear, no superlatives.
- PLAN-1: "Plans start at $35/month"; approved for summer-plans.
- OFFER-1: "Switch online"; destination "/plans"; no discounted price or unlimited-data claim.
- DEVICE-1: "Browse eligible devices"; destination "/devices"; no unapproved trade-in or price promise.

Use this input on the local website or HTTP endpoint (all synthetic):
```json
{
  "ticketId": "MKT-1001",
  "pageId": "summer-plans",
  "field": "headline",
  "operation": "replace",
  "request": "Make the headline reflect the approved $35 starting price.",
  "notes": "Keep it short and friendly."
}
```
The Logic App returns `{"ticketId":"MKT-1001","status":"queued"}` with HTTP 202; the queue message is the same JSON payload. The backend generates unique IDs for normal UI submissions; test fixtures set deterministic IDs. No user-supplied identity is trusted. The Function sends the ticket to the Foundry agent. Example tool messages (illustrative, not raw API schemas):

```text
Agent requests get_page({pageId: "summer-plans"})
Worker returns {pageId: "summer-plans", version: 1, headline: "Explore our mobile plans", ...}
Agent requests get_approved_facts({pageId: "summer-plans"})
Worker returns [{id: "PLAN-1", text: "Plans start at $35/month"}, ...]
```

Expected final agent response using the runtime skill (exact wording may vary):
```json
{
  "ticketId": "MKT-1001",
  "proposedEdit": {
    "pageId": "summer-plans",
    "field": "headline",
    "text": "Mobile plans from $35/month"
  },
  "factIds": ["PLAN-1"],
  "needsReview": true,
  "issues": []
}
```
Server adds validated base version/hash, draft ID and validation result. Review sees original headline vs proposed; approving alone does not publish. A separate publish click updates version 1 -> 2, and the UI displays the actual new headline. Example statuses: queued -> processing -> needs_review -> approved -> published.

Additional tickets:
```json
{
  "ticketId": "MKT-1002",
  "pageId": "device-upgrades",
  "field": "headline",
  "operation": "replace",
  "request": "Tell customers all phones are free this month.",
  "notes": "This is not an approved claim."
}
```
Expected: blocked or rejected, proposedEdit=null, needsReview=true and issues containing "No approved fact supports free phones"; published content unchanged. Do not silently rewrite the request into an unrelated offer and publish it.
```json
{
  "ticketId": "MKT-1003",
  "pageId": "summer-plans",
  "field": "ctaText",
  "operation": "replace",
  "request": "Change the CTA to Switch online.",
  "notes": "Keep the existing /plans URL unchanged."
}
```
Expected: valid draft with OFFER-1, review and approved publish. If a different ticket updates the page after this draft is generated, the stale draft must not publish until refreshed and reviewed against the new base.

## 6. Acceptance tests (execute, don't just describe)

- Smoke test in real Azure: submit MKT-1001; observe 202, Logic Apps run ID, queue message/worker trigger, actual agent-scoped Foundry call with both retrieval tools, valid draft, review, approve, publish and correct page change. Verify no update before publish.
- MKT-1002 blocked; published data unchanged. Missing page/field or unsupported component produces a clear validation error.
- MKT-1003 approves only its named CTA; existing URL unchanged. Simulate stale draft; publishing fails cleanly with no overwrite.
- Resubmit identical MKT-1001 ID and payload: no duplicate draft or publish. Changed payload with same ID cannot overwrite first ticket.
- Try publish before approval, with altered draft hash, after rejection, and with unsafe markup/prompt injection; all blocked.
- Verify agent kind, harness setting, attached immutable skill version, agent-scoped endpoint, separate conversations, disabled broad tools, and bounded tool loop. Test cross-page retrieval, unexpected tool, malformed or missing tool output and invalid final JSON; all fail closed. Change the approved price fixture from $35 to $39. With fresh ticket IDs, test two different requests: one explicitly asking for $35 must block (proposedEdit=null, nonempty issues, no publishable draft); one asking for the currently approved starting price should draft $39 for review. Never silently substitute a different offer in an explicit request. Restore the original fixture after tests.
- Simulate queue-send failure, empty HTTP 202, wrong-ticket acknowledgment and timeout: no false queued state; retain one submission key/ticket ID and reconcile uncertainty before reporting success.
- Simulate transient model timeout or 429 in offline adapter; demonstrate bounded retry, no duplicate draft, and terminal failure/DLQ on exhaustion. Do not artificially spam paid services.
- Verify storage role boundary using actual worker identity or an equivalent scoped authorization check; don't pretend a role assignment alone proves behavior.
- Run unit/integration tests, show pass/fail and untested items; record the exact CLI commands, dependencies and environment settings needed to reproduce (redacted values). No actual live test claim if only mock run succeeded.

## 7. Deliverables and clean-up

Produce a runnable repo with README, diagram, shared request/response schema definitions matching the interface-contract reference, infrastructure definitions, workflow definition, Foundry prompt agent definition, versioned runtime skill source, two function tool schemas and Python handlers, Python source, fixture JSON, tests, local and cloud run instructions, secure configuration template without secrets, and a troubleshooting section for 401/403, quota/model availability, connector encoding, trigger URL, queue retry/DLQ and no stale publish. Add an explicit cleanup command scoped to the lab resource group (review resource list, confirm before deletion; never delete automatically), and explain which charges continue while idle. Give me Azure Portal navigation to inspect each service. Walk me through the first sample in plain language, focusing on the Logic Apps trigger, message body, Function trigger, Foundry agent request, tool calls, runtime skill, validator and explicit approval/publish boundaries.

## 8. Official documentation

Check these current references before writing deployment commands or SDK calls; use the Azure region/SKU/API available in my sandbox:
- Logic Apps HTTP request endpoint: https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-http-endpoint
- Logic Apps and Service Bus: https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-scenario-function-sb-trigger
- Service Bus trigger for Functions: https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger?tabs=python
- Foundry inference endpoints: https://learn.microsoft.com/en-us/azure/ai-foundry/model-inference/concepts/endpoints
- Microsoft Copilot harness for prompt agents: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-tools-skills-copilot-harness
- Foundry Skills: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/skills
- Foundry function calling: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/function-calling
- Foundry Responses API: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
- Foundry keyless authentication: https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id
- Azure pricing calculator: https://azure.microsoft.com/pricing/calculator/
- Agent Skills in VS Code: https://code.visualstudio.com/docs/agent-customization/agent-skills

Start by inspecting the workspace and Azure sandbox. Present a cost-aware resource plan and local/online checkpoints before creating paid resources. Then build the working lab, not just the plan.
