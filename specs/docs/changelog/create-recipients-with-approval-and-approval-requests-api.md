---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Create recipients with approval, and the new Approval Requests API

API tokens can now add recipients that wait for a person to approve them in Mercury. You can track those requests with the new Approval Requests API.

#### Create recipients with approval

<Anchor target="_blank" href="https://docs.mercury.com/reference/createrecipient">Create recipient</Anchor> now returns `202` with a pending approval request, instead of `200` with the recipient, when the call needs approval. A call needs approval when:

* you set `requireApproval: true` on the request,
* the token has only the new `recipients:request` scope, or
* your organization requires approval for this connection.

The requester or an administrator approves the request in Mercury. Each request includes a `dashboardLink` to the page where it can be approved or rejected. Once it's approved, Mercury creates the recipient.

If your integration calls Create recipient, make sure it handles the `202` response.

#### Approval Requests API

* **<Anchor target="_blank" href="https://docs.mercury.com/reference/listapprovalrequests">List</Anchor>** approval requests. Administrators see every request; other members see only their own.
* **<Anchor target="_blank" href="https://docs.mercury.com/reference/getapprovalrequest">Get</Anchor>** a request by ID, for example to check whether it's been approved.
* **<Anchor target="_blank" href="https://docs.mercury.com/reference/cancelapprovalrequest">Cancel</Anchor>** a pending request you submitted.

A request's `status` is `pending`, `approved`, `completed`, `failed`, `rejected`, `cancelled`, or `expired`. When it's `completed`, `result` holds what the action created. When it's `failed`, `failure` says why. Pending requests expire after 30 days.

#### Webhooks, events, and scopes

* New `approvalRequest.created` and `approvalRequest.updated` event types for webhooks and the Events API.
* New scopes for custom API tokens: `recipients:request`, `approval_requests:read`, and `approval_requests:cancel`.

Approval requests also work through the Mercury MCP server.
