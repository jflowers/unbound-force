## 1. Implementation

- [ ] 1.1 Snapshot the root `.gitignore` in stealth mode when it
  exists but is untracked, alongside the tracked files.

## 2. Tests

- [ ] 2.1 Fake `dewey` through `ExecCmdInDir` that appends its
  paths to `<dir>/.gitignore`.
- [ ] 2.2 Stealth init leaves a tracked `.gitignore` unchanged
  and ran `dewey init` in the target.
- [ ] 2.3 Stealth init leaves an untracked `.gitignore` unchanged.
- [ ] 2.4 Normal init keeps dewey's lines.

## 3. Docs and verification

- [ ] 3.1 CHANGELOG entry.
- [ ] 3.2 `make check`.
