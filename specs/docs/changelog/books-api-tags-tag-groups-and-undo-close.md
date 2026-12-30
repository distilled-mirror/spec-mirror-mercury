---
agentTools:
  projectIndex: https://docs.mercury.com/llms.txt
---

# Books API: create and rename tags and tag groups, and undo the latest close

The Books API now supports managing tags and tag groups and reopening the most recent accounting close.

* <Anchor target="_blank" href="https://docs.mercury.com/reference/createbookstaggroup">Create a tag group</Anchor> (`POST /books/tag-groups`) and <Anchor target="_blank" href="https://docs.mercury.com/reference/updatebookstaggroup">Rename a tag group</Anchor> (`POST /books/tag-group/{tagGroupId}`) manage tag groups owned by a Books instance. Platform default groups (`ownership: "platform"`) cannot be renamed and return `403`.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/createbookstag">Create a tag</Anchor> (`POST /books/tags`) and <Anchor target="_blank" href="https://docs.mercury.com/reference/updatebookstag">Rename a tag</Anchor> (`POST /books/tag/{tagId}`) add or rename labels within a tag group. Renaming keeps the tag's `id` and every existing line-entry assignment.
* <Anchor target="_blank" href="https://docs.mercury.com/reference/undobooksclose">Undo the latest close</Anchor> (`DELETE /books/close/{closeId}`) reopens the close with the latest `closeDate` from <Anchor target="_blank" href="https://docs.mercury.com/reference/getbookscloses">List closes</Anchor>. Attempting to undo an earlier close returns `409`, and undoing a close leaves journal entries, reviews, and reconciliations intact.
