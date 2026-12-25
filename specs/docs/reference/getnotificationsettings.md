---
updatedAt: 2026-12-24T20:04:20.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Get notification settings

Retrieve your personal notification settings in the organization the credential acts for, as shown on Settings > Notifications. A setting must match every filter you send. Mercury adds notification types and categories over time; treat unknown values as new rather than errors.

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "NotificationCategory": {
        "enum": [
          "cashFlow",
          "suspiciousActivity",
          "tasksAndApprovals",
          "yourSpending",
          "accountBalances",
          "accounting",
          "billPay",
          "invoicing",
          "checkPayments",
          "collaboration",
          "creditAccount",
          "mercurySubscription",
          "thirdPartyIntegrations",
          "recipients",
          "reimbursements",
          "transfers",
          "userManagement"
        ],
        "type": "string"
      },
      "NotificationChannel": {
        "enum": [
          "email",
          "push",
          "sms"
        ],
        "type": "string"
      },
      "NotificationSetting": {
        "description": " One setting on the page: a notification type, or one account or card of a per-account or per-card type, with\n its channels.",
        "properties": {
          "canDisable": {
            "description": " Whether you can turn the setting off through the API. You can turn a security alert on, but not off.",
            "type": "boolean"
          },
          "category": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationCategory"
              },
              {
                "description": " The section of the settings page that the notification type belongs to."
              }
            ]
          },
          "channels": {
            "description": " The channels the page offers for the setting, in the page's order.",
            "items": {
              "$ref": "#/components/schemas/NotificationSettingChannel"
            },
            "type": "array"
          },
          "description": {
            "description": " The setting's description on the page, where it has one.",
            "nullable": true,
            "type": "string"
          },
          "name": {
            "description": " The setting's label on the page. Labels can change; use the type and target to identify a setting.",
            "type": "string"
          },
          "target": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationSettingTarget"
              },
              {
                "description": " The account or card, for settings that the page shows for each account or card."
              }
            ],
            "nullable": true
          },
          "thresholdKind": {
            "allOf": [
              {
                "$ref": "#/components/schemas/ThresholdKind"
              },
              {
                "description": " What the threshold measures, for settings that have a threshold."
              }
            ],
            "nullable": true
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationType"
              },
              {
                "description": " The permanent key of the notification type."
              }
            ]
          }
        },
        "required": [
          "type",
          "category",
          "name",
          "canDisable",
          "channels"
        ],
        "type": "object"
      },
      "NotificationSettingChannel": {
        "description": " One channel of a setting, as the settings page shows it.",
        "properties": {
          "channel": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationChannel"
              },
              {
                "description": " The channel: email, push or SMS."
              }
            ]
          },
          "enabled": {
            "description": " Whether the page shows the setting as on for this channel.",
            "type": "boolean"
          },
          "threshold": {
            "description": " The threshold the page shows, in the unit that the setting's threshold kind names: US dollars, or a percent of\n the credit limit. Absent for settings without a threshold. A card purchases channel that is enabled with no\n threshold notifies on every purchase, of any amount. A low balance threshold update applies only when the same\n update enables the channel.",
            "multipleOf": 0.01,
            "nullable": true,
            "type": "number"
          }
        },
        "required": [
          "channel",
          "enabled"
        ],
        "type": "object"
      },
      "NotificationSettingTarget": {
        "description": " The account or the card that a per-account or per-card setting is for.",
        "properties": {
          "id": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              },
              {
                "description": " The account ID that the accounts API returns, or the card ID that the cards API returns."
              }
            ]
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationTargetType"
              },
              {
                "description": " Whether the setting is for an account or a card."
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
      "NotificationSettingsAppliesTo": {
        "description": " The person and the company these settings belong to. Settings are per person and per company.",
        "properties": {
          "organizationId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UUID"
              }
            ]
          },
          "userId": {
            "allOf": [
              {
                "$ref": "#/components/schemas/UserId"
              }
            ]
          }
        },
        "required": [
          "userId",
          "organizationId"
        ],
        "type": "object"
      },
      "NotificationSettingsResponse": {
        "description": " One page of your notification settings in one company, as the notification settings page shows them.",
        "properties": {
          "appliesTo": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationSettingsAppliesTo"
              },
              {
                "description": " The person and the company these settings belong to."
              }
            ]
          },
          "page": {
            "description": " Cursors for the next and previous pages of results.",
            "properties": {
              "nextPage": {
                "type": "string"
              },
              "previousPage": {
                "type": "string"
              }
            },
            "type": "object"
          },
          "settings": {
            "description": " The settings on this page of results.",
            "items": {
              "$ref": "#/components/schemas/NotificationSetting"
            },
            "type": "array"
          }
        },
        "required": [
          "appliesTo",
          "settings",
          "page"
        ],
        "type": "object"
      },
      "NotificationTargetType": {
        "enum": [
          "account",
          "card"
        ],
        "type": "string"
      },
      "NotificationType": {
        "enum": [
          "incomingTransactions",
          "outgoingTransactions",
          "monthlyCashFlowDigest",
          "cashFlowInsights",
          "internationalCardTransactions",
          "onlineCardPurchases",
          "failedCardTransactions",
          "failedPayments",
          "twoFactorResetRequests",
          "paymentApprovalRequests",
          "cardRequests",
          "cardLimitRequests",
          "userInviteRequests",
          "userRemovalRequests",
          "userPermissionChangeRequests",
          "roleChangeRequests",
          "userRestoreRequests",
          "accessAndAdminRequests",
          "checksNeedingApproval",
          "spendPolicyExceptionRequests",
          "cardUnlockRequests",
          "reimbursementUpdates",
          "transactionsNeedingDetails",
          "weeklyMissingDetailsReminder",
          "receiptRequestTexts",
          "budgetNearLimit",
          "budgetReset",
          "budgetResetReminder",
          "cardLimitChanges",
          "cardLockWarnings",
          "spendPolicyExceptionDecisions",
          "cardPurchases",
          "lowBalance",
          "accountingSyncFailures",
          "billsReceived",
          "billsReadyForReview",
          "invoicePaid",
          "uncashedChecks",
          "commentsOnMyTransactions",
          "repliesToMyComments",
          "creditBalance",
          "creditLimitChanges",
          "earlyPaymentReminder",
          "autopayOnLowAvailableCredit",
          "autopayUsedBackupAccount",
          "subscriptionRenewalReminders",
          "subscriptionInsufficientBalance",
          "thirdPartyAppConnections",
          "recipientPaymentDetailsUpdates",
          "expensesPendingReview",
          "expensesApprovedForPayment",
          "reimbursementsSent",
          "reimbursementsFailed",
          "autoTransferRuleChanges",
          "usersAdded"
        ],
        "type": "string"
      },
      "ThresholdKind": {
        "enum": [
          "minimumAmountUsd",
          "balanceBelowUsd",
          "percentOfCreditLimit"
        ],
        "type": "string"
      },
      "UUID": {
        "example": "00000000-0000-0000-0000-000000000000",
        "format": "uuid",
        "type": "string"
      },
      "UserId": {
        "description": "ID for the user",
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
    "/notification-settings": {
      "get": {
        "description": "Retrieve your personal notification settings in the organization the credential acts for, as shown on Settings > Notifications. A setting must match every filter you send. Mercury adds notification types and categories over time; treat unknown values as new rather than errors.",
        "operationId": "getNotificationSettings",
        "parameters": [
          {
            "in": "query",
            "name": "type",
            "required": false,
            "schema": {
              "description": "Only return settings of these notification types. Repeat the parameter to send more than one.",
              "items": {
                "enum": [
                  "incomingTransactions",
                  "outgoingTransactions",
                  "monthlyCashFlowDigest",
                  "cashFlowInsights",
                  "internationalCardTransactions",
                  "onlineCardPurchases",
                  "failedCardTransactions",
                  "failedPayments",
                  "twoFactorResetRequests",
                  "paymentApprovalRequests",
                  "cardRequests",
                  "cardLimitRequests",
                  "userInviteRequests",
                  "userRemovalRequests",
                  "userPermissionChangeRequests",
                  "roleChangeRequests",
                  "userRestoreRequests",
                  "accessAndAdminRequests",
                  "checksNeedingApproval",
                  "spendPolicyExceptionRequests",
                  "cardUnlockRequests",
                  "reimbursementUpdates",
                  "transactionsNeedingDetails",
                  "weeklyMissingDetailsReminder",
                  "receiptRequestTexts",
                  "budgetNearLimit",
                  "budgetReset",
                  "budgetResetReminder",
                  "cardLimitChanges",
                  "cardLockWarnings",
                  "spendPolicyExceptionDecisions",
                  "cardPurchases",
                  "lowBalance",
                  "accountingSyncFailures",
                  "billsReceived",
                  "billsReadyForReview",
                  "invoicePaid",
                  "uncashedChecks",
                  "commentsOnMyTransactions",
                  "repliesToMyComments",
                  "creditBalance",
                  "creditLimitChanges",
                  "earlyPaymentReminder",
                  "autopayOnLowAvailableCredit",
                  "autopayUsedBackupAccount",
                  "subscriptionRenewalReminders",
                  "subscriptionInsufficientBalance",
                  "thirdPartyAppConnections",
                  "recipientPaymentDetailsUpdates",
                  "expensesPendingReview",
                  "expensesApprovedForPayment",
                  "reimbursementsSent",
                  "reimbursementsFailed",
                  "autoTransferRuleChanges",
                  "usersAdded"
                ],
                "type": "string"
              },
              "type": "array"
            }
          },
          {
            "in": "query",
            "name": "category",
            "required": false,
            "schema": {
              "description": "Only return settings in these categories. Repeat the parameter to send more than one.",
              "items": {
                "enum": [
                  "cashFlow",
                  "suspiciousActivity",
                  "tasksAndApprovals",
                  "yourSpending",
                  "accountBalances",
                  "accounting",
                  "billPay",
                  "invoicing",
                  "checkPayments",
                  "collaboration",
                  "creditAccount",
                  "mercurySubscription",
                  "thirdPartyIntegrations",
                  "recipients",
                  "reimbursements",
                  "transfers",
                  "userManagement"
                ],
                "type": "string"
              },
              "type": "array"
            }
          },
          {
            "in": "query",
            "name": "channel",
            "required": false,
            "schema": {
              "description": "Only return settings that offer at least one of these channels. Repeat the parameter to send more than one. With `enabled`, the same channel must match both filters.",
              "items": {
                "enum": [
                  "email",
                  "push",
                  "sms"
                ],
                "type": "string"
              },
              "type": "array"
            }
          },
          {
            "in": "query",
            "name": "enabled",
            "required": false,
            "schema": {
              "description": "Only return settings with at least one channel that is on (`true`) or off (`false`). With `channel`, only the channels you name are checked.",
              "type": "boolean"
            }
          },
          {
            "in": "query",
            "name": "targetType",
            "required": false,
            "schema": {
              "description": "Only return per-account (`account`) or per-card (`card`) settings.",
              "enum": [
                "account",
                "card"
              ],
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "accountId",
            "required": false,
            "schema": {
              "description": "Only return settings for this account. Use an account ID from `getAccounts`. An ID you have no settings for returns an empty list.",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "cardId",
            "required": false,
            "schema": {
              "description": "Only return settings for this card. Use a card ID from `listCards`. An ID you have no settings for returns an empty list.",
              "format": "uuid",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "limit",
            "required": false,
            "schema": {
              "default": 500,
              "description": "Maximum number of results to return. Allowed range: 1 to 500. Defaults to 500",
              "format": "int64",
              "maximum": 500,
              "minimum": 1,
              "type": "integer"
            }
          },
          {
            "in": "query",
            "name": "order",
            "required": false,
            "schema": {
              "default": "asc",
              "description": "Sort order. Can be 'asc' or 'desc'. Defaults to 'asc'",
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
              "description": "Start the page at this setting (inclusive). The cursor is `<type>` for a company-wide setting or `<type>:<targetId>` for an account or card setting. Cannot be combined with start_after or end_before.",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "start_after",
            "required": false,
            "schema": {
              "description": "Start the page after this setting (exclusive). To get the next page, send `page.nextPage` from the previous response. The cursor is `<type>` for a company-wide setting or `<type>:<targetId>` for an account or card setting. Cannot be combined with start_at or end_before.",
              "type": "string"
            }
          },
          {
            "in": "query",
            "name": "end_before",
            "required": false,
            "schema": {
              "description": "End the page before this setting (exclusive). To get the previous page, send `page.previousPage` from the previous response. The cursor is `<type>` for a company-wide setting or `<type>:<targetId>` for an account or card setting. Cannot be combined with start_at or start_after.",
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/NotificationSettingsResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Invalid `end_before` or `start_after` or `start_at` or `order` or `limit` or `cardId` or `accountId` or `targetType` or `enabled` or `channel` or `category` or `type`"
          }
        },
        "summary": "Get notification settings",
        "tags": [
          "Notification Settings"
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
      "description": "View and manage your personal notification settings",
      "name": "Notification Settings"
    }
  ]
}
```
