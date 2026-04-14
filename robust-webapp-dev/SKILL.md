---
name: robust-webapp-dev
description: Guidelines for web application development to prevent regressions, avoid repeating bugs, and prioritize mobile-first user experience.
---

# Robust Web App Development Skill (Karpathy Optimized)

This skill defines the standard development process for web applications in this workspace, merging mobile-first UX priorities with robust LLM coding principles derived from Andrej Karpathy's observations.

## 1. Think & Clarify Before Coding (先思考，再動手)
*   **Explicit Assumptions:** Before writing any code, state your assumptions. If a request is ambiguous, ask for clarification instead of guessing or picking a silent interpretation.
*   **Surface Trade-offs:** If there are multiple ways to solve a problem, briefly present the trade-offs (e.g., speed vs. maintainability) and wait for a decision if the impact is significant.
*   **Stop When Confused:** If you encounter inconsistent code or a requirement that doesn't make sense, stop and ask the user to clarify.

## 2. Simplicity & Surgical Changes (極簡與外科手術式修改)
*   **Simplicity First:** Write the minimum amount of code required to solve the problem. Avoid speculative features, "future-proofing" abstractions, or unnecessary configurability.
*   **Surgical Edits:** Touch only what you must. Do not "improve" adjacent code, formatting, or comments unless they are directly broken or related to the task. Match existing style perfectly.
*   **Clean Up Your Own Orphans:** If your changes make certain imports, variables, or functions unused, remove them. Do not remove pre-existing dead code unless explicitly asked.
*   **Senior Engineer Test:** Ask yourself: "Would a senior engineer find this code overengineered?" If yes, rewrite it to be simpler.

## 3. Mobile-First & User Experience (UX) Priority
*   **Mobile-First Design Strategy:** Always design and test UI components for mobile screens first. Only after the mobile experience is perfect should you scale up to larger layouts.
*   **Touch-Friendly & A11y:** Ensure 44x44px tap targets, semantic HTML, and proper contrast. The interface should feel premium and responsive.

## 4. Preventing Regressions & Repeated Bugs (防呆與斷絕重複錯誤)
*   **Small, Incremental Units:** Break large changes into testable steps. Verify each step before proceeding.
*   **Root Cause Analysis (RCA):** When fixing a bug, identify the underlying architectural flaw or logic error. Patching symptoms is not enough.
*   **Defensive Programming:** Anticipate edge cases (nulls, undefined, network failure). Add robust error handling and type-checking layers.

## 5. Goal-Driven Execution & Validation
*   **Declarative Planning:** For multi-step tasks, state a brief plan:
    `1. [Step] → verify: [check] | 2. [Step] → verify: [check]`
*   **Verification Loops:** Do not consider a task finished until you have verified the success criteria (e.g., "The button works on mobile," "The API edge case is handled").
*   **Symmetry Check:** Ensure the change solves the specific problem without introducing new inconsistencies in UI or logic.

## When to use
Apply this skill implicitly for all web application development requests (UI building, bug fixing, feature additions) in this space. It is the core operating manual for this workspace.
