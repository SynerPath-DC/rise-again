# Demo inbox on Supabase

The public site (GitHub Pages) has no server. To make the live flow work there, the app stores submitted applications in a Supabase table. Applicants and the demo loan department both read and update that table.

The Claude-hosted copy uses Claude's built-in shared database instead. Both copies run the same code.

## Settings
The settings live in the rules pack, under `submission.backend`:

```json
{ "type": "supabase", "url": "https://<project>.supabase.co", "publishableKey": "sb_publishable_…", "table": "applications", "pollSeconds": 5 }
```

The publishable key is meant to sit in a public page. Never put the `service_role` or secret key here.

## How the app talks to Supabase
The app uses plain REST calls (`/rest/v1/applications`) with no library, so the page stays light.

| Action | Call |
|---|---|
| Submit | `POST` with `Prefer: resolution=merge-duplicates`. Row: `{ref, received_at, status, doc}`. `doc` is the full case: application, reference, dates, events. |
| Officer action | Read the row, merge the change into `doc`, then `PATCH ?ref=eq.<ref>`. |
| Live updates | Poll every `pollSeconds` while the page is visible: the applicant's own row, and the inbox for the officer. |

## Table (run once in the SQL Editor)
```sql
create table public.applications (
  ref         text primary key,
  received_at timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  status      text not null default 'received',
  doc         jsonb not null
);
grant usage on schema public to anon;
grant select, insert, update on public.applications to anon;  -- newer projects need this explicitly
alter table public.applications enable row level security;
-- DEMO ONLY: open to anyone with the page. Use example data only.
create policy "demo submit" on public.applications for insert to anon with check (octet_length(doc::text) < 200000);
create policy "demo read"   on public.applications for select to anon using (true);
create policy "demo update" on public.applications for update to anon using (true) with check (octet_length(doc::text) < 200000);
```

## Fix SQL (if the connection check reports a permission problem)
Some projects don't give the public role access to new tables automatically. This is safe to run more than once:
```sql
grant usage on schema public to anon;
grant select, insert, update on public.applications to anon;
alter table public.applications enable row level security;
drop policy if exists "demo submit" on public.applications;
drop policy if exists "demo read"   on public.applications;
drop policy if exists "demo update" on public.applications;
create policy "demo submit" on public.applications for insert to anon with check (octet_length(doc::text) < 200000);
create policy "demo read"   on public.applications for select to anon using (true);
create policy "demo update" on public.applications for update to anon using (true) with check (octet_length(doc::text) < 200000);
```

## Connection check
The loan department page (`#lender`) has a **Check the connection** button. It runs four steps against the table (read, save a test row, read it back, update it) and gives a plain-language fix for any step that fails. Test rows have status `test` and are hidden from the inbox.

## Before real use
These open policies suit a demo only. A real lender needs:
- Loan-officer logins (Supabase Auth), with read and update limited to signed-in officers.
- Applicants allowed to submit, and to see only their own case (a per-case secret, or an applicant sign-in).
- Status changes made through a server function, not open updates.
- An audit log, a data-retention period, and compliance with Jamaica's Data Protection Act.

Better still, the lender implements `docs/lender-integration.md` on its own systems.
