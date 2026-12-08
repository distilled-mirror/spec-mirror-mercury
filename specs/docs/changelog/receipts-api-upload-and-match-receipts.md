---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Receipts API: upload and match receipts

You can now upload receipts and match them to transactions:

1. <Anchor target="_blank" href="https://docs.mercury.com/reference/createreceiptuploadurl">Request an upload URL</Anchor>. The presigned URL expires after five minutes. Replay with the same `Idempotency-Key` to get a fresh one.
2. Upload the file.
3. <Anchor target="_blank" href="https://docs.mercury.com/reference/matchreceipt">Start matching</Anchor>, then poll <Anchor target="_blank" href="https://docs.mercury.com/reference/getreceipt">Get receipt</Anchor> for the result.

<Anchor target="_blank" href="https://docs.mercury.com/reference/listreceipts">List receipts</Anchor> to see all uploads.
