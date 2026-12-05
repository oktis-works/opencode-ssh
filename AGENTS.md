# Agent Instructions - OpenCode SSH

## Release & Publish Workflow

This project uses an **automatic release workflow** triggered on merge to main. The publish to npm happens automatically after CI passes on the merged PR.

### How It Works

1. **Open PR** → CI runs automatically (typecheck, test, build)
2. **Wait for CI to pass** ✅ (branch protection blocks merge until CI passes)
3. **Merge PR** → merge commit pushed to main
4. **Publish workflow triggers automatically** → checks version changed vs npm registry → publishes to npm + creates tag + creates GitHub Release with .tgz asset

### ⚠️ CRITICAL: Version Sync Required Before Release

**ALWAYS run `bun run version:sync` after editing package.json version.**
This script syncs the version to:
- `src/version.ts` (PLUGIN_VERSION)
- `marketplace.json`

**Failure to run this causes:**
- Version mismatch between package.json, src/version.ts, and marketplace.json
- Build failures or incorrect version in published package
- CI/test failures due to version drift

### Required Steps for Release

Release branches must follow the pattern `release/vX.Y.Z` (for example `release/v2.1.6`).

```bash
# 1. Ensure you're on main with latest changes
git checkout main
git pull

# 2. Create release branch with the version pattern
git checkout -b release/vX.Y.Z

# 3. Make changes, bump version in package.json, then:
bun run version:sync  # ⚠️ MANDATORY - syncs version to src/version.ts and marketplace.json

# 4. Commit version bump (verify sync worked!)
git add -A
git commit -m "chore: bump version to X.Y.Z"
git push origin release/vX.Y.Z

# 5. Open PR → wait for CI to pass ✅
# Branch protection requires CI to pass before merge

# 6. Merge PR (squash or merge commit)
# This pushes merge commit to main → triggers publish workflow automatically

# 7. Publish workflow runs automatically:
#    - Checks if version changed vs npm registry
#    - If changed: build → test → publish to npm → create tag vX.Y.Z → create GitHub Release with .tgz
#    - If not changed: skips silently
```

### Verify Version Sync After Running
```bash
# Quick verification - all three should match
cat package.json | grep '"version"'
cat src/version.ts | grep PLUGIN_VERSION
cat marketplace.json | grep '"version"'
```

### Publish Workflow Behavior

The `.github/workflows/publish.yml` workflow:
- **Triggers on**: `push` to `main` (automatic on merge)
- **Checks**: Version in package.json vs latest on npm registry
- **If version changed**: Runs typecheck, test, build → publishes to npm with provenance → creates git tag `vX.Y.Z` → creates GitHub Release with `.tgz` asset
- **If version not changed**: Skips all steps silently

### Important Rules

1. **Never publish without CI passing** - branch protection enforces this on PR merge
2. **Version must be bumped in PR** - publish compares package.json vs npm registry
3. **Run `version:sync` after version bump** - keeps `src/version.ts` and `marketplace.json` in sync
4. **Release is automatic on merge** - no manual tag/release creation needed
5. **Trusted Publisher (OIDC)** - no npm token needed, uses GitHub Actions OIDC
6. **Release branches always come from main** - never create release branches manually

### Commands Reference

```bash
# Development
npm install          # Install dependencies (uses package-lock.json)
bun run dev          # Watch mode TypeScript compilation (if configured)
npm run typecheck    # TypeScript check
npm run test         # Run tests with bun test
npm run build        # Build (runs version:sync + tsc)
bun run version:sync # Sync package.json version to src/version.ts and marketplace.json

# Release preparation (in release branch)
bun run version:sync  # After editing package.json version
git add -A && git commit -m "chore: bump version to X.Y.Z"
git push origin release/vX.Y.Z
# Open PR → wait for CI ✅ → merge → auto publish
```