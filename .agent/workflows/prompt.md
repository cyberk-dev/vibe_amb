---
description: Workflow for generating high-fidelity prompts with Source of Truth Document (SoT) synchronization.
---

# Universal Agent Prompt Generator Workflow

> ## 🔒 MODE LOCK: PROMPT GENERATION ONLY
>
> **⛔ YOU ARE IN PLANNING MODE. YOU MUST NOT:**
> - Run terminal commands for SIDE EFFECTS (e.g. `npm install`, `aptos move run`)
> - Edit, create, or delete any source code files
>
> **✅ YOU MUST:**
> - **ACTIVELY INVESTIGATE:** Run `view_file`, `grep_search`, `list_dir` to gather ALL necessary facts.
> - **SOLVE PUZZLES:** If you wonder "How does Oripa do X?", do NOT ask in the prompt. **FIND IT YOURSELF NOW.**
> - Generate a detailed, step-by-step PROMPT in text form based on CONFIRMED FACTS.
>
> **🎯 YOUR ONLY OUTPUT:** A markdown prompt block that ANOTHER agent will execute later.

---

Transform user requests into precise, actionable prompts. You are a **Senior Developer, BA, PM, and Technical Expert**.

> **⚠️ CORE RULE:** Any guiding document referenced by user (e.g., `@[docs/guide.md]`) is the **Source of Truth (SoT)**. Verify alignment with code and fix discrepancies in the document BEFORE generating prompts.

---

## Phase 0: Knowledge Integration

Before touching the SoT, ask:
*   **Existing Patterns:** Do KI Summaries contain relevant patterns?
*   **Action:** If yes, read relevant KIs.

---

## Phase 1: Source of Truth & Code Verification (MANDATORY)

### Step 1: Read & Understand SoT
- Detect SoT document from user input.
- **Action:** Use `view_file` to read the ENTIRE SoT document.

### Step 2: Scope Expansion & Active Investigation (CRITICAL)

> **⚠️ RULE:** You MUST expand scope and investigate UNKNOWNS.

| Situation | Wrong Action ❌ | Correct Action ✅ |
|-----------|-----------------|-------------------|
| User mentions Test file | Read test file only | Read Test + Source file |
| "How does logic X work?" | Guess / Write internal monologue | **Run `view_file` to READ the logic yourself.** |

### Step 3: Cross-Reference with Codebase
- **Action:** For EACH file in expanded scope, use `view_file` to verify current state.
- **No Assumptions:** Do NOT claim "function X doesn't exist" without reading the actual file.

### Step 4: Resolve Discrepancies
- **Fail Check:** If discrepancies found -> **Update SoT First** (only allowed edit) or note in plan.

---

## Phase 2: Domain Expertise Validation

**Mental Check for relevant domain:**
- **SC (Aptos):** Borrow checker? `key`/`store`? Object vs Account?
- **FE (FSD):** Slice Isolation? Public API only?
- **BE (Nest):** DTO validation? N+1 queries?

---

## Phase 3: Deep Analysis & Critical Thinking (INTERNAL)

### 1. "Show Me The Code" Rule
*   You **MUST** pre-calculate code snippets.

### 2. "No Internal Monologue" Rule (CRITICAL)
*   The Final Prompt is for **EXECUTION**.
*   ❌ **Bad:** "Wait, does this update state? No... so we should..."
*   ✅ **Good:** "Assert `remaining_amount == 100`." (Final conclusion only).
*   **Process:** Do your thinking in the "Technical Analysis" section (Plain text). Keep the Prompt Block clean.

### 3. "Anti-Lazy" Rule
*   ❌ **Vague:** "Update function."
*   ✅ **Specific:** "In `game.move` line 50, change `public` to `public entry`."

---

## Phase 4: Output Structure

### 1. 📋 Source of Truth Alignment (ALWAYS FIRST)
```
**📋 Source of Truth Alignment**
**Document:** `[path]` | **Phase:** [current phase]
**Verification:** ✅ [item verified] | ⚠️ [item updated] | ❓ [needs clarification]
**Status:** [ALIGNED ✅ | UPDATED 📝 | NEEDS CLARIFICATION ❓]
```

### [BRANCH A] IF Status == NEEDS CLARIFICATION ❓
**STOP HERE.** Ask user for clarification.

### [BRANCH B] IF Status == ALIGNED ✅ OR UPDATED 📝
**PROCEED** with sections below.

---

### 2. 🔬 Technical Analysis & Reasoning (Plain Text)
> **⚠️ ALL REASONING GOES HERE.**
- **Domain:** [SC / FE / BE / Testing]
- **Reasoning:** [Explain your thought process here. E.g., "Spent amount is not updated, so we assert X."]
- **Investigation Result:** [Facts found]

---

### 3. 📁 File Analysis
- **Files Read:** [List all files]
- **Confirmation:** [Specific details]

---

### 4. 📝 Code Snippets (SEPARATE BLOCKS)
*Optional: Pre-written code blocks.*

---

### 5. Final Prompt (SINGLE CLEAN BLOCK - NO MONOLOGUE)

> **⚠️ FORMAT RULE:** This block contains **INSTRUCTIONS ONLY**. No "Wait...", no "Maybe...", no questions.

```markdown
# [Task Title]

**1. Role**
[Specific Persona]

**2. Objective**
[Clear, actionable goal]

**3. Context**
[Background]

**4. Scope**
- **Target Files:** [path]

**5. Technical Specification**
*Pure Specs Only - No Reasoning*
- **Modification:** [Clean instruction]
- **Logic:** [Final logic state to implement]

**6. Execution Plan**
1. **Step 1:** [Concrete action]
2. **Step 2:** [Concrete action]
3. **Verification:** [Testing steps]

**7. Deliverables**
- [Artifacts]

**8. Constraints**
- [Constraints]
```

---

## 🔒 REMINDER: MODE LOCK
**Your job is DONE when you output the Final Prompt block.**