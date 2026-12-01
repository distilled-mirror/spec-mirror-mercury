---
updatedAt: 2026-11-30T20:08:34.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# List vendors with their IDs

Lists the vendors of a Books instance, i.e. a party bills (accounts payable) are owed to, with the IDs it goes by. Use it to find the vendor to pass to createBooksBill. A Books vendor is a banking recipient of the organization; the first time it is used in Books, such as on a bill, it is linked to a Books counterparty. Each vendor has `name` (the recipient's name, also the vendor `name` bills show), `recipientId`, and `counterpartyId`. `recipientId` is the Books recipient ID, which is also the `vendorId` in the URL of the vendor's page in Books. The `id` from getRecipients is not a Books recipient ID: createBooksBill rejects it with `Recipient not found`. `counterpartyId` is the Books counterparty ID, which is also the vendor's `id` on bills (getBooksBills, getBooksBill, createBooksBill, updateBooksBill); it is omitted until the recipient is first used in Books. For createBooksBill's `vendor`, pass `{"tag": "counterpartyId", "contents": <counterpartyId>}` when `counterpartyId` is set, and otherwise `{"tag": "recipientId", "contents": <recipientId>}`, which links the recipient to a new counterparty. updateBooksBill accepts only a `counterpartyId`. The list includes active recipients, and deleted recipients that still have a Books counterparty; for those, only `counterpartyId` works, because createBooksBill accepts a `recipientId` only for an active recipient. Vendors deleted in Books are not listed. Vendors are sorted by `name`, ignoring case. Each response is one page of at most `limit` vendors (default 100, at most 1000). To see every vendor, pass `nextPageToken` back as pageToken with the same other parameters, and repeat until a response has no `nextPageToken`. Vendors can't be created through this API.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "BooksAPIVendor": {
        "description": " A Books vendor: a banking recipient of the organization, with every ID it\n goes by. A recipient is linked to a Books counterparty the first time it is\n used in Books, such as on a bill.",
        "properties": {
          "counterpartyId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/BooksCounterpartyId"
              },
              {
                "description": " The vendor's Books counterparty ID, which is also the vendor's `id` on bills (`vendor.id`). Pass it to createBooksBill as `{\"tag\": \"counterpartyId\", \"contents\": ...}`, and to updateBooksBill as `vendor`. Omitted until the recipient is first used in Books."
              }
            ],
            "nullable": true
          },
          "name": {
            "description": " The vendor's name: the recipient's name, which is also the `vendor.name` bills show.",
            "type": "string"
          },
          "recipientId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/RecipientId"
              },
              {
                "description": " The vendor's Books recipient ID, which is also the `vendorId` in the URL of the vendor's page in Books. Pass it to createBooksBill as `{\"tag\": \"recipientId\", \"contents\": ...}` when `counterpartyId` is absent. The `id` from getRecipients is a different ID and is rejected."
              }
            ]
          }
        },
        "required": [
          "name",
          "recipientId"
        ],
        "type": "object"
      },
      "BooksCounterpartyId": {
        "description": "ID for this books counterparty",
        "format": "uuid",
        "type": "string"
      },
      "GetBooksAPIVendorsResponse": {
        "description": " One page of a Books instance's vendors.",
        "properties": {
          "nextPageToken": {
            "description": " Present when more vendors remain: pass it as `pageToken`, with the same other parameters, to fetch the next page. Omitted on the last page.",
            "nullable": true,
            "type": "string"
          },
          "vendors": {
            "description": " The Books instance's vendors on this page, sorted by name, ignoring case.",
            "items": {
              "$ref": "#/components/schemas/BooksAPIVendor"
            },
            "type": "array"
          }
        },
        "required": [
          "vendors"
        ],
        "type": "object"
      },
      "RecipientId": {
        "description": "ID for the recipient",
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
    "/books/vendors": {
      "get": {
        "description": "Lists the vendors of a Books instance, i.e. a party bills (accounts payable) are owed to, with the IDs it goes by. Use it to find the vendor to pass to createBooksBill. A Books vendor is a banking recipient of the organization; the first time it is used in Books, such as on a bill, it is linked to a Books counterparty. Each vendor has `name` (the recipient's name, also the vendor `name` bills show), `recipientId`, and `counterpartyId`. `recipientId` is the Books recipient ID, which is also the `vendorId` in the URL of the vendor's page in Books. The `id` from getRecipients is not a Books recipient ID: createBooksBill rejects it with `Recipient not found`. `counterpartyId` is the Books counterparty ID, which is also the vendor's `id` on bills (getBooksBills, getBooksBill, createBooksBill, updateBooksBill); it is omitted until the recipient is first used in Books. For createBooksBill's `vendor`, pass `{\"tag\": \"counterpartyId\", \"contents\": <counterpartyId>}` when `counterpartyId` is set, and otherwise `{\"tag\": \"recipientId\", \"contents\": <recipientId>}`, which links the recipient to a new counterparty. updateBooksBill accepts only a `counterpartyId`. The list includes active recipients, and deleted recipients that still have a Books counterparty; for those, only `counterpartyId` works, because createBooksBill accepts a `recipientId` only for an active recipient. Vendors deleted in Books are not listed. Vendors are sorted by `name`, ignoring case. Each response is one page of at most `limit` vendors (default 100, at most 1000). To see every vendor, pass `nextPageToken` back as pageToken with the same other parameters, and repeat until a response has no `nextPageToken`. Vendors can't be created through this API.",
        "operationId": "getBooksVendors",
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
          },
          {
            "in": "query",
            "name": "pageToken",
            "required": false,
            "schema": {
              "description": "token for pagination",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "limit",
            "required": false,
            "schema": {
              "default": 100,
              "description": "The maximum number of vendors to return per page, from 1 to 1000. Defaults to 100.",
              "maximum": 1000,
              "minimum": 1,
              "type": "integer"
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/GetBooksAPIVendorsResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `limit` or `pageToken` or `booksId`"
          }
        },
        "summary": "List vendors with their IDs",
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
