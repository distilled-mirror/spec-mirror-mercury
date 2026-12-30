---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Reimbursements API: attach receipts when creating a reimbursement

You can now attach receipt files when submitting a reimbursement through <Anchor target="_blank" href="https://docs.mercury.com/reference/createreimbursement">Create a reimbursement</Anchor> (`POST /spend/reimbursements`) and Mercury MCP.

* Request an upload URL for each receipt with <Anchor target="_blank" href="https://docs.mercury.com/reference/createattachmentuploadurl">Request an attachment upload URL</Anchor> (`POST /attachments`). Upload the non-empty file (up to 32 MB) with an HTTP `PUT` request to `uploadUrl` within five minutes, then pass up to 10 `attachmentId` values in `attachmentIds`.
* Each attachment must be an unconfirmed API upload owned by the same member. `PUT /spend/reimbursements/{reimbursementId}` keeps existing receipt attachments when updating other fields.
* Requesting upload URLs requires the `transactions:update` scope or Read and Write access. Submitting the reimbursement requires `reimbursements:manage` or Read and Write access.
