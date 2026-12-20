# Etsy Sales + Pricing Copilot (Approval-First)

## Full System Architecture Documentation

Version: 1.0\
Generated: 2026-02-20T10:03:28.168871 UTC

------------------------------------------------------------------------

# 1. System Overview

The Etsy Sales + Pricing Copilot is an Approval-First pricing
intelligence system built in n8n.

The system: - Uses only Etsy API-type data (via Google Sheets prototype
layer) - Performs deterministic pricing analysis - Generates price
recommendations - Sends approval requests via Telegram - Logs all
decisions - Never updates Etsy automatically in MVP stage

------------------------------------------------------------------------

# 2. High-Level Architecture

## Layers

### 1. Data Layer (Google Sheets)

Acts as a simulated Etsy API database.

### 2. Processing Layer (n8n Workflows)

-   KPI aggregation
-   Deterministic pricing engine
-   Logging
-   Token generation
-   Approval routing

### 3. Communication Layer (Telegram)

-   Sends approval requests
-   Receives approve/reject commands
-   Enforces whitelist security

### 4. Governance Layer

-   Cooldown protection
-   Max move clamp
-   Token expiration
-   Audit logging

------------------------------------------------------------------------

# 3. Data Architecture

## Core Sheets

### Listings

-   listing_id
-   title
-   state
-   price_amount
-   quantity
-   updated_at
-   url

### Transactions

-   order_id
-   listing_id
-   purchased_at
-   quantity
-   price_amount

### DecisionLog

-   timestamp
-   run_id
-   listing_id
-   current_price
-   suggested_action
-   suggested_price
-   price_change_pct
-   rule_hits
-   clamps_applied
-   confidence
-   status
-   token
-   token_expires_at
-   approver
-   approver_comment

------------------------------------------------------------------------

# 4. Workflow Architecture

## WF-01: Daily Analyzer

Trigger: - Schedule 10:00 Europe/Vilnius

Steps: 1. Read Listings 2. Read Transactions 3. Aggregate 7-day KPIs 4.
Compute deterministic recommendation 5. Apply guardrails 6. Generate
approval token 7. Append DecisionLog (status=pending) 8. Send Telegram
approval message

------------------------------------------------------------------------

## WF-02: Telegram Approval Listener

Trigger: - Telegram new message

Steps: 1. Parse command (APPROVE / REJECT) 2. Validate sender 3. Lookup
DecisionLog by token 4. Validate token 5. Update status 6. Confirm via
Telegram

------------------------------------------------------------------------

## WF-03: Pending Digest

Trigger: - Daily 18:00

Function: - Count pending approvals - Send summary message

------------------------------------------------------------------------

## WF-04: Data Health Check

Trigger: - 09:50 daily

Checks: - Missing price - Zero quantity anomalies - Missing listing_id -
Invalid numeric values

------------------------------------------------------------------------

# 5. Deterministic Pricing Logic (Etsy-Only MVP)

Signals:

Demand classification: - demand_hot: orders_7d \>= 10 - demand_ok:
3--9 - demand_cold: \< 3

Inventory classification: - stock_low: quantity \<= 3 - stock_ok: \> 3

Decision matrix:

  Demand   Stock   Action
  -------- ------- ----------
  Hot      Low     Raise 8%
  Hot      OK      Raise 5%
  OK       Low     Raise 4%
  OK       OK      Keep
  Cold     OK      Lower 5%
  Cold     Low     Keep

Guardrails: - Max move ±8% - Cooldown throttle if \<7 days - Charm
pricing (.99 rounding) - Action threshold: ≥1% change

------------------------------------------------------------------------

# 6. Security Model

-   Telegram whitelist (single user_id)
-   Token expiration (24h)
-   Status must be pending
-   Idempotent approval handling

------------------------------------------------------------------------

# 7. Logging & Audit

DecisionLog acts as: - Historical audit trail - Experiment tracking -
Governance record - Approval lifecycle store

------------------------------------------------------------------------

# 8. Future Expansion

-   Etsy API live integration
-   Competitor ingestion
-   Margin guardrails
-   A/B pricing experiments
-   Multi-channel support
