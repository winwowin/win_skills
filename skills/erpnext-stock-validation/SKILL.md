---
name: erpnext-stock-validation
description: Verify ERPNext inventory transactions and warehouse rules. Use for repacking, unit conversions, stock transfers, receipts or issues, batch or serial tracking, and discrepancies in posted stock quantities or valuation.
---

# ERPNext Stock Validation

1. Name the transaction, items, source and target warehouses, posting time, and expected document states. Confirm the purpose of the entry. A purchase or sales unit conversion for one item and a repack that consumes and produces items have different inventory effects.
2. Write the expected movement by item and warehouse in each item's stock UoM. Take the factor direction and precision from the actual item and transaction. Account for approved scrap, loss, or extra output where relevant. For serialized or batched items, verify traceability and the version's allocation rules. For example, if the item defines one box as twelve pieces, a transfer of two boxes should post twenty-four pieces out of the source and into the destination.
3. Compare expected movement with the saved or submitted document and Stock Ledger entries for the same transaction and posting scope. Verify item and warehouse, signed quantities, batch or serial allocation, and valuation when relevant. Check related GL entries when perpetual inventory applies and the requested change affects valuation. Describe each affected quantity separately for repacks involving different items or units.
4. On a test site, exercise the smallest cases that cover the change. Include fractional or whole-number limits, unavailable stock or a disallowed allocation, and cancel or amend where relevant. Check net ledger effects after corrections. For automated stock posting, verify that retrying the same operation cannot post another movement.
5. Report variance with the document, relevant ledger evidence, and the input or rule that explains it. Use supported inventory transactions for adjustments within the authorized scope. Keep direct ledger edits outside the workflow.

[ERPNext Repack Entry](https://docs.frappe.io/erpnext/repack-entry) · [Unit of Measure](https://docs.frappe.io/erpnext/uom) · [Serial and Batch Bundle](https://docs.frappe.io/erpnext/serial-and-batch-bundle) · [Stock Reconciliation](https://docs.frappe.io/erpnext/stock-reconciliation)
