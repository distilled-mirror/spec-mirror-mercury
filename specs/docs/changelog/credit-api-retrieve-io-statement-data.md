---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Credit API: retrieve IO statement data

<Anchor target="_blank" href="https://docs.mercury.com/reference/getcreditaccountstatements">Get credit account statements</Anchor> returns historical IO credit card statements as structured data, paginated by cursor. Each statement has its billing period, opening balance, and closing balance. The balances use the same posting-date boundaries as the statement PDF. Filter by start date with `start` and `end`.
