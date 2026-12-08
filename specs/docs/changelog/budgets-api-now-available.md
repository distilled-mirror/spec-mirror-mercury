---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Budgets API now available

Create and manage spend budgets through the API.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/listbudgets">List</Anchor> and <Anchor target="_blank" href="https://docs.mercury.com/reference/getbudget">get</Anchor> budgets, plus a budget's <Anchor target="_blank" href="https://docs.mercury.com/reference/getbudgetmembers">members</Anchor> and <Anchor target="_blank" href="https://docs.mercury.com/reference/getbudgetexpenditures">expenditures</Anchor>.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/createbudget">Create</Anchor> a budget as a draft, then add members and publish it from the Mercury dashboard. <Anchor target="_blank" href="https://docs.mercury.com/reference/updatebudget">Update</Anchor> or <Anchor target="_blank" href="https://docs.mercury.com/reference/archivebudget">archive</Anchor> it.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/assigntransactiontobudget">Assign a transaction</Anchor> to a budget. Pass `allowOverspend: true` to allow an assignment that exceeds the limit.

Card objects now include `spendLimitType`, which says whether card limits or budgets govern spend, and a `budgets` array listing the active budgets linked to the card.
