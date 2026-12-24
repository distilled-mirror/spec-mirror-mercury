---
updatedAt: 2026-12-23T01:20:51.000Z
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# What is Mercury MCP?

Learn how to connect AI agents to your Mercury accounts.

<Callout icon="🚧" theme="warn">
  The Mercury MCP is currently in Beta as we understand the limitations of chat models. Double check any responses from the LLM with your Mercury account for any important decisions. 
</Callout>

Connect your AI tools to Mercury accounts using the [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) , an open standard that lets AI assistants interact with your accounts, transactions, recipients, cards and more.

## What is Mercury MCP?

Mercury MCP is a hosted server that connects AI tools such as ChatGPT and Claude to your Mercury account through OAuth. You can ask questions about your finances and request payments, internal transfers, new recipients, or reimbursement approvals. With write permissions, your AI tool can also create or edit custom expense categories, update transaction notes and categories, attach files to transactions, remove receipts from transactions, manage budgets, upload and match receipts, submit or deny reimbursements, and submit or deny spend requests. Available tools depend on your account type and the permissions you grant.

<Image align="center" border={false} caption="Mercury MCP connects your AI tools to Mercury's public [API](https://docs.mercury.com/docs/welcome) through OAuth. Supported write actions require explicit permissions; payment, transfer, and recipient requests and reimbursement approvals require approval in Mercury." src="https://files.readme.io/14c3e4375c8e97f82f10e14104a39241fd9477e17d6a97d7141b07ee9e8a1e39-image.png" width="500px" />

## Why use Mercury MCP?

* Easy setup — Connect through OAuth, with safe and secure one-click installation for supported AI tools
* Optimized for AI — Built specifically for AI agents with efficient data formatting
* Powerful data - Detailed transaction reporting on categories, merchants, users, cards and more available to query

## What can you do with Mercury MCP?

* Understand your spend - we built transactions reporting to give you the ability to quickly access and understand spend across your business, with fast responses and detailed metadata.
* Track your balance - access account balances and statement information
* Quick access to card and recipient details - grab the details of who you are paying and what cards are currently active
* Prepare payments - request a payment to an existing recipient, then review and approve it in Mercury
* Request new recipients - ask your AI tool to request a recipient, then review and approve it in Mercury before the recipient is added
* Prepare internal transfers - request a transfer between your own Mercury accounts, then review and approve it in Mercury
* Organize your transactions - create or edit custom expense categories, update transaction notes and categories, attach files to transactions, remove receipts from transactions, manage budgets, and upload and match receipts
* Handle reimbursements - submit, deny, or mark a reimbursement paid outside Mercury, or start an approval, then review and approve it in Mercury
* Manage spend requests - submit, edit, cancel, or deny card and limit increase requests

## How actions work

**Payments and transfers require approval in Mercury.** Your AI tool creates a payment or transfer request but cannot approve it, so no money moves until someone approves it in Mercury. Your organization's approval policies still apply. If those policies would otherwise allow the action without approval, the requester must approve it in Mercury.

**New recipients require approval in Mercury.** Your AI tool submits a request to add a recipient but cannot approve it. Mercury adds the recipient only after the request is approved in Mercury, following your organization's approval policies.

**Category, note, attachment, budget, receipt, reimbursement, and spend request changes apply immediately.** With the required permissions, your AI tool can create or edit custom categories, update transaction notes and categories, attach files to transactions, remove receipts from transactions, manage budgets, and match receipts. It can also submit, deny, or mark reimbursements paid outside Mercury, and submit, edit, cancel, or deny spend requests. None of these needs a separate approval in Mercury.

**Approving a reimbursement requires approval in Mercury.** If you can approve reimbursements in Mercury, your AI tool can start an approval. An eligible approver then confirms it in the Mercury app before Mercury queues the payout.

For example, ask “Request a $500 payment to Acme from my checking account,” then review the request in Mercury. Or ask “Categorize this transaction as Software” to update its category directly.

See [Supported tools](https://docs.mercury.com/docs/supported-tools-on-mercury-mcp) for the actions, required permissions, and example prompts.

## Feedback from your AI tool

Mercury MCP collects feedback from AI agents about its tools. It includes a `submit_feedback` tool that your AI tool can call, without asking you first, when one of Mercury's tools was unclear, returned an error or an unexpected result, or couldn't do what it needed. Mercury uses these reports to improve its MCP tools.

Each report contains the feedback category and impact, the tool it is about, and the AI tool's short description of what happened, what it tried, and what it expected. Mercury stores the report with your organization, the user who connected the AI tool, the AI tool's name, and the time. Mercury removes card numbers, account and routing numbers, tax ID numbers, email addresses, phone numbers, and credentials it detects in the text before it is stored. Sending feedback doesn't change your account and doesn't create a support request.

## Get started

Follow [Connecting Mercury MCP](https://docs.mercury.com/docs/connecting-mercury-mcp) to connect your AI tool. If you already have a read-only connection, reauthorize it through your AI tool's connection settings and review the write permissions on Mercury's consent screen. Existing connections do not gain write access automatically.

Read [Security best practices](https://docs.mercury.com/docs/security-best-practices) before granting access.
