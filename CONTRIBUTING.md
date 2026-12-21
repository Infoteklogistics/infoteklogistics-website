# Contributing

How we change this repository. The rules are short so they get followed.

## Branches

`main` is always what is live. Work on a branch and merge through a pull request.

| Prefix | Use for | Example |
|---|---|---|
| `feat/` | New page or feature | `feat/case-study-retail-rollout` |
| `fix/` | Something broken or wrong | `fix/contact-phone-link` |
| `content/` | Wording or image changes | `content/partners-pricing-copy` |
| `docs/` | README and other documentation | `docs/readme` |
| `chore/` | Housekeeping with no visible change | `chore/update-sitemap-dates` |

## Commit messages

Format: `type(scope): what changed`, in the present tense, under about 70 characters.

```
fix(forms): accept 11-digit phone numbers starting with 1
content(home): update coverage statement
```

One logical change per commit. Explain why in the body when the reason is not obvious.

## Pull requests

- Say what changed and why, and link the task if there is one.
- Add a screenshot for anything visual.
- Work through the release checklist in the README.
- At least one other person reviews before merge. Whoever merges checks the live site afterwards.

## What never goes in this repository

It is public. No passwords, keys, tokens, customer details, internal pricing or contracts.
