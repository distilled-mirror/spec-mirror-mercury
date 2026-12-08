---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Issue single-use cards via API

<Anchor target="_blank" href="https://docs.mercury.com/reference/createcard">Create card</Anchor> now takes an optional `cardConfiguration` for issuing special card types, including **single-use cards**. A single-use card closes automatically after its first approved purchase, and its status then reads `singleUseConsumed`.

* Card objects now include `isSingleUse`.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/listcards">List cards</Anchor> takes new `isSingleUse` filters.
