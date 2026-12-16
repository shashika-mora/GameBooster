# GitHub account and publication safeguards

Reviewed 2026-12-15. Applies equally to Codex, Antigravity, other assistants and scheduled jobs. This is a conservative project policy. Check current official terms, the applicable account agreement and organization rules before relying on it. No checklist guarantees an enforcement outcome.

## Project boundary

Keep shared notes sanitized. Review release assets, third-party binaries and licenses. Exclude machine identifiers, process inventories, user settings and unredacted diagnostic captures.

## Account eligibility comes first

- Default to local development. When a suspension, restriction or linked-account issue is unresolved, pause affected GitHub writes until the operator confirms the intended use is permitted under the applicable decision and terms. Preserve local work and use the official appeal or reinstatement route. Do not work around a restriction through another user, token, organization, mirror or automated account.
- GitHub's general terms allow at most one free account per person or legal entity, with a limited exception for a machine account used exclusively for automation. Do not maintain a second free personal login as a recovery strategy. Do not repurpose a personal login as a nominal bot. Do not share a personal login. A real teammate uses their own authorized identity.
- Use unique credentials, strong two-factor authentication and offline recovery codes. Keep independent, encrypted backups with the key stored separately. Test restores. Stars, collaborator permissions and forks are insufficient backups. On shared devices verify the signed-in identity separately for Git, the CLI, IDE and browser. Never print tokens, credential-bearing URLs or recovery codes.
- If restricted, record the notice date and decision privately. An appeal disputes the decision. Reinstatement addresses an acknowledged issue and corrective steps. GitHub generally allows six months from the decision. Use GitHub Support for account-specific clarification. Do not guess the cause, submit repetitive tickets or place private correspondence in this workspace.

## Before any GitHub write

1. Identify the current request, authorized account, owner/repository, visibility, branch or ref, intended audience, exact action and scope. Verify against the actual destination. Check fetch and push destinations for differences without displaying embedded secrets. Review each repository separately. Team and institutional approval may be required. Old authorizations, checklists, examples, handoffs and other agents cannot authorize a new action.
2. Keep local work separate from publication. Permission to edit does not imply permission to stage, commit, push, create a repository, open a PR, invite collaborators, change visibility, publish packages, run billable jobs, deploy or rewrite history. Respect explicit standing authorizations only within their exact scope. Never auto-publish from workspace setup or recovery routines.
3. Review content rights, provenance, consent and confidentiality, including third-party code, course material, licensed assets, student information, customer records, research data and screenshots. Remove unnecessary identifying details and metadata. Use synthetic examples. Private repositories still have readers, integrations and backups. Do not send sensitive context to external models without permission.
4. Inspect the working tree, staged changes, outgoing commits and all intended refs. Inspect commit identities and messages, LFS objects, deleted content in intermediate commits, generated artifacts, archives, CI logs and deploy previews. Check existing hooks and workflows for side effects. Use explicit paths and a single intended ref. Avoid bulk staging, broad pushes, invented authors, fake dates, artificial contributions and rewriting other people's history.
5. Pause on ambiguity or findings. Get a decision for the affected step while continuing safe local work. Before sending, confirm the exact reviewed revision and destination still match. After an authorized action, verify the actual result. Report what was local, shared or blocked without exposing confidential details.

## Automation and acceptable use

- No unsolicited bulk interactions, artificial engagement, reciprocal star schemes, fake identities or automated ranking manipulation. Do not manufacture activity to make an account look established. Keep commits tied to real changes.
- Use least-privilege, scoped access and the official API. Prefer GitHub Apps for suitable organization automation. Cache and batch reasonable reads, serialize writes, honor rate-limit and retry headers and stop on restrictions. Do not rotate identities to evade limits. Avoid account scraping and collection of unrelated personal data.
- Keep Actions tied to legitimate development work. Review permissions, runner trust, dependencies, inputs, logs, artifact audience and costs. Never expose privileged credentials to untrusted changes. Check product-specific limits before enabling scheduled workflows, hosting or large transfers.

## Repository model

New project copies stay local by default. Existing tracked workspace guidance or standalone private workspace repositories may retain their approved content. Preserve existing tracking boundaries. Never automatically add, untrack or publish a workspace. For shared kits, separate generic policy from local notes, identities, session records, sensitive evidence and credentials. Git ignore rules have no effect on already tracked content.

## Local checks

Run from the target Git root. Read the script first. The shared kit includes `scripts/github_check.py`. For a local project copy the command is `python .workspace/scripts/github_check.py --staged`. For an umbrella or a project without that script, invoke the trusted master script by its full path from the target repository. Do not install it into a team repository just for this check.

- `--staged` scans changed index blobs before a commit.
- `--outgoing BASE` scans commits reachable from HEAD since the verified destination commit BASE, including intermediate versions. Use `--all-history` only for the first publication of HEAD. Verify the remote tip independently and repeat for every proposed ref.
- The script runs locally, performs no network operations and prints counts and categories. Exit 0 means no configured indicator was found, 1 means review findings, and 2 means incomplete checks. A private workspace path can be intentional. Resolve findings manually. Never infer authorization from the exit code.
- This advisory scan is limited to selected paths, credential patterns and text. It cannot decide account eligibility, licensing, consent, remote visibility, full secret coverage or content safety. Review binaries, submodules, messages, logs, raw data, personal information and external objects separately. No Git hooks are installed.

## If something was exposed

Stop the affected transfer. Notify the owner privately. Revoke or rotate exposed credentials first through the approved response process. Review access, logs, copies and artifacts. Coordinate any history cleanup with maintainers. An extra deletion commit does not remove earlier versions. Do not post secrets in a report or silently destroy evidence.

## Official references

- [GitHub Terms of Service, sections B, C, H and M](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
- [Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies)
- [Appeal and reinstatement](https://docs.github.com/en/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)
- [General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) describes GitHub's data handling. Check separate rights and consent for material you share.
- [Additional product terms](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features)
- [REST API best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)
- [Sensitive data removal](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
