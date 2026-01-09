# GitHub Milestones & Issues Integration Plan

## Executive Summary

Refactor the GSD workflow to optionally sync with GitHub Milestones and Issues, enabling teams to benefit from GitHub's project management features while maintaining GSD's local-first, offline-capable workflow.

---

## Current State Analysis

### What GSD Has Now

| Component | Local File | Purpose |
|-----------|------------|---------|
| Milestones | `.planning/MILESTONES.md` | Historical record of shipped versions |
| Milestone Archives | `.planning/milestones/v[X.Y]-ROADMAP.md` | Full details of completed milestones |
| Issues | `.planning/ISSUES.md` | Deferred enhancements (ISS-XXX format) |
| Roadmap | `.planning/ROADMAP.md` | Active phases and progress |
| State | `.planning/STATE.md` | Current position, decisions, context |

### Git Integration Points

- **Git Tags**: Created on milestone completion (v1.0, v1.1, etc.)
- **Semantic Commits**: `feat()`, `fix()`, `docs:` for phase completion
- **No GitHub API**: Zero integration with GitHub's project management features

---

## Design Decisions

### 1. Source of Truth: Local-First

**Decision**: Local files remain the source of truth; GitHub is a sync target.

**Rationale**:
- GSD works offline and in any environment
- Existing workflows don't break
- GitHub becomes optional enhancement, not requirement
- Users can start projects without GitHub repos

### 2. Sync Direction: Bidirectional with Conflict Resolution

**Decision**: Support both push (local → GitHub) and pull (GitHub → local).

| Direction | Use Case |
|-----------|----------|
| Push | Publish milestone progress, create issues from local ISSUES.md |
| Pull | Import issues created via GitHub UI, sync labels/status |

**Conflict Strategy**: Local wins by default, with `--prefer-github` flag for pull operations.

### 3. Mapping Strategy

#### Milestones

| GSD Concept | GitHub Concept |
|-------------|----------------|
| Milestone (v1.0, v1.1) | GitHub Milestone |
| Milestone completion date | GitHub Milestone due date |
| Phase count | Milestone description |
| Git tag | GitHub Release (linked) |

#### Issues

| GSD Concept | GitHub Concept |
|-------------|----------------|
| ISS-XXX | GitHub Issue #NNN |
| Issue Type | GitHub Label |
| Effort estimate | GitHub Label (quick/medium/substantial) |
| Suggested phase | GitHub Milestone assignment |
| Open/Closed status | GitHub Issue state |

### 4. Authentication

**Decision**: Use `gh` CLI (GitHub's official CLI) for authentication.

**Rationale**:
- Already installed in most dev environments
- Handles OAuth/token management
- Well-documented, maintained by GitHub
- Works with Enterprise GitHub

---

## Implementation Plan

### Phase 1: Configuration & Detection

**Goal**: Add GitHub integration configuration without breaking existing workflows.

#### Tasks

1. **Create `.planning/config.json` GitHub section**
   ```json
   {
     "github": {
       "enabled": false,
       "sync": "manual",
       "repo": null,
       "issue_prefix": "GSD",
       "create_releases": true,
       "label_mapping": {
         "Performance": "performance",
         "Refactoring": "refactoring",
         "UX": "enhancement",
         "Testing": "testing",
         "Documentation": "documentation",
         "Accessibility": "accessibility"
       }
     }
   }
   ```

2. **Add `gh` CLI detection utility**
   ```bash
   # Check gh installed and authenticated
   gh auth status 2>/dev/null && echo "GITHUB_READY" || echo "GITHUB_NOT_READY"
   ```

3. **Create `/gsd:github-init` command**
   - Detect current repo's GitHub remote
   - Prompt for sync preferences
   - Write config to `.planning/config.json`
   - Optionally create initial GitHub Milestone for current work

#### Files to Create/Modify
- `commands/gsd/github-init.md` (new)
- `get-shit-done/templates/config.json` (modify - add github section)

---

### Phase 2: Issue Sync

**Goal**: Sync local ISS-XXX issues with GitHub Issues.

#### Tasks

1. **Create `/gsd:sync-issues` command**

   **Push mode** (local → GitHub):
   - Read `.planning/ISSUES.md`
   - For each open issue without GitHub link:
     - Create GitHub Issue via `gh issue create`
     - Add ISS-XXX reference to body
     - Apply labels based on Type
     - Assign to milestone if suggested phase maps
   - Update ISSUES.md with GitHub issue links

   **Pull mode** (GitHub → local):
   - Fetch open issues via `gh issue list`
   - Filter by GSD label or milestone
   - For issues not in ISSUES.md:
     - Generate next ISS-XXX number
     - Add to "Open Enhancements"
   - Sync status changes (closed → move to Closed Enhancements)

2. **Modify `consider-issues.md` workflow**
   - After closing issues locally, offer GitHub sync
   - `"Sync closures to GitHub?"` prompt
   - Close GitHub issues via `gh issue close`

3. **Create issue link format**
   ```markdown
   ### ISS-001: [Brief description]

   - **GitHub:** [#123](https://github.com/owner/repo/issues/123)
   - **Discovered:** Phase 2 Task 3 (2024-01-15)
   ...
   ```

#### Files to Create/Modify
- `commands/gsd/sync-issues.md` (new)
- `commands/gsd/consider-issues.md` (modify - add sync step)
- `get-shit-done/templates/issues.md` (modify - add GitHub link field)

---

### Phase 3: Milestone Sync

**Goal**: Sync GSD milestones with GitHub Milestones and Releases.

#### Tasks

1. **Modify `create-milestone.md` workflow**

   After creating local milestone:
   ```
   <step name="github_milestone">
   <config-check>
   if github.enabled:
     - Create GitHub Milestone via `gh api`
     - Set title: "v[X.Y] [Name]"
     - Set description: Phase range, goal
     - Link in STATE.md
   </config-check>
   </step>
   ```

2. **Modify `complete-milestone.md` workflow**

   After git tag creation:
   ```
   <step name="github_release">
   <config-check>
   if github.enabled && github.create_releases:
     - Close GitHub Milestone via `gh api`
     - Create GitHub Release from tag via `gh release create`
     - Include key accomplishments in release notes
     - Link release in MILESTONES.md
   </config-check>
   </step>
   ```

3. **Create milestone link format**
   ```markdown
   ## v1.0 MVP (Shipped: 2024-01-20)

   **GitHub:** [Milestone](https://github.com/owner/repo/milestone/1) | [Release](https://github.com/owner/repo/releases/tag/v1.0)

   **Delivered:** Initial MVP with core features
   ...
   ```

#### Files to Create/Modify
- `get-shit-done/workflows/create-milestone.md` (modify)
- `get-shit-done/workflows/complete-milestone.md` (modify)
- `get-shit-done/templates/milestone.md` (modify - add GitHub links)

---

### Phase 4: Phase-to-Issue Linking

**Goal**: Optionally create GitHub Issues for phases, enabling PR linking.

#### Tasks

1. **Create `/gsd:link-phases` command**
   - For each phase in current milestone:
     - Create GitHub Issue with phase details
     - Title: "Phase [N]: [Name]"
     - Body: Goal, dependencies, research needs
     - Assign to milestone
   - Update ROADMAP.md with issue links

2. **Modify `execute-plan.md` workflow**
   - If phase has linked GitHub Issue:
     - Reference issue in commit messages
     - Comment on issue with progress
     - Close issue on phase completion

3. **Add PR auto-linking**
   - Detect PRs that reference phase issues
   - Update ROADMAP.md with PR links
   - Include PR status in `/gsd:progress` output

#### Files to Create/Modify
- `commands/gsd/link-phases.md` (new)
- `get-shit-done/workflows/execute-plan.md` (modify)
- `commands/gsd/progress.md` (modify)

---

### Phase 5: Two-Way Sync & Webhooks (Advanced)

**Goal**: Keep local and GitHub in sync automatically.

#### Tasks

1. **Create `/gsd:sync` unified command**
   ```
   /gsd:sync              # Sync everything (issues + milestones)
   /gsd:sync issues       # Just issues
   /gsd:sync milestones   # Just milestones
   /gsd:sync --pull       # Prefer GitHub changes
   /gsd:sync --push       # Prefer local changes (default)
   ```

2. **Add sync status to `/gsd:progress`**
   ```
   GitHub Sync:
   - Last sync: 2024-01-20 14:30
   - Issues: 5 open (synced)
   - Milestone: v1.1 (synced)
   - Pending: 2 local changes to push
   ```

3. **Document GitHub Actions workflow** (optional)
   - Provide template for auto-sync on push
   - Update local files when GitHub issues change
   - Requires repository secret setup

#### Files to Create/Modify
- `commands/gsd/sync.md` (new)
- `commands/gsd/progress.md` (modify)
- `get-shit-done/templates/github-actions-sync.yml` (new - optional)

---

## API Reference

### GitHub CLI Commands Used

```bash
# Authentication
gh auth status

# Issues
gh issue create --title "..." --body "..." --label "..." --milestone "..."
gh issue close <number>
gh issue list --milestone "..." --state open --json number,title,body,labels
gh issue view <number> --json number,title,body,state,labels

# Milestones
gh api repos/{owner}/{repo}/milestones --method POST -f title="..." -f description="..."
gh api repos/{owner}/{repo}/milestones/{number} --method PATCH -f state="closed"
gh api repos/{owner}/{repo}/milestones --jq '.[].title'

# Releases
gh release create v1.0 --title "v1.0 MVP" --notes "..."
gh release view v1.0 --json tagName,url
```

---

## Migration Path

### For Existing GSD Projects

1. Run `/gsd:github-init` to configure
2. Run `/gsd:sync issues --push` to publish existing issues
3. Run `/gsd:sync milestones --push` to create GitHub milestones for active work
4. Continue normal workflow - sync happens at completion points

### For New Projects

1. `/gsd:new-project` (unchanged)
2. `/gsd:create-roadmap` (unchanged)
3. `/gsd:github-init` (new - optional, can run anytime)
4. Continue normal workflow

---

## Configuration Options

```json
{
  "github": {
    "enabled": true,
    "sync": "manual|on-complete|auto",
    "repo": "owner/repo",
    "issue_prefix": "GSD",
    "create_releases": true,
    "link_phases": false,
    "label_mapping": {
      "Performance": "performance",
      "Refactoring": "tech-debt",
      "UX": "enhancement",
      "Testing": "testing",
      "Documentation": "docs",
      "Accessibility": "a11y"
    }
  }
}
```

| Option | Values | Description |
|--------|--------|-------------|
| `enabled` | true/false | Master switch for GitHub features |
| `sync` | manual/on-complete/auto | When to sync (manual = explicit command, on-complete = after phase/milestone, auto = continuous) |
| `repo` | owner/repo | GitHub repository (auto-detected if not set) |
| `issue_prefix` | string | Prefix for issues created from GSD (helps filtering) |
| `create_releases` | true/false | Create GitHub Releases from milestone tags |
| `link_phases` | true/false | Create GitHub Issues for each phase |
| `label_mapping` | object | Map GSD issue types to GitHub labels |

---

## Success Criteria

### Phase 1 Complete When
- [ ] `/gsd:github-init` command exists and works
- [ ] Config schema documented
- [ ] `gh` CLI detection works
- [ ] No breaking changes to existing workflows

### Phase 2 Complete When
- [ ] `/gsd:sync-issues` pushes new issues to GitHub
- [ ] `/gsd:sync-issues --pull` imports GitHub issues
- [ ] `consider-issues` offers sync option
- [ ] Issue links display in ISSUES.md

### Phase 3 Complete When
- [ ] `create-milestone` creates GitHub Milestone (if enabled)
- [ ] `complete-milestone` closes GitHub Milestone
- [ ] `complete-milestone` creates GitHub Release (if enabled)
- [ ] Milestone links display in MILESTONES.md

### Phase 4 Complete When
- [ ] `/gsd:link-phases` creates issues for phases
- [ ] Phase commits reference GitHub issues
- [ ] PR links tracked in ROADMAP.md
- [ ] `/gsd:progress` shows phase issue status

### Phase 5 Complete When
- [ ] `/gsd:sync` unified command works
- [ ] Sync status in progress output
- [ ] GitHub Actions template available
- [ ] Full documentation complete

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| `gh` CLI not installed | Graceful fallback with clear instructions |
| GitHub API rate limits | Cache responses, batch operations |
| Merge conflicts (local vs GitHub) | Local-first by default, clear conflict messages |
| Private repos | `gh` handles auth automatically |
| Enterprise GitHub | `gh` supports GHE, document setup |
| Offline work | All features work offline, sync when connected |

---

## Documentation Updates

After implementation, update:

1. **README.md**: Add GitHub integration section
2. **`/gsd:help`**: Document new commands
3. **`references/git-integration.md`**: Expand to cover GitHub

---

## Implementation Priority

**Recommended order**: Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5

- Phases 1-3 provide most value for least effort
- Phase 4 is valuable for teams with PR-based workflows
- Phase 5 is advanced/optional for power users

**Estimated scope per phase**: 3-5 files modified/created, 200-400 lines of workflow markdown
