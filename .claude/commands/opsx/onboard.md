---
name: "OPSX: Onboard"
description: Guided onboarding - walk through a complete OpenSpec workflow cycle
category: Workflow
tags: [workflow, tutorial]
---

**Purpose**: Walk a new user through the complete OpenSpec workflow with a real (small) example.

**Steps**

1. **Welcome**:
   "Let's walk through a complete workflow cycle. I'll guide you step by step."

2. **Pick a small change**:
   AskUserQuestion: "Describe a small improvement you'd like to make (e.g., add a field, fix a label, add validation)."

3. **Walk through each phase**:

   ### Phase 1: Create artifacts
   - Run `/opsx:ff` with their description
   - Explain what each artifact is and why it matters

   ### Phase 2: Review artifacts
   - Show the generated proposal, design, specs, tasks
   - Explain the structure

   ### Phase 3: Implement
   - Run `/opsx:apply` for one task
   - Explain the task loop

   ### Phase 4: Verify
   - Run `/opsx:verify`
   - Explain the verification dimensions

   ### Phase 5: Archive
   - Run `/opsx:archive`
   - Explain the archive process

4. **Summary**:
   "You've completed a full cycle. Here's what we did and how each part connects."

**Guardrails**
- Go slow -- explain each step before executing
- Let user ask questions between phases
- Use their actual codebase, not a hypothetical example
