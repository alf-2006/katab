# Royal Letters

A private platform for writing letters that arrive like letters: a link, a security question, and then parchment. Built for one author, in Arabic, right to left.

![The public entry page](assets/letter.png)

## What this is

A small full-stack application with a single purpose: the author writes a letter to someone, locks it with questions only that person can answer, and sends a link. The recipient opens the link, answers, and the letter appears on a parchment page in a royal Arabic typeface. They can write back, and the reply lands in the author's dashboard.

Two ideas shape the code more than the feature list. The first is that the letters are private at rest, not just behind a login: every text field in the database is encrypted with AES-256-GCM before it is written, so the database on its own shows nothing readable. The second is that a letter can be timed: it stays sealed until a date the author chooses, the recipient sees a live countdown instead of the letter, and both sides get a push notification when it opens.

It is a pnpm monorepo, and the split is honest about what belongs where: an Express API with PostgreSQL and Drizzle, a React and Vite front end that installs as a PWA, and three generated libraries between them so the client and the server cannot drift apart.

## Screens

There is one public page and one private side. The public page starts with a seal and a single field: the recipient pastes the token from their link.

The public page is a letter: a countdown if the letter is still sealed, then the security questions, then the parchment. The private side is the author's dashboard, the compose page with its optional unlock time, the letter detail with the replies, and settings for the profile, the password, the security questions and push notifications.

## What it includes

**Sealed by questions.** Each letter carries its own questions and answers. The answers are normalized before comparison, lowercased and trimmed, so a capital letter or a trailing space does not lock someone out of their own letter. The letter itself is reachable only through a token of 20 random bytes in hex.

**Timed letters.** A letter can be scheduled. The API runs a check every minute, flips a letter to unlocked when its time passes, and sends a push notification to the recipient and to the author. Until then the recipient gets a countdown with days, hours, minutes and seconds, not a blurred letter.

**Encryption at rest.** `artifacts/api-server/src/crypto.ts` encrypts every sensitive column with AES-256-GCM using a key from the environment. Letter bodies, titles, recipient names, questions, answers, replies and the admin profile all go through it.

**Two-step admin login.** Password first, then two security questions, with the answers stored as bcrypt hashes. Sessions are HTTP-only cookies that last seven days, and changing the password invalidates them so the next request forces a fresh login.

**Replies.** The recipient answers from the letter page. The reply is stored encrypted, the author sees it in the letter detail, and can answer back.

**Installable, with push.** A service worker handles install and push, the VAPID public key comes from the API, and both the author's settings page and the recipient's letter page can subscribe.

**Mobile first.** The admin dashboard is a table on a wide screen and a list of cards on a phone, the sidebar becomes a slide-out with a backdrop, and every control is at least 44 pixels tall for a thumb.

## Architecture

![Architecture](assets/architecture.svg)

The interactive version is [`assets/architecture.html`](assets/architecture.html): open it in a browser and click a box. GitHub renders the SVG above but will not run the script inside the HTML file, so it downloads instead of running.

```mermaid
flowchart LR
  subgraph Client["React PWA"]
    Admin["Admin pages<br/>dashboard, compose, settings"]
    Public["Public letter page<br/>countdown, questions, reply"]
  end
  subgraph Api["Express 5"]
    Routes["Routes<br/>auth, letters, verify, replies, push"]
    Crypto["AES-256-GCM<br/>field encryption"]
    Sched["Unlock scheduler<br/>every 60 seconds"]
    Push["web-push<br/>VAPID"]
  end
  subgraph Data["PostgreSQL"]
    Db[("letters, questions, replies,<br/>admin_config, push_subscriptions")]
  end

  Admin --> Routes
  Public --> Routes
  Routes --> Crypto
  Crypto --> Db
  Sched --> Db
  Sched --> Push
  Push --> Public
```

Three libraries sit between the two ends: an OpenAPI spec, a generated React Query client, and generated Zod schemas. The spec is the contract; Orval regenerates the client and the validators from it, so a route change that is not reflected in the spec fails at the type level rather than in production.

## Design map

The theme is a single light palette, chosen to look like paper rather than an app: aged parchment, warm ivory, royal gold and deep ink.

| Element | Value | Where it appears |
| --- | --- | --- |
| Gold | `#C9A84C` | Rules, seals, small caps, the countdown numerals |
| Ivory | `#FAF7F0` | Page background, cards |
| Parchment | `#FAF7F0` with a gradient overlay | The letter itself |
| Wax seal | Deep red with a gold border | Closing the letter |
| Direction | Right to left | The whole product, Arabic first |
| Mode | Light only | There is no dark theme, on purpose |

Type does the rest of the work, and the three faces have separate jobs. Rakkas for display: titles, page headers, the seal. Aref Ruqaa Ink for the letter body, a calligraphic hand that reads like a manuscript rather than a document. Cairo for every control, because a button label needs to be legible before it is beautiful.

## Stack

| Layer | Choice |
| --- | --- |
| Monorepo | pnpm workspaces, Node 24, TypeScript 5.9 |
| API | Express 5, Zod v4, Drizzle ORM, PostgreSQL |
| Front end | React, Vite, Tailwind CSS v4, Framer Motion |
| Contract | OpenAPI spec, Orval generated client and schemas |
| Auth | Cookie sessions, `bcryptjs` at cost 12 |
| Crypto | AES-256-GCM through Node's built-in `crypto` |
| Push | `web-push` with VAPID keys, service worker |

## Run it

```bash
pnpm install
pnpm --filter @workspace/api-server run dev     # API
pnpm --filter @workspace/royal-letters run dev  # front end
```

The API needs a PostgreSQL database and the encryption key before it will start; the rest of the environment has defaults for a first local run. The front end reads the API base URL from its own environment.

## Environment

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `ENCRYPTION_KEY` | 64 character hex, the 32 byte AES-256 key for every encrypted field |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH` | The author's account, seeded into `admin_config` on first run |
| `SECURITY_Q1`, `SECURITY_A1`, `SECURITY_Q2`, `SECURITY_A2` | The two security questions and their answers, seeded on first run |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_EMAIL` | Web push credentials |

Changing `ENCRYPTION_KEY` after letters exist makes them unreadable, so it belongs in a secret store and nowhere else.

## Repository layout

```
artifacts/api-server/     Express API: routes, crypto, push, unlock scheduler
artifacts/royal-letters/  React PWA: dashboard, compose, letter view, settings
lib/api-spec/             OpenAPI spec and Orval config
lib/api-client-react/     Generated React Query hooks
lib/api-zod/              Generated Zod schemas
lib/db/                   Drizzle schema and connection
```

## Where it runs

The front end is a static build, so it deploys to Vercel with a single rewrite to `index.html`; the API runs on Replit against its PostgreSQL. A letter's public URL is the front end plus its token, and it is the only thing a recipient ever needs.
