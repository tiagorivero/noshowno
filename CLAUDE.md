# NoShowNo — Project rules

## What it is
Multi-tenant appointment scheduling system: public landing page with online booking +
management panel for the schedule/calendar. The same codebase serves dental clinics,
physical therapists, psychologists, hair salons, beauty centers, and vet clinics.

## Architecture
- Simple monorepo: backend/ and frontend/ are independent projects.
- Backend: strict layers. routes → middleware → controllers → services → prisma.
  Controllers do NOT touch Prisma directly; they call services.
  Services do NOT know about req/res.
- Frontend: api/ does not import React. Components do not import axios.
- One file, one responsibility. If a file passes ~150 lines, split it by responsibility.

## Conventions
- Strict TypeScript. No `any` without a comment justifying it.
- Input validation with Zod, always at the boundary (middleware), never inside the service.
- Spanish for UI text, error messages, and domain names (turno, cliente, profesional,
  servicio, negocio). English only for generic technical names.
- DB table and column names: snake_case. In TS code: camelCase (mapped by Prisma).
- Money: stored as integers (cents). Never float.

## Time — the most important rule in the project
- EVERY instant is stored in the database as `timestamptz` in UTC.
- Each business has its own IANA time zone in negocios.zonaHoraria. The time shown to
  users is the BUSINESS's time zone, never the visitor's browser time zone.
- Business hours are stored as minutes since midnight in local time (540 = 09:00),
  not as timestamps.
- FORBIDDEN to build an instant with `new Date(year, month, day)` or by concatenating
  strings. Every conversion goes through src/utils/fechas.ts, which uses Luxon.

## Multi-tenant
- EVERY domain table carries negocioId, even though today there's only one business.
- EVERY service function that reads or writes data receives negocioId as its first
  parameter. If you write a query without filtering by negocioId, it's wrong.

## What NOT to do
- Do not install new dependencies without asking me first.
- Do not create summary, notes, or documentation files I didn't ask for.
- Do not refactor working code that isn't part of the current step.
- Do not invent data in the UI: if an endpoint doesn't exist yet, tell me.
- Do not use literal Tailwind colors (bg-blue-500, text-gray-700). Only semantic tokens.
