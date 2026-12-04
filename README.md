# Standalone Travel Assistant — Public Case Study

**Focus:** AI tool-agent integration, booking workflows and application security  
**Source code:** Private  
**Status:** Local-only; production deployment and live partner verification remain pending

## Overview

A business-travel assistant that lets employees search, compare, approve, book and manage flights and hotels through Telegram. It combines policy-aware comparison, traveller/manager approvals, repricing, supplier handoff tracking and duplicate-booking protection.

## My contribution

The project began from an existing uploaded codebase. My work principally completed the standalone Kimi/runtime integration, supplier-contract fixes, PostgreSQL/Docker setup, installable packaging, documentation and runtime/configuration tests.

- Integrated Kimi through an OpenAI-compatible provider and six typed agent tools.
- Completed Telegram, Skyscanner and Booking.com integration paths and contract tests.
- Added signed approvals, ownership checks, idempotency, repricing and uncertain-outcome reconciliation.
- Delivered Docker Compose, PostgreSQL schema initialisation and installable packaging.

The underlying domain models, comparison engine and original booking saga were largely pre-existing and are not presented as new original work.

## Verified validation

- **153 tests passed**
- **21/21 deliberate safety mutations caught**
- Two simulated Telegram flows reached **COMPLETED**
- Timeout recovery completed without duplicate supplier orders
- **83 files** verified in the private source repository

These are local test outcomes, not production adoption, booking volume, model accuracy or uptime claims.

## Production boundary

Real PostgreSQL/DBOS recovery certification, supplier sandboxes, CI, live deployment, AI evaluation and production observability remain future work. Direct payment handling would require separate PCI/payment review.

## Confidentiality

This public repository is documentation-only. Application source, staff data, credentials, supplier configuration, private prompts and reusable workflow implementation remain private.
