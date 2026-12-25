---
updatedAt: 2026-12-24T18:01:40.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Get Spend Requests settings

Read whether the organization accepts Spend Requests, how many are pending, and the `confirmationVersion` to send when turning them off. Only an active Administrator of the organization can read the setting. The token needs the `spend_requests:read` scope or Read access.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1SpendRequestSettingsResponse": {
        "description": " The organization's Spend Requests setting.",
        "properties": {
          "confirmationVersion": {
            "description": " Send this back when turning the setting off. It changes whenever the setting or the pending\n Spend Requests change.",
            "type": "string"
          },
          "enabled": {
            "description": " Whether members can submit new Spend Requests.",
            "type": "boolean"
          },
          "pendingCount": {
            "description": " How many pending Spend Requests turning the setting off would cancel.",
            "maximum": 9223372036854776000,
            "minimum": -9223372036854776000,
            "type": "integer"
          }
        },
        "required": [
          "enabled",
          "pendingCount",
          "confirmationVersion"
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
    "/spend/spend-requests/settings": {
      "get": {
        "description": "Read whether the organization accepts Spend Requests, how many are pending, and the `confirmationVersion` to send when turning them off. Only an active Administrator of the organization can read the setting. The token needs the `spend_requests:read` scope or Read access.",
        "operationId": "getSpendRequestSettings",
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ApiV1SpendRequestSettingsResponse"
                }
              }
            },
            "description": ""
          },
          "403": {
            "description": "The token's user is not an active Administrator of the organization, or the token lacks the required scope."
          },
          "404": {
            "description": "The Spend Requests settings are not available for this organization."
          }
        },
        "summary": "Get Spend Requests settings",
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
