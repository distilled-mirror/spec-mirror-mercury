---
updatedAt: 2026-12-23T00:20:57.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Deny a spend request

Deny a pending spend request on behalf of the organization. Requires card management permissions and access to the card's funding account for limit requests.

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
    "/spend/spend-requests/{spendRequestId}/deny": {
      "post": {
        "description": "Deny a pending spend request on behalf of the organization. Requires card management permissions and access to the card's funding account for limit requests.",
        "operationId": "denySpendRequest",
        "parameters": [
          {
            "in": "path",
            "name": "spendRequestId",
            "required": true,
            "schema": {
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
            "description": "`spendRequestId` not found"
          },
          "409": {
            "description": "The spend request is no longer pending or is held by an in-progress approval (do not retry); or another request with the same `Idempotency-Key` is still in flight or did not cache its response (retry with the same key while in flight; if the earlier attempt failed with a server error or timed out, check the original request's outcome before retrying with a new key, because the write may have committed)."
          },
          "422": {
            "description": "The Idempotency-Key was reused for a different spend request or by another user."
          }
        },
        "summary": "Deny a spend request",
        "tags": [
          "Spend Requests"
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
      "description": "Manage Spend Management card and limit increase requests",
      "name": "Spend Requests",
      "x-business-only": true
    }
  ]
}
```
