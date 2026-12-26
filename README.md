# Tru-Nest

**Find a flatmate you'll actually get along with, without a broker.**

Tru-Nest is a flatmate and room finder for India, starting with Pune. You build a profile around how you live, swipe through people, see how well you match, and chat once you both like each other.

**Live:** https://nestr-app.vercel.app

## What it does

- **Swipe deck.** Browse flatmates one card at a time. Liking each other makes a match.
- **Compatibility score.** Compares budget, location, sleep, cleanliness, social habits, smoking, pets and more. It's a fixed formula over saved preferences, not an AI guess.
- **Face verification.** A short live scan (blink, smile, turn your head) checks that you match your profile photos.
- **Chat.** Realtime messages between matches, with unread counts and activity status.
- **Rooms.** List a room, browse listings and save the ones you like.
- **Profiles.** Up to six photos, plus budget, move-in date and lifestyle.

## How face verification works

1. The server starts a session and picks which actions to ask for.
2. The browser runs the scan with MediaPipe and face-api.js.
3. The **server** holds the match threshold and makes the decision. The browser can't mark itself verified.
4. After three failed tries, a person reviews it.
5. A scheduled job deletes captures 30 days after a decision.

This replaced an earlier Aadhaar-based check, so the app no longer needs government ID numbers.

## Stack

| Part | Tools |
| --- | --- |
| App | React 18, TypeScript, Vite, Tailwind CSS, Framer Motion |
| Backend | Supabase: Postgres, Auth, Storage, Realtime, Edge Functions |
| Face scan | MediaPipe Tasks Vision, face-api.js |
| Hosting | Vercel |

## Run it

```bash
npm install
cp .env.example .env.local   # add your Supabase URL and anon key
npm run dev
```

The database schema is in `supabase/migrations`. Apply it to your own Supabase project before signing up. Set `VITE_DEMO_MODE=true` to add 50 fictional, clearly tagged flatmates that live only in your browser.

| Command | What it does |
| --- | --- |
| `npm test` | Unit tests |
| `npm run lint` | ESLint |
| `npm run build` | Production build |

## Project layout

```
src/pages        one file per screen
src/components   UI, grouped by feature
src/services     all Supabase reads and writes
src/lib/face     the face scan and liveness checks
supabase         migrations and Edge Functions
```

## Who built it

- [@avbalotra](https://github.com/avbalotra) started the project and owns the [original repo](https://github.com/avbalotra/Tru-nest).
- [@deevj37378](https://github.com/deevj37378) built the swipe deck, face verification, real-user matching and chat, multi-photo upload, and signup and security fixes ([merged PRs](https://github.com/avbalotra/Tru-nest/pulls?q=is%3Apr+is%3Amerged+author%3Adeevj37378)).
