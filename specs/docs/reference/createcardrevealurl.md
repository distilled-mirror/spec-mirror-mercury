---
updatedAt: 2026-12-19T14:33:14.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Create a card reveal URL

Returns a short-lived URL for retrieving an agent card's full card number, expiration date, and CVC. This endpoint is available only for agent cards and requires the same `cards:reveal` permission as the deprecated Vault endpoint.

The `revealUrl` is hosted on `lithic.com`, the domain of Mercury's card processing partner Lithic. Send a `GET` request to the URL with `Accept: application/json` before `expiresAt` (about 60 seconds after creation) to receive `pan`, `exp_month`, `exp_year`, and `cvv`. If you restrict outbound hosts, allow `lithic.com`.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "CardRevealUrlResponse": {
        "description": "A short-lived link for retrieving an agent card's sensitive details.",
        "properties": {
          "expiresAt": {
            "description": "The RFC 3339 timestamp when the URL stops working.",
            "format": "date-time",
            "type": "string"
          },
          "revealUrl": {
            "description": "A signed URL on lithic.com for retrieving the card details.",
            "type": "string"
          }
        },
        "required": [
          "revealUrl",
          "expiresAt"
        ],
        "type": "object"
      }
    },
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
    "/cards/{cardId}/reveal-url": {
      "post": {
        "description": "Returns a short-lived URL for retrieving an agent card's full card number, expiration date, and CVC. This endpoint is available only for agent cards and requires the same `cards:reveal` permission as the deprecated Vault endpoint.\n\nThe `revealUrl` is hosted on `lithic.com`, the domain of Mercury's card processing partner Lithic. Send a `GET` request to the URL with `Accept: application/json` before `expiresAt` (about 60 seconds after creation) to receive `pan`, `exp_month`, `exp_year`, and `cvv`. If you restrict outbound hosts, allow `lithic.com`.",
        "operationId": "createCardRevealUrl",
        "parameters": [
          {
            "in": "path",
            "name": "cardId",
            "required": true,
            "schema": {
              "description": "Unique identifier for a card",
              "format": "uuid",
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/CardRevealUrlResponse"
                }
              }
            },
            "description": ""
          },
          "404": {
            "description": "`cardId` not found"
          }
        },
        "summary": "Create a card reveal URL",
        "tags": [
          "Cards"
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
      "description": "Manage cards",
      "name": "Cards"
    }
  ]
}
```
