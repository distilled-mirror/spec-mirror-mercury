---
updatedAt: 2026-12-01T00:22:48.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Unmark a reimbursement as paid outside Mercury

Undo a paid-outside-Mercury mark and return the reimbursement to pending review. The token’s user needs the “Reimbursement approval and submission” or “Policy management and approval” permission, and the token needs the `reimbursements:manage` scope or Read and Write access. Access to the organization’s reimbursement account isn’t required. Self-unmarking works only when the organization allows self-approval or has only one admin. Reimbursements that aren’t marked paid outside Mercury can’t be unmarked.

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
    "/spend/reimbursements/{reimbursementId}/unmark-paid": {
      "post": {
        "description": "Undo a paid-outside-Mercury mark and return the reimbursement to pending review. The token’s user needs the “Reimbursement approval and submission” or “Policy management and approval” permission, and the token needs the `reimbursements:manage` scope or Read and Write access. Access to the organization’s reimbursement account isn’t required. Self-unmarking works only when the organization allows self-approval or has only one admin. Reimbursements that aren’t marked paid outside Mercury can’t be unmarked.",
        "operationId": "unmarkReimbursementPaid",
        "parameters": [
          {
            "in": "path",
            "name": "reimbursementId",
            "required": true,
            "schema": {
              "description": "ID for the expense",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "header",
            "name": "Idempotency-Key",
            "required": false,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "204": {
            "description": ""
          },
          "400": {
            "description": "Invalid `Idempotency-Key`"
          },
          "404": {
            "description": "`reimbursementId` not found"
          }
        },
        "summary": "Unmark a reimbursement as paid outside Mercury",
        "tags": [
          "Reimbursements"
        ],
        "x-business-only": true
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
      "description": "Manage Spend Management reimbursements. Automated access is permitted, including from apps and AI agents. You're responsible for your API tokens and for the apps and agents that use them. See [Getting Started](https://docs.mercury.com/docs/getting-started) and sections 2 (Our Proprietary Rights) and 3.2 (Third-Party AI and Connected Services) of the [Terms of Use](https://mercury.com/legal/terms).",
      "name": "Reimbursements",
      "x-business-only": true
    }
  ]
}
```
