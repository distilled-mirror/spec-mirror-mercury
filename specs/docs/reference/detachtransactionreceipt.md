---
updatedAt: 2026-12-22T16:34:37.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Remove a receipt from a transaction

Remove a receipt attachment from a transaction, whether attached manually or auto-matched. Only the member who owns the attachment can remove it; admins cannot remove another member's receipt. To correct a wrongly attached receipt, remove it here, then upload a new file with createAttachmentUploadUrl and attach it with attachUploadToTransaction (reattaching the same attachmentId to this transaction returns 409 while another transaction still links it, or 404 once its last link is removed). Removing the last qualifying receipt rechecks the transaction's receipt requirement and can reopen a receipt task. Links to other transactions stay intact, the stored file is retained, and the attachment record is soft-deleted only after its last active link is removed. On getReceipt, match history keeps status `matched` and `matchedTransactionId` while `matchedAttachmentId` is omitted; a manual Gmail scan can match it again. Removal does not undo an accounting export. Repeating a removal that already succeeded returns 404 and leaves state unchanged; after an ambiguous response, reread the transaction (scoped tokens also need `transactions:read`) before assuming success. The token needs the `transactions:update` scope or Read and Write access (`receipts:manage` alone is insufficient) and transaction edit access.

# OpenAPI definition

```json
{
  "components": {
    "securitySchemes": {
      "bearerAuth": {
        "description": "Bearer token authentication for Mercury API.\n\nUse your API token in the Authorization header:\n`Authorization: Bearer TOKEN`\n\nExample:\n`Authorization: Bearer secret-token:mercury_production_wma_24SCp4G81X3yHL4Wq8FgzuaP9ye3VKf2mgTDctXyRg5HY_yrucrem`\n\nYour Mercury API token should include the 'secret-token:' prefix.\nTokens can be generated from your Mercury dashboard settings.\n",
        "scheme": "bearer",
        "type": "http"
      }
    }
  },
  "info": {
    "description": "Streamline financial tasks with secure account management and transaction processing. Enables user registration, balance tracking, and payment handling.",
    "title": "Mercury API",
    "version": "1.0.0"
  },
  "openapi": "3.0.0",
  "paths": {
    "/transaction/{transactionId}/attachments/{attachmentId}": {
      "delete": {
        "description": "Remove a receipt attachment from a transaction, whether attached manually or auto-matched. Only the member who owns the attachment can remove it; admins cannot remove another member's receipt. To correct a wrongly attached receipt, remove it here, then upload a new file with createAttachmentUploadUrl and attach it with attachUploadToTransaction (reattaching the same attachmentId to this transaction returns 409 while another transaction still links it, or 404 once its last link is removed). Removing the last qualifying receipt rechecks the transaction's receipt requirement and can reopen a receipt task. Links to other transactions stay intact, the stored file is retained, and the attachment record is soft-deleted only after its last active link is removed. On getReceipt, match history keeps status `matched` and `matchedTransactionId` while `matchedAttachmentId` is omitted; a manual Gmail scan can match it again. Removal does not undo an accounting export. Repeating a removal that already succeeded returns 404 and leaves state unchanged; after an ambiguous response, reread the transaction (scoped tokens also need `transactions:read`) before assuming success. The token needs the `transactions:update` scope or Read and Write access (`receipts:manage` alone is insufficient) and transaction edit access.",
        "operationId": "detachTransactionReceipt",
        "parameters": [
          {
            "in": "path",
            "name": "transactionId",
            "required": true,
            "schema": {
              "description": "ID of the transaction to remove the receipt from. Use the transaction's `id`, or `matchedTransactionId` paired with `matchedAttachmentId` from getReceipt.",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "path",
            "name": "attachmentId",
            "required": true,
            "schema": {
              "description": "ID of the receipt attachment on the transaction. Use `attachments[].id` from the transaction or the live `matchedAttachmentId` from getReceipt. Do not pass a receipt upload ID, check image, filename, or guessed ID.",
              "format": "uuid",
              "type": "string"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "The receipt was removed from the transaction."
          },
          "403": {
            "description": "The token is read-only or lacks the `transactions:update` scope (`receipts:manage` alone is insufficient), or its member can't edit this transaction."
          },
          "404": {
            "description": "The receipt attachment link wasn't found. This includes organizations where receipt removal is disabled, another organization's transaction, an attachment owned by another member (admins can't remove another member's receipt), a transaction that doesn't link to that attachment, or a receipt already removed."
          },
          "422": {
            "description": "The attachment isn't a receipt (for example, a bill or other file). Only receipt attachments can be removed through this endpoint."
          }
        },
        "summary": "Remove a receipt from a transaction",
        "tags": [
          "Transactions"
        ]
      }
    }
  },
  "security": [
    {
      "bearerAuth": []
    }
  ],
  "servers": [
    {
      "description": "Mercury API URL",
      "url": "https://api.mercury.com/api/v1"
    }
  ],
  "tags": [
    {
      "description": "Manage transactions",
      "name": "Transactions"
    }
  ]
}
```
