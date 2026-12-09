---
updatedAt: 2026-12-08T20:14:50.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Attach an uploaded file to a transaction

Attach a file uploaded through createAttachmentUploadUrl to a transaction as a receipt, bill, or other file. Upload the file before attaching it. Only the member whose token requested the upload URL can attach the file. You can attach the same upload to more than one transaction. The token needs the `transactions:update` scope or Read and Write access.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApiV1AttachTransactionAttachmentRequest": {
        "description": " Attach an uploaded file to a transaction.",
        "properties": {
          "attachmentType": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1AttachmentType"
              }
            ]
          }
        },
        "required": [
          "attachmentType"
        ],
        "type": "object"
      },
      "ApiV1AttachmentType": {
        "enum": [
          "receipt",
          "bill",
          "other"
        ],
        "type": "string"
      },
      "ApiV1TransactionAttachmentResponse": {
        "description": " A file attached to a transaction.",
        "properties": {
          "attachmentId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/AttachmentId"
              }
            ]
          },
          "attachmentType": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApiV1AttachmentType"
              }
            ]
          },
          "downloadUrl": {
            "description": " A presigned URL to download the file. It expires after 12 hours.",
            "type": "string"
          },
          "fileName": {
            "maxLength": 299,
            "minLength": 1,
            "type": "string"
          },
          "transactionId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TransactionMetadataId"
              }
            ]
          }
        },
        "required": [
          "attachmentId",
          "transactionId",
          "fileName",
          "attachmentType",
          "downloadUrl"
        ],
        "type": "object"
      },
      "AttachmentId": {
        "description": "ID for the attachment.",
        "format": "uuid",
        "type": "string"
      },
      "TransactionMetadataId": {
        "description": "ID for this transaction",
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
    "/transaction/{transactionId}/attachments/{attachmentId}": {
      "post": {
        "description": "Attach a file uploaded through createAttachmentUploadUrl to a transaction as a receipt, bill, or other file. Upload the file before attaching it. Only the member whose token requested the upload URL can attach the file. You can attach the same upload to more than one transaction. The token needs the `transactions:update` scope or Read and Write access.",
        "operationId": "attachUploadToTransaction",
        "parameters": [
          {
            "in": "path",
            "name": "transactionId",
            "required": true,
            "schema": {
              "description": "ID for this transaction",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "path",
            "name": "attachmentId",
            "required": true,
            "schema": {
              "description": "ID for the attachment.",
              "format": "uuid",
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ApiV1AttachTransactionAttachmentRequest"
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
                  "$ref": "#/components/schemas/ApiV1TransactionAttachmentResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "The request body is invalid, the file hasn't been uploaded to the attachment's uploadUrl yet, or Mercury couldn't read the uploaded file's size, in which case upload it again."
          },
          "403": {
            "description": "The token is read-only or lacks the `transactions:update` scope, or its member can't edit this transaction."
          },
          "404": {
            "description": "The transaction or attachment wasn't found. This includes another organization's transaction, an attachment another member uploaded or deleted, and organizations that attachment uploads aren't available to."
          },
          "409": {
            "description": "The file is already attached to this transaction. If it was removed from this transaction, upload the file again to attach it."
          },
          "413": {
            "description": "The uploaded file is larger than 32 MB."
          }
        },
        "summary": "Attach an uploaded file to a transaction",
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
