# data-broker-cleanup

A Claude skill that helps you find your own listings on data broker and people-search sites, rank them by how much they expose, prepare each opt-out request, keep a tracker, and recheck every 90 days for re-listings.

It is an ongoing campaign, not a one-click service. Claude does the searching, previewing and paperwork; **you press every final submit button**, solve every CAPTCHA, click every email confirmation link and enter every code.

> **Not legal advice.** This is practical help for removing your own information. It does not guarantee removal, and nothing here is legal advice.

## What it does

- **Discover:** searches the major people-search and data broker sites for your own listings and notes what each one shows (with details masked in chat).
- **Rank:** orders sites by exposure risk, so the listings that show the most go first.
- **Prepare:** shows you a per-site preview of exactly what will be entered, and only fills a form after you say yes for that site. It never gives a site more than its listing already shows.
- **Track:** keeps a tracker (one row per record) with status, dates and next recheck.
- **Recheck:** schedules rechecks (at the site's stated processing window, then every 90 days) to catch re-listings.
- **Upstream and marketing:** points you to upstream brokers and suppression lists (OptOutPrescreen, DMAchoice, Do Not Call).
- **State law check:** each run, looks up the current status of your state's privacy law, since some sites only honor requests from states that require them to.

## Install

**In the Claude apps (claude.ai, desktop, mobile)**

1. Download this repository (Code > Download ZIP) or clone it.
2. Zip the `data-broker-cleanup` folder itself, so the zip contains `data-broker-cleanup/SKILL.md`.
3. In Claude, open **Settings > Capabilities > Skills** (on some plans, **Customize > Skills**), choose upload, and pick the zip.
4. Start a chat and ask something like "Run the data broker cleanup."

**In Claude Code**

Copy the `data-broker-cleanup` folder into `~/.claude/skills/` (for you) or `.claude/skills/` in a project, then ask Claude Code to run it.

Claude needs web browsing for discovery and forms. A browser where you can watch and take over works best, since many sites have bot checks that only you should solve.

## Important things to know

- **You press every final submit.** The skill stops before any submit, send or confirm button. "Do them all" never replaces the per-site yes.
- **Your own data only.** It is for removing your own listings, or those of an adult who has agreed and handles their own confirmations. It is not a tool for finding people.
- **Your details stay with you.** Your profile and tracker live in your own spreadsheet or files. Never commit them to this repository or any fork; the `.gitignore` excludes common tracker and export files, but check before you push.
- **Site lists change.** Opt-out pages move, sites merge, and new ones appear. The skill verifies each opt-out page live, but expect some links in it to go stale.
- **Laws change.** Whether a site must honor your request depends on your state. The skill's notes on Massachusetts (the Data Privacy Act, S.2619 / H.5479) were current as of **2026-12-16**; that bill was in conference committee and would die if not enacted before January 6, 2027. The skill checks the current status each run, but don't rely on the date in the text.

## Optional: anonymous refusal log

If you choose, the skill keeps a separate, anonymous log of each site's outcome (accepted, refused because of your state, needs an account, and so on). Each row holds only a random contributor code, two-letter state, month, site, operator, outcome, the site's generic policy sentence and minutes spent. It never holds names, emails, phone numbers, addresses, links or screenshots.

Pooled with friends, these logs show how often residents of states without a privacy law are turned away, which is useful evidence for legislators. The log is off by default, and sharing it is always your own act: the skill never sends or uploads it. With a small group, report totals rather than rows, and get each person's OK before sharing.

For Massachusetts residents, [advocacy/massachusetts-letter.md](advocacy/massachusetts-letter.md) has a fill-in letter to your own legislators. Check the bill's current status before sending.

## Credits and license

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Please keep personal details out of issues and pull requests.

MIT License. See [LICENSE](LICENSE), which also credits the MIT-licensed projects whose ideas this skill draws on: [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), [mh-mansouri/data-broker-removal-skill](https://github.com/mh-mansouri/data-broker-removal-skill) and [afaro-ai/afaro](https://github.com/afaro-ai/afaro). The skill's text is original.
