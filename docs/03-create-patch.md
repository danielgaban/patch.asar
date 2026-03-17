# Step 3: Create a Patch

After editing files in `work/`, capture your changes as a patch:

```bash
diff -ruN --strip-trailing-cr original/ work/ > patches/NNN-short-description.patch
git add patches/NNN-short-description.patch
git commit -m "patch: add NNN-short-description"
```

## Flag Meanings

| Flag | Meaning                                              |
|------|------------------------------------------------------|
| `-r` | Recursive — descend into subdirectories              |
| `-u` | Unified format — standard 3-line context per hunk   |
| `-N` | Treat absent files as empty (handles new files)      |

## Notes

- Only `patches/` is committed to git. `original/` and `work/` stay local.
- Use the naming convention `NNN-short-description.patch` for clarity (zero-padded 3-digit integer).
- Example: `patches/001-disable-telemetry.patch`
