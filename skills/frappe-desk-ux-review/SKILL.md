---
name: frappe-desk-ux-review
description: Review or improve the usability and accessibility of existing Frappe Desk forms, lists, and reports. Use for operator workflows, Thai field labels, keyboard navigation, validation messages, dense tables, or confusing document states.
---

# Frappe Desk UX Review

1. Pick the operator role and one representative task, such as entering a stock transfer or reviewing a pending approval. Observe the workflow in the installed Desk version with realistic data and the relevant language. Identify where the operator makes a decision, repeats work, or needs feedback.
2. Walk the task using keyboard input and the normal pointing device. Check label and help text clarity, tab order, focus in dialogs, validation and error recovery, empty and loading states, and whether row actions can be understood in context. Verify that status is conveyed in text as well as color and that Thai text and units remain readable in dense tables.
3. Prefer existing Desk components and conventions for field controls, dialogs, status, and list filters. Keep validation and permissions enforced on the server. Keep the UI status aligned with the actual document state or queued job outcome.
4. For an audit, report each problem with the role, screen, observed evidence, effect on the task, and a suggested change. When implementation is requested, test the same route again with the relevant roles and state transitions. Distinguish manual usability observations from automated accessibility checks and report coverage accurately.

[Frappe Form Scripts](https://docs.frappe.io/framework/user/en/api/form) · [WCAG Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
