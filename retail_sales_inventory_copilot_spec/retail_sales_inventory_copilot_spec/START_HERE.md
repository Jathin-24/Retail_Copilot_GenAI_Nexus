# START HERE

Give the `prompts/13_AGENT_PROMPT.md` file to OpenAI Code/Codex.

Before coding, instruct it:

> Read `docs/00_MASTER_INSTRUCTIONS.md`, then read every file under `docs/`. Follow them as the authoritative implementation specification. Do not skip files. Build and test the project incrementally. Do not claim success unless you actually run the required commands.

Recommended workflow:
1. Put this entire folder inside the project repository.
2. Ask the coding agent to read `START_HERE.md`.
3. Then give it `prompts/13_AGENT_PROMPT.md`.
4. Let it implement in stages.
5. Require it to run tests after each major stage.
6. Require a final fresh-clone/startup test.
7. Review the Git history and ensure there are genuine incremental commits.

Important submission detail:
The repository README first line must be exactly `TRACK_ID=PS6` because that is the explicit repository submission instruction, despite the problem statement being labeled PS03.
