# Supabase database layer

This directory contains the database schema, security policies, seed data,
database tests and Edge Functions for UNSWager. The migration files are the
source of truth: apply them in timestamp order rather than editing the live
database manually.

## Data model

- `profiles` stores the application identity linked to `auth.users`.
- `markets` and `outcomes` describe the questions users can bet on.
- `positions` stores one user's stake per market and outcome.
- `ledger` is the append-only balance history. A user's balance is derived from
  the sum of their ledger entries instead of being stored as mutable state.
- `profile_balances` exposes the derived balance through a security-invoker
  view.

## Important invariants

1. Ledger rows cannot be updated or deleted. The trigger in the core schema
   protects the audit trail at the database boundary.
2. `place_bet` runs as one transaction and locks the profile, market and
   outcome rows before checking the balance and writing the position, ledger
   entry and pool update.
3. Row-level security is enabled for every public table. The client can read
   public market data, but user-owned positions and ledger rows are scoped to
   `auth.uid()`.
4. The Apple/zID migration derives a zID when it is unambiguous, backfills
   existing profiles and leaves ambiguous identities for explicit onboarding.

## Migration conventions

- Keep the timestamp prefix and use a short, action-oriented suffix.
- Make migrations rerunnable where practical with `if exists` and
  `if not exists` guards.
- Keep privilege changes next to the policy or function they protect.
- Add a focused SQL test under `tests/` when a migration introduces a security
  or financial invariant.

## Local verification

From the repository root, create `.env` from `.env.example`, start the local
Supabase stack, then apply the migrations and run the SQL tests against the
local project. Never commit a service-role key, database password or real
project credentials.
