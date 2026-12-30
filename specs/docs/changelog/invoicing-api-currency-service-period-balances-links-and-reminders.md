---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Invoicing API: currency, service periods, payment balances, links, and automatic reminders

Invoice endpoints now support additional fields across <Anchor target="_blank" href="https://docs.mercury.com/reference/createinvoice">Create invoice</Anchor>, <Anchor target="_blank" href="https://docs.mercury.com/reference/updateinvoice">Update invoice</Anchor>, <Anchor target="_blank" href="https://docs.mercury.com/reference/getinvoice">Get invoice</Anchor>, and <Anchor target="_blank" href="https://docs.mercury.com/reference/listinvoices">List invoices</Anchor>.

* `currencyCode`: accepted on Create invoice requests (ISO 4217 code, defaults to `USD`); returned in Create, Update, Get, and List invoice responses.
* `servicePeriodStartDate` and `servicePeriodEndDate` (`YYYY-MM-DD`): accepted on Create and Update invoice requests; returned in Create, Update, and Get invoice responses.
* `autoRemindersEnabled`: accepted on Create and Update invoice requests to toggle automated payment reminders (1 week and 1 day before and after the due date); returned in Create, Update, and Get invoice responses.
* `amountPaid` and `outstandingBalance`: returned in Create, Update, Get, and List invoice responses (null when `currencyCode` is not `USD`).
* `paymentPageUrl` and `pdfUrl`: returned in Create, Update, Get, and List invoice responses as public links to the customer payment page and invoice PDF (null for cancelled invoices).
