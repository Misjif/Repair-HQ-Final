# Turning on sync between two phones (one-time, ~10 minutes)

Do this ONCE on either phone/computer. Then both phones just enter the same two values.

## 1. Create the free database
1. Go to **console.firebase.google.com** and sign in with a Google account.
2. **Create a project** → name it anything (e.g. `blackmoor`) → you can turn OFF Google Analytics → Create.
3. Left sidebar: **Build → Realtime Database** → **Create Database**.
4. Pick any location.
5. When it asks about security rules, choose **Start in locked mode**. (Locked is correct — you set
   real rules in the next step. "Test mode" just writes a rule that expires in 30 days, which would
   kill your sync mid-move.)
6. At the top of the Data tab you'll see your URL, like
   `https://blackmoor-default-rtdb.firebaseio.com` — **copy it.** That's the "Firebase database URL".

Note: locked mode denies everything, so the app can't sync until you finish step 2. That's expected.

## 2. Set the rules
1. Realtime Database → **Rules** tab.
2. Decide your room code now (e.g. `blackmoor-move-7fq2`) — you'll use the same one in the app.
3. Replace the rules with this, putting YOUR room code in place of the example, then **Publish**:

```json
{
  "rules": {
    "blackmoor-move-7fq2": {
      ".read": true,
      ".write": true
    }
  }
}
```

This exposes only that one path. Someone who found your database URL still couldn't read anything,
list what exists, or write anywhere — the room code acts as the shared password. Keep it unguessable.

**If you change the room code later, update these rules to match**, or sync will quietly stop working.

Prefer not to maintain that? This version accepts any room code of 12+ characters, no edits needed later:

```json
{
  "rules": {
    "$room": {
      ".read": "$room.length >= 12",
      ".write": "$room.length >= 12"
    }
  }
}
```

## 3. Turn sync on — on BOTH phones
1. Open the app → tap the **☁️ Sync is off** bar near the top → **Set up**.
2. Paste the **Firebase database URL**.
3. Tap **🎲 Make a code** on the first phone (or type your own, e.g. `blackmoor-move-7fq2`).
4. Tap **Turn on sync**.
5. On the second phone, enter the **same URL and the same room code**, then Turn on sync.

That's it. The bar turns green and shows "Synced just now".

## What syncs
- Every checkbox: packing items, upkeep timers, inspection repairs
- Box photos and their item lists (each phone downloads photos it doesn't have)
- Home Binder notes

## What doesn't
- Which tab you're on, and your local "carried over" flags — those stay per-device on purpose.

## How it behaves
- Updates land within about 12 seconds, and immediately after you tap something.
- Work offline all you want; it merges when you're back on. Neither phone overwrites the other.
- Unchecking on one phone removes it on the other (it isn't re-added by the stale copy).
- If you both edit the SAME box's item list within the same few seconds, the later edit wins.
  Different boxes and different rooms never conflict.

## Turning it off
Sync bar → Settings → **Turn off**. Everything keeps working locally.
