---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Transactions API: merchant details, card ID, GL allocations, duplicate override, and filters

Transaction responses, payment endpoints, and transaction listing now support additional fields and query filters.

* `merchant` on transaction responses includes card merchant details (`id`, 4-digit MCC `categoryCode`, Mercury `category`, and local `amount` and `currency` for international card purchases).
* `cardId` on transaction responses identifies the debit or credit card behind a card payment or refund (null otherwise, including for card fee transactions). Look up card details with <Anchor target="_blank" href="https://docs.mercury.com/reference/getcard">Get card</Anchor>.
* `glAllocations` on transaction responses lists GL code allocations assigned through a connected accounting integration. Use `glAllocations` instead of the deprecated `generalLedgerCodeName`, which does not reflect GL codes assigned by Mercury auto-categorization rules.
* `duplicateCheckOverride` on <Anchor target="_blank" href="https://docs.mercury.com/reference/createtransaction">Send money</Anchor> and <Anchor target="_blank" href="https://docs.mercury.com/reference/requestsendmoney">Request send money</Anchor> skips the 24-hour duplicate payment check when set to `true`.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/listtransactions">List all transactions</Anchor> (`GET /transactions`) adds three query filters: repeatable `cardId`, repeatable `accountingStatus` (`pending`, `reviewed`, `syncing`, `synced`, `errored`, `excluded`, or `unsyncable`), and `reviewGroup` (`readyToApprove`, `needsReview`, `missingCoding`, or `missingReceiptOrNote`). `reviewGroup` works on its own or with `accountingStatus=pending`; combining it with any other `accountingStatus` returns `400`.
