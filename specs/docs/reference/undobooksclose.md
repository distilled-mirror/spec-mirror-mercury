---
updatedAt: 2026-12-17T03:03:18.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Undo the latest close

Undoes (reopens) the books' latest close, the one with the latest `closeDate`, by its `closeId` from getBooksCloses. The books are then closed through the close before it, or not closed at all if it was the only one. Only the latest close can be undone: any other close is a 409 and nothing is deleted. A `closeId` that getBooksCloses doesn't return, including a close that was already undone, is a 404 and nothing changes. Undoing a close changes no journal entries, reviews, or reconciliations. A 503 means Books couldn't undo the close or couldn't confirm the undo; retrying the same request is safe, and a retry after an undo that landed returns 404. Returns no content on success.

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
    "/books/close/{closeId}": {
      "delete": {
        "description": "Undoes (reopens) the books' latest close, the one with the latest `closeDate`, by its `closeId` from getBooksCloses. The books are then closed through the close before it, or not closed at all if it was the only one. Only the latest close can be undone: any other close is a 409 and nothing is deleted. A `closeId` that getBooksCloses doesn't return, including a close that was already undone, is a 404 and nothing changes. Undoing a close changes no journal entries, reviews, or reconciliations. A 503 means Books couldn't undo the close or couldn't confirm the undo; retrying the same request is safe, and a retry after an undo that landed returns 404. Returns no content on success.",
        "operationId": "undoBooksClose",
        "parameters": [
          {
            "in": "path",
            "name": "closeId",
            "required": true,
            "schema": {
              "description": "unique id for a close; emitted as base-58, but a base-16 UUID is also accepted",
              "example": "7JRNsKwy2Lw66caxVU7WGC",
              "format": "base58 (max length 22)",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "booksId",
            "required": false,
            "schema": {
              "description": "The Books instance to act on. Must be the token organization's own instance, which it defaults to.",
              "format": "uuid",
              "type": "string"
            }
          }
        ],
        "responses": {
          "204": {
            "description": ""
          },
          "400": {
            "description": "Invalid `booksId`"
          },
          "404": {
            "description": "`closeId` not found"
          }
        },
        "summary": "Undo the latest close",
        "tags": [
          "Books"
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
      "description": "Manage organization books",
      "name": "Books",
      "x-business-only": true
    }
  ]
}
```
