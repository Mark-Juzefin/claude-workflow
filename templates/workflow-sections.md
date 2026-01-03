# Workflow Sections for CLAUDE.md

Add these sections to your existing project CLAUDE.md to enable feature workflow.

---

## Section 1: Add to top of CLAUDE.md (after project intro)

```markdown
## Current Focus

**Active feature:** [docs/features/001-your-first-feature/](docs/features/001-your-first-feature/)

Full roadmap: [docs/roadmap.md](docs/roadmap.md)
```

---

## Section 2: Feature Workflow (add after Current Focus)

```markdown
## Feature Workflow

**On session start:**
1. Read this file and the active feature's `README.md`
2. Check which subtask is current (first unchecked in Tasks list)
3. Check if plan exists for that subtask (look for `plan-subtask-N.md` link)
4. If no plan - start planning phase
5. If plan exists - continue implementation from checkboxes

**Planning phase:**
1. Discuss approach with user, explain trade-offs and alternatives
2. When user approves the plan - save it to `docs/features/{feature-folder}/plan-subtask-N.md`
3. Add plan link to README.md
4. Then proceed to implementation

**During implementation:**
1. Follow the approved plan step by step
2. User runs tests manually and fixes issues themselves
3. Update checkboxes in feature file as tasks complete

**When feature is complete:**
1. Prompt the user: "Feature complete! Want to mark it as done and move to the next one?"
2. If yes:
   - Mark feature status as Done in feature file
   - Update roadmap.md table
   - Update "Active feature" link in this file to next feature

**Slash commands:**
- `/feature-status` - Show progress dashboard for all features
- `/new-feature [name] [description]` - Create new feature folder with template
- `/pr-summary` - Generate PR title and description for squash merge
```

---

## Section 3: Create folder structure

```bash
mkdir -p docs/features
touch docs/roadmap.md
```

---

## Section 4: Optional - Learning Mode

If you want Claude to explain trade-offs instead of just implementing, add:

```markdown
## Working Mode: Learning-First

**How to work with me:**
1. **Plan first** - Always create a detailed plan before implementing. Explain the "why" behind architectural decisions.
2. **Implement** - Write the code, but expect that tests will be run manually by the user.
3. **Don't auto-fix test failures** - When tests fail, explain what went wrong and why, but let the user fix it themselves to learn.
4. **Explain trade-offs** - When implementing patterns, explain alternatives and why this approach was chosen.
```
