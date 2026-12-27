# Marketing AI Azure Lab — Interface contracts

This is the concrete implementation contract for GitHub Copilot. Build the endpoints, Pydantic models, queue encoding, agent-tool schemas, state transitions and integration tests from these examples. All data and IDs are fictional. Azure-generated URLs, opaque IDs, ETags and hashes below are illustrative; obtain real values from the deployed services. SDK-shaped examples intentionally describe relevant fields, not an exhaustive Azure wire schema. Check the current official documentation linked in SKILL.md before implementation.

## Map of interfaces

| # | Caller | Receiver | Input | Output |
|---|---|---|---|---|
| 1 | Ticket webpage | Python web backend | Marketing request | Ticket ID, queued |
| 2 | Python backend | Logic App HTTP trigger | Full ticket JSON | HTTP 202 |
| 3 | Logic App | Service Bus queue | Ticket message | Broker accepts message |
| 4 | Service Bus trigger | Python Azure Function | Dequeued ticket + delivery metadata | Completed/abandoned message; durable status |
| 5 | Azure Function | Foundry prompt agent | Ticket + explicit conversation ID | Tool calls or final response |
| 6 | Agent via Function | get_page | Page ID | Current published page |
| 7 | Agent via Function | get_approved_facts | Page ID | Approved facts and brand rules |
| 8 | Foundry prompt agent | Azure Function | Final proposed edit JSON | Independent validation and saved draft |
| 9 | Review webpage | Python backend | GET ticket | Draft + before/after and validation |
| 10 | Reviewer webpage | Approval endpoint | Exact draft ID/hash and decision | Approved/rejected state |
| 11 | Reviewer webpage | Separate publisher endpoint | Approved draft ID/hash | Published revision or conflict |
| 12 | Website | Mock CMS page read | Page ID | Current published content |

Follow a single request, MKT-1001, through all 12 interfaces. The browser never calls Foundry or Logic Apps directly; credentials stay on the server. Phase A uses a localhost UI/backend, then the cloud integration is enabled.

## 1. Browser → ticket web backend

A marketing employee fills a form requesting a new headline. The browser submits:

```http
POST /api/tickets
Content-Type: application/json
Idempotency-Key: submit-1001
```
```json
{
  "pageId": "summer-plans",
  "field": "headline",
  "operation": "replace",
  "request": "Make the headline reflect the approved $35 starting price.",
  "notes": "Keep it short and friendly."
}
```

Backend validates the form, allocates a unique ticket ID, and preserves the mapping from submission key to ticket ID/payload hash across retries. The response to the browser comes only after a successful Logic App enqueue (interface 2):

```json
{"ticketId":"MKT-1001","status":"queued","statusUrl":"/api/tickets/MKT-1001"}
```

The backend emits this 202 only after validating the explicit queue acknowledgment from interface 2. It means queued, not drafted. Return 400 for validation failure or 409 for same submission key with a different request. On an unconfirmed acknowledgment show submission unconfirmed (e.g. HTTP 503 with ticketId and statusUrl); retain the ID for reconciliation. Do not claim queued from an empty response.

## 2. Python web backend → Logic App HTTP request trigger

The backend calls the configured HTTPS trigger URL (credential from secure server-side configuration, never include in JS, source or logs).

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

Required: ticketId, pageId, field, operation, request. notes is optional. Reject other fields, unknown page/component, unsupported operation and oversized text. Allowed pages are summer-plans and device-upgrades; allowed fields headline, body and ctaText; operation replace only.

Logic Apps validates and queues, then returns an explicit HTTP Response action with status 202 and content type application/json after successful Service Bus enqueue (interface 3):

```json
{"ticketId":"MKT-1001","status":"queued"}
```

A Request trigger without a Response action may return HTTP 202 before enqueue; the backend must require valid JSON with matching ticketId and status="queued", not just HTTP status. A malformed ticket returns 400; a confirmed queue failure returns an appropriate non-2xx error. Empty/malformed 202, mismatched ID or timeout is submission unconfirmed. Use bounded HTTP retries with the same ticket ID. If the backend writes a queued status record after acknowledgement, conditionally create it only if absent; never overwrite worker progress. If submission is uncertain, check by ticket ID rather than issuing a new ticket.

## 3. Logic App → Azure Service Bus

The queue is named marketing-tickets. Logic Apps sends the validated ticket as one JSON message (encode per selected connector and decode once in worker). Broker metadata:

```json
{
  "messageId": "MKT-1001",
  "contentType": "application/json",
  "correlationId": "MKT-1001",
  "body": {
    "ticketId": "MKT-1001",
    "pageId": "summer-plans",
    "field": "headline",
    "operation": "replace",
    "request": "Make the headline reflect the approved $35 starting price.",
    "notes": "Keep it short and friendly."
  }
}
```

This object illustrates message properties plus body; the body itself is the ticket from interface 2, not a second wrapper. The queue accepts the message; the Logic App records a successful send and returns 202. On error, don't report success.

For the lab, leave broker duplicate detection disabled so conflicting ticket IDs are observable by the worker. Protect tickets using application-side canonical payload hash and conditional storage operations. If broker deduplication is enabled later, ensure different payloads cannot be silently discarded as duplicates.

## 4. Service Bus → Azure Functions worker

The Service Bus trigger invokes Python with the message. Example decoded input (SDK adapter, not literal Azure envelope):

```json
{
  "messageId":"MKT-1001",
  "deliveryCount":1,
  "body":{
    "ticketId":"MKT-1001",
    "pageId":"summer-plans",
    "field":"headline",
    "operation":"replace",
    "request":"Make the headline reflect the approved $35 starting price.",
    "notes":"Keep it short and friendly."
  }
}
```

The worker validates again; conditionally reserves ticketId + canonical payload hash, assigns execution attempt and changes status to processing. It then invokes Foundry (5–8). On successful durable terminal draft or blocked status the trigger completes the message. Transient errors cause retry/abandon; permanent failures and DLQ exhaustion are visible and correlated to the ticket. No HTTP response sent by the queue worker.

## 5. Worker → Foundry prompt agent (Microsoft Copilot harness)

Create an explicit fresh conversation for the attempt using the agent-scoped client. Set configured Foundry project endpoint and agent name. SDK-shaped pseudocode:

```python
client = project.get_openai_client(agent_name=agent_name)
conversation = client.conversations.create()
response = client.responses.create(
    conversation=conversation.id,
    input=json.dumps(ticket)
)
```

The agent already has the versioned marketing-content-editor skill, its instructions and precisely two function-tool definitions. The worker sends the ticket object as serialized JSON, not the whole build skill. The agent can return requests for tools before a final draft. Use the agent-specific Responses endpoint, not the project/model endpoint. On all calls omit store or set store=true and do not use previous_response_id; continue tool turns in the same conversation. Retain actual conversation ID and version in the ticket audit. A new ticket never shares the preceding ticket's conversation.

## 6. Foundry → get_page → Foundry

The agent may ask for the page using the following function-call item (illustrative IDs):

```json
{
  "type":"function_call",
  "name":"get_page",
  "call_id":"call_page_1001",
  "arguments":"{\"pageId\":\"summer-plans\"}"
}
```

The model requests this function; Azure does not magically execute Python. The worker parses and validates the arguments, confirms the page ID matches the ticket, then executes its own get_page function against private storage.

Returned data (snapshot retained by worker, including actual storage ETag):

```json
{
  "pageId":"summer-plans",
  "version":1,
  "fields":{
    "headline":"Explore our mobile plans",
    "body":"Find a plan that fits your needs.",
    "ctaText":"See plans",
    "ctaUrl":"/plans"
  }
}
```

The worker sends a function_call_output item with the original call_id through the agent-scoped Responses API in the same conversation. The API output property is serialized JSON text, e.g.:

```json
{
  "type":"function_call_output",
  "call_id":"call_page_1001",
  "output":"{\"pageId\":\"summer-plans\",\"version\":1,\"fields\":{\"headline\":\"Explore our mobile plans\",\"body\":\"Find a plan that fits your needs.\",\"ctaText\":\"See plans\",\"ctaUrl\":\"/plans\"}}"
}
```

## 7. Foundry → get_approved_facts → Foundry

The agent requests a second read-only function call (it may request both together):

```json
{
  "type":"function_call",
  "name":"get_approved_facts",
  "call_id":"call_facts_1001",
  "arguments":"{\"pageId\":\"summer-plans\"}"
}
```

The worker validates page scope and returns:

```json
{
  "pageId":"summer-plans",
  "catalogVersion":1,
  "facts":[
    {"id":"BRAND-1","approvedText":"Cascade Mobile","rules":["Friendly and clear","No unapproved superlatives"]},
    {"id":"PLAN-1","approvedText":"Plans start at $35/month","rules":["Retain the starting-price qualifier"]},
    {"id":"OFFER-1","approvedText":"Switch online","ctaUrl":"/plans","rules":["No discounted price or unlimited-data claim"]}
  ]
}
```

Serialize this object in a function_call_output with call_id=call_facts_1001. If both calls arrive together, execute both validated handlers and return both outputs in one Responses request. For sequential calls return each result in the same conversation as needed. Follow the bounded loop in SKILL.md.

A missing page/catalog, cross-page request, unknown function, malformed args or failed retrieval blocks the ticket; no arbitrary function invocation, direct web lookup or inferred facts.

## 8. Foundry agent → worker → durable draft

After reviewing page and facts, the agent returns final output_text as a JSON string:

```json
{
  "ticketId":"MKT-1001",
  "proposedEdit":{
    "pageId":"summer-plans",
    "field":"headline",
    "text":"Mobile plans from $35/month"
  },
  "factIds":["PLAN-1"],
  "needsReview":true,
  "issues":[]
}
```

The worker parses JSON, validates the schema, actual tool results, requested field, allowed facts, text safety, and base page snapshot. Only after independent validation does the worker write a durable draft. Illustrative persisted record:

```json
{
  "ticketId":"MKT-1001",
  "status":"needs_review",
  "draftId":"draft-MKT-1001-v1",
  "draftHash":"sha256:example-draft-hash",
  "pageId":"summer-plans",
  "basePageVersion":1,
  "basePageETag":"example-etag-v1",
  "field":"headline",
  "before":"Explore our mobile plans",
  "after":"Mobile plans from $35/month",
  "factIds":["PLAN-1"],
  "factCatalogVersion":1,
  "validation":{"passed":true,"issues":[]}
}
```

In real code calculate a cryptographic hash of the canonical immutable draft, including ticket/page/field/base version, proposal and facts. The displayed placeholder strings are not real hashes or ETags. The agent cannot approve or publish, and its needsReview flag is not an authorization field.

A separate blocked ticket MKT-1002 asks for unapproved free phones. Example agent result:

```json
{
  "ticketId":"MKT-1002",
  "proposedEdit":null,
  "factIds":[],
  "needsReview":true,
  "issues":["No approved fact supports free phones."]
}
```

Persist status=blocked and reason, without a publishable draft.

## 9. Review UI → status backend

`GET /api/tickets/MKT-1001` returns HTTP 200 and the durable draft record above. Before drafting, return the current queued/processing state. Unknown ticket returns 404. Show the existing vs proposed values, applicable fact evidence, validation result, and approval state. Any draft-hash change invalidates prior approval.

## 10. Human reviewer → approval endpoint

Reviewer clicks Approve; the website submits an explicit decision:

```http
POST /api/tickets/MKT-1001/approve
Content-Type: application/json
```
```json
{
  "draftId":"draft-MKT-1001-v1",
  "draftHash":"sha256:example-draft-hash"
}
```

The backend derives operator identity from authorized local execution context, not browser-supplied identity. It checks status=needs_review, validation, exact draft and hash. Record approval with reviewer identity, timestamp and immutable draft hash. Example HTTP 200:

```json
{
  "ticketId":"MKT-1001",
  "status":"approved",
  "draftId":"draft-MKT-1001-v1",
  "draftHash":"sha256:example-draft-hash",
  "approvalId":"approval-1001"
}
```

A separate `POST /api/tickets/MKT-1001/reject` with draftId, draftHash and reason records rejected status. Approval does not alter the CMS. Return 409 for stale or invalid state; a new draft requires a new approval. No model, Logic App or queue message may call the approval endpoint automatically.

## 11. Human operator → publishing endpoint → CMS

Reviewer clicks Publish:

```http
POST /api/tickets/MKT-1001/publish
Content-Type: application/json
```
```json
{
  "draftId":"draft-MKT-1001-v1",
  "draftHash":"sha256:example-draft-hash",
  "approvalId":"approval-1001"
}
```

The local operator backend, separate from the queue worker, loads the authoritative saved record, verifies approval matches the exact hash, validates current rules and base ETag, then performs a conditional CMS update to ONLY the named field. Archive page revision 1; persist publishId and new page revision atomically with the current page update; reconcile ticket/audit on retry. The client cannot supply arbitrary text, page, ETag or reviewer identity in this POST.

HTTP 200 example:

```json
{
  "ticketId":"MKT-1001",
  "status":"published",
  "publishId":"publish-1001",
  "pageId":"summer-plans",
  "previousVersion":1,
  "currentVersion":2
}
```

Identical publish retry returns the previous success; it does not create a second revision. If another update has changed the page since drafting, return HTTP 409:

```json
{
  "error":"stale_draft",
  "message":"The published page changed after this draft was generated. Generate and approve a new draft."
}
```

No write if unapproved, rejected, altered, blocked or stale.

## 12. Website → mock CMS read endpoint

`GET /api/pages/summer-plans` returns HTTP 200 and current structured content. Before publish it returns version 1 and the old headline. After publish:

```json
{
  "pageId":"summer-plans",
  "version":2,
  "fields":{
    "headline":"Mobile plans from $35/month",
    "body":"Find a plan that fits your needs.",
    "ctaText":"See plans",
    "ctaUrl":"/plans"
  }
}
```

The local UI renders these values as escaped text in known template components. No arbitrary HTML generated by the agent. Production systems would replace the mock CMS adapter with a narrowly scoped authenticated CMS integration.

## End-to-end test and error matrix

- Valid MKT-1001: 202 → queued → processing → needs_review → approved → published (version 1 to 2). Assert the old page remains visible until the publish call.
- Unsupported MKT-1002: blocked; no publishable draft.
- Valid MKT-1003: field ctaText becomes "Switch online" using OFFER-1; ctaUrl remains /plans. If based on stale revision, 409; re-draft/review required.
- Repeat same ticket ID/payload: no duplicate processing or final draft. Same ID/different payload: conflict, audit, no overwrite.
- Attempt other-page or unknown tool: block, no arbitrary code execution.
- Failed Service Bus send: explicit non-2xx acknowledgment; no browser queued state. Simulated empty/malformed 202, wrong ticketId or timeout: submission unconfirmed, not queued; reconcile with the original ticket ID.
- With approved fixture changed to $39, fresh MKT-1004 explicitly requests $35: blocked (proposedEdit=null, nonempty issues, no publishable draft). Fresh MKT-1005 requests the currently approved starting price: $39 draft for review, not published. Restore original $35 fixture after test.
- Simulated model 429 or timeout: bounded retry; preserve ticket ID; terminal failure/DLQ visible.
- Approve wrong draft/hash, publish before approval, publish after reject or change draft after approval: reject, no CMS mutation.
- Count actual workflow runs, queue deliveries, all agent/tool turns, total input/output tokens where reported, time, validation results, approval time and cost per successful published update.
