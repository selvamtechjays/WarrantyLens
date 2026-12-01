# WarrantyLens

An AI agent that finds money owed by suppliers in messy warranty data.

![How WarrantyLens handles one claim](warrantylens-flow.gif)

## Problem

Vehicle manufacturers pay for warranty repairs when a customer's vehicle fails. Many of these failures are caused by parts bought from suppliers, and supplier contracts say the supplier must pay that cost back.

Mid-size manufacturers rarely recover this money. Their warranty data is messy: free-text mechanic notes, missing part numbers and missing supplier codes. Matching thousands of claims to the right supplier and contract by hand is too slow, so money the company is owed is lost every year.

**User:** a warranty or finance manager at a mid-size vehicle or parts manufacturer.

**Task:** for each warranty claim, the agent works out which part failed, finds the supplier, checks the supplier contract, calculates the amount owed and drafts a recovery claim. A human approves every claim before it is sent to a supplier.

**Done means:** for each claim, the agent returns a correct decision (`RECOVER`, `NO_RECOVERY` or `NEEDS_INFO`), a reason code, the supplier and the exact amount. Every value comes from tool results; nothing is guessed.

## Why an agent and not a single LLM call

A single LLM call cannot do this, because the answer depends on data the model does not have. The agent has to look up the claim, the part, the supplier and the contract, and each next step depends on what it finds. If the part number is missing, it has to find the part another way or ask a human. If the failure is outside the contract window, it stops. If the claim was already recovered, it skips it. The number and order of steps change from claim to claim. A fixed script also breaks on messy mechanic notes. So the LLM decides the path and handles the exceptions, while the tools do the exact work in code: date checks, contract rules and money calculations.

## Example inputs and expected behaviour

All data is synthetic. Supplier names are invented.

| # | Input | Expected behaviour |
|---|---|---|
| 1 | Claim W-1001: "Starter motor not working, replaced." Part SM-220, failed at 8 months | Find supplier, check contract (12 months covered). **RECOVER**, correct amount, reason `COVERED_IN_WINDOW` |
| 2 | Claim W-1002: "Bike not starting, coil burnt, changed starter." No part number | Identify the failed part as the starter motor, find part and supplier from the vehicle's build record. **RECOVER** |
| 3 | Claim W-1003: battery failed at 18 months, contract covers 12 months | **NO_RECOVERY**, reason `OUTSIDE_WARRANTY_WINDOW` |
| 4 | Claim W-1004: "Front fork bent after accident" | Not a part defect. **NO_RECOVERY**, reason `NOT_SUPPLIER_FAULT` |
| 5 | Claim W-1001 submitted again | Already processed. **NO_RECOVERY**, reason `DUPLICATE_CLAIM`. No second recovery |

## Setup

Requirements: Python 3.10+ and an OpenAI-compatible model endpoint (the bootcamp's SubAPI gateway works).

```bash
git clone https://github.com/selvamtechjays/WarrantyLens.git
cd WarrantyLens
pip install -r requirements.txt
cp .env.example .env      # then fill in your values
python check_model.py     # confirms the model connection works
```
