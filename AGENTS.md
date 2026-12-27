# LSW1 progress

Setup, data flow and checks are in [README.md](README.md).

- lsw1-decomp owns the dataset schema. Keep `lib/schema.ts` compatible with its
  `tools/export_progress.py`, and reject unknown schema versions.
- This site is public: never ship retail binaries, disassembly, compiler tools or experiment logs.
- Don't overstate progress. An objdiff score isn't strict verification or promotion, missing sweep
  results aren't zero candidates, and `data/seed.json` isn't a verified build.
