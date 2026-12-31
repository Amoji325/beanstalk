# Beanstalk

A diary app where every entry grows a vine. Type, talk, take a photo or scan a handwritten page,
and it becomes a leaf, a fruit, a flower or a root on your beanstalk. Shake your phone and an old
memory falls out.

**Stack:** React Native 0.85, Expo 56, TypeScript, SQLite, Supabase (Postgres and Storage), Clerk, Reanimated

I built this with [Claude Code](https://claude.com/claude-code) as a coding partner. The commits it
co-wrote say so.

## What it does

- **Four kinds of entry.** Text, voice notes up to 5 minutes, photos, and multi-page document scans
  with automatic edge detection and cropping.
- **Works offline.** Entries save to a database on the phone first, so writing never waits for a
  network connection.
- **Shake to remember.** Shaking the phone brings back a random entry. It skips entries containing
  words like "panic" or "grief", so a good moment doesn't bring back a bad one.
- **Several stalks, six themes.** Keep separate diaries, each with its own look.
- **Accounts.** Email sign-up, password and email changes, and full account deletion.

## How saving works

```mermaid
flowchart LR
  A[New entry] --> B[(SQLite on the phone)]
  B --> C[Appears on the vine]
  B -. in the background .-> D[Upload photo or audio]
  D --> E[(Upsert row in Supabase)]
  E --> F[Mark as synced in SQLite]
  B -. in the background .-> G[Tag mood and topic]
```

The order matters. The local write is the only step the user waits for. The row is marked as synced
only after both the media upload and the database write succeed, so a dropped connection leaves the
entry safe on the phone and flagged as not yet synced. Entry ids are made on the phone and the cloud
write is an upsert, so sending the same entry twice doesn't create a duplicate.

## Where to look

| Problem | How it's handled | Where |
|---|---|---|
| The interface shouldn't wait on the network | Local insert first, then a fire-and-forget sync | `src/screens/MainContainer.tsx` |
| A half-finished upload shouldn't look finished | `is_synced` flips only after the upload and the upsert both succeed | `src/database/sync.ts` |
| iOS changes an app's file paths after a reinstall, which breaks saved photo links | Stored paths are rewritten to the current container id when read | `src/database/db.ts` |
| Supabase has to know who is calling, but sign-in is handled by Clerk | A custom `fetch` attaches a fresh Clerk token to every Supabase request | `src/lib/supabase.ts` |
| Walking shouldn't count as a shake | Detection compares consecutive accelerometer readings, which cancels out gravity | `src/hooks/useDeviceShake.ts` |
| Old installs have an older database | Columns are added one at a time at startup, and existing ones are skipped | `src/database/db.ts` |

## Run it

You need Node, Xcode or Android Studio, and free Clerk and Supabase projects. The document scanner
and other native modules mean Expo Go won't work, so these commands build a development app.

```bash
npm install
npm run ios        # or: npm run android
```

Create a `.env` file first:

```
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
```

- **Clerk:** add a JWT template named `supabase`.
- **Supabase:** create a `beans` table with the columns in `beanToCloudRecord` (`src/database/sync.ts`)
  and a storage bucket named `bean-assets`.
- The table and its row-level security rules were set up in the Supabase dashboard, so they aren't in
  this repo yet.

## Known limits

- **Sync goes one way, with no automatic retry yet.** `syncPendingBeans` finds and resends entries
  that failed to upload, but nothing calls it yet. Signing in on a new phone doesn't restore entries.
- **Mood and topic tags come from keyword rules.** The code can load an on-device ONNX model, but no
  model is included.
- **Media links are public.** File names are random, but anyone with a link can open the file. Real
  users' diaries would need a private bucket with signed links.
- **Only the first page** of a multi-page scan is backed up to the cloud.
- **Voice notes aren't transcribed.**

## Next steps

1. Call the retry when the app opens or reconnects
2. Move media to a private bucket
3. Add the database schema and security rules to the repo as migrations
4. Restore entries on a new device
