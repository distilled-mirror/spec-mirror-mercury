---
updatedAt: 2026-12-30T22:16:43.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Get a spend request

Retrieve details of a specific spend request (card request or limit increase request) by its id.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1SpendRequestCardKind": {
        "enum": [
          "debit",
          "credit"
        ],
        "type": "string"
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
      "ApiV1SpendRequestResponse": {
        "description": " Unified spend request resource returned by GET and list endpoints.",
        "properties": {
          "amount": {
            "allOf": [
              {
                "$ref": "#/components/schemas/Dollar"
              },
              {
                "description": " Requested USD amount. For @card@ requests, optional spending limit. For @limit@ requests,\n the requested new total spending limit when @spendLimitType@ is @cardLimit@, or the requested\n additional budget allocation increase when @spendLimitType@ is @budgets@. When\n @extendsTemporaryLimit@ is true, the unchanged amount of the temporary limit being extended."
              }
            ],
            "nullable": true
          },
          "cardId": {
            "description": " Target card for a limit request, or the issued card for an approved card request.",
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
                "description": " Requested card kind (@debit@ or @credit@) for card requests."
              }
            ],
            "nullable": true
          },
          "cardRealm": {
            "description": " Requested card realm (@virtual@ or @physical@) for card requests.",
            "nullable": true,
            "type": "string"
          },
          "createdAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              },
              {
                "description": " Timestamp when the request was created."
              }
            ]
          },
          "duration": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1SpendRequestDuration"
              },
              {
                "description": " Whether a limit increase is @permanent@ or @temporary@."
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
                "description": " Requested expiration date (custom card expiry for card requests, or end date for temporary limit requests)."
              }
            ],
            "nullable": true
          },
          "extendsTemporaryLimit": {
            "description": " Whether a @limit@ request asks only to move the last day of the card's current temporary limit,\n keeping its amount. Only @memo@ and @expirationDate@ of such a request can be updated. Omitted on\n @card@ requests.",
            "nullable": true,
            "type": "boolean"
          },
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              },
              {
                "description": " Stable identifier for this spend request."
              }
            ]
          },
          "issuedCardId": {
            "description": " Card issued when a card request was approved.",
            "format": "uuid",
            "nullable": true,
            "type": "string"
          },
          "limitPeriod": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1SpendRequestLimitPeriod"
              },
              {
                "description": " Limit reset period for card requests (@daily@, @weekly@, @monthly@, or @yearly@)."
              }
            ],
            "nullable": true
          },
          "memo": {
            "description": " Reason or note supplied by the requester.",
            "type": "string"
          },
          "nickname": {
            "description": " Optional card nickname requested on a card request.",
            "maxLength": 299,
            "minLength": 1,
            "nullable": true,
            "type": "string"
          },
          "requesterUserId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UserId"
              },
              {
                "description": " User who submitted the spend request."
              }
            ]
          },
          "reviewedAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              },
              {
                "description": " Timestamp when the request was approved, denied, or cancelled."
              }
            ],
            "nullable": true
          },
          "reviewedByUserId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UserId"
              },
              {
                "description": " Reviewer who approved or denied the request, when reviewed."
              }
            ],
            "nullable": true
          },
          "spendLimitType": {
            "allOf": [
              {
                "$ref": "#/components/schemas/SpendLimitType"
              },
              {
                "description": " How the target card's purchase spending is controlled (@cardLimit@ or @budgets@). Present on\n @limit@ requests; omitted on @card@ requests."
              }
            ],
            "nullable": true
          },
          "status": {
            "allOf": [
              {
                "$ref": "#/components/schemas/SpendRequestStatus"
              },
              {
                "description": " Current review status (@pending@, @approved@, @denied@, @cancelled@, or @expired@)."
              }
            ]
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/SpendRequestType"
              },
              {
                "description": " Whether this is a @card@ request or a @limit@ increase request."
              }
            ]
          },
          "updatedAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              },
              {
                "description": " Timestamp when the request was last updated."
              }
            ]
          }
        },
        "required": [
          "id",
          "type",
          "status",
          "requesterUserId",
          "memo",
          "createdAt",
          "updatedAt"
        ],
        "type": "object"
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
      "SpendLimitType": {
        "enum": [
          "cardLimit",
          "budgets"
        ],
        "type": "string"
      },
      "SpendRequestStatus": {
        "description": "Lifecycle status of the spend request.",
        "enum": [
          "pending",
          "approved",
          "denied",
          "cancelled",
          "expired"
        ],
        "type": "string"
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
      },
      "UserId": {
        "description": "ID for the user",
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
    "/spend/spend-requests/{spendRequestId}": {
      "get": {
        "description": "Retrieve details of a specific spend request (card request or limit increase request) by its id.",
        "operationId": "getSpendRequest",
        "parameters": [
          {
            "in": "path",
            "name": "spendRequestId",
            "required": true,
            "schema": {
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
                  "$ref": "#/components/schemas/ApiV1SpendRequestResponse"
                }
              }
            },
            "description": ""
          },
          "404": {
            "description": "`spendRequestId` not found"
          }
        },
        "summary": "Get a spend request",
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
