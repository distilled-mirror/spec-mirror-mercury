---
updatedAt: 2026-12-29T19:24:10.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Request an attachment upload URL

Request a presigned URL to upload a file, such as a receipt, to attach to a transaction or a reimbursement. Upload the file with an HTTP PUT request to uploadUrl within five minutes, then attach it to a transaction with attachUploadToTransaction or pass attachmentId in attachmentIds when calling createReimbursement. Mercury does not match the file to a transaction on its own. For 24 hours, a replay by the same member with the same Idempotency-Key and file name, ignoring any directories, returns the same attachment with a fresh upload URL, until the attachment is attached to a transaction or deleted. The token needs the `transactions:update` scope or Read and Write access.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1AttachmentUploadUrlRequest": {
        "description": " Request a presigned URL to upload a file.",
        "properties": {
          "fileName": {
            "description": " The file's name, including its extension.",
            "maxLength": 299,
            "minLength": 1,
            "type": "string"
          }
        },
        "required": [
          "fileName"
        ],
        "type": "object"
      },
      "ApiV1AttachmentUploadUrlResponse": {
        "description": " The new attachment and the presigned URL to upload its file to. Upload the file with an HTTP\n @PUT@ request to @uploadUrl@, then attach it to a transaction or pass @attachmentId@ when\n creating a reimbursement. Mercury does not try to match the file to a transaction.",
        "properties": {
          "attachmentId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/AttachmentId"
              }
            ]
          },
          "uploadUrl": {
            "description": " The presigned URL to upload the file to.",
            "type": "string"
          }
        },
        "required": [
          "attachmentId",
          "uploadUrl"
        ],
        "type": "object"
      },
      "AttachmentId": {
        "description": "ID for the attachment.",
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
    "/attachments": {
      "post": {
        "description": "Request a presigned URL to upload a file, such as a receipt, to attach to a transaction or a reimbursement. Upload the file with an HTTP PUT request to uploadUrl within five minutes, then attach it to a transaction with attachUploadToTransaction or pass attachmentId in attachmentIds when calling createReimbursement. Mercury does not match the file to a transaction on its own. For 24 hours, a replay by the same member with the same Idempotency-Key and file name, ignoring any directories, returns the same attachment with a fresh upload URL, until the attachment is attached to a transaction or deleted. The token needs the `transactions:update` scope or Read and Write access.",
        "operationId": "createAttachmentUploadUrl",
        "parameters": [
          {
            "description": "A unique key for this upload. For 24 hours, a replay by the same member with the same key and file name returns the same attachment, until it is attached or deleted.",
            "in": "header",
            "name": "Idempotency-Key",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ApiV1AttachmentUploadUrlRequest"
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
                  "$ref": "#/components/schemas/ApiV1AttachmentUploadUrlResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "The request body is invalid, the Idempotency-Key header is missing or blank, or fileName does not name a file."
          },
          "403": {
            "description": "The token is read-only or lacks the `transactions:update` scope, or the member or organization can't use the API."
          },
          "404": {
            "description": "Attachment uploads aren't available to this organization."
          },
          "409": {
            "description": "A request with this Idempotency-Key is still being processed or failed, or its attachment was already attached or deleted. Use a new Idempotency-Key to upload another file."
          },
          "415": {
            "description": "Files with this extension can't be uploaded."
          },
          "422": {
            "description": "The Idempotency-Key was already used with a different file name or by another member."
          }
        },
        "summary": "Request an attachment upload URL",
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
