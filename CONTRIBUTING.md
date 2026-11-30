# How to Contribute

We're so thankful you're considering contributing to an [open source project of the U.S. government](https://code.gov/)! If you're unsure about anything, just ask, or submit the issue or pull request anyway. The worst that can happen is you'll be politely asked to change something. We appreciate all friendly contributions.

We encourage you to read this project's CONTRIBUTING policy (you are here), its [LICENSE](LICENSE), and its [README](README.md).

## Getting Started

Follow [Local Development](README.md#local-development) to install the skills and their tools. Then try one against a public repo before you change anything, so you know what normal output looks like.

Issues labeled `good first issue` are a good place to start.

### Team Specific Guidelines

The OSPO maintains this repo. See [COMMUNITY.md](COMMUNITY.md) for who reviews and approves changes.

### Building dependencies

Nothing to build. The scripts use only the Python standard library. The external tools each skill needs are listed in the README and in each skill's `SKILL.md`.

### Building the Project

There's no build step. A skill is ready to use once its folder is in your agent's skills directory.

To add a new skill, create `skills/<name>/SKILL.md`, where `<name>` is lowercase with hyphens and matches the `name` field in the frontmatter. Write a `description` that clearly says when the agent should use it, because that text is what triggers the skill. Then add a row to the skills table in the README.

### Workflow and Branching

1. Fork the repo, or branch off `main` if you're on the team.
2. Make your change on a short-lived branch.
3. Open a pull request against `DSACMS/ospo-skills/main`.
4. Get a review from an approver, then merge.

### Testing Conventions

There's no automated test suite yet. Before opening a PR:

- Run `ruff check` and `python3 -m py_compile` on any script you touched.
- Run the skill end to end in at least one agent. We use [DSACMS/repodive-tools](https://github.com/DSACMS/repodive-tools) as a smoke test because it's public and small.
- Put a short summary of the result in the PR. Never commit output from a private repo.

### Coding Style and Linters

- Keep `SKILL.md` frontmatter to the standard `name` and `description` fields so skills work in every agent.
- Keep `SKILL.md` short. Long detail goes in `references/`.
- Scripts are Python 3.9+, standard library only, and must pass `ruff check`.
- Write in plain language.

### Writing Issues

Start the title with the skill name, for example `outbound: tier 4 scorecard check fails on private repos`. Say what you asked the agent to do, what you expected, what happened, and which agent you used.

### Writing Pull Requests

Keep each PR to one skill or one change. In the description, say what changed and why, which agent you tested with, and what the result was.

## Reviewing Pull Requests

At least one approver from [COMMUNITY.md](COMMUNITY.md) must approve before anything merges.

Pay extra attention to anything in `scripts/`. These scripts run on people's machines with their GitHub tokens, so check for:

- network calls;
- writes outside the output folder;
- anything that runs code from the repo being analyzed;
- anything that could print a secret.

## Shipping Releases

We tag a release whenever a skill changes, using semantic versioning (`X.Y.Z`). The release notes list which skills changed. That way teams can tell which version produced a given report.

## Documentation

Each skill's `SKILL.md` and `references/` are its documentation. If you change how a skill behaves, update those files in the same PR. If you add or remove a skill, update the README table too. Doc fixes are always welcome. Just [file an issue](https://github.com/DSACMS/ospo-skills/issues) or open a PR.

## AI Usage

This is a repo of AI skills, so using AI to help write them is fine. Just:

- Say in your PR if AI wrote a meaningful part of it.
- Review and test everything yourself before asking someone else to.
- Never paste secrets, tokens, or non-public CMS data into an AI tool.

See the OSPO's [Gen AI usage guidance](https://dsacms.github.io/ospo-guide/outbound/gen-ai-policy/) for more.

## Policies

### Open Source Policy

We adhere to the [CMS Open Source Policy](https://github.com/CMSGov/cms-open-source-policy). If you have any ,questions, just [shoot us an email](mailto:opensource@cms.hhs.gov).

### Security and Responsible Disclosure Policy

_Submit a vulnerability:_ Vulnerability reports can be submitted through [Bugcrowd](https://bugcrowd.com/cms-vdp). Reports may be submitted anonymously. If you share contact information, we will acknowledge receipt of your report within 3 business days.

For more information about our Security, Vulnerability, and Responsible Disclosure Policies, see [SECURITY.md](SECURITY.md).

## Public domain

This project is in the public domain within the United States, and copyright and related rights in the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).

All contributions to this project will be released under the CC0 dedication. By submitting a pull request or issue, you are agreeing to comply with this waiver of copyright interest.