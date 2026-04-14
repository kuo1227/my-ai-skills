---
name: robust-webapp-dev
description: Guidelines for web application development to prevent regressions, avoid repeating bugs, and prioritize mobile-first user experience.
---

# Robust Web App Development Skill

This skill defines the standard development process for web applications in this workspace. Follow these guidelines to ensure maintainability, avoid regressions, and deliver top-tier user experiences.

## 1. Mobile-First & User Experience (UX) Priority
* **Mobile-First Design Strategy:** Always design and test UI components for mobile screens first. Only after the mobile experience is perfect should you scale up to tablet and desktop layouts using responsive design (e.g., CSS media queries, Tailwind's `md:`, `lg:` prefixes).
* **Touch-Friendly Interfaces:** Ensure all interactive elements (buttons, links, form fields) have adequate tap targets (minimum 44x44 pixels) and sufficient spacing to prevent accidental taps.
* **Performance Optimization:** Optimize assets and minimize heavy client-side processing to ensure fast loading and smooth interactions on mobile networks and devices.
* **Accessibility (A11y):** Implement semantic HTML, proper ARIA labels, and ensure adequate color contrast.

## 2. Preventing Regressions (避免越改越壞)
* **Small, Incremental Changes:** Do not attempt massive, sweeping changes without breaking them down into smaller, testable units.
* **State Management Guardrails:** When modifying state logic, explicitly audit how the change impacts other connected components. Always preserve existing functionality that is unrelated to the current task.
* **Component Isolation:** Ensure UI components are decoupled. Changing the style or logic of one component should not inadvertently break another.
* **Verification Checks:** If modifying core features (like authentication, booking flows, etc.), perform systematic verification of the entire flow before declaring the task complete.

## 3. Breaking the Cycle of Repeated Bugs (避免重複產生bugs)
* **Root Cause Analysis (RCA):** When fixing a bug, do not just patch the symptom. Analyze *why* the bug occurred and fix the underlying logic, data structure, or architectural flaw.
* **Defensive Programming:** Anticipate edge cases, undefined states, null values, and unexpected user inputs. Add type-checking, fallback values, and robust error handling layers.
* **Document the "Why":** Add concise comments explaining *why* a particular fix was implemented if the logic is non-obvious to prevent future revisions from accidentally reverting the fix.

## 4. Development Workflow Execution
1. **Analyze:** Carefully review the requested changes against existing PRDs, context, or known constraints.
2. **Plan (Impact Radius):** Identify all files and systems that will be affected by your change. Ask for clarification if dependencies are unclear.
3. **Execute:** Write clean, modular, and well-documented code prioritizing mobile-first layout.
4. **Validate:** Perform a cross-check of your changes. Ensure mobile layout is intact, state is robust, and no console errors/regressions are introduced.

## When to use
Apply this skill implicitly for all web application development requests (UI building, bug fixing, feature additions) in this space, especially for critical SaaS applications or customer-facing tools.
