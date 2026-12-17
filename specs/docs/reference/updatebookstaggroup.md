---
updatedAt: 2026-12-16T19:39:09.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Rename a tag group

Renames one of a Books instance's own tag groups and returns it as `tagGroup`, in the shape getBooksTagGroups lists it (`id`, `name`, `ownership`, `createdAt`). Only groups whose `ownership` is `instance` can be renamed; renaming a platform default group (`ownership` `platform`) fails with 403. Pass the new `name` (1 to 255 characters, not blank); it must be unique among the instance's own groups, and a name one of them already has fails with a 4xx and the reason. The renamed group keeps its `id` and its tags, and every line entry and transaction keeps the tags applied to it. If the request fails with a 5xx, the rename may still have been saved: list groups with getBooksTagGroups and look for the new `name` before retrying. To find group IDs, use getBooksTagGroups; to create a group, use createBooksTagGroup.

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
      "UTCTime": {
        "example": "2016-07-22T00:00:00Z",
        "format": "yyyy-mm-ddThh:MM:ssZ",
        "type": "string"
      },
      "UpdateBooksAPITagGroupRequest": {
        "description": " Request to rename one of the instance's own tag groups.",
        "properties": {
          "name": {
            "description": " The tag group's new name, 1 to 255 characters and not blank. It must be unique among the instance's own tag groups.",
            "format": "size < 256",
            "type": "string"
          }
        },
        "required": [
          "name"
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
    "/books/tag-group/{tagGroupId}": {
      "post": {
        "description": "Renames one of a Books instance's own tag groups and returns it as `tagGroup`, in the shape getBooksTagGroups lists it (`id`, `name`, `ownership`, `createdAt`). Only groups whose `ownership` is `instance` can be renamed; renaming a platform default group (`ownership` `platform`) fails with 403. Pass the new `name` (1 to 255 characters, not blank); it must be unique among the instance's own groups, and a name one of them already has fails with a 4xx and the reason. The renamed group keeps its `id` and its tags, and every line entry and transaction keeps the tags applied to it. If the request fails with a 5xx, the rename may still have been saved: list groups with getBooksTagGroups and look for the new `name` before retrying. To find group IDs, use getBooksTagGroups; to create a group, use createBooksTagGroup.",
        "operationId": "updateBooksTagGroup",
        "parameters": [
          {
            "in": "path",
            "name": "tagGroupId",
            "required": true,
            "schema": {
              "description": "The ID of the tag group to rename, as returned by getBooksTagGroups or createBooksTagGroup.",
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
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/UpdateBooksAPITagGroupRequest"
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
          },
          "404": {
            "description": "`tagGroupId` not found"
          }
        },
        "summary": "Rename a tag group",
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
