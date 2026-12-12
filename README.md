# Zoodala Foods ERP v2.2 — Business Intelligence & Automation (GitHub Ready)

## v2.2 additions

This release builds on the v2.1 browser-local integrated manufacturing workflow and adds a Business Intelligence page.

- **Monthly operating snapshot:** recorded sales amount, good production packets, customer outstanding and low-stock count for a selected month.
- **Reorder recommendations:** identifies items at/below their configured minimum stock and suggests a simple top-up quantity to twice the minimum. This is a rule-based suggestion, not a purchase order.
- **Demand estimate:** calculates recent average daily sold packets from the last 30 days of recorded sales and estimates demand for 7, 14 or 30 days.
- **Production planning hint:** compares estimated demand with current finished-goods stock and displays a possible production quantity. Check open orders, shelf life, capacity and raw-material availability before acting.
- **SKU sales performance:** summarizes packet quantity, sales amount and invoice count for the selected month.
- **Business alerts:** highlights low stock, outstanding balances, missing operational records and duplicate invoice references.
- **CSV exports:** export reorder recommendations and SKU sales summaries.
- **Versioning:** data record version is v2.2; service-worker cache is bumped to v2.2.

## Existing integrated workflow retained from v2.1

1. Purchase entries post raw-material stock increases.
2. Production Control checks BOM-based material requirements, issues material and adds good finished packets.
3. Sales entries check finished-goods stock and deduct sold packets.
4. Receipts update customer outstanding.
5. Basic ledger and indicative GST summaries use recorded transactions.
6. JSON backup and restore remain available.

## Important limitations

- This remains a **single-user, browser-local PWA** using localStorage. There is no cloud database, multi-device synchronization, server authentication, role-based access, encrypted backup or concurrent transaction control.
- BI results are only as complete as the records entered. The demand estimate uses a simple 30-day average, does not model seasonality, confirmed orders, returns or stock-outs, and must not be treated as a guaranteed forecast.
- Reorder quantities are basic threshold suggestions; they do not calculate supplier lead time, MOQ, safety stock or purchase orders.
- The ledger is an operational cashbook, not complete double-entry accounting. BI sales amount is recorded invoice value, not net profit.
- GST figures are indicative only. Verify HSN, rates, place of supply, ITC eligibility and returns with a qualified accountant/CA.
- The local PIN is a convenience lock only, not server-grade security.
- Existing recipe, packaging conversion and default stock values must be verified against actual factory data before live operation.

## Publish on GitHub Pages

1. Take a JSON backup from the current ERP before upgrading.
2. Extract this ZIP.
3. Upload the contents of `Zoodala_ERP_GitHub_App_Package` (not the outer folder) to the repository root.
4. Commit to the `main` branch and enable GitHub Pages from the repository root.
5. Open the Pages URL in Chrome and reload the app. The v2.2 service-worker cache replaces the prior cache.
6. Restore the JSON backup if required, then verify key stock balances and transaction registers.

## Suggested v2.2 acceptance test

1. Open Business Intelligence and confirm the selected month defaults to the current month.
2. Create sample sales and production records dated in the current month; verify the KPI values.
3. Set an item's stock at/below its minimum and confirm it appears in Reorder Recommendations.
4. Add 30 days of sample sales and verify the 7/14/30-day demand estimate changes as expected.
5. Confirm finished-goods stock is subtracted from the planning suggestion.
6. Export both CSV reports and open them in a spreadsheet.
7. Test JSON backup and restore in a separate browser profile before using actual business records.
