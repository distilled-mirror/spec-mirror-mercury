---
updatedAt: 2026-12-24T18:04:05.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Connecting Mercury MCP

Learn how to get started and plug Mercury into your AI tool.

This guide shows how to connect your AI tool to Mercury with the Model Context Protocol (MCP).

The Mercury MCP server URL is `https://mcp.mercury.com/mcp`.

## Before you start

Nothing to set up on Mercury's side. Your AI tool registers itself the first time it connects.

Adding the server grants no access on its own. Your browser opens Mercury's sign-in page. Review the account and requested permissions before selecting **Allow**. Mercury issues a token with the permissions you grant for that account. Cancel at the sign-in screen and the tool gets nothing.

Write permissions let your AI tool request payments, internal transfers, and new recipients, and start reimbursement approvals. It can also create or edit custom categories, update transaction notes and categories, attach files to transactions, remove receipts from transactions, manage budgets, upload and match receipts, submit or deny reimbursements, and submit, edit, cancel, or deny spend requests. If you are an Administrator, it can also turn Spend Requests on or off for your organization. Payments, transfers, new recipients, and reimbursement approvals still require approval in Mercury. Other changes apply immediately. See [Supported tools](https://docs.mercury.com/docs/supported-tools-on-mercury-mcp) for the scope and behavior of each action.

Find your tool below. To write your own client, read [Build your own client](#build-your-own-client).

## Connect through an official integration

Mercury MCP is available as an official integration on:

* [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a17ae803744819187a3079d37479dae)
* [Claude](https://claude.com/marketplace/connectors/mercury)
* [Cursor](https://cursor.com/marketplace/mercury)
* [Perplexity](https://www.perplexity.ai/computer/connectors?connector=mercury)
* [Gemini Enterprise](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/mercury-mcp)
* <Anchor target="_blank" href="https://www.town.com/integrations/mercury">Town</Anchor>
* Grok Bot
* Microsoft 365 Copilot
* Notion
* Replit
* Muse

<br />Click a link above to add the Mercury MCP or search for Mercury in your platform's connectors, plugins, or integrations directory, then follow the prompts to connect your account.

If you use Claude Code, Codex CLI, or another MCP client, follow the client-specific or manual setup instructions below.

### Claude Code

1. Add the server.

   ```bash
   claude mcp add --transport http -s user mercury https://mcp.mercury.com/mcp
   ```

   The `-s user` flag adds the server to every project. Leave the flag out to add the server to the current project only.

2. Sign in.

   ```bash
   claude mcp login mercury
   ```

   Your browser opens. Sign in to Mercury and select **Allow**. The terminal waits at an `Or paste the redirect URL here:` prompt. You do not need to paste anything. The browser completes the handoff. The terminal then shows this line:

   ```
   Authenticated with "mercury". Its tools are now available in Claude Code.
   ```

   You can also sign in from inside a session. Run `/mcp` and select **Authenticate**.

3. Check the connection.

   ```bash
   claude mcp list
   ```

   The output shows this line:

   ```
   mercury: https://mcp.mercury.com/mcp (HTTP) - ✔ Connected
   ```

Now ask Claude a question about your accounts.

<br />

### Codex CLI

1. Add the server.

   ```bash
   codex mcp add mercury --url https://mcp.mercury.com/mcp
   ```

   Codex registers itself and starts the OAuth flow. Your browser opens. Sign in to Mercury and select **Allow**. The terminal shows these lines:

   ```
   Added global MCP server 'mercury'.
   Detected OAuth support. Starting OAuth flow…
   Successfully logged in.
   ```

   If the browser does not open, run `codex mcp login mercury` to start the sign-in by hand. Older versions of Codex do not start the OAuth flow from `codex mcp add`, so they need this command every time.

2. Check the connection.

   ```bash
   codex mcp list
   ```

   The `mercury` row shows `enabled` in the `Status` column and `OAuth` in the `Auth` column:

   ```
   Name     Url                          Bearer Token Env Var  Status   Auth
   mercury  https://mcp.mercury.com/mcp  -                     enabled  OAuth
   ```

   Before you sign in, the `Auth` column shows `Not logged in`.

<br />

### Other MCP clients

Set the server URL to `https://mcp.mercury.com/mcp` over streamable HTTP and let the client run the OAuth flow.

If the client cannot find the authorization server on its own, point it at the protected resource metadata document:

```
https://mcp.mercury.com/.well-known/oauth-protected-resource
```

<br />

## Enable actions on an existing connection

Existing read-only connections do not gain write access automatically. You must sign in again and explicitly grant the write permissions on Mercury's consent screen.

1. Open the Mercury connection in your AI tool's settings.
2. Use its reconnect or reauthorize option. If it has neither, disconnect and add Mercury again.
3. Sign in to Mercury.
4. Review the account and requested permissions.
5. Select **Allow** to grant access.
6. Refresh the tool list or start a new chat if the new actions do not appear.

Connection controls differ by client. Asking for a write action in chat does not by itself grant write access. Your Mercury permissions and the capabilities available to your account still apply.

## Troubleshooting

**I can read data, but write actions are missing**

Follow [Enable actions on an existing connection](#enable-actions-on-an-existing-connection). The connection must have each action's required scope. If the actions are still missing after reauthorization, check that you connected the intended account and contact <api@mercury.com>.

**My AI tool created a payment request, but the money has not moved**

Open Mercury and look for the request under **Needs approval** in Tasks or Payments. Complete the required approval there. Creating a request, or confirming it in your AI tool, does not mean the payment has been sent.

**My AI tool requested a recipient, but I can't find the recipient**

The recipient is added only after the request is approved. Open the link your AI tool returned, or look for the request under **Needs approval** in Tasks, and complete the approval there. Ask your AI tool to check the request with `getApprovalRequest`.

`! Needs authentication`**&#x20;in&#x20;**`claude mcp list`

You added the server but did not sign in. Run `claude mcp login mercury`.

`claude mcp login`**&#x20;exits without opening a browser**

The command needs a terminal. Over SSH, connect with `ssh -t` so it can prompt.

**The connection stops after a few days**

Sign in again. In Claude, a connector session lasts about 3 days on the same chat thread. Command line tools last longer, because Mercury returns a refresh token to any client that requests the `offline_access` scope.

<br />

## Build your own client

Mercury supports [OAuth 2.0 Dynamic Client Registration (RFC 7591)](https://datatracker.ietf.org/doc/html/rfc7591). Your client asks Mercury for its own credentials at runtime. Nobody has to create an app for you first.

### The three endpoints

| Endpoint      | URL                                 | When you use it                                                                                                   |
| :------------ | :---------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Registration  | `https://mcp.mercury.com/register`  | Once, the first time your client runs. Returns a client ID. Store it and reuse it.                                |
| Authorization | `https://mcp.mercury.com/authorize` | Every time a user signs in. Open this in a browser, not in code. Returns a short-lived code to your redirect URI. |
| Token         | `https://mcp.mercury.com/token`     | Twice. Once to trade the code for a token, and again later to refresh an expired token.                           |

### The order to call them in

1. **Register.** `POST /register`. Store the `client_id`. Registering on every start creates a new client each time.
2. **Send the user to authorize.** Open `/authorize` in a browser with your `client_id`, your `redirect_uri`, `response_type=code`, a PKCE `code_challenge`, and `resource=https://mcp.mercury.com/mcp`. The user signs in and selects **Allow**.
3. **Exchange the code for a token.** `POST /token` with `grant_type=authorization_code`, the `code` from your redirect URI, and the PKCE `code_verifier`.
4. **Call the MCP server.** `POST https://mcp.mercury.com/mcp` with `Authorization: Bearer <access token>`.
5. **Refresh when the token expires.** `POST /token` with `grant_type=refresh_token`. This needs the `offline_access` scope from step 2.

### Rules Mercury enforces

* Mercury requires PKCE with the `S256` method and rejects `plain`.
* Request the `read` scope for read tools. For write actions, request the specific scopes listed below and obtain the user's consent. Add `offline_access` only if you want to refresh without sending the user back to the browser.
* Token endpoint authentication is `client_secret_basic` or `none`. Use `none` for a command line or native app.
* The `client_name` must not begin with the word "Mercury", or registration fails with `client_name must not begin with "Mercury"`. That reserved prefix stops a third-party client presenting itself as Mercury on the consent screen. Mercury stores your client as `Mercury MCP for { Your App Name }`.

### Write permission scopes

| Scope                      | Tool                                                                                                                                      | Effect                                                                                                                                                                                                                                                   |
| :------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `transactions:request`     | `requestSendMoney`                                                                                                                        | Create a payment request that requires approval in Mercury.                                                                                                                                                                                              |
| `transfers:request`        | `requestTransferMoney`                                                                                                                    | Create an internal transfer request that requires approval in Mercury.                                                                                                                                                                                   |
| `recipients:request`       | `createRecipient`                                                                                                                         | Request a new recipient. Mercury adds it only after the request is approved in Mercury.                                                                                                                                                                  |
| `approval_requests:cancel` | `cancelApprovalRequest`                                                                                                                   | Cancel a pending approval request that you submitted.                                                                                                                                                                                                    |
| `categories:create`        | `createCategory`                                                                                                                          | Create a custom expense category immediately.                                                                                                                                                                                                            |
| `categories:edit`          | `editCategory`                                                                                                                            | Edit a custom expense category immediately.                                                                                                                                                                                                              |
| `transactions:update`      | `updateTransaction`, `createAttachmentUploadUrl`, `attachUploadToTransaction`, `detachTransactionReceipt`                                 | Update or clear a transaction's note or category, attach files to a transaction, or remove a receipt you own, immediately.                                                                                                                               |
| `budgets:manage`           | `createBudget`, `updateBudget`, `archiveBudget`, `assignTransactionToBudget`                                                              | Create draft budgets, and update, archive, or assign transactions to budgets immediately.                                                                                                                                                                |
| `receipts:manage`          | `createReceiptUploadUrl`, `matchReceipt`                                                                                                  | Upload a receipt and match it to a transaction.                                                                                                                                                                                                          |
| `reimbursements:manage`    | `createReimbursement`, `updateReimbursement`, `cancelReimbursement`, `approveReimbursement`, `denyReimbursement`, `markReimbursementPaid` | Submit, edit, cancel, approve, deny, or mark reimbursements paid outside Mercury. Approving a reimbursement requires a separate approval in the Mercury app before Mercury queues the payout.                                                            |
| `spend_requests:manage`    | `createSpendRequest`, `updateSpendRequest`, `cancelSpendRequest`, `denySpendRequest`, `setSpendRequestsEnabled`                           | Submit, edit, cancel, or deny card and limit increase requests immediately. Administrators can also turn Spend Requests on or off, and turning them off permanently cancels every pending request. Approving a spend request happens in the Mercury app. |

A connection without a tool's required scope cannot use that write tool. A write scope does not let your client approve payment, transfer, or recipient requests or bypass Mercury's approval policies. `reimbursements:manage` lets your client start a reimbursement approval, which an eligible approver must confirm in the Mercury app. Request only the permissions your client needs.

### Discovering the endpoints

The three URLs above are stable, so a client written only for Mercury can skip this section.

A client meant to work with any MCP server should discover them instead. Discovery takes two steps. Usually one company holds your data and another issues the tokens. Mercury runs both, so here both steps point at the same host.

1. Read the protected resource metadata. It names the authorization server.

   ```
   GET https://mcp.mercury.com/.well-known/oauth-protected-resource

     "authorization_servers": ["https://mcp.mercury.com"]
   ```

2. Read that authorization server's metadata. It names the three endpoints above.

   ```
   GET https://mcp.mercury.com/.well-known/oauth-authorization-server

     "registration_endpoint": "https://mcp.mercury.com/register"
     "authorization_endpoint": "https://mcp.mercury.com/authorize"
     "token_endpoint": "https://mcp.mercury.com/token"
   ```

Two gaps to plan for. A `401` response carries no `resource_metadata` pointer in its `WWW-Authenticate` header. Mercury also serves the protected resource metadata only at the root path above, not at `/.well-known/oauth-protected-resource/mcp`. A client that relies on either needs the hardcoded URLs instead.

### Register your client

```bash
curl -sS -X POST https://mcp.mercury.com/register \
  -H "Content-Type: application/json" \
  -d '{
    "redirect_uris": ["http://127.0.0.1:8080/callback"],
    "client_name": "Your App Name",
    "token_endpoint_auth_method": "none"
  }'
```

That registers a command line or native app. Mercury returns a `client_id` and no secret, so you have nothing to store. PKCE proves your identity at the token endpoint.

For a web app, use an `https` redirect URI and leave `token_endpoint_auth_method` out. Mercury then returns a `client_secret` too, and your app authenticates with `client_secret_basic`.

<br />

## Notes

* You decide whether to connect your Mercury data to a third party and grant supported write permissions. Payment, transfer, and recipient requests and reimbursement approvals require approval in Mercury. Other changes apply immediately.
* Mercury does **not** offer a non-hosted MCP at this time.
* We verified the command line steps on this page with Claude Code 2.1.220 and codex-cli 0.145.0.
