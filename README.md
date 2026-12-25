# Halloween Galim

A small web app for the Halloween trick-or-treat in Bat Galim, Haifa, on 31.10.2026. Neighbors registered their homes as candy stations or spooky activities, and families got a map to walk between them. On the night: 21 candy stations, 5 activities and over 100 kids.

Live: https://batgalim-halloween.vercel.app. The event is over, so the map is closed, and every registration was deleted on 1.11.

The site is in Hebrew and built for phones.

## Pages

- `/`: event info and guidelines.
- `/register`: register a home (candy) or an activity, and drop its pin on a map.
- `/get-map`: a short sign-up for families who want to see the map.
- `/map`: the map, for registered people only, once the organizers publish it. It also prints, with a numbered list of the places, for kids without a phone.

## Stack

- **Next.js 16** (App Router, Cache Components), TypeScript and Tailwind, hosted on **Vercel**, which deploys every push.
- **Supabase** (Postgres with row-level security) for the registrations.
- **Leaflet** with **OpenStreetMap** tiles for the maps. No API keys.

## How privacy works

The map shows real homes, so the rules live in the database, not only in the page:

- The browser uses Supabase's public key, which can only add registrations. It can't read, change or delete them.
- The map comes from one database function, `map_points`. It returns map fields only, never phone numbers, and only to someone with a valid access key, once the organizers have published the map.
- Every registration creates a random access key, kept in a cookie. Organizers can remove anyone by marking their row as rejected, which also closes their access. An organizer's own row can be flagged so they see the map before it's published.
- No door codes are collected, and the site asks search engines not to list it.

## Running it

1. `npm install`
2. Copy `.env.example` to `.env.local` and fill in your Supabase project URL and its public (anon) key.
3. Run the files in `supabase/migrations/` in order, in Supabase's SQL Editor.
4. `npm run dev`, then open http://localhost:3000.

Organizers do everything else in the Supabase Table Editor, such as hiding a registration or publishing the map. There's no admin page.

## How it was built

With Claude Code. `CLAUDE.md` is the spec and the log of decisions made along the way. All the event's texts and settings are in `config/event.ts`.
