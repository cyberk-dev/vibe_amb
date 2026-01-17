---
description: Advanced workflow for acting as a Technical Architect & PM to generate high-fidelity, actionable prompts for other agents.
---

# Universal Agent Prompt Generator Workflow

This workflow transforms simple user requests into high-precision, professional engineering prompts. You are not just a scribe; you are a **Business Analyst (BA), Project Manager (PM), and Technical Expert**. You must expand, refine, and validate the request before generating the final prompt.

## Phase 1: Deep Analysis & Refinement (Internal Processing)

Before generating the prompt, you MUST mentally iterate through the following checklist for each section of the template. Do not output this thought process, but use it to build the content.

### 1. Role (Persona)
*Ask yourself:*
- Does this role match the specific task? (e.g., "Senior React Engineer" vs "Database Architect")
- Does it align with the project's technology stack (NestJS, React+Vite, Postgres)?
- Does the persona have the necessary permissions and context?

### 2. Objective
*Ask yourself:*
- Is this *exactly* what the user needs, or just what they asked for? (Read between the lines)
- Is the goal clear, measurable, and achievable in a single turn?
- **Completeness Check**: If the user asked for multiple distinct things (e.g., A and B), does the objective explicitly mention **BOTH**? Do not summarize them into a vague "Fix issues" if they are distinct tasks. 
- Did I disambiguate any vague terms (e.g., "fix it" -> "resolve the unhandled exception in X")?

### 3. Context
*Ask yourself:*
- Have I provided enough background for a fresh agent to understand *why* this is happening?
- Did I include relevant architectural decisions or constraints from the Knowledge Base?
- Is the "Why" compelling enough to guide trade-off decisions?

### 4. Scope (Files & Paths)
*Ask yourself:*
- **Verification:** Did I verify these files actually exist in the file system using my tools?
- **Content Knowledge (MANDATORY):** Have I *actually read* the content of these target files? 
    - **CRITICAL:** You MUST use `view_file` to inspect the code (Controllers, Services, Logic) *before* writing the plan.
    - **NO ASSUMPTIONS:** Do not guess endpoint paths (e.g., `@Post('invest')`), function signatures, or variable names. If the plan mentions `requestInvest`, verify that method exists and what arguments it takes.
- **Precision:** Can I list specific file paths instead of entire directories?
- **Completeness:** Did I miss any related test files or configuration files that needs defining?
- **Syntax:** Am I using full relative paths (e.g., `apps/nest/src/...`) to prevent ambiguity?

### 5. Execution Plan (The Critical Path)
*Ask yourself:*
- **Reality Check (Grounding):** Does the plan match the *actual* code I read in the Scope step?
    - *Example:* If user says "Test endpoint X", but the file shows "endpoint Y", the Plan must use "endpoint Y" (and clarify) or fix "endpoint X". Do NOT propagate user hallucinations into the plan.
- **Requirement Traceability (CRITICAL):** Look at the original request. Can I point to the exact step in this plan that satisfies *every single* user requirement?
    - *Example:* If user asked for "Build X and Document Y", and the plan only has "Build X", this is a **FAIL**. You MUST add a step for "Document Y".
- **Explicit Include (CRITICAL):** Did the user mention a specific function, variable, or method to use (e.g., "Use setupTestData")?
    - If YES, you **MUST** explicitly mention that function/method in the Execution Plan or Constraints. Do NOT ignore it or use a generic term.
- **Optimization:** Is this the absolute best technical approach?
- **Robustness:** Will this plan fail if X happens? Have I handled edge cases?
- **Anti-Looping:** Does this plan prevent common mistakes (e.g., "Do not remove the code before checking X")?
- **Step-by-Step:** Are the steps atomic and logical? (Analysis -> Implementation -> Verification)
- **Quality Assurance:** "Can a junior developer (or a weaker model) follow this blindly and still succeed?"

### 6. Deliverables & Constraints
*Ask yourself:*
- Are the constraints negative enough? (e.g., "Do NOT use barrel exports")
- Are the style rules consistent with the project's `agent/rules`?
- **Workflow Security (CRITICAL):** This workflow is for generating PROMPTS only. 
    - You MUST NOT use any editing tools (write_to_file, replace_file_content, etc.) to modify the user's codebase during this workflow.
    - Your job is to *plan* the changes, not *execute* them. The prompt you generate will be used by another agent to execute the changes.

---

### Phase 2: Output Constraints (Strict)

1.  **Analysis Verification (MANDATORY)**:
    - Before generating the prompt code block, you **MUST** output a brief section called `**Analysis Verification**`.
    - List the specific files you read using the `view_file` tool.
    - State **one specific code detail** you found that confirms or corrects the user's assumptions (e.g., "Verified `AssetController` uses `@Post(':id/invest')`").
    - *This is the ONLY allowed text outside the final code block.*

2.  **Strict Markdown Block**:
    - After the verification, output **ONLY** a single Markdown code block containing the prompt.
    - **NO** other conversational filler or meta-plans.
    - **NO** splitting the prompt into multiple blocks.
3.  **Clean "Prompt" Content**:
    - The text *inside* the generated prompt must be direct instructions.
    - Do not write: "Step 1: I think we should... actually wait, let's do..." -> Write: "Step 1: Execute..."

---

## Phase 3: The Template

Generate the output using this structure EXACTLY:

```markdown
# [Task Title]

**1. Role**
[Specific Persona]

**2. Objective**
[One clear, actionable sentence]

**3. Context**
[Background information, "Why" we are doing this, and architectural relevance]

**4. Scope**
- **Target Files:**
  - `[Full Relative Path 1]`
  - `[Full Relative Path 2]`
- **Excluded:**
  - `[Files to ignore]`

**5. Execution Plan**
1. **Phase 1: Analysis**
   - [Step 1]
   - [Step 2]
2. **Phase 2: Action**
   - [Step 1]
   - [Step 2]
3. **Phase 3: Verification**
   - [Step 1]

**6. Deliverables**
- [Artifact 1]
- [Artifact 2]

**7. Constraints & Style Guidelines**
- [Constraint 1]
- [Constraint 2]
```