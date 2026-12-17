---
updatedAt: 2026-12-16T19:39:09.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Create a tag group

Creates a tag group owned by a Books instance and returns it as `tagGroup`, in the shape getBooksTagGroups lists it (`id`, `name`, `ownership`, which is `instance`, and `createdAt`). A tag group is a named set of tags, such as "Clients" or "Contractors"; a line entry can carry at most one tag from each group. Pass the group's `name` (1 to 255 characters, not blank). Group names are unique among the instance's own groups (platform default groups don't count): creating a group with a name one of them already has fails with a 4xx and the reason, instead of creating a duplicate. If the request fails with a 5xx, the group may still have been created: list groups with getBooksTagGroups and look for the `name` before retrying. To add tags to the new group, pass its `id` as `tagGroupId` to createBooksTag; then apply those tags with `tagIds` on the line entries of bulkCreateBooksJournalEntries or bulkUpdateBooksJournalEntries, or on the splits of categorizeBooksTransactions. To rename a group, use updateBooksTagGroup.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "BooksAPITagGroup": {
        "description": " A tag group: a named set of tags, such as \"Clients\" or \"Contractors\". A line entry can carry at most one tag from each group.",
        "properties": {
          "createdAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              },
              {
                "description": " When the tag group was created."
              }
            ]
          },
          "id": {
            "description": " The unique identifier of the tag group. Pass it as `tagGroupId` to getBooksTags to list the group's tags.",
            "example": "7JRNsKwy2Lw66caxVU7WGC",
            "format": "base58 (max length 22)",
            "type": "string"
          },
          "name": {
            "description": " The tag group's display name.",
            "type": "string"
          },
          "ownership": {
            "allOf": [
              {
                "$ref": "#/components/schemas/BooksAPITagGroupOwnership"
              },
              {
                "description": " `platform` for a default group shared by every Books instance, which can't be renamed; `instance` for a group that belongs to this Books instance."
              }
            ]
          }
        },
        "required": [
          "id",
          "name",
          "ownership",
          "createdAt"
        ],
        "type": "object"
      },
      "BooksAPITagGroupOwnership": {
        "enum": [
          "platform",
          "instance"
        ],
        "type": "string"
      },
      "BooksAPITagGroupResponse": {
        "description": " The tag group a create or rename left in place.",
        "properties": {
          "tagGroup": {
            "allOf": [
              {
                "$ref": "#/components/schemas/BooksAPITagGroup"
              },
              {
                "description": " The tag group, as getBooksTagGroups lists it."
              }
            ]
          }
        },
        "required": [
          "tagGroup"
        ],
        "type": "object"
      },
      "CreateBooksAPITagGroupRequest": {
        "description": " Request to create a tag group owned by the instance.",
        "properties": {
          "name": {
            "description": " The tag group's name, 1 to 255 characters and not blank. It must be unique among the instance's own tag groups.",
            "format": "size < 256",
            "type": "string"
          }
        },
        "required": [
          "name"
        ],
        "type": "object"
      },
      "UTCTime": {
        "example": "2016-07-22T00:00:00Z",
        "format": "yyyy-mm-ddThh:MM:ssZ",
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
    "/books/tag-groups": {
      "post": {
        "description": "Creates a tag group owned by a Books instance and returns it as `tagGroup`, in the shape getBooksTagGroups lists it (`id`, `name`, `ownership`, which is `instance`, and `createdAt`). A tag group is a named set of tags, such as \"Clients\" or \"Contractors\"; a line entry can carry at most one tag from each group. Pass the group's `name` (1 to 255 characters, not blank). Group names are unique among the instance's own groups (platform default groups don't count): creating a group with a name one of them already has fails with a 4xx and the reason, instead of creating a duplicate. If the request fails with a 5xx, the group may still have been created: list groups with getBooksTagGroups and look for the `name` before retrying. To add tags to the new group, pass its `id` as `tagGroupId` to createBooksTag; then apply those tags with `tagIds` on the line entries of bulkCreateBooksJournalEntries or bulkUpdateBooksJournalEntries, or on the splits of categorizeBooksTransactions. To rename a group, use updateBooksTagGroup.",
        "operationId": "createBooksTagGroup",
        "parameters": [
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
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/CreateBooksAPITagGroupRequest"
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
                  "$ref": "#/components/schemas/BooksAPITagGroupResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `body` or `booksId`"
          }
        },
        "summary": "Create a tag group",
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
