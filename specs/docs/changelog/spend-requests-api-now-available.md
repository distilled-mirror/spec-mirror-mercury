---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Spend Requests API now available

Business accounts can now submit, inspect, and review card requests and spend limit increase requests through the API.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/createspendrequest">Create</Anchor> a new card request (`type: "card"`) or a limit increase request on an existing open card you own (`type: "limit"`). Your organization must have Spend Requests enabled, and members with card management permissions cannot submit requests.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/listspendrequests">List</Anchor> spend requests, filtered by `status`, `type`, `requesterId`, or `cardId`, or <Anchor target="_blank" href="https://docs.mercury.com/reference/getspendrequest">get</Anchor> one by its ID. Reviewers with card management access see all card requests and limit requests on accounts they can access; other members see only their own requests.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/updatespendrequest">Update</Anchor> or <Anchor target="_blank" href="https://docs.mercury.com/reference/cancelspendrequest">cancel</Anchor> a pending spend request as its requester.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/denyspendrequest">Deny</Anchor> a pending spend request on behalf of your organization. Requires card management permissions and, for limit requests, access to the card's funding account. Approving a spend request happens in Mercury.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/getspendrequestsettings">Check</Anchor> whether your organization accepts spend requests, or <Anchor target="_blank" href="https://docs.mercury.com/reference/setspendrequestsenabled">turn them on or off</Anchor>. Only Administrators can use these two endpoints. Turning spend requests off cancels every pending request.

Custom API tokens and OAuth2 connections use `spend_requests:read` (or `read`) for read endpoints and `spend_requests:manage` for write endpoints. All eight operations also work through the Mercury MCP server.
