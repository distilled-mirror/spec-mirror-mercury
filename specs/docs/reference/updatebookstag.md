---
updatedAt: 2026-12-16T21:38:46.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Rename a tag

Renames a tag of a Books instance and returns it as `tag`, in the shape getBooksTags lists it (`id`, `name`, `tagGroupId`, `tagGroupName`, `enabled`). A tag is a label in a tag group, such as a client in a "Clients" group. Pass the new `name` (1 to 255 characters, not blank); it must be unique within the tag's group, and a name the group already has fails with a 4xx and the reason. The renamed tag keeps its `id`, and every line entry and transaction it is applied to keeps it. Tags in platform default groups can be renamed as well as those in the instance's own groups. If the request fails with a 5xx, the rename may still have been saved: list tags with getBooksTags, filtered by the new `name`, before retrying. To find tag IDs, use getBooksTags; to create a tag, use createBooksTag.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "BooksAPITag": {
        "description": " A tag: a label in a tag group, such as one client in a \"Clients\" group. Apply it to a line entry by passing its `id` in the line entry's `tagIds`; a line entry can carry at most one tag from each group.",
        "properties": {
          "enabled": {
            "description": " Whether the tag is enabled. Disabled tags are hidden from lists unless `includeDisabled` is true.",
            "type": "boolean"
          },
          "id": {
            "description": " The unique identifier of the tag, to pass in `tagIds`.",
            "example": "7JRNsKwy2Lw66caxVU7WGC",
            "format": "base58 (max length 22)",
            "type": "string"
          },
          "name": {
            "description": " The tag's display name.",
            "type": "string"
          },
          "tagGroupId": {
            "description": " The identifier of the tag group the tag belongs to.",
            "example": "7JRNsKwy2Lw66caxVU7WGC",
            "format": "base58 (max length 22)",
            "type": "string"
          },
          "tagGroupName": {
            "description": " The display name of the tag group the tag belongs to.",
            "type": "string"
          }
        },
        "required": [
          "id",
          "name",
          "tagGroupId",
          "tagGroupName",
          "enabled"
        ],
        "type": "object"
      },
      "BooksAPITagResponse": {
        "description": " The tag a create or rename left in place.",
        "properties": {
          "tag": {
            "allOf": [
              {
                "$ref": "#/components/schemas/BooksAPITag"
              },
              {
                "description": " The tag, as getBooksTags lists it."
              }
            ]
          }
        },
        "required": [
          "tag"
        ],
        "type": "object"
      },
      "UpdateBooksAPITagRequest": {
        "description": " Request to rename a tag.",
        "properties": {
          "name": {
            "description": " The tag's new name, 1 to 255 characters and not blank. It must be unique within the tag's group.",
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
    "/books/tag/{tagId}": {
      "post": {
        "description": "Renames a tag of a Books instance and returns it as `tag`, in the shape getBooksTags lists it (`id`, `name`, `tagGroupId`, `tagGroupName`, `enabled`). A tag is a label in a tag group, such as a client in a \"Clients\" group. Pass the new `name` (1 to 255 characters, not blank); it must be unique within the tag's group, and a name the group already has fails with a 4xx and the reason. The renamed tag keeps its `id`, and every line entry and transaction it is applied to keeps it. Tags in platform default groups can be renamed as well as those in the instance's own groups. If the request fails with a 5xx, the rename may still have been saved: list tags with getBooksTags, filtered by the new `name`, before retrying. To find tag IDs, use getBooksTags; to create a tag, use createBooksTag.",
        "operationId": "updateBooksTag",
        "parameters": [
          {
            "in": "path",
            "name": "tagId",
            "required": true,
            "schema": {
              "description": "The ID of the tag to rename, as returned by getBooksTags or createBooksTag.",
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
                "$ref": "#/components/schemas/UpdateBooksAPITagRequest"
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
                  "$ref": "#/components/schemas/BooksAPITagResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `body` or `booksId`"
          },
          "404": {
            "description": "`tagId` not found"
          }
        },
        "summary": "Rename a tag",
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
