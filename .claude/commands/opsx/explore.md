---
name: "OPSX: Explore"
description: Enter explore mode - think through ideas before building
category: Workflow
tags: [workflow, exploration]
---

**Purpose**: Think before building. Explore ideas, analyze feasibility, identify risks -- without committing to implementation.

**Input**: Topic or question to explore.

**Steps**

1. **If no input, ask**: "What do you want to explore or think through?"

2. **Deep exploration**:
   - Break down the idea into components
   - Identify hidden assumptions and blind spots
   - Map relevant codebase areas
   - Find existing patterns and code that relates
   - Evaluate feasibility and complexity
   - Surface risks and unknowns

3. **Output structured analysis**:

   Save to `openspec/changes/strategy/{topic}.md`:

   ---
   # Exploration: {topic}

   ## Summary
   {2-3 sentences}

   ## Components
   {breakdown of the idea}

   ## Codebase Context
   {relevant modules, patterns, files}

   ## Feasibility
   {what's easy, what's hard, what's unknown}

   ## Risks
   {technical risks, assumptions to validate}

   ## Recommendations
   {next steps -- build, explore more, or abandon}
   ---

4. **Present findings** and ask if user wants to proceed to building.

**Guardrails**
- This is exploratory -- NO code changes, NO pipeline state changes
- Be honest about uncertainties
- Focus on the project's actual codebase, not generic advice
