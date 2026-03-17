# Step 2: Copy to Work Directory

Always start from a clean copy of `original/`:

```bash
rm -rf work/
cp -r original/ work/
```

- `work/` is gitignored. All your edits happen here.
- Re-run these two commands any time you want to reset `work/` to the upstream state.

## Track / Verify Changes

To see what you've modified at any time before generating a patch:

```bash
diff -ruN original/ work/
```

This shows exactly what's been added, changed, or removed — the same diff that will end up in your patch file.
