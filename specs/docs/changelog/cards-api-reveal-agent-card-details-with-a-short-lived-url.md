---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Cards API: Reveal agent card details with a short-lived URL

You can now get a short-lived, signed URL that reveals an <Anchor target="_blank" href="https://support.mercury.com/hc/en-us/articles/51299754284948-Agent-cards-Giving-AI-agents-a-card-of-their-own#h_01KZPGP83VSK98EBE0X5Y1E983">agent card</Anchor>'s full card number, expiration date, and CVC. It replaces the Vault API's reveal endpoint, which is now deprecated.

```
POST https://api.mercury.com/api/v1/cards/{cardId}/reveal-url
```

See the <Anchor target="_blank" href="https://docs.mercury.com/reference/createcardrevealurl">Create a card reveal URL</Anchor> reference for the full request and response.

The response holds the URL and the time it stops working:

```json
{
  "revealUrl": "https://api.lithic.com/v1/embed/card?embed_request=...&hmac=...",
  "expiresAt": "2026-12-18T17:00:00Z"
}
```

#### The reveal URL is on lithic.com

`revealUrl` is on the `lithic.com` domain. Lithic is Mercury's card processing partner, and your integration fetches the card details from Lithic directly. If your integration restricts which hosts it can call, allow `lithic.com`.

#### Using the endpoint

* Call it on the standard API host, `https://api.mercury.com/api/v1`, not the Vault host.
* It takes an API token or OAuth2 token with the same permission as the Vault reveal endpoint.
* The token must belong to the cardholder. Another member's token cannot reveal the card.
* The URL expires about a minute after it's issued, at `expiresAt`. Request a new one each time you need the card details.
* It works for agent cards only. Other cards return `403`.

#### Vault reveal endpoint deprecated

<Anchor target="_blank" href="https://docs.mercury.com/reference/revealcardpan">Reveal card details</Anchor> (`GET https://vault-api.mercury.com/api/v1/cards/{cardId}/reveal`) is deprecated and no longer works. Switch your integration to <Anchor target="_blank" href="https://docs.mercury.com/reference/createcardrevealurl">Create a card reveal URL</Anchor> (`POST /cards/{cardId}/reveal-url`).
