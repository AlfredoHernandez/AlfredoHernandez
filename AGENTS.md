# GitHub profile

The README of this repo is shown on the GitHub profile page of AlfredoHernandez.

## Notes

- `README.md` is the profile. GitHub renders it with its own Markdown and HTML rules: no CSS, no scripts.
- `main` is protected: every change goes through a pull request, also for admins. Force pushes and deleting `main` are blocked.
- `.github/workflows/stats-cards.yml` makes the GitHub stats and top languages cards every day, with the github-readme-stats Action, and commits them to the `output` branch. A bot writes that branch: do not edit it by hand. The README loads the cards from `raw.githubusercontent.com/AlfredoHernandez/AlfredoHernandez/output/`. The stats card hides the Issues and Contributed to lines only while their count is 0. The workflow uses the `STATS_TOKEN` secret, so the cards also count private activity in repos that AlfredoHernandez owns (not in organizations' repos), and the languages card includes private repos; without that secret it falls back to `GITHUB_TOKEN`, which counts only public activity. `STATS_TOKEN` is a fine-grained token: resource owner AlfredoHernandez, all repositories, read-only Metadata, Issues and Pull requests, and no Contents access, so the card code cannot read private source code. It expires: when the workflow fails with an authentication error, make a new one with the same settings and replace the secret. GitHub turns off scheduled workflows after 60 days with no activity in the repo: if the cards stop changing, turn the workflow on again in the Actions tab.

## Project commands

- Platform: none
- Build: none
- Fast tests: none
- Slow tests: none
- Format: none
- Tickets: none
- CI: none
