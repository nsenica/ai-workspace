# Public-release checklist

Use this checklist for the initial public release **and** for future publication of changes that could expose private material. It is an operational checklist, not permission to change repository visibility or publish.

## Identity, license and scope

- [ ] Confirm the product name, intended audience and truthful README status.
- [ ] Include an approved explicit license (`LICENSE`) and align contribution language.
- [ ] Inspect Git author **and committer** names/emails across all commits and refs proposed for publication. Use a public-safe identity if desired.
- [ ] Confirm only generic guidance and synthetic examples; no real project references, identifiers, private workspace index, handoffs or internal paths.

## Privacy and history

- [ ] Audit **all reachable commits**, branches, tags, PR histories, releases and workflow artifacts that will become public—not only the current file tree.
- [ ] Review contents, filenames, URLs, fixtures, generated artifacts and metadata for credentials, personal email addresses, internal infrastructure and confidential context.
- [ ] Run an appropriate secret scanner where practical, and perform a manual review; no scanner proves the absence of sensitive data.
- [ ] Confirm no private project branch/history is merged into the public repository and no automatic private-to-public push is configured.

## Usability and compatibility

- [ ] Validate relative Markdown links and illustrative JSON/templates.
- [ ] Test a fresh clone or template-derived **private** workspace with at least one fictional project, including optional `INFORMATION.md` and `PENDING.md`.
- [ ] Ask a fresh read-only reviewer/agent to identify the next gate, reported vs verified claims and authorization boundaries without seeing the previous discussion. Check that it reads the short operating instructions and relevant project files, not all generic guides by default.
- [ ] In a disposable fictional workspace, test multiple authorized checkpoints: changed supporting finding and same-update handoff refresh, uncertain materialization retained, verified materialization retired, unrelated unresolved context preserved and no-change checkpoint. Re-resume read-only. Test a file-specific write restriction: a supporting record may change, but an out-of-scope handoff must remain byte-identical and be reported stale. Verify original reported-only evidence is preserved and subsequent reports are separately attributed.
- [ ] Test upstream → private downstream adoption on disposable checkout(s), accounting for related and unrelated Git histories. Confirm local project files and stricter rules survive. Never push downstream commits upstream.
- [ ] Review contribution expectations, security guidance and GitHub repository settings, including the template option if desired.

## Publication gate

- [ ] Independently review the exact intended public commit/tree and verify it against the release candidate.
- [ ] Obtain **explicit owner go/no-go** for making the repository public or publishing a new version.
- [ ] After publication, check actual visibility, repository files, history, license display, template behavior and external onboarding instructions.

If any check fails or cannot be established, preserve the limitation and do not claim that check passed. For an initial release, keep the repository private until owner authorization. For an already-public foundation, audit proposed content and commit metadata before any public ref or PR is created; keep unapproved versions off the default branch and do not tag or publish a release until authorized.
