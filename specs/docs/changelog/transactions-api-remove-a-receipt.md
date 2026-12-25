---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Transactions API: remove a receipt from a transaction

You can now <Anchor target="_blank" href="https://docs.mercury.com/reference/detachtransactionreceipt">remove a receipt from a transaction</Anchor>, whether it was attached manually or matched automatically:

```
DELETE https://api.mercury.com/api/v1/transaction/{transactionId}/attachments/{attachmentId}
```

* Only the member who owns the receipt can remove it, and they must still have access to the transaction in Mercury. Administrators cannot remove another member's receipt.
* Only receipts can be removed. Bills and other files return `422`.
* Removing the last receipt that meets the transaction's receipt requirement can reopen a receipt task.
* A removal cannot be undone. To put the file back, <Anchor target="_blank" href="https://docs.mercury.com/reference/createattachmentuploadurl">upload it again</Anchor>.

The token needs the `transactions:update` scope or Read and Write access. `receipts:manage` alone is not enough.

The Mercury MCP server offers the same action as `detachTransactionReceipt`. See <Anchor target="_blank" href="https://docs.mercury.com/docs/supported-tools-on-mercury-mcp">Supported tools</Anchor>.
