---
updatedAt: 2026-12-24T20:04:20.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Update notification settings

Atomically update 1 to 25 distinct `(type, target, channel)` personal notification settings for the credential's user in its organization. Security alerts (`canDisable: false`) can be turned on but not off, and SMS settings are read-only. Turning on `cardPurchases` without a `threshold` notifies on every purchase and replaces any stored threshold, so resend the threshold to keep it. `lowBalance` threshold writes apply only when `enabled: true`. Turning on some settings also ends a pause that covers a group of settings on that channel, which can resume alerts in other categories. The response lists only the settings you sent.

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
      "NotificationSettingUpdate": {
        "description": " One notification setting change to apply on a single channel.",
        "properties": {
          "channel": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationChannel"
              },
              {
                "description": " The channel to change (`email` or `push`). SMS settings are read-only through the API."
              }
            ]
          },
          "enabled": {
            "description": " Whether to turn the channel on or off. Security alerts (`canDisable: false`) can be turned on, not off.",
            "type": "boolean"
          },
          "target": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationSettingTarget"
              },
              {
                "description": " Required for per-account (`lowBalance`) and per-card (`cardPurchases`) settings; omit for company-wide settings."
              }
            ],
            "nullable": true
          },
          "threshold": {
            "description": " Optional threshold in the unit named by `thresholdKind`: US dollars for `minimumAmountUsd` or\n `balanceBelowUsd`, or a percentage (0 to 100) for `percentOfCreditLimit`. For `cardPurchases`, leaving\n it out with `enabled: true` notifies on every purchase and replaces any stored threshold; leaving it out with\n `enabled: false` keeps the stored threshold.\n For `lowBalance`, threshold writes apply only when `enabled: true`.",
            "multipleOf": 0.01,
            "nullable": true,
            "type": "number"
          },
          "type": {
            "allOf": [
              {
                "$ref": "#/components/schemas/NotificationType"
              },
              {
                "description": " The permanent key of the notification type to change."
              }
            ]
          }
        },
        "required": [
          "type",
          "channel",
          "enabled"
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
      "UpdateNotificationSettingsRequest": {
        "description": " Batch request to update 1 to 25 distinct `(type, target, channel)` notification settings atomically.",
        "properties": {
          "updates": {
            "description": " The 1 to 25 distinct settings to update atomically.",
            "items": {
              "$ref": "#/components/schemas/NotificationSettingUpdate"
            },
            "type": "array"
          }
        },
        "required": [
          "updates"
        ],
        "type": "object"
      },
      "UpdateNotificationSettingsResponse": {
        "description": " The updated notification settings after applying a batch write.",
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
          "settings": {
            "description": " The updated settings, sorted by cursor. Absent when the changes were saved but could not be read back; get the\n settings again to see them.",
            "items": {
              "$ref": "#/components/schemas/NotificationSetting"
            },
            "nullable": true,
            "type": "array"
          }
        },
        "required": [
          "appliesTo"
        ],
        "type": "object"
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
      "post": {
        "description": "Atomically update 1 to 25 distinct `(type, target, channel)` personal notification settings for the credential's user in its organization. Security alerts (`canDisable: false`) can be turned on but not off, and SMS settings are read-only. Turning on `cardPurchases` without a `threshold` notifies on every purchase and replaces any stored threshold, so resend the threshold to keep it. `lowBalance` threshold writes apply only when `enabled: true`. Turning on some settings also ends a pause that covers a group of settings on that channel, which can resume alerts in other categories. The response lists only the settings you sent.",
        "operationId": "updateNotificationSettings",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/UpdateNotificationSettingsRequest"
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
                  "$ref": "#/components/schemas/UpdateNotificationSettingsResponse"
                }
              }
            },
            "description": ""
          },
          "400": {
            "description": "Validation error (empty or oversized batch, duplicate key, SMS write, disabling a security alert, invalid or inaccessible target, a setting or channel that isn't available, or an invalid or unexpected threshold)."
          },
          "403": {
            "description": "The token is read-only or lacks the `notification_settings:manage` scope, or its member can't change one of these settings or can't use the API."
          }
        },
        "summary": "Update notification settings",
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
