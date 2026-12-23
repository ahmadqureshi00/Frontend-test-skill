# Frontend Test Skill

A universal, reusable **hard frontend testing skill** for developers: plug it
into **Claude Code or any AI agent** and let the agent hard-test the full
frontend of your app, vibecoded or hand-written. Works for any web application:
ERP, CRM, POS, e-commerce, SaaS dashboard, admin panel, booking system,
school/hospital system, or a simple business website with forms.

It was born from a real bug hunt: the owner of an ERP found 3 bugs by using the
app; this script found **84** (5 Critical, 28 High, 41 Medium, 7 Low) by walking
every element, attacking every chain, and refusing silent behaviour.

## What it tests

The **frontend**, and the frontend's link with the backend and database **as a
user sees it**: data loading, saving, totals, chains between screens, and what
comes back after save. It does **not** test backend core logic, database
structure, schema design, or server internals.

## How to use it

### With Claude Code (recommended)

```bash
git clone https://github.com/ahmadqureshi00/Frontend-test-skill.git
mkdir -p ~/.claude/skills/frontend-hard-test
cp Frontend-test-skill/SKILL.md ~/.claude/skills/frontend-hard-test/SKILL.md
```

That installs it for every project. For one project only, copy it to
`.claude/skills/frontend-hard-test/SKILL.md` inside that project instead.
Then open your app in Claude Code and say:

> Hard test the frontend of this project.

The agent maps your screens, roles and chains first, then runs every phase of
the script adapted to your project's names (order/customer/item instead of
bill/party/product), and reports bugs by severity with evidence.

### With any other agent

The skill is one self-contained `SKILL.md` file, so it integrates anywhere:

- **Agents with a skills folder** (Agent Skills format): copy `SKILL.md` into
  a folder named `frontend-hard-test` in that agent's skills directory.
- **Agents that read project instructions** (`AGENTS.md`, `CLAUDE.md`, rules
  files): add this line and keep `SKILL.md` in the repo:

  ```md
  When asked to hard test the frontend, read SKILL.md in this repo and follow
  the full script, adapted to this project's screens, roles and chains.
  ```

- **Any chat agent**: paste `frontend-testing-script-universal.md` into the
  conversation with your app's details and ask for the full hard test.

### As a manual checklist

Open [`frontend-testing-script-universal.md`](frontend-testing-script-universal.md)
and follow the phases in order. Do not skip ahead to pretty screens before
inventory, safety, and data setup are done. Every phase has a purpose, exact
steps, what to look at (the "nature" of the check), and pass/fail signs.

## What's inside (26 sections)

1. Purpose and principles
2. Setup, test data, and safety
3. Inventory mapping (always first)
4. Static audit (code reading, before live testing)
5. Live user testing: shell, login, navigation
6. Element-by-element checklist (every screen)
7. Forms: create, save, edit, preview, print
8. Function and chain testing (the heart)
9. Lists, search, filter, sort, pagination
10. Reports (frontend view)
11. Permissions from the frontend
12. Layout, spacing, scroll, overflow
13. Responsive, devices, browsers
14. States: loading, empty, error, success
15. Validation and wrong-input attack list
16. Keyboard and accessibility
17. Performance feel (frontend)
18. Network, cache, concurrency (frontend effects)
19. Frontend security surface
20. Language, dates, numbers, currency
21. Visual regression
22. Bug recording: severity and format
23. Regression suite (after every fix round)
24. Pass/fail and sign-off
25. Reusable templates
26. Worked example: a real ERP bug hunt, 84 bugs mapped to the phases

## Files in this repo

| File | What it is |
|---|---|
| `SKILL.md` | The skill: trigger instructions plus the full script, ready to drop into an agent's skills folder |
| `frontend-testing-script-universal.md` | The standalone script, for reading or manual testing |
| `CHANGELOG.md` | Every technique added as experience grows |
| `LICENSE` | MIT, use it freely |

## It keeps growing

This is a living script. Whenever a new testing technique or bug class shows up
in real project work, it gets added to the right phase and recorded in
[`CHANGELOG.md`](CHANGELOG.md). Found a check that is missing? Open an issue or
a pull request with the bug it would have caught.

## License

MIT. Download it, use it on any project, share it. See [LICENSE](LICENSE).
