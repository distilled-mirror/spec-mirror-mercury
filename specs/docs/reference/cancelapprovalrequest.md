---
updatedAt: 2026-12-15T15:30:15.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Cancel an approval request

Cancel a pending approval request you submitted. Returns 409 if the request is no longer pending.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "ApprovalActionType": {
        "description": "The action an approval request runs once approved, such as createRecipient. Mercury can add new values. Clients must accept unknown values.",
        "enum": [
          "createRecipient",
          "approveReimbursement",
          "deleteRecipient",
          "updateRecipient"
        ],
        "type": "string"
      },
      "ApprovalRequestFailure": {
        "description": " Why an approved request's action failed.",
        "properties": {
          "code": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestFailureCode"
              },
              {
                "description": " What kind of failure stopped the action."
              }
            ]
          },
          "message": {
            "description": " Why the action failed, in words. Present only for actions that share their failure reasons.",
            "nullable": true,
            "type": "string"
          }
        },
        "required": [
          "code"
        ],
        "type": "object"
      },
      "ApprovalRequestFailureCode": {
        "enum": [
          "validationFailed",
          "executionFailed"
        ],
        "type": "string"
      },
      "ApprovalRequestId": {
        "description": "ID for the approval request",
        "format": "uuid",
        "type": "string"
      },
      "ApprovalRequestInput": {
        "description": "The action's input as submitted, in the shape of the action's own create request body.",
        "type": "object"
      },
      "ApprovalRequestResponse": {
        "description": " An action that waits for a person's approval before Mercury runs it.",
        "properties": {
          "actionType": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalActionType"
              },
              {
                "description": " The action Mercury runs once the request is approved, such as @createRecipient@."
              }
            ]
          },
          "dashboardLink": {
            "description": " A link to the page in the Mercury app where the request can be approved or rejected.",
            "type": "string"
          },
          "failure": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestFailure"
              },
              {
                "description": " Why the action failed. Present only when the status is @failed@."
              }
            ],
            "nullable": true
          },
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestId"
              },
              {
                "description": " The approval request's id."
              }
            ]
          },
          "input": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestInput"
              },
              {
                "description": " The action's input as submitted. Present only while the request is pending and your token can read\n the action's resource, such as with @recipients:read@ for @createRecipient@."
              }
            ],
            "nullable": true
          },
          "requirement": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequirement"
              },
              {
                "description": " Who must approve the request, as decided when it was submitted."
              }
            ]
          },
          "resourceType": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalResourceType"
              },
              {
                "description": " The kind of resource the action creates, such as @recipient@."
              }
            ]
          },
          "result": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestResult"
              },
              {
                "description": " What the action produced. Present only when the status is @completed@."
              }
            ],
            "nullable": true
          },
          "status": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ApprovalRequestStatus"
              },
              {
                "description": " Where the request stands."
              }
            ]
          }
        },
        "required": [
          "id",
          "status",
          "actionType",
          "resourceType",
          "requirement",
          "dashboardLink"
        ],
        "type": "object"
      },
      "ApprovalRequestResult": {
        "description": " What an approved request's action produced once it completed.",
        "properties": {
          "resourceId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              },
              {
                "description": " The id of the resource the action created, of the request's @resourceType@."
              }
            ]
          }
        },
        "required": [
          "resourceId"
        ],
        "type": "object"
      },
      "ApprovalRequestStatus": {
        "enum": [
          "pending",
          "approved",
          "completed",
          "failed",
          "rejected",
          "cancelled",
          "expired"
        ],
        "type": "string"
      },
      "ApprovalRequirement": {
        "enum": [
          "requesterOrAdmin",
          "requester",
          "oneAdmin",
          "twoAdmins"
        ],
        "type": "string"
      },
      "ApprovalResourceType": {
        "description": "The kind of resource an approval request's action creates or acts on, such as recipient. Mercury can add new values. Clients must accept unknown values.",
        "enum": [
          "recipient",
          "reimbursement"
        ],
        "type": "string"
      },
      "UUID": {
        "example": "00000000-0000-0000-0000-000000000000",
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
    "/approval-requests/{approvalRequestId}/cancel": {
      "post": {
        "description": "Cancel a pending approval request you submitted. Returns 409 if the request is no longer pending.",
        "operationId": "cancelApprovalRequest",
        "parameters": [
          {
            "in": "path",
            "name": "approvalRequestId",
            "required": true,
            "schema": {
              "description": "ID for the approval request",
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
                  "$ref": "#/components/schemas/ApprovalRequestResponse"
                }
              }
            },
            "description": ""
          },
          "403": {
            "description": "The approval request was submitted by another member; only its requester can cancel it."
          },
          "404": {
            "description": "`approvalRequestId` not found"
          },
          "409": {
            "description": "The approval request is no longer pending, so it cannot be cancelled."
          }
        },
        "summary": "Cancel an approval request",
        "tags": [
          "Approval Requests"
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
      "description": "Read and cancel actions that wait for approval before Mercury runs them",
      "name": "Approval Requests"
    }
  ]
}
```
