# 160+ Free Working Excel Templates (.XLSX) & Formula Guides for India (Zero Sign-Up)

A free, open-resource directory of **160+ ready-to-use Excel templates (`.xlsx`) with working formulas** and Indian compliance calculation guides — curated by **[ihatepaid.com](https://ihatepaid.com)**. Zero email walls, zero watermarks, zero paid upgrades.

> **Browse All Templates:** **[160+ Free Excel Templates Hub](https://ihatepaid.com/sheets.html)** · **[Free Online Excel Editor](https://ihatepaid.com/online-excel-editor/)** · **[Excel Formulas Cheat Sheet](https://ihatepaid.com/guides/free-online-excel-formulas-cheat-sheet/)**

---

## 1. Indian GST Formulas (CGST / SGST / IGST)

Use these standard formulas in Indian GST invoices (`Taxable Value = Qty * Rate - Discount`):

| Tax Type | Supply Condition | Excel Formula | Notes |
|---|---|---|---|
| **CGST** | Intra-state (`Seller State = Buyer State`) | `=IF(StateCode=SellerState, TaxableValue*(GSTRate/2), 0)` | Half of total GST rate (e.g., 9% on 18% slab) |
| **SGST / UTGST** | Intra-state (`Seller State = Buyer State`) | `=IF(StateCode=SellerState, TaxableValue*(GSTRate/2), 0)` | Matches CGST for intra-state billing |
| **IGST** | Inter-state (`Seller State <> Buyer State`) | `=IF(StateCode<>SellerState, TaxableValue*GSTRate, 0)` | Full GST slab (5%, 12%, 18%, 28%) |
| **Line Total** | All GST Invoices | `=ROUND(TaxableValue + CGST + SGST + IGST, 2)` | Rounds to nearest paisa |
| **Reverse GST (Inclusive -> Base)** | Price includes GST | `=InclusivePrice / (1 + GSTRate)` | Extracts pre-tax taxable value |

- Ready-to-use download: **[Free GST Invoice Excel Template (India)](https://ihatepaid.com/gst-invoice-excel-template/)**

---

## 2. Indian HR Payroll, EPF & ESIC Formulas

| Component | Rule / Cap | Excel Formula | Notes |
|---|---|---|---|
| **Prorated Earned Basic** | Paid Days out of Month Days | `=ROUND((BasicSalary / TotalDays) * PaidDays, 0)` | Handles LOP / attendance adjustments |
| **Employee EPF (12%)** | 12% on Basic+DA (statutory ₹15,000 cap optional) | `=ROUND(MIN(BasicPlusDA, 15000) * 0.12, 0)` | Use `=ROUND(BasicPlusDA*0.12, 0)` if uncapped |
| **Employer EPF + EPS** | 8.33% EPS (max ₹1,250) + 3.67% EPF | `=ROUND(MIN(BasicPlusDA,15000)*0.0833, 0)` (EPS) | Remainder of 12% goes to EPF A/c 1 |
| **Employee ESIC (0.75%)** | Applicable if Gross Wages <= ₹21,000/mo | `=IF(GrossWages<=21000, CEILING(GrossWages*0.0075, 1), 0)` | Rounded up to next rupee |
| **Employer ESIC (3.25%)** | Applicable if Gross Wages <= ₹21,000/mo | `=IF(GrossWages<=21000, CEILING(GrossWages*0.0325, 1), 0)` | Statutory employer contribution |
| **Net Take-Home Pay** | Gross - Deductions | `=GrossEarned - (EPF + ESIC + PT + TDS)` | Clean payslip summary |

- Ready-to-use download: **[Free HR & Payroll Excel Templates](https://ihatepaid.com/sheets/hr/)**

---

## 3. Inventory & Stock Reorder Formulas

| Metric | Excel Formula | Purpose |
|---|---|---|
| **Closing Stock** | `=OpeningStock + Purchases - Sales` | Daily / monthly stock ledger |
| **Reorder Point (ROP)** | `=(AvgDailyUsage * LeadTimeDays) + SafetyStock` | Triggers purchase order before stockout |
| **Reorder Status Flag** | `=IF(ClosingStock<=ReorderPoint, "REORDER NOW", "OK")` | Instant conditional alert in stock sheets |
| **Inventory Turnover** | `=COGS / AVERAGE(OpeningInventory, ClosingInventory)` | Measures stock movement speed |
| **FIFO Stock Valuation** | `=SUMPRODUCT(RemainingBatchQty, BatchUnitCost)` | Tracks batch-wise inventory cost |

- Ready-to-use download: **[Free Inventory & Stock Excel Sheets](https://ihatepaid.com/sheets/inventory/)**

---

## 4. Complete Free Excel Template Categories (.XLSX)

- **[All 160+ Free Excel Templates Hub](https://ihatepaid.com/sheets.html)**
- **[GST Invoice Excel Template (India)](https://ihatepaid.com/gst-invoice-excel-template/)**
- **[Finance & Accounting Excel Sheets](https://ihatepaid.com/sheets/finance/)** (Ledger, P&L, Balance Sheet, Cash Flow, Expense Tracker)
- **[HR & Payroll Excel Sheets](https://ihatepaid.com/sheets/hr/)** (Salary Register, Attendance, Payslip, Leave Tracker)
- **[Inventory & Stock Excel Sheets](https://ihatepaid.com/sheets/inventory/)** (Stock Register, Purchase Order, Godown Tracker)
- **[Retail & POS Excel Sheets](https://ihatepaid.com/sheets/retail/)** (Kirana Billing, Daily Sales, Margin Calculator)
- **[Construction & BOQ Excel Sheets](https://ihatepaid.com/sheets/construction/)** (BOQ, Contractor Billing, Material Estimator)
- **[Hospital & Clinic Excel Sheets](https://ihatepaid.com/sheets/hospital/)** (OPD Register, Pharmacy Stock, Billing)
- **[Fleet & Transport Excel Sheets](https://ihatepaid.com/sheets/fleet/)** (Trip Log, Diesel Mileage, Freight Lorry Ledger)
- **[Trading & Business Excel Sheets](https://ihatepaid.com/sheets/trading/)** (Quotation, Proforma Invoice, Vendor Comparison)

## 5. Browser-Local Spreadsheet & PDF-to-Excel Converters

- **[Convert PDF Tables to Editable Excel (.XLSX)](https://ihatepaid.com/pdf-to-excel/)**
- **[Bank Statement PDF to Excel Converter](https://ihatepaid.com/bank-statement-to-excel/)**
- **[Free Online Excel Editor (Open & Edit .XLSX in Browser)](https://ihatepaid.com/online-excel-editor/)**
- **[Free Online Excel Formulas Cheat Sheet](https://ihatepaid.com/guides/free-online-excel-formulas-cheat-sheet/)**

---
Maintained by [Amandeep Singh](https://ihatepaid.com/about.html) — **[ihatepaid.com](https://ihatepaid.com)**
