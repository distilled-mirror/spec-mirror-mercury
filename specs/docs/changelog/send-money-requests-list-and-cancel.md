---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Send Money API: list and cancel send money approval requests

You can now list and cancel send money approval requests submitted through <Anchor target="_blank" href="https://docs.mercury.com/reference/requestsendmoney">Request send money</Anchor>.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/listsendmoneyapprovalrequests">List send money approval requests</Anchor> (`GET /request-send-money`), available since April 2026, returns a cursor-paginated list of requests for your organization. Filter by `accountId` or `status` (`pendingApproval`, `approved`, `rejected`, or `cancelled`).
* <Anchor target="_blank" href="https://docs.mercury.com/reference/cancelsendmoneyapprovalrequest">Cancel a send money request</Anchor> (`POST /request-send-money/{requestId}/cancel`) cancels a pending request. Only the original requester can cancel it, and only while its status is `pendingApproval`.
