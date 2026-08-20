## Start from the develop

When you start work on a new feature, begin in the **develop** branch. That gives you a clean starting point.

Do not start from **main** or **master**. Those branches are for production. Only the Engineering Lead creates hotfix branches.

## Naming your branch

Use this pattern:

| Type | Use for |
|---|---|
| `feature` | Adding something new |
| `improvement` | Improving something that already exists |
| `bugfix` | Fixing a bug |

The name should include:

1. The type of work
2. A short description from the task title
3. The issue or task number

## Example

For issue #38 with issue title: "Shoots new notification":

```bash
git checkout develop
git pull
git checkout -b feature/shoots-new-notification-38
```
