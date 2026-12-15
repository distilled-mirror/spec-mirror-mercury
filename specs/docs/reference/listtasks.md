---
updatedAt: 2026-12-15T05:04:59.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# List tasks

Retrieve a paginated list of tasks for the user who created the API token. Returns active tasks, newest first, by default. Supports filtering by status and category.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "PositiveDollar": {
        "description": "A positive dollar amount with at least 1 cent.",
        "format": "double",
        "minimum": 0.01,
        "type": "number"
      },
      "Task": {
        "description": " A task that a user must complete.",
        "properties": {
          "amount": {
            "allOf": [
              {
                "$ref": "#/components/schemas/PositiveDollar"
              },
              {
                "description": " The amount in USD that the task is about."
              }
            ],
            "nullable": true
          },
          "category": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskCategory"
              }
            ]
          },
          "completedAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              }
            ],
            "nullable": true
          },
          "createdAt": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              },
              {
                "description": " The date when Mercury created the task."
              }
            ]
          },
          "description": {
            "type": "string"
          },
          "dueDate": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UTCTime"
              }
            ],
            "nullable": true
          },
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              }
            ]
          },
          "kind": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskKind"
              },
              {
                "description": " The type of task. Mercury can add new values. Clients must accept unknown\n values."
              }
            ]
          },
          "product": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskProduct"
              }
            ]
          },
          "relatedResource": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskRelatedResource"
              },
              {
                "description": " The resource that the task refers to."
              }
            ],
            "nullable": true
          },
          "resolution": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskResolution"
              }
            ]
          },
          "status": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskNotificationStatus"
              }
            ]
          },
          "title": {
            "type": "string"
          },
          "urgency": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskUrgency"
              }
            ]
          },
          "webUrl": {
            "description": " The Mercury URL where you can complete the task.",
            "type": "string"
          }
        },
        "required": [
          "id",
          "kind",
          "status",
          "category",
          "product",
          "urgency",
          "title",
          "description",
          "createdAt",
          "webUrl",
          "resolution"
        ],
        "type": "object"
      },
      "TaskCategory": {
        "description": "Open-ended task category. Current values include approvals, people, transactions, spending, verification, accounting, access, and account. Clients must accept new values.",
        "type": "string"
      },
      "TaskKind": {
        "enum": [
          "approveSendMoneyRequest",
          "approveBatchSendMoneyRequest",
          "approveTransferMoneyRequest",
          "approveWireDrawdownAuthorizationRequest",
          "approveMoneyMovementLimitRequest",
          "approveChangeApprovalRulesRequest",
          "approveChangeApprovalPolicyRequest",
          "approveUpdateOrgUserPermissionsRequest",
          "approveRemoveUserRequest",
          "approveInviteUserRequest",
          "approveRestoreUserRequest",
          "approveMfaResetRequest",
          "userEmailBouncedConfirm",
          "userEmailBouncedSupport",
          "confirmDebitCardRollover",
          "completePersonalApplicationAfterPayrollOnboarding",
          "updateCompanyLegalAddress",
          "approveMultiAdminSettingRequest",
          "approveSeparationOfDutiesRequest",
          "choiceRolloverInvitation",
          "choiceRolloverChecklist",
          "staleAttestation",
          "pbKycRefresh",
          "pbTrustResignCertificate",
          "payrollSelfOnboardingRequired",
          "pbInvestApplicationInvite",
          "plaidAccountClassification",
          "approveAchAuthorization",
          "checkbookReversePositivePayPendingReview",
          "replacedDepositoryAccountNumbers",
          "spendPolicyActionRequired",
          "userInformationActionRequired",
          "billingEngineOverduePayment",
          "partnerBankRolloverChecklist",
          "partnerBankRolloverKycApproved",
          "partnerBankRolloverKycRequested",
          "partnerBankRolloverKycReviewInformation",
          "partnerBankRolloverInvite",
          "verifyReimbursementPayoutAccount",
          "incompleteAccountMapping",
          "reauthenticateRutterConnection",
          "updateQuickbooksConnection",
          "updateXeroConnection",
          "postOnboardingExpenseOnboardOrganization",
          "ebbuwAutopay",
          "requestForInformation",
          "mobileRedirectToWeb",
          "approveUpdateOrganizationRoleRequest",
          "reconnectPlaidLinkForBooks",
          "reviewAgentProposal",
          "verifyAutoForwardEmail",
          "reviewTreasuryPortfolio",
          "treasuryApprovedSetUpPortfolio",
          "directDeposit",
          "reviewAutocatCategorization",
          "budgetOverspendReview",
          "approveRiskRuleOverrideInvitation",
          "approveQueuedPaymentApprovalRequest",
          "approveActionApprovalRequest",
          "approveExpenseReimbursement",
          "reviewCardRequest",
          "reviewElevatedPermissionAsk",
          "reviewSpendLimitRequest",
          "reviewSpendPolicyExceptionRequest",
          "reviewSpendPolicyUnlockRequest",
          "reviewBudgetTransactionAssignmentRequest",
          "addPasskey",
          "connectGmailForReceiptMatching",
          "setUpReceiptMatching",
          "downloadMobileApp",
          "updatePayrollDirectDeposit",
          "completeStateTaxWithholding",
          "insufficientFundsForPayroll",
          "approveFundPbFromBbTransferRequest",
          "formationFile83bTask",
          "formationOfficersAndDirectorsTask"
        ],
        "type": "string"
      },
      "TaskNotificationStatus": {
        "enum": [
          "active",
          "completed"
        ],
        "type": "string"
      },
      "TaskProduct": {
        "description": "Open-ended task product. Current values include banking, books, payroll, general, and command. Clients must accept new values.",
        "type": "string"
      },
      "TaskRelatedResource": {
        "description": " The resource that the task refers to.",
        "properties": {
          "id": {
            "description": " The ID of the resource. To get the resource, use the API operation for\n its type. That operation requires its own scope.",
            "type": "string"
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskRelatedResourceType"
              },
              {
                "description": " The type of resource. Mercury can add new values. Clients must accept\n unknown values."
              }
            ]
          }
        },
        "required": [
          "type",
          "id"
        ],
        "type": "object"
      },
      "TaskRelatedResourceType": {
        "enum": [
          "transaction",
          "sendMoneyApprovalRequest",
          "transferMoneyApprovalRequest"
        ],
        "type": "string"
      },
      "TaskResolution": {
        "description": " How to complete the task.",
        "properties": {
          "method": {
            "allOf": [
              {
                "$ref": "#/components/schemas/TaskResolutionMethod"
              }
            ]
          },
          "operations": {
            "description": " The API operations that can complete the task. Each operation requires\n its own scope. This list is empty when you must complete the task in the\n Mercury app. Mercury can add new values. Clients must accept unknown\n values.",
            "items": {
              "$ref": "#/components/schemas/TaskResolutionOperation"
            },
            "type": "array"
          }
        },
        "required": [
          "method",
          "operations"
        ],
        "type": "object"
      },
      "TaskResolutionMethod": {
        "enum": [
          "api",
          "mercuryApp"
        ],
        "type": "string"
      },
      "TaskResolutionOperation": {
        "enum": [
          "uploadTransactionAttachment",
          "updateTransaction"
        ],
        "type": "string"
      },
      "TaskUrgency": {
        "description": "Open-ended task urgency. Current values include critical and normal. Clients must accept new values.",
        "type": "string"
      },
      "TasksResponse": {
        "properties": {
          "page": {
            "properties": {
              "nextPage": {
                "$ref": "#/components/schemas/UUID"
              },
              "previousPage": {
                "$ref": "#/components/schemas/UUID"
              }
            },
            "type": "object"
          },
          "tasks": {
            "items": {
              "$ref": "#/components/schemas/Task"
            },
            "type": "array"
          }
        },
        "required": [
          "tasks",
          "page"
        ],
        "type": "object"
      },
      "UTCTime": {
        "example": "2016-07-22T00:00:00Z",
        "format": "yyyy-mm-ddThh:MM:ssZ",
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
    "/tasks": {
      "get": {
        "description": "Retrieve a paginated list of tasks for the user who created the API token. Returns active tasks, newest first, by default. Supports filtering by status and category.",
        "operationId": "listTasks",
        "parameters": [
          {
            "in": "query",
            "name": "status",
            "required": false,
            "schema": {
              "enum": [
                "active",
                "completed"
              ],
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "category",
            "schema": {
              "items": {
                "description": "Open-ended task category. Current values include approvals, people, transactions, spending, verification, accounting, access, and account. Clients must accept new values.",
                "type": "string"
              },
              "type": "array"
            }
          },
          {
            "in": "query",
            "name": "limit",
            "required": false,
            "schema": {
              "default": 50,
              "description": "Maximum number of results to return. Allowed range: 1 to 100. Defaults to 50",
              "format": "int64",
              "maximum": 100,
              "minimum": 1,
              "type": "integer"
            }
          },
          {
            "in": "query",
            "name": "order",
            "required": false,
            "schema": {
              "default": "desc",
              "description": "Sort order. Can be 'asc' or 'desc'. Defaults to 'desc'",
              "enum": [
                "asc",
                "desc"
              ],
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "start_at",
            "required": false,
            "schema": {
              "description": "The ID of the task to start the page at (inclusive). Cannot be combined with start_after or end_before.",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "start_after",
            "required": false,
            "schema": {
              "description": "The ID of the task to start the page after (exclusive). When provided, results will begin with the task immediately following this ID. Use this for standard forward pagination to get the next page of results. Cannot be combined with end_before.",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "end_before",
            "required": false,
            "schema": {
              "description": "The ID of the task to end the page before (exclusive). When provided, results will end just before this ID and work backwards. Use this for reverse pagination or to retrieve previous pages. Cannot be combined with start_after.",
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
                  "$ref": "#/components/schemas/TasksResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `end_before` or `start_after` or `start_at` or `order` or `limit` or `category` or `status`"
          }
        },
        "summary": "List tasks",
        "tags": [
          "Tasks"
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
      "description": "View the tasks that need action in Mercury",
      "name": "Tasks"
    }
  ]
}
```
