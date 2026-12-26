# Contributing

Thanks for improving the kit. Friends and users are welcome to open pull requests (PRs). This repo holds templates and operating rules only. It must never contain anyone's personal job-search data.

## Ground rules

- **No personal data, ever.** No names, emails, phone numbers, addresses, resumes, portfolio banks with real metrics, application lists, referrer names, rejection history, screenshots with personal details, or tracker exports. Use placeholders like `[Your Name]`, `[Company]`, `$XXXK`.
- **Templates, not instances.** Changes should improve a template, rule, or instruction so any user benefits. Do not commit your filled-in criteria, answer bank, or portfolio bank; keep those in your own private workspace.
- **No credentials or secrets.** No passwords, tokens, verification codes, cookies, or account details in code, docs, issues, or PR descriptions.
- **Keep guardrails intact.** Do not weaken: never invent experience, unverified submissions are never counted as applied, referral outreach needs owner approval, no AI assistance on take-homes or live interviews, company cap max 5 applications per company per rolling 30 days (lower published limit wins). A PR that changes a guardrail must explain why in the description.
- **Neutral, factual copy.** Board and template text stays plain: no agreeable, congratulatory, or motivational verbiage. No em dashes in resume-facing templates.

## PR process

1. Fork the repo and create a branch from `main`, for example `fix/company-cap-wording` or `feat/new-channel-template`.
2. Make one focused change per PR. Update every place a rule lives: if you change a rule in `README.md`, mirror it in the relevant template (`criteria-template.md`, `pipeline-job-template.md`, `resume-autopilot-rules.md`, etc.) so the files do not drift.
3. Add a `CHANGELOG.md` entry under Unreleased.
4. Grep your diff for personal data before pushing. When in doubt, replace it with a placeholder.
5. Open the PR with: what changed, why, which files, and how you checked it (for example, ran a pipeline run with the new template, or reviewed the rendered Markdown).
6. A maintainer reviews, may request changes, and merges. Squash merge is preferred; keep the PR title as the commit summary.

## What makes a good PR

- A clearer setup step, a missing pause condition, a new ATS/account-gate pattern and how to report it, a better batching or reconciliation rule, a template field that prevented a real mistake.
- Evidence from use, anonymized: "a company annulled applications past its cap" is useful; naming your applications is not needed.
- Small, reviewable diffs. Large rewrites: open an issue first to discuss.

## Issues

Bug reports and ideas are welcome as issues. Describe the template or rule, what happened in generic terms, and what you expected. Strip personal data before posting.

## License

By contributing, you agree your contribution is licensed under the MIT License in `LICENSE`.
