---
updatedAt: 2026-12-19T14:33:14.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Reveal card details (deprecated)

This Vault endpoint is deprecated and no longer works. Use `createCardRevealUrl` (`POST /cards/{cardId}/reveal-url` on `api.mercury.com`) instead.

> 🚧 **Deprecated: use `POST /cards/{cardId}/reveal-url` instead**
>
> This endpoint is deprecated. To reveal an agent card's details, call <Anchor target="_blank" href="https://docs.mercury.com/reference/createcardrevealurl">Create a card reveal URL</Anchor> (`POST https://api.mercury.com/api/v1/cards/{cardId}/reveal-url`) on the standard API host. It returns a short-lived `revealUrl` and its `expiresAt` time. The `revealUrl` is on the `lithic.com` domain: Lithic is Mercury's card processing partner, and your integration fetches the card details from Lithic directly. If your integration restricts which hosts it can call, allow `lithic.com`.

Learn more about agent cards in <Anchor target="_blank" href="https://support.mercury.com/hc/en-us/articles/51299754284948/">our help center article</Anchor>. Please note that only <Anchor target="_blank" href="https://support.mercury.com/hc/en-us/articles/51299754284948-Agent-cards-Giving-AI-agents-a-card-of-their-own#h_01KZPGP83VSK98EBE0X5Y1E983">agent cards</Anchor>' details can be revealed.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "CardExpiration": {
        "description": "Month and year the card expires.",
        "properties": {
          "month": {
            "description": "Calendar month.",
            "example": 8,
            "maximum": 12,
            "minimum": 1,
            "type": "integer"
          },
          "year": {
            "description": "Four-digit calendar year.",
            "example": 2026,
            "maximum": 2999,
            "minimum": 2000,
            "type": "integer"
          }
        },
        "required": [
          "month",
          "year"
        ],
        "type": "object"
      },
      "CardRevealResponse": {
        "description": " Sensitive card details returned by the card reveal endpoint: the card's\n full number, expiration, and CVC.",
        "properties": {
          "cardNumber": {
            "description": " The card's full primary account number (PAN).",
            "type": "string"
          },
          "cvc": {
            "description": " The card's card verification code (CVC).",
            "type": "string"
          },
          "expiration": {
            "allOf": [
              {
                "$ref": "#/components/schemas/CardExpiration"
              },
              {
                "description": " Month and year the card expires."
              }
            ]
          }
        },
        "required": [
          "cardNumber",
          "expiration",
          "cvc"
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
    "/cards/{cardId}/reveal": {
      "get": {
        "deprecated": true,
        "description": "This Vault endpoint is deprecated and no longer works. Use `createCardRevealUrl` (`POST /cards/{cardId}/reveal-url` on `api.mercury.com`) instead.",
        "operationId": "revealCardPan",
        "parameters": [
          {
            "in": "path",
            "name": "cardId",
            "required": true,
            "schema": {
              "description": "Unique identifier for a card",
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
                  "$ref": "#/components/schemas/CardRevealResponse"
                }
              }
            },
            "description": ""
          },
          "404": {
            "description": "`cardId` not found"
          }
        },
        "servers": [
          {
            "description": "Mercury Vault API URL",
            "url": "https://vault-api.mercury.com/api/v1"
          }
        ],
        "summary": "Reveal card details (deprecated)",
        "tags": [
          "Vault"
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
      "description": "Vault API — sensitive data access",
      "name": "Vault"
    }
  ]
}
```
