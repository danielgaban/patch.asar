# Step 4: Apply a Patch

Reset `work/` to a clean state, then apply the patch:

```bash
rm -rf work/ && cp -r original/ work/
patch -p1 -d work/ < patches/NNN-short-description.patch
```

## Dry Run

Test whether a patch applies cleanly without modifying any files:

```bash
patch --dry-run -p1 -d work/ < patches/NNN-short-description.patch
```

## Flag Meanings

| Flag | Meaning                                                                 |
|------|-------------------------------------------------------------------------|
| `-p1`| Strip one leading path component from diff headers (`original/` prefix)|
| `-d work/` | Change to `work/` before applying                              |

The `-p1` flag is needed because `diff -ruN original/ work/` produces headers like:

```
--- original/some/file.js
+++ work/some/file.js
```

With `-p1`, `patch` strips the first directory segment, resolving paths relative to `work/`.
