# OSPO Skills

Agent skills that let an AI coding agent carry out CMS Open Source Program Office workflows, like repodives and outbound reviews, from start to finish.

## About the Project

A skill is a folder with a `SKILL.md` file that tells an AI agent how to do one job, plus whatever scripts and reference docs it needs. Skills use the open [Agent Skills](https://agentskills.io) format, so the same folder works in Claude Code, GitHub Copilot, OpenAI Codex, Gemini CLI, Cursor and other compatible agents.

| Skill | What it does |
|---|---|
| [repodive](skills/repodive) | Deep dive into a repo. Covers code size and complexity, commit history and bus factor, PR, issue and release health, hygiene against the maturity tiers, secret and sensitive-data scans, AI usage and cost estimates. Ends in a Repodive Report. Built on [repodive-tools](https://github.com/DSACMS/repodive-tools). |
| [outbound](skills/outbound) | Takes a repo through the tier-specific [outbound review checklist](https://github.com/DSACMS/repo-scaffolder). Runs the readiness checks, fixes gaps on a branch, fills in the checklist and writes a go-live runbook. |

Agents never make the calls that belong to people. Sign-offs, approvals and making a repo public stay with the team.

## Using the Skills

These skills run tools like git, gitleaks and scc. That means they need an agent that can use a terminal, such as Claude Code, Copilot agent mode, Codex CLI or Gemini CLI. A plain chat window can read a skill but can't do the work.

**1. Install the tools.** You need git and Python 3.9 or newer. The skills also use:

- **repodive:** `scc` and `gitleaks`, plus `gh` (optional)
- **outbound:** `gitleaks`, plus `bulk_extractor` for tiers 2–4 and `scorecard` for tier 4

```bash
brew install scc gitleaks gh
```

**2. Put the skills where your agent looks for them.**

```bash
git clone https://github.com/DSACMS/ospo-skills.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r ospo-skills/skills/* ~/.claude/skills/

# Copilot, Codex, Gemini CLI, Cursor, VS Code
mkdir -p ~/.agents/skills && cp -r ospo-skills/skills/* ~/.agents/skills/
```

If you symlink the folders instead of copying them, `git pull` keeps you up to date.

**3. Ask for what you want.** Set `GITHUB_TOKEN` (or run `gh auth login`), then just ask the agent, for example "repodive DSACMS/repodive-tools" or "help me outbound ORG/REPO as Tier 1". The agent picks the right skill from your request.

## Core Team

A list of core team members responsible for the code and documentation in this repository can be found in [COMMUNITY.md](COMMUNITY.md).

## Repository Structure

```plaintext
.
├── skills/
│   ├── repodive/     # SKILL.md, scripts/, references/
│   └── outbound/     # SKILL.md, scripts/, references/
└── .github/          # workflows and templates
```

Each folder in `skills/` is one skill. `SKILL.md` holds the instructions and the description that tells the agent when to use it. `scripts/` and `references/` are optional.

Top-level docs: [CONTRIBUTING.md](CONTRIBUTING.md), [COMMUNITY.md](COMMUNITY.md), [GOVERNANCE.md](GOVERNANCE.md), [SECURITY.md](SECURITY.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Development and Software Delivery Lifecycle

The following guide is for members of the project team who have access to the repository as well as code contributors. The main difference between internal and external contributions is that external contributors will need to fork the project and will not be able to merge their own pull requests. For more information on contributing, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Local Development

Set up the tools as in [Using the Skills](#using-the-skills). Clone the repo and symlink the skill you're working on into your agent's skills folder, so your edits take effect right away:

```bash
ln -s "$PWD/skills/repodive" ~/.claude/skills/repodive
```

Then ask the agent to use it and check the output. There's nothing to build.

## Coding Style and Linters

- Each `SKILL.md` has frontmatter with only the two standard fields: a `name` that matches its folder and a `description` that says what the skill does and when to use it. Sticking to those keeps skills portable across agents.
- Keep `SKILL.md` short and put the detail in `references/`.
- Scripts are Python 3.9+ using only the standard library. Run `ruff check` before opening a PR.
- Write docs in plain language.

## Branching Model

Short-lived branches off `main`, merged through reviewed pull requests. `main` is protected.

## Contributing

Thank you for considering contributing to an Open Source project of the US Government! For more information about our contribution guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Community

The OSPO Skills team takes a community-first, open source approach to this project. We believe government software should be built in the open and licensed so anyone can download it, run it without paying third parties, and use it as they like.

We want to hear from other agencies and open source offices doing similar work, and from anyone whose workflow could become a skill.

### Community Guidelines

Principles and guidelines for taking part in our open source community can be found in [COMMUNITY.md](COMMUNITY.md). Please read them before joining or starting a conversation in this repo. All community members and participants are expected to follow the community guidelines and code of conduct in community spaces, including code repositories, communication channels and venues, and events.

## Governance

Information about how the OSPO Skills community is governed may be found in [GOVERNANCE.md](GOVERNANCE.md).

## Feedback

Have an idea for a new skill, or a skill that didn't behave? [Open an issue](https://github.com/DSACMS/ospo-skills/issues) or email [opensource@cms.hhs.gov](mailto:opensource@cms.hhs.gov).

## Policies

### Open Source Policy

We adhere to the [CMS Open Source
Policy](https://github.com/CMSGov/cms-open-source-policy). If you have any
questions, just [shoot us an email](mailto:opensource@cms.hhs.gov).

### Security and Responsible Disclosure Policy

_Submit a vulnerability:_ Vulnerability reports can be submitted through [Bugcrowd](https://bugcrowd.com/cms-vdp). Reports may be submitted anonymously. If you share contact information, we will acknowledge receipt of your report within 3 business days.

For more information about our Security, Vulnerability, and Responsible Disclosure Policies, see [SECURITY.md](SECURITY.md).

### Software Bill of Materials (SBOM)

A Software Bill of Materials (SBOM) is a formal record containing the details and supply chain relationships of various components used in building software.

In the spirit of [Executive Order 14028 - Improving the Nation’s Cyber Security](https://www.gsa.gov/technology/it-contract-vehicles-and-purchasing-programs/information-technology-category/it-security/executive-order-14028), a SBOM for this repository is provided here: https://github.com/DSACMS/ospo-skills/network/dependencies.

For more information and resources about SBOMs, visit: https://www.cisa.gov/sbom.

## Public domain

This project is in the public domain within the United States, and copyright and related rights in the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/) as indicated in [LICENSE](LICENSE).

All contributions to this project will be released under the CC0 dedication. By submitting a pull request or issue, you are agreeing to comply with this waiver of copyright interest.