---
updatedAt: 2026-12-16T00:37:13.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Set categories

Set the custom category (categoryId) on up to 100 transactions. categoryId comes from listCategories. It is different from mercuryCategory and from a GL code. This can't clear a category. Use updateTransaction to clear one transaction. Needs the `transactions:update` scope. Send 1 to 100 assignments. Each assignment pairs a transactionId with a categoryId, and each transaction appears at most once. changedIds were written. unchangedIds already had that category. errors names each transaction the category cannot apply to, for example when it is not eligible for the transaction's type, and includes the message. A categoryId that is unknown, or that belongs to another organization, fails the whole request with 400, and nothing is written.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "CategoryId": {
        "description": "ID for the category",
        "format": "uuid",
        "type": "string"
      },
      "SetTransactionCategoriesRequest": {
        "description": " The assignments to apply, each to a different transaction.",
        "properties": {
          "assignments": {
            "description": " 1 to 100 assignments. Each transaction at most once. Sets categoryId and can't clear it.",
            "items": {
              "$ref": "#/components/schemas/TransactionCategoryAssignment"
            },
            "minItems": 1,
            "type": "array"
          }
        },
        "required": [
          "assignments"
        ],
        "type": "object"
      },
      "SetTransactionCategoriesResponse": {
        "description": " Each requested transaction lands in exactly one list.",
        "properties": {
          "changedIds": {
            "description": " The category was written.",
            "items": {
              "$ref": "#/components/schemas/TransactionMetadataId"
            },
            "type": "array"
          },
          "errors": {
            "description": " The category cannot apply to the transaction, for example because it is\n not eligible for the transaction's type.",
            "items": {
              "$ref": "#/components/schemas/SetTransactionCategoryError"
            },
            "type": "array"
          },
          "unchangedIds": {
            "description": " Already had the requested category; left as they were.",
            "items": {
              "$ref": "#/components/schemas/TransactionMetadataId"
            },
            "type": "array"
          }
        },
        "required": [
          "changedIds",
          "unchangedIds",
          "errors"
        ],
        "type": "object"
      },
      "SetTransactionCategoryError": {
        "description": " Why a category could not be set on a transaction.",
        "properties": {
          "message": {
            "description": " Why, for example the category is not eligible for the transaction's type.",
            "type": "string"
          },
          "transactionId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TransactionMetadataId"
              },
              {
                "description": " The transaction the category could not be set on."
              }
            ]
          }
        },
        "required": [
          "transactionId",
          "message"
        ],
        "type": "object"
      },
      "TransactionCategoryAssignment": {
        "description": " One transaction and the category to set on it.",
        "properties": {
          "categoryId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/CategoryId"
              },
              {
                "description": " Custom category id from listCategories. Not mercuryCategory and not a GL code."
              }
            ]
          },
          "transactionId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TransactionMetadataId"
              },
              {
                "description": " The transaction to categorize."
              }
            ]
          }
        },
        "required": [
          "transactionId",
          "categoryId"
        ],
        "type": "object"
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
    "/transactions/set-category": {
      "post": {
        "description": "Set the custom category (categoryId) on up to 100 transactions. categoryId comes from listCategories. It is different from mercuryCategory and from a GL code. This can't clear a category. Use updateTransaction to clear one transaction. Needs the `transactions:update` scope. Send 1 to 100 assignments. Each assignment pairs a transactionId with a categoryId, and each transaction appears at most once. changedIds were written. unchangedIds already had that category. errors names each transaction the category cannot apply to, for example when it is not eligible for the transaction's type, and includes the message. A categoryId that is unknown, or that belongs to another organization, fails the whole request with 400, and nothing is written.",
        "operationId": "setTransactionCategory",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/SetTransactionCategoriesRequest"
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
                  "$ref": "#/components/schemas/SetTransactionCategoriesResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `body`"
          }
        },
        "summary": "Set categories",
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
