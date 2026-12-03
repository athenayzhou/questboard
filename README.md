# questboard

turn chores into quests. design a quest, complete it, and the result is stored in PostgreSQL. A closed beta ran with 10 people.


![QuestBoard](docs/screenshot.png)

**live demo:** not deployed yet.

## run local

```bash
npm install
```

create `.env.local` in the project root:

```
DATABASE_URL=postgres://USER:PASSWORD@HOST:5432/DATABASE
```

`src/lib/db.ts` reads `DATABASE_URL`. for a DigitalOcean database, also set `DO_DB_CA_PEM` to the CA certificate.

```bash
npm run dev
```

open http://localhost:3000

```bash
npm test
npm run lint
```

## stack

Next.js, React 19, TypeScript, Zustand, PostgreSQL, React Three Fiber, Zod, Vitest, and React Testing Library.


## quest based system

- 3D scene built with React Three Fiber. Completing a quest goes from a click in the scene, through Zustand and Next.js API routes, into PostgreSQL.
- completed chores become verb-object pairs, get clustered, and are named as skills, with readiness checks and mastery-based decay.
- keyboard access, ARIA labels, and reduced motion.
- shared boards, friend invites, and sending quests. closed beta used invite keys and an in-app feedback table.
