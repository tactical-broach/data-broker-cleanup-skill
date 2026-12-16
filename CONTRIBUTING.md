# Contributing

Thanks for helping keep this skill useful. Opt-out pages move, sites merge, new brokers appear and state laws change, so reports and fixes from people who run it are the main way it stays current.

## Keep personal details out

This is a privacy tool, and everything in a public repo, its issues and its pull requests is public forever (even after deletion, copies may survive).

- **Never post real names, addresses, phone numbers, emails, birth dates, relatives' names, listing URLs, record IDs or screenshots of listings**, yours or anyone else's. Not in issues, pull requests, commit messages, examples or test data.
- **Never commit a tracker, profile or refusal log.** The `.gitignore` excludes common spreadsheet and CSV files, but check `git status` before you push.
- **Use obviously fake examples** such as "Jane Example, 123 Sample St, Anytown" if you need one.
- **Describe, don't show.** "The form now asks for date of birth" is enough. If a screenshot really helps, crop it to the form itself with every personal field blank or blurred.
- **Check your commit identity.** Use your GitHub no-reply email (GitHub > Settings > Emails) if you don't want your personal email in the history.

If you spot personal details in an issue or PR, don't quote them. Flag it for the maintainer, who will hide or remove it.

## Refusal logs

The skill's optional refusal log is anonymous by design, but small groups can still be identified from row-level data.

- **Share totals only** in issues or PRs (for example "MA, 2026-12: 9 sites tried, 5 refused for state law"), never individual rows.
- Don't add a pooled log or dataset to this repo.
- Quote a site's refusal wording only as its generic policy sentence (20 words or less), never text addressed to a person.

## Reporting a change

Use the **Site changed its opt-out** issue template when a site moves its opt-out page, adds or removes a requirement (account, ID, phone code, payment), starts or stops refusing a state, merges with another site or shuts down. Use the **Law status update** template when a state privacy law passes, takes effect, or dies.

## Pull requests

1. Fork the repo and create a branch.
2. Edit `data-broker-cleanup/SKILL.md` (or the README or advocacy templates). Keep the skill's core rules intact: the user presses every final submit, only the user's own data, no new data given to sites, and personal details kept out of shared places. PRs that weaken these won't be merged.
3. For any site or law change, include a source link (the opt-out page or the bill page) and the date you checked it.
4. Keep wording original. Don't paste text from other opt-out lists or guides unless their license allows it, and credit them in `LICENSE`.
5. Test it if you can: zip the `data-broker-cleanup` folder, upload it as a skill, and run the part you changed.
6. Open a pull request describing what changed and why.

The maintainer reviews and merges. Contributions are accepted under the MIT License in `LICENSE`.

This project is practical help, not legal advice.
