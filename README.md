# Kogito

An AI homework tutor for middle and high school students. It guides students to the answer with questions instead of giving it, and remembers how each student learns. When the AI isn't enough, a parent books a human tutor for a live video session.

**Live:** [kogito-seven.vercel.app](https://kogito-seven.vercel.app)

![Kogito home page](docs/screenshot.png)

## What it does

- **Socratic tutor.** The model asks guiding questions, gives a hint when the student is stuck, and never does the homework. Math renders with KaTeX.
- **Whiteboard.** The tutor draws diagrams from templates (geometry, lists, connections) instead of free drawing, so figures stay clean.
- **Long-term memory.** After a session, a second model call extracts lasting facts about the student (what they struggle with, what works for them). The most important ones are added to the next session's prompt.
- **Concept mastery.** Concepts are stored as a graph. Each session updates the student's mastery score, with XP and badges on top.
- **Live tutoring.** Parents search for tutors, book sessions, and pay. Sessions run over WebRTC video.
- **Schools.** A school admin manages classes, teachers and parents, and writes rules for the AI tutor. The rules are stored; applying them to sessions is next.
- **Usage quotas.** Each student has a chat quota tied to the family's plan.

## Roles

Student, parent, tutor, school admin, staff, and admin each have their own dashboard.

## Stack

- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS
- PostgreSQL with Prisma 7
- Auth.js (Google and email/password)
- Vercel AI SDK with Qwen 2.5 72B Instruct on Hugging Face
- Stripe for billing
- Jitsi and PeerJS for video
- Deployed on Vercel

## Run locally

Create a `.env` file with the variables below, then:

```bash
npm install
npx prisma migrate deploy
npm run dev
```

| Variable | Used for |
|---|---|
| `DATABASE_URL` | PostgreSQL |
| `HUGGINGFACE_API_KEY` | Tutor and memory models |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Billing |

## Code map

- `src/lib/kogito/engine.ts`: tutor prompt, whiteboard templates, session flow
- `src/lib/kogito/memory.ts`: memory extraction and retrieval
- `src/lib/kogito/badges.ts`: badge rules
- `prisma/schema.prisma`: data model
