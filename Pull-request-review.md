## When you are assigned

You will get a notification when someone assigns you as a reviewer on a pull request. Open the PR on GitHub and read the description first. It should explain what changed and how to test it.

### Review the changes

1. Open the **Files changed** tab.
2. Read through the code and leave comments on anything unclear, incorrect, or worth improving.
3. Use **Start a review** so your comments are grouped together instead of sent one by one.

### What to check

- Does the code do what the PR description says?
- Are there obvious bugs or edge cases?
- Is the change easy to understand?
- Does it follow existing project patterns?
- Have you tested the feature using the steps in the description?

### Leave your decision

When you finish your review, choose one of these:

| Action | When to use |
|---|---|
| **Approve** | The PR looks good and is ready to merge |
| **Request changes** | Something needs to be fixed before merge |
| **Comment** | You have feedback but are not blocking merge |

Be clear and specific in your comments. Say what should change and why.

### After your review

If you requested changes, the author will update the PR and ask for another review when ready.

If you approved, the PR can be merged into **develop** once all required reviewers have approved.
