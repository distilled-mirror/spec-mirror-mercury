---
updatedAt: 2026-12-29T19:24:10.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Create a reimbursement

Submit a new reimbursement as the token's user. Only that user can edit or cancel it. Returns the new reimbursement id.

To attach receipts, request an upload URL for each file with createAttachmentUploadUrl (which requires the `transactions:update` scope or Read and Write access), upload the file, then pass each `attachmentId` in `attachmentIds`. An organization’s policy can require a receipt and block a reimbursement without one with a 422.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1CreateReimbursementRequest": {
        "description": " Create a reimbursement (a regular, non-mileage expense).",
        "properties": {
          "amount": {
            "description": " The positive amount spent.",
            "multipleOf": 0.01,
            "type": "number"
          },
          "attachmentIds": {
            "description": " Receipt files, in the order to show them: up to 10 `attachmentId` values from createAttachmentUploadUrl. Upload each file first. Omit for no attachments.",
            "items": {
              "$ref": "#/components/schemas/AttachmentId"
            },
            "nullable": true,
            "type": "array"
          },
          "categoryId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/CategoryId"
              }
            ],
            "nullable": true
          },
          "currency": {
            "allOf": [
              {
                "$ref": "#/components/schemas/CurrencyCode"
              },
              {
                "description": " The currency the money was spent in (e.g. \"USD\")."
              }
            ]
          },
          "datePaidFor": {
            "allOf": [
              {
                "$ref": "#/components/schemas/Day"
              },
              {
                "description": " When the money was actually spent."
              }
            ]
          },
          "merchantName": {
            "description": " Where the money was spent, e.g. \"Starbucks\".",
            "maxLength": 299,
            "minLength": 1,
            "type": "string"
          },
          "notes": {
            "maxLength": 5000,
            "minLength": 1,
            "nullable": true,
            "type": "string"
          }
        },
        "required": [
          "amount",
          "currency",
          "datePaidFor",
          "merchantName"
        ],
        "type": "object"
      },
      "ApiV1CreateReimbursementResponse": {
        "description": " The stable id of a freshly created reimbursement; GET it for the full view.",
        "properties": {
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ExpenseId"
              }
            ]
          }
        },
        "required": [
          "id"
        ],
        "type": "object"
      },
      "AttachmentId": {
        "description": "ID for the attachment.",
        "format": "uuid",
        "type": "string"
      },
      "CategoryId": {
        "description": "ID for the category",
        "format": "uuid",
        "type": "string"
      },
      "CurrencyCode": {
        "type": "string"
      },
      "Day": {
        "example": "2016-07-22",
        "format": "date",
        "type": "string"
      },
      "ExpenseId": {
        "description": "ID for the expense",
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
    "/spend/reimbursements": {
      "post": {
        "description": "Submit a new reimbursement as the token's user. Only that user can edit or cancel it. Returns the new reimbursement id.\n\nTo attach receipts, request an upload URL for each file with createAttachmentUploadUrl (which requires the `transactions:update` scope or Read and Write access), upload the file, then pass each `attachmentId` in `attachmentIds`. An organization’s policy can require a receipt and block a reimbursement without one with a 422.",
        "operationId": "createReimbursement",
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
                "$ref": "#/components/schemas/ApiV1CreateReimbursementRequest"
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
                  "$ref": "#/components/schemas/ApiV1CreateReimbursementResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "The request body is invalid, an attachment’s file hasn’t been uploaded to its `uploadUrl` yet, the uploaded file is empty, or Mercury couldn’t read the uploaded file’s size, in which case upload it again."
          },
          "403": {
            "description": "The token lacks the `reimbursements:manage` scope, its member cannot submit reimbursements, or reimbursements are not enabled for this organization."
          },
          "404": {
            "description": "The category or an attachment wasn’t found. This includes another member’s, another organization’s, a deleted, a confirmed, or a web-session attachment."
          },
          "409": {
            "description": "A request with this Idempotency-Key is still being processed or failed. Retry with a new Idempotency-Key."
          },
          "413": {
            "description": "An uploaded file is larger than 32 MB."
          },
          "422": {
            "description": "The organization’s policy blocks the reimbursement, for example because it requires a receipt; the amount or currency isn’t valid; `attachmentIds` has more than 10 IDs; or the Idempotency-Key was already used with a different request or by another member."
          }
        },
        "summary": "Create a reimbursement",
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
