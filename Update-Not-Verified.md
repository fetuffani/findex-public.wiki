# The update could not be verified

You are probably here because findex refused an update. **Nothing was installed**, and the version you have keeps
working.

## Current status

✅ **No known problem.** The signing key has not changed since version 0.3.0. If findex refused an update, please
[open an issue](https://github.com/fetuffani/findex-public/issues) before installing anything.

## What it means

Each release is signed by its author, and findex only installs updates signed with the key it knows. A refusal means one
of these:

- **The key was replaced.** This page will say so above, with the new key.
- **The release is incomplete**, for example because it was still being published. Try again in an hour.
- **The files were changed by someone else.** This is what the check protects you from.

## How to update by hand

Only do this if the status above says it is safe.

1. Download the latest version from the [official releases page](https://github.com/fetuffani/findex-public/releases).
2. Check it, as explained in [How do I check a download myself?](FAQ#how-do-i-check-a-download-myself)
3. Close findex and extract the new version over the old one. Your settings and index are kept.

## Keys

| Key | Used for | Status |
|---|---|---|
| `RWTt+5HqK8illtYEwHEI6aEog4PvUPZw8Scbbot6LLT9YFfC7vT1Sue+` | 0.3.0 and later | in use |
