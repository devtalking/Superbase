# DevTalking Episode — Supabase Integration

Complete database setup for all 8 tables.

## Quick Setup (5 steps)

### Step 1 — Create Supabase Project
1. Go to https://supabase.com → New Project
2. Name it "devtalking-episode"
3. Set a strong database password
4. Choose a region close to your users

### Step 2 — Run the SQL Schema
1. In your Supabase dashboard → SQL Editor → New Query
2. Copy the ENTIRE contents of `sql/schema.sql`
3. Click "Run" — all tables, triggers, RLS policies created instantly

### Step 3 — Set Environment Variables
```bash
cp .env.local.example .env.local
```
Then fill in your keys from Supabase dashboard → Settings → API:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`

### Step 4 — Install Supabase package
```bash
npm install @supabase/supabase-js
```

### Step 5 — Copy files into your Next.js project
```
lib/supabase.js          → your-app/lib/supabase.js
hooks/useAuth.js         → your-app/hooks/useAuth.js
hooks/useVotes.js        → your-app/hooks/useVotes.js
pages/api/subscribe.js   → your-app/pages/api/subscribe.js
pages/api/apply.js       → your-app/pages/api/apply.js
pages/api/stats.js       → your-app/pages/api/stats.js
```

Then wrap your _app.js with AuthProvider:
```js
// pages/_app.js
import { AuthProvider } from "../hooks/useAuth";
export default function App({ Component, pageProps }) {
  return (
    <AuthProvider>
      <Component {...pageProps} />
    </AuthProvider>
  );
}
```

---

## Database Tables

| Table          | Purpose                              | RLS |
|----------------|--------------------------------------|-----|
| `profiles`     | User profiles (extends auth.users)   | ✅  |
| `episodes`     | Podcast episodes (published/upcoming)| ✅  |
| `votes`        | Episode votes (1 per user per ep)    | ✅  |
| `subscribers`  | Newsletter subscribers               | ✅  |
| `applications` | Guest applications                   | ✅  |
| `tools`        | Developer tools directory            | ✅  |
| `tool_votes`   | Tool upvotes                         | ✅  |
| `tool_saves`   | Bookmarked tools per user            | ✅  |

## Views

| View                 | Purpose                              |
|----------------------|--------------------------------------|
| `episode_leaderboard`| Upcoming episodes ranked by votes    |
| `dashboard_stats`    | Aggregate stats for admin dashboard  |

## Usage Examples

### Auth
```js
import { signUp, signIn, signOut } from "../lib/supabase";

// Sign up
await signUp({ email: "user@web3.com", password: "pass123", name: "Alex" });

// Sign in
await signIn({ email: "user@web3.com", password: "pass123" });
```

### Voting
```js
import { toggleVote } from "../lib/supabase";
const { voted } = await toggleVote(user.id, episodeId);
// voted: true = just voted, false = vote removed
```

### Newsletter
```js
import { subscribe } from "../lib/supabase";
await subscribe({ email: "user@web3.com", name: "Alex", frequency: "weekly", topics: ["New Episodes", "Dev Tools"] });
```

### Applications
```js
import { submitApplication } from "../lib/supabase";
await submitApplication({ name, email, project, description, why, ... });
```

### Realtime votes
```js
import { subscribeToEpisodes } from "../lib/supabase";
const channel = subscribeToEpisodes((payload) => {
  // payload.new.vote_count updated in real time
  console.log("Episode updated:", payload.new);
});
// cleanup
channel.unsubscribe();
```
