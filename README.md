# OfferMochi

An anonymized template of a working job-search autopilot system. Give this folder to your Muse, fill in your own portfolio and criteria, and your Muse runs the same system for you: scan job boards on a schedule, filter by your criteria, tailor a resume per job description from your portfolio bank, apply in small checkpointed batches, track everything on a board, reconcile email signals, and report back after every run.

No personal data from the original system is included. Every value is a placeholder you replace.

## Installation (tight)

1. Clone or unzip this repo. Give the folder to your Muse: "Set this up for me using README.md."
2. Connect Gmail. Save LinkedIn login via the Secure Vault card. No passwords in chat.
3. Give Muse your resumes and LinkedIn profile. It builds your portfolio bank; you resolve conflicts.
4. Set criteria: titles, location, pay floor, exclusions, referral-first, paused, cooldowns. Max 5 applications per company per rolling 30 days (lower if a company publishes a lower limit).
5. Fill the answer bank: contact, work authorization, salary, standard answers.
6. Muse creates the tracker board and schedules the pipeline, for example 9 AM / 5 PM / 1 AM local.
7. Review the first tailored resumes. Then authorize explicitly: "Apply hands-off within my criteria. Pause for unknown facts, personal essays, account creation, duplicates, cooldowns, and paused companies."
8. Every run reports: applied, scanned, scan time, application time, new JD signals, blockers. A run log is written every run, including failed runs.

Referral rules are yours to lift: when you tell Muse to cold-apply at a referral-first company, it records the lift (and any cooldown override) in criteria, the skill, and all pipeline jobs, and applies without waiting for a referral. Referral-first stays in force only for companies you have not lifted.

## What the system does

1. **Scans** LinkedIn Easy Apply, Indeed, Wellfound, Built In, and official company boards (plus direct sites for hardware/semiconductors, pharma/biotech, universities, consulting as configured) three times a day.
2. **Filters** by your criteria: titles, levels, location, pay floor, exclusions, cooldowns, referral-first companies, and a company cap of max 5 applications per company per rolling 30 days.
3. **Tailors** a resume and application package per job description from your portfolio bank: selects 5-7 bodies of work by industry and focus, reorders by relevance, rewords in the JD's vocabulary, never invents experience.
4. **Applies** hands-off within your criteria, in small batches (one channel or about 10 roles), checkpointing the tracker after each confirmed submission.
5. **Tracks** every role on a board: applied, interviewing, opportunity, packet-ready, lead, closed; counts with day-over-day and week-over-week deltas; application accounting sorted most recent first.
6. **Reconciles email**: application confirmations, recruiter screens, rejections (which start cooldown clocks), delivery-failure notices, pending action-required tasks.
7. **Reports** after every run: jobs applied, jobs scanned, refresh/scan time, application time, JD signals never seen before, problems flagged. If a batch hits a 45-minute cap without returning, an immediate notification with root cause analysis and resolution suggestions.
8. **Learns**: a running tally of frequent JD skills and requirements, rated against your current strength, so you know what to improve.

## Architecture summary

Layers:

- **Owner**: you. Criteria, explicit autopilot authorization, approvals for referral outreach, mobile notifications.
- **Control**: your Muse main chat plus three scheduled pipeline jobs (for example 9am / 5pm / 1am local).
- **Knowledge**: custom skill (operating rules), criteria file, standard answer bank, portfolio bank (your bodies of work), JD skills tally.
- **Scan**: job boards and official company sites, read through the cloud browser.
- **Execution**: cloud browser with saved logins (Secure Vault), Gmail verification codes pulled through the protected flow, resume autopilot, submission via Easy Apply and external ATS (Ashby, Greenhouse, Workday, Lever, etc.).
- **State**: tracker board (space with its own database), Gmail signals, mandatory run log per run.
- **Guardrails**: referral-first list (liftable per company), company cap max 5/30 days, paused companies, cooldowns, permanent exclusions, no invented facts, no bracketed placeholders in resumes, neutral factual board copy, 45-minute cap escalation.

Flow: scan -> filter by criteria -> tailor resume/package -> apply in small checkpointed batches -> update tracker -> reconcile Gmail signals -> summary notification -> update JD skills tally -> improvement loop.

## Setup steps (you + your Muse)

1. **Connect Gmail** so verification codes and application signals can be pulled without you relaying codes.
2. **Save logins** for LinkedIn (and Dice, Wellfound, Workday tenants as needed) through the Secure Vault. Never paste passwords or card numbers in chat.
3. **Build your portfolio bank** from your Google Drive resumes, LinkedIn profile, promotion/review documents (sanitized: no internal codenames or other people's names in external material), and transcripts. Use `portfolio-bank-template.md`. Resolve every conflict between sources (dates, titles, metrics) with yourself as the authority; record resolutions in the bank.
4. **Set criteria** using `criteria-template.md`: titles, levels, location, pay floor, exclusions, referral-first companies and named referrers, paused companies, cooldowns from your rejection history, and the company cap (max 5 applications per company per rolling 30 days).
5. **Fill the answer bank** using `answer-bank-template.md`.
6. **Create the tracker space** using `tracker-board-spec.md` (Applications / Interview Prep / Professional Growth tabs).
7. **Schedule the pipeline** three times daily using `pipeline-job-template.md`. Start with one run manually commanded, review the run log and summary, then enable the schedule.
8. **Enable autopilot explicitly**: state in chat that Muse may apply hands-off within your criteria, which channels are exhaust-all, and what must pause for you (essays beyond the answer bank, unknown personal facts, CAPTCHA/account creation, duplicates, cooldown/paused companies).
9. **Review the first tailored resumes** against real JDs in different industries before trusting volume. Approve the pattern, then let it run.

## Files in this kit

- `criteria-template.md`: targeting rules.
- `portfolio-bank-template.md`: your bodies of work, the source of truth for customization.
- `resume-autopilot-rules.md`: how resumes are tailored and styled.
- `answer-bank-template.md`: standard application answers.
- `pipeline-job-template.md`: scheduled job instructions.
- `tracker-board-spec.md`: board design and metric definitions.
- `skills-tally-template.md`: frequent JD skills tracking.

## Guardrails

- Never invent experience, metrics, titles, or dates. Gaps are handled by selection and framing only; gap analysis goes in the run log/report, never in the resume.
- No bracketed placeholders or gap-to-fill sections in any resume or package.
- Referral-first companies: prepare outreach drafts, never message a referrer without your approval. You can lift referral-first per company at any time ("cold apply at X"); the lift and any cooldown override are recorded everywhere and cold applications proceed.
- Company application cap: maximum 5 applications per company per rolling 30 days, unless a company publishes a lower limit (use the lower one) or you override a named company. Count tracker applications in the last 30 days plus the current run before submitting; apply best-fit roles first, queue excess roles, and report the queue. Exceeding a company's cap can annul the extra applications.
- Paused companies, cooldowns, and permanent exclusions are honored until you lift them.
- Unverified submissions are never counted as applied. A batch not returned in about 45 minutes is logged unverified, escalated to you immediately with root cause analysis, and reconciled via Gmail/portal status before any resubmit.
- Neutral, factual board copy. No agreeable, congratulatory, or motivational verbiage.
- Purchases are out of scope: this system never pays for anything.

## Limitations

- **Platform terms**: LinkedIn and company sites set their own rules on automated access and applications. Saved-login browser use can hit security checkpoints, rate limits, CAPTCHAs, and account gates; those roles get skipped and reported, not forced.
- **Verification codes**: some ATS flows send codes or require account creation; codes are pulled from connected Gmail through the protected flow and submissions are serialized one at a time. Expired codes mean restarting that application.
- **Essays**: company-resonance essays are drafted from your portfolio plus the JD, with no invented personal claims. Genuinely personal statements are yours to draft first; Muse polishes lightly.
- **No AI assistance** on take-home assignments or in live interviews. Where a company sets its own candidate AI policy, that policy governs.
- **Counts are only as good as confirmations**: submitted means confirmed on page or by email. Incomplete runs are reported as incomplete.
- **Public share links** for the tracker board publish a copy that starts with your data, then keeps its own; data never syncs. Check what the copy shows before sharing widely.

## Results example (generic)

A typical first autopilot day: scan several hundred listings across channels, filter to a few dozen eligible, submit confirmed applications in batches with a tailored resume per company, tracker updated per confirmation, run log written, summary sent with applied/scanned counts, phase times, new JD signals, and blockers. Interview responses (recruiter screens) arrive by email over following days and are reconciled into the tracker, starting cooldown clocks on rejections.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Pull requests welcome; no personal data in any contribution.

## License

MIT. See [LICENSE](LICENSE).
