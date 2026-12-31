# 2027 Tracker

A minimalist, mobile-first yearly productivity tracker. It is a static site: no build step, package manager, or server is required.

## Files

- `index.html` — the complete application (HTML, CSS, and JavaScript).
- `README.md` — deployment and optional Supabase setup.

## Run locally

Open `index.html` in a modern browser. For best results, use a small local static server (for example VS Code Live Server) because some browsers restrict features when opening local files directly.

## Deploy to GitHub Pages

1. Create a new GitHub repository, for example `2027-tracker`.
2. Upload **the contents** of this folder to the repository root. `index.html` must be at the root (not inside another `src` or project folder).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages section.

## Data and local storage

All changes are saved immediately to this browser's `localStorage`. This works offline after the page and its assets have loaded. Local storage is separate for each browser/device, so use Export JSON / Import JSON to move data manually between devices.

Export a JSON backup from **Settings → Backup & restore** before changing browsers or restoring data. Import replaces the current local tracker state after confirmation.

## Optional phone + laptop sync with Supabase

The app uses the Supabase JavaScript client from a CDN. You can keep using the tracker locally without Supabase. To enable cloud sync:

### 1. Create a project

1. Create a free project at https://supabase.com/.
2. In **Project Settings → API**, copy the Project URL and the publishable/anon key.
3. In the app, open **Settings → Cloud sync**, paste those values, and choose **Save & connect**.
4. Create an account with your email and password. If email confirmation is enabled, confirm the email before signing in.
5. Sign in on each device using the same account.

### 2. Create the database table

In Supabase, open **SQL Editor → New query** and run:

```sql
create table if not exists public.tracker_2027 (
  user_id uuid primary key references auth.users(id) on delete cascade,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.tracker_2027 enable row level security;

create policy "Users can read their own tracker"
on public.tracker_2027 for select
to authenticated
using (auth.uid() = user_id);

create policy "Users can insert their own tracker"
on public.tracker_2027 for insert
to authenticated
with check (auth.uid() = user_id);

create policy "Users can update their own tracker"
on public.tracker_2027 for update
to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

### 3. Sync notes and security

- Use only the **publishable/anon key** in the browser. Never put a Supabase `service_role` key in this static site.
- Row Level Security is essential. The policies above restrict each row to its authenticated owner.
- The app saves locally first, then attempts to push changes to Supabase after a short debounce. It pulls the signed-in user's row on sign-in.
- Cloud sync is a convenience, not a replacement for backups. Export JSON periodically.
- This first version uses a single JSON payload per user. Avoid editing the same account on two devices simultaneously while offline; simultaneous offline edits can overwrite one another when each device reconnects. For normal sequential phone/laptop use, sign in on both devices and allow the latest changes to sync.
- Supabase Auth email confirmation settings are controlled in your Supabase project.

## How scoring works

- Daily `Read 20 pages`: 2 points, automatically seeded for each date.
- Two weekly video slots: 4 points each.
- Custom tasks: selected point weight.
- Weekly score: `min(10, earned points / planned points × 10)`. The weekly planned baseline is 14 daily reading points plus 8 video points, plus the weights of custom weekly tasks. A date outside 2027 is excluded from the daily baseline.
- The contribution heatmap uses weighted points from completed daily tasks and weekly/monthly milestones.

## Notes on the first version

- Weekly and monthly custom tasks are tracked at their respective scope and can be checked in Daily view (weekly tasks) or their scope view.
- Monthly book milestones are two slots per month; title fields are optional.
- The reading streak includes one missed-day grace per calendar month. The streak display is calculated from the current date through the year-to-date history.
- This is a single-user personal tracker. If you want to evolve it later, the data model can be extended with task editing, recurring templates, richer conflict resolution, or multi-user workspaces.
