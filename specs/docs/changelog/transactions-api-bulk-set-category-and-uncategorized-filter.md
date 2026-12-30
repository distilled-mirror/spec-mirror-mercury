---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Transactions API: bulk set categories and filter uncategorized transactions

You can now assign custom categories to up to 1,000 transactions in one call and filter transactions by whether they have a custom category.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/settransactioncategory">Set categories</Anchor> (`POST /transactions/set-category`) takes 1 to 1,000 `(transactionId, categoryId)` assignments, with each transaction listed at most once. The response groups every requested transaction into `changedIds`, `unchangedIds`, or `skipped` (with the reason, such as `categoryDeleted`, `categoryNotVisibleForKind`, or `ineligible`). To clear a category on a single transaction, use <Anchor target="_blank" href="https://docs.mercury.com/reference/updatetransaction">Update transaction</Anchor>.
* The `uncategorized` boolean query parameter on <Anchor target="_blank" href="https://docs.mercury.com/reference/listtransactions">List all transactions</Anchor> (`GET /transactions`) filters to transactions without a custom `categoryId` (`true`) or with one (`false`). You cannot combine `uncategorized=true` with `categoryId`.

Both features work on custom Mercury categories from <Anchor target="_blank" href="https://docs.mercury.com/reference/listcategories">List categories</Anchor>, not `mercuryCategory` or accounting GL codes. Setting categories requires the `transactions:update` scope or Read and Write access.
