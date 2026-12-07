# Setup Notes

I added `CLAUDE.md` with a one-line project description, the three main npm commands, repository conventions, and a compact architecture map. I deliberately left out app implementation details and course instructions that are already clear from the code or `README.md`, because those would add noise and quickly become stale.

The shared permission rules allow `npm test`, ask before `git push`, and deny reading `.env` or force-pushing. The allow rule speeds up routine verification. The deny rules prevent accidental exposure of local secrets and destructive history changes; without them, a session could read environment variables or rewrite remote history.

The settings file is shared in `.claude/settings.json`, while personal overrides remain excluded by `.gitignore`.
