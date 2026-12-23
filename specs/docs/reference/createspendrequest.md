---
updatedAt: 2026-12-23T00:20:57.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Create a spend request

Submit a new spend request as the token's user: either a new card request (`type: "card"`) or a limit increase request on an existing open card owned by the requester (`type: "limit"`). For limit requests, `amount` is the requested new total spending limit on `cardLimit`-funded cards, or the requested additional budget allocation increase on `budgets`-funded cards. Returns the new spend request id.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1CreateSpendRequestRequest": {
        "description": " Request payload for @POST /api/v1/spend/spend-requests@.",
        "properties": {
          "amount": {
            "allOf": [
              {
                "$ref": "#/components/schemas/Dollar"
              },
              {
                "description": " Positive USD amount. Optional spending limit for @card@ requests; required for @limit@\n requests. For @limit@ requests on @cardLimit@-funded cards, this is the requested new total\n spending limit; on @budgets@-funded cards, this is the requested additional budget allocation\n increase."
              }
            ],
            "nullable": true
          },
          "cardId": {
            "description": " Existing open card owned by the requester. Required for @limit@ requests; omitted for @card@ requests.",
            "format": "uuid",
            "nullable": true,
            "type": "string"
          },
          "cardKind": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1SpendRequestCardKind"
              },
              {
                "description": " Optional card kind for @card@ requests; defaults to @credit@."
              }
            ],
            "nullable": true
          },
          "cardRealm": {
            "description": " Optional card realm for @card@ requests; defaults to @virtual@.",
            "nullable": true,
            "type": "string"
          },
          "duration": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1SpendRequestDuration"
              },
              {
                "description": " @permanent@ or @temporary@. Defaults to @permanent@."
              }
            ],
            "nullable": true
          },
          "expirationDate": {
            "allOf": [
              {
                "$ref": "#/components/schemas/Day"
              },
              {
                "description": " Optional end date for temporary limit requests or one-time card requests."
              }
            ],
            "nullable": true
          },
          "limitPeriod": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1SpendRequestLimitPeriod"
              },
              {
                "description": " Optional limit period for @card@ requests; defaults to @monthly@."
              }
            ],
            "nullable": true
          },
          "memo": {
            "description": " Non-empty reason for the spend request (at most 140 characters).",
            "type": "string"
          },
          "nickname": {
            "description": " Optional nickname for @card@ requests.",
            "maxLength": 299,
            "minLength": 1,
            "nullable": true,
            "type": "string"
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/SpendRequestType"
              },
              {
                "description": " @card@ to request a new card, or @limit@ to request a limit increase on an existing card."
              }
            ]
          }
        },
        "required": [
          "type",
          "memo"
        ],
        "type": "object"
      },
      "ApiV1CreateSpendRequestResponse": {
        "properties": {
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              }
            ]
          }
        },
        "required": [
          "id"
        ],
        "type": "object"
      },
      "ApiV1SpendRequestCardKind": {
        "enum": [
          "debit",
          "credit"
        ],
        "type": "string"
      },
      "ApiV1SpendRequestConflictResponse": {
        "description": " Structured 409 conflict payload returned when a pending card or limit request already exists.",
        "properties": {
          "blockingRequestId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              }
            ],
            "nullable": true
          },
          "cardLastFour": {
            "nullable": true,
            "type": "string"
          },
          "errors": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ErrorMessage"
              }
            ]
          },
          "submittedAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              }
            ],
            "nullable": true
          }
        },
        "required": [
          "errors"
        ],
        "type": "object"
      },
      "ApiV1SpendRequestDuration": {
        "enum": [
          "permanent",
          "temporary"
        ],
        "type": "string"
      },
      "ApiV1SpendRequestLimitPeriod": {
        "enum": [
          "daily",
          "weekly",
          "monthly",
          "yearly"
        ],
        "type": "string"
      },
      "Day": {
        "example": "2016-07-22",
        "format": "date",
        "type": "string"
      },
      "Dollar": {
        "description": "A dollar amount",
        "format": "double",
        "type": "number"
      },
      "ErrorMessage": {
        "properties": {
          "message": {
            "type": "string"
          }
        },
        "required": [
          "message"
        ],
        "type": "object"
      },
      "SpendRequestType": {
        "description": "Kind of spend request: `card` (request a new card) or `limit` (increase limit on an existing card).",
        "enum": [
          "card",
          "limit"
        ],
        "type": "string"
      },
      "UTCTime": {
        "example": "2016-07-22T00:00:00Z",
        "format": "yyyy-mm-ddThh:MM:ssZ",
        "type": "string"
      },
      "UUID": {
        "example": "00000000-0000-0000-0000-000000000000",
        "format": "uuid",
        "type": "string"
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
    "/spend/spend-requests": {
      "post": {
        "description": "Submit a new spend request as the token's user: either a new card request (`type: \"card\"`) or a limit increase request on an existing open card owned by the requester (`type: \"limit\"`). For limit requests, `amount` is the requested new total spending limit on `cardLimit`-funded cards, or the requested additional budget allocation increase on `budgets`-funded cards. Returns the new spend request id.",
        "operationId": "createSpendRequest",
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
                "$ref": "#/components/schemas/ApiV1CreateSpendRequestRequest"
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
                  "$ref": "#/components/schemas/ApiV1CreateSpendRequestResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `body` or `Idempotency-Key`"
          },
          "409": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ApiV1SpendRequestConflictResponse"
                }
              }
            },
            "description": "Conflict: a pending card request or pending limit increase request for the target card already exists (returns `blockingRequestId`, `submittedAt`, and `cardLastFour` when available; do not retry), the card uses a shared budget that cannot take limit increase requests (do not retry), or another request with the same `Idempotency-Key` is still in flight or did not cache its response (retry with the same key while in flight; if the earlier attempt failed with a server error or timed out, check the original request's outcome before retrying with a new key, because the write may have committed)."
          },
          "422": {
            "description": "The requested limit is not greater than the card's current limit or exceeds the maximum storable amount, or the Idempotency-Key was reused with a different request payload or user."
          }
        },
        "summary": "Create a spend request",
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
