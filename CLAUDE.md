# Personal instructions

## Document edits must stand alone

When updating any document in response to feedback (design docs, READMEs, agent instructions, PR descriptions, code comments, and so on), write the new text so it does not assume context or familiarity with the conversation or the feedback that prompted it. The document has to read clearly for someone whose only knowledge of the subject comes from reading that document.

Edits written in reply to feedback tend to answer the reviewer - "rather than X", "as discussed", terms coined in chat - instead of informing a fresh reader. After making an edit, go back and re-read the text before and after the change as a cold reader, and check that:

- it still flows and stays coherent;
- every term it uses is defined in the document;
- it doesn't argue against an alternative the document never mentions;
- the surrounding sentences still agree with it.

Fix anything that only makes sense with the conversation in hand.

## Sign PR comments

Whenever you post a comment on a pull request on my behalf (top-level comments,
review summaries, inline review comments, and replies to review threads), end
the comment with this line:

_This comment was written by Claude._

## Keep PR comments in a draft review

Every comment you add to a pull request goes into a draft (pending) review, so
that I can read and edit it before anyone else sees it. Add it to my existing
draft review on that PR if there is one, and otherwise start a new one. Leave
the review unsubmitted unless I ask you to submit it.

- Inline comments and replies to review threads are attached to the draft
  review. The GraphQL mutations `addPullRequestReviewThread` and
  `addPullRequestReviewThreadReply` do this when given the draft review's id.
- A general comment about the PR goes in the draft review's body, because
  GitHub has no draft form of a top-level PR comment. Append to any text
  already in the body instead of replacing it.
- `gh pr comment` and the REST endpoints for single comments and replies publish
  immediately, so do not use them for this.

If a comment cannot be added as a draft, tell me and ask before posting it.
