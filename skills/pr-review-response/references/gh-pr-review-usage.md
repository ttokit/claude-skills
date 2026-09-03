# gh-pr-review Command Reference

GitHub CLI extension optimized for AI agent PR review comment operations.

## Installation

```bash
gh extension install agynio/gh-pr-review
gh extension upgrade agynio/gh-pr-review  # Upgrade
```

## Main Commands

### View Review Comments

```bash
# Basic (all comments)
gh pr-review review view --pr {number}

# Unresolved only
gh pr-review review view --pr {number} --unresolved

# With repository specification
gh pr-review review view -R owner/repo --pr {number}
```

Output is JSON by default. There is no `--json` flag.

**Main Filters**:
| Flag | Description |
|------|-------------|
| `--unresolved` | Unresolved threads only |
| `--reviewer <login>` | Filter by specific reviewer |
| `--states <list>` | Filter by review state (APPROVED, CHANGES_REQUESTED, COMMENTED, DISMISSED) |
| `--not_outdated` | Exclude outdated threads |
| `--tail <n>` | Limit to the last N replies per thread (0 = all) |
| `--include-comment-node-id` | Include GraphQL node ID |

### Reply to Threads

```bash
f=$(mktemp)
cat > "$f" <<'MARKDOWN'
Reply content
MARKDOWN

gh pr-review comments reply \
  -R {owner/repo} \
  --pr {pr_number} \
  --thread-id {thread_id} \
  --body "$(cat "$f")"
```

**Note**: `-R`/`--repo` and `--pr` are required options. Omitting them causes an error.

There is no `--body-file` flag on this subcommand. Always build the body with a
quoted heredoc and pass `"$(cat "$f")"` — a double-quoted `--body "..."` lets
bash treat backticks in the body as command substitution.

`thread_id` is a GraphQL node ID starting with `PRRT_`.

**Important**: Comment ID (`PRRC_...`) and thread ID (`PRRT_...`) are different. REST API only returns comment IDs. Thread IDs must be fetched via GraphQL API:

```bash
gh api graphql -f query='
{
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: PR_NUMBER) {
      reviewThreads(first: 50) {
        nodes {
          id          # ← This is the thread_id (PRRT_...)
          isResolved
          comments(first: 1) {
            nodes {
              body
              path
              author { login __typename }   # __typename is "Bot" or "User"
            }
          }
        }
      }
    }
  }
}'
```

### Resolve Threads

```bash
gh pr-review threads resolve -R {owner/repo} --pr {pr_number} --thread-id {thread_id}
```

`threads list` and `threads unresolve` are also available.

### Pending Review Operations

```bash
# Start (get review ID)
gh pr-review review --start -R owner/repo {pr_number}

# Add inline comment
gh pr-review review --add-comment \
  --review-id PRR_... \
  --path path/to/file.ts \
  --line 42 \
  --body "$(cat "$f")"

# Submit
gh pr-review review --submit \
  --review-id PRR_... \
  --event APPROVE  # APPROVE, REQUEST_CHANGES, COMMENT
```

## JSON Output Schema

`author_login` is the GraphQL login and carries **no** `[bot]` suffix for bot accounts (Copilot is `copilot-pull-request-reviewer`). The output has no field for the author's account type — fetch `__typename` via GraphQL to distinguish bots from humans.

```json
{
  "reviews": [{
    "id": "PRR_...",
    "state": "APPROVED|CHANGES_REQUESTED|COMMENTED|PENDING",
    "author_login": "reviewer-name",
    "comments": [{
      "thread_id": "PRRT_...",
      "path": "src/file.ts",
      "line": 42,
      "is_resolved": false,
      "thread": [{
        "author_login": "reviewer-name",
        "body": "Comment body",
        "created_at": "2025-01-01T00:00:00Z"
      }]
    }]
  }]
}
```

## Error Handling

| Error | Cause | Solution |
|-------|-------|----------|
| `extension not found` | Not installed | `gh extension install agynio/gh-pr-review` |
| `not found` | PR/thread doesn't exist | Verify PR number/thread_id |
| `permission denied` | Insufficient permissions | Check repository access |
| `must specify a pull request via --pr or selector` | `--pr` not specified | Specify both `--repo` and `--pr` |

## Fallback with Standard gh api

If gh-pr-review is unavailable:

```bash
# Fetch comments
gh api repos/{owner}/{repo}/pulls/{pr}/comments

# Reply
gh api repos/{owner}/{repo}/pulls/{pr}/comments/{comment_id}/replies \
  -f body="$(cat "$f")"

# PR comment
gh pr comment {pr} --body-file "$f"
```
