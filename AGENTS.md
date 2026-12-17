# GitHub profile

The README of this repo is shown on the GitHub profile page of AlfredoHernandez.

## Notes

- `README.md` is the profile. GitHub renders it with its own Markdown and HTML rules: no CSS, no scripts.
- `main` is protected: every change goes through a pull request, also for admins. Force pushes and deleting `main` are blocked.
- `.github/workflows/stats-cards.yml` makes the GitHub stats cards every day, with the github-readme-stats Action, and commits them to the `output` branch. A bot writes that branch: do not edit it by hand. The README loads the cards from `raw.githubusercontent.com/AlfredoHernandez/AlfredoHernandez/output/`. The workflow uses `GITHUB_TOKEN`, so the cards count only public activity. GitHub turns off scheduled workflows after 60 days with no activity in the repo: if the cards stop changing, turn the workflow on again in the Actions tab.

## Project commands

- Platform: none
- Build: none
- Fast tests: none
- Slow tests: none
- Format: none
- Tickets: none
- CI: none
