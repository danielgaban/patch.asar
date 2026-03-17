# Step 1: Extract the .asar

Extract the upstream archive into `original/`:

```bash
npx @electron/asar extract app.asar original/
```

**Notes:**
- `original/` is gitignored — re-run this command any time to regenerate it.
- Never edit files inside `original/` directly. It is the clean reference used to generate diffs and reset `work/`.
