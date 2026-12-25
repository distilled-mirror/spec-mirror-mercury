---
updatedAt: 2026-12-24T18:01:40.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Turn Spend Requests on or off

Turn Spend Requests on or off for the organization. Turning them off cancels every pending Spend Request, so send the `confirmationVersion` from the latest `GET /spend/spend-requests/settings`; it is required when `enabled` is false. Only an active Administrator of the organization can change the setting. The token needs the `spend_requests:manage` scope or Read and Write access. Missing or stale confirmation versions and blocked approvals change nothing, so a corrected retry may reuse its `Idempotency-Key`. After a server error or timeout, check the original request’s outcome before retrying because the change may have committed.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1UpdateSpendRequestSettingsRequest": {
        "properties": {
          "confirmationVersion": {
            "description": " Required when turning the setting off: the @confirmationVersion@ from reading the settings.",
            "nullable": true,
            "type": "string"
          },
          "enabled": {
            "description": " Whether members can submit new Spend Requests. Turning this off cancels every pending Spend Request.",
            "type": "boolean"
          }
        },
        "required": [
          "enabled"
        ],
        "type": "object"
      },
      "ApiV1UpdateSpendRequestSettingsResponse": {
        "properties": {
          "cancelledCount": {
            "description": " How many pending Spend Requests this update cancelled. Zero when the setting already had the\n requested value.",
            "maximum": 9223372036854776000,
            "minimum": -9223372036854776000,
            "type": "integer"
          },
          "enabled": {
            "type": "boolean"
          }
        },
        "required": [
          "enabled",
          "cancelledCount"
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
      "post": {
        "description": "Turn Spend Requests on or off for the organization. Turning them off cancels every pending Spend Request, so send the `confirmationVersion` from the latest `GET /spend/spend-requests/settings`; it is required when `enabled` is false. Only an active Administrator of the organization can change the setting. The token needs the `spend_requests:manage` scope or Read and Write access. Missing or stale confirmation versions and blocked approvals change nothing, so a corrected retry may reuse its `Idempotency-Key`. After a server error or timeout, check the original request’s outcome before retrying because the change may have committed.",
        "operationId": "setSpendRequestsEnabled",
        "parameters": [
          {
            "in": "header",
            "name": "Idempotency-Key",
            "required": false,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ApiV1UpdateSpendRequestSettingsRequest"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ApiV1UpdateSpendRequestSettingsResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `body` or `Idempotency-Key`, or `confirmationVersion` missing when turning Spend Requests off. Sending the current value changes nothing and needs no `confirmationVersion`."
          },
          "403": {
            "description": "The token's user is not an active Administrator of the organization, or the token lacks the required scope."
          },
          "404": {
            "description": "The Spend Requests settings are not available for this organization."
          },
          "409": {
            "description": "The setting or the pending Spend Requests changed since `confirmationVersion` was read, a pending Spend Request is being reviewed, or another request with the same `Idempotency-Key` is still in flight or did not cache its response (retry with the same key while in flight; if the earlier attempt failed with a server error or timed out, check the original request's outcome before retrying with a new key, because the write may have committed)."
          },
          "422": {
            "description": "The `Idempotency-Key` was already used with a different body or by another member."
          }
        },
        "summary": "Turn Spend Requests on or off",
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
