---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Notification Settings API now available

You can now read and change your personal Mercury notification settings through the API.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/getnotificationsettings">Get</Anchor> your notification settings, filtered by type, category, channel, on or off state, account, or card.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/updatenotificationsettings">Update</Anchor> up to 25 settings in one request. If any update is invalid, none are applied.

A few rules to know before you update settings:

* Changes apply only to the user the token or OAuth2 connection belongs to, in that organization.
* You can change email and push settings. SMS settings are read-only.
* Security alerts (`canDisable: false`) can be turned on but not off.
* When you turn on `cardPurchases` for a card, include `threshold` to keep a minimum amount. Without it, you are notified of every purchase.

Read Only API tokens can get settings, and Read and Write tokens can also update them. Custom API tokens need Fetch Notification Settings to get settings and Manage Notification Settings to update them. OAuth2 connections use `notification_settings:read` (or `read`) to get settings and `notification_settings:manage` to update them.
