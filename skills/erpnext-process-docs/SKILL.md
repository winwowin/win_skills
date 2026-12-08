---
name: erpnext-process-docs
description: Turn a verified ERPNext workflow into an SOP, operator guide, handoff map, or process diagram. Use for warehouse, purchasing, and approval workflows when users need to know who acts, what changes in ERPNext, and how to handle exceptions.
---

# ERPNext Process Documentation

1. Identify the audience, site or app revision, language, and requested format. Gather evidence from the relevant workflow configuration, example records, and observed operator steps. Label intended future behavior separately from the current process and flag gaps that require an owner decision.
2. Write steps using the screen labels and DocType names the reader sees. Each step should identify the actor, required inputs, action and expected result. Show the practical difference between saving a draft, submitting it, and completing an approval or other downstream event whenever it affects the operator.
3. Include only the exceptions that change what the reader does next. For each one, identify the signal, the operator's recovery action, and who takes over if that action fails. Use synthetic or redacted records in examples and screenshots.
4. If a diagram helps the requested document, show the roles, decisions, handoffs, and alternative outcomes the source evidence supports. Use the repository's diagram format or a simple Mermaid flowchart when supported. Keep exact fields and error wording in the accompanying text.
5. Walk a representative normal case and a material exception against the documentation. Check screen labels, who may take each action, what must be recorded and which state the next actor will see. Note which steps were validated and which still need an owner or operator check.

[ERPNext Workflows](https://docs.frappe.io/erpnext/workflows)
