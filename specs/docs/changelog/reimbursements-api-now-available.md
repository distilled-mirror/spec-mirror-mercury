---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Reimbursements API now available

You can now manage employee reimbursements through the API:

* **<Anchor target="_blank" href="https://docs.mercury.com/reference/createreimbursement">Create</Anchor>**: submit a reimbursement as the token's user. Only that user can edit or cancel it.
* **List / Get / Update**: retrieve reimbursements and edit pending ones.
* **Approve / Deny / Cancel**: move a reimbursement through review.
* **<Anchor target="_blank" href="https://docs.mercury.com/reference/markreimbursementpaid">Mark paid</Anchor> / <Anchor target="_blank" href="https://docs.mercury.com/reference/unmarkreimbursementpaid">Unmark paid</Anchor>**: record that the submitter was paid outside Mercury, for example by check or payroll. Mercury won't pay the reimbursement, and its `paymentStatus` reads `paidOutsideMercury`. Unmark returns it to pending review.

Reimbursement responses now include `attachments`.
