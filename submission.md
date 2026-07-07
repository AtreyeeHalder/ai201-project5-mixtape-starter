# Project 5: Mixtape — Submission

## AI Usage

<!--how you used AI tools during codebase navigation and debugging, what they helped you understand, and where you verified or overrode their output-->

I used Claude Code in this project, mostly for explaining the codebase and helping me write the README in a professional format. I asked it to explain what code did and why a given line was wrong, then verified each claim myself by reading the code, the seed data, and by running the tests.

**Where AI helped:**
- **Issue 1 (streak):** It explained that `weekday()` returns 6 for Sunday, so consecutive-day listens on Sundays fell through to the reset branch. I asked whether changing `6` to `7` would work, and it explained that `weekday()` never returns 7, so that "fix" is dead code that passes tests by accident.
- **Issue 5 (playlist):** When I asked whether `[::-1]` would work instead, it caught that reversing the list would pass the count test but fail the ordering test, so I found that the correct fix is to remove the slice, not replace it.

**Where I had to verify or override it:**
- **Issue 3 (search duplicates):** It confidently claimed the `outerjoin(song_tags)` caused a 3-tag song to return 3 duplicate rows. I ran `pytest tests/test_search.py` and the seed script: **all five tests passed against the unmodified code, and search returned exactly one result.** Investigating, I found that the code uses SQLAlchemy's legacy `db.session.query(Song).all()` API, which deduplicates ORM entities by primary-key identity, so the join never produces visible duplicates in SQLAlchemy 2.0. The planted bug simply doesn't reproduce here. Because the assignment requires reproducing a bug before fixing it, I dropped Issue 3 and documented Issue 5 instead. This showed me the importance of needing to verify rather than blindly trusting the AI's explanation.

Overall, the AI was a strong tool for orientation and for explaining unfamiliar syntax, but it was overconfident about runtime behavior it hadn't observed. Running the tests was what separated the real bugs from the plausible-sounding ones.



## Codebase Map

Mixtape is a Flask + SQLAlchemy REST API for a social music app: users share songs, rate them, build collaborative playlists, track listening streaks, and see what friends are playing. There's no frontend or templates, every route returns JSON.

### Architecture Overview

The app uses a three-layer structure with a strict, consistent separation:

1. **`app.py`:** the app factory (`create_app`). Instantiates the shared `db = SQLAlchemy()`, reads config from env vars (falling back to a local SQLite file `mixtape.db`), registers four blueprints under URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. The `db` object lives here and is imported everywhere else; this is the standard Flask "shared extension object" pattern.

2. **`routes/`:** thin HTTP adapters. Each file is one blueprint. Routes do only three things: parse the request (`request.get_json()`, query args), call exactly one service function, and format the response (`jsonify` + status code). They own the error-to-HTTP mapping: services raise `ValueError`, and routes catch it and turn it into a `400` (bad input) or `404` (not found). Routes contain zero business logic.

3. **`services/`:** all business logic and every DB query lives here. One service file per feature area.

### The main files

**`models.py`** (defines 6 model classes plus 3 association tables):

- `User`: has `username`, `email`, and streak tracking (`listening_streak`, `last_listened_at`). Self-referential many-to-many `friends` relationship via the `friendships` table (`lazy="dynamic"`).
- `Tag`: just a unique `name`; joined to songs via `song_tags`.
- `Song`: `title`, `artist`, `album`, `genre`, plus `shared_by` (foreign key to the User who shared it) and a `share_note`. Many-to-many `tags`.
- `ListeningEvent`: one row per listen (`user_id`, `song_id`, `listened_at`). This is the event log that both streaks and the feed are built on.
- `Rating`: a user's 1–5 `score` for a song. There is no rating field on Song — ratings are their own table, with a `UniqueConstraint(user_id, song_id)` so each user has at most one rating per song.
- `Playlist`: `name`, `created_by`, `is_collaborative` flag.
- `Notification`: `user_id` (recipient), `notification_type` string, `body` text, `read` flag.

Notable model detail: `playlist_entries` is not a plain join table. It carries extra columns, `position` (explicit ordering), `added_by`, and `added_at`. So songs in a playlist have a defined order and provenance, not just insertion order. IDs everywhere are UUID strings (`generate_uuid`), and timestamps default to timezone-aware UTC.

**Route files** (each maps directly to a service):
- `routes/songs.py`: `/search`, `GET /<id>` (detail), `POST /<id>/rate`, `POST /<id>/listen`.
- `routes/playlists.py`: create, get detail, get songs, add song.
- `routes/users.py`: get user, get `/streak`, get `/notifications`, mark notification read. (Only route file that touches a model directly — `get_user` reads `User` inline rather than through a service.)
- `routes/feed.py`: `/listening-now` and `/activity`.

**Service files:**
- `streak_service.py`: `record_listening_event` (writes a `ListeningEvent`, then updates the streak) and the core `update_listening_streak` day-math. Streak rules: first listen → 1; same day → no change; consecutive day → +1; gap → reset to 1.
- `feed_service.py`: `get_friends_listening_now` (friends' listens within a recent-time window defined by the `RECENT_THRESHOLD` constant, deduped to one most-recent song per friend) and `get_activity_feed` (most recent N events, no time filter).
- `search_service.py`: `search_songs` (case-insensitive `ilike` match on title OR artist, with a join to tags) and `get_song`.
- `notification_service.py`: owns `create_notification` plus `rate_song` and `add_to_playlist`. **Notifications and ratings live in the same service** because rating/adding a song is what triggers a notification to the song's original sharer.
- `playlist_service.py`: create, `get_playlist_songs` (ordered by `position`), get metadata, get user's playlists.

**Support files:** `seed_data.py` populates test data; `requirements.txt` deps; `tests/` has `test_streaks.py`, `test_search.py`, `test_playlists.py`.

### Data flow: adding a song to a playlist → notification

This is the clearest cross-feature flow and shows why notifications and playlists are wired together:

1. `POST /playlists/<playlist_id>/songs` with JSON `{song_id, added_by}` hits `add_song` in [routes/playlists.py](routes/playlists.py#L43).
2. The route validates both fields are present, then calls `add_to_playlist(playlist_id, song_id, added_by)` — which lives in **`notification_service.py`**, not `playlist_service.py`.
3. `add_to_playlist` loads the `Song`, the adding `User`, and the `Playlist` (raising `ValueError` if any is missing), then appends the song to `playlist.songs` and commits.
4. It then checks `if song.shared_by != added_by_user_id` — i.e. don't notify yourself — and calls `create_notification(user_id=song.shared_by, type="song_added_to_playlist", body="...")` for the **original sharer** of the song.
5. `create_notification` writes a `Notification` row and commits.
6. Later, the sharer sees it via `GET /users/<id>/notifications` → `get_notifications`, ordered most-recent-first.

The parallel flow — `POST /songs/<id>/rate` → `rate_song` — also lives in `notification_service.py`. `rate_song` upserts the `Rating` (updates the existing row if the user already rated, else inserts).

### Patterns worth noting

- **Routes delegate immediately to services.** Business logic and DB access never leak into the route layer (the one exception is `get_user` in users.py).
- **Errors flow via `ValueError`.** Services raise `ValueError` with a message; routes translate to HTTP status codes. There's no custom exception hierarchy.
- **The `ListeningEvent` log is the backbone.** Both streaks and both feeds are derived from it rather than from denormalized counters (except `listening_streak`, which is cached on `User`).
- **"Service" is organized by feature, not by model.** `notification_service` owns rating and playlist-add because those are the *actions that produce notifications* — grouping is by user-facing behavior, not by table.
- **Everything commits inside the service.** Each service function that mutates state calls `db.session.commit()` itself; there's no unit-of-work wrapper at the route boundary.

## Root Cause Analysis

<!--📋 Root Cause Analysis Format
For each of the 3+ bugs you fix, write an entry in your submission doc with all five of these fields:

Issue number and title
How you reproduced it — What steps did you take to confirm the bug exists before touching any code? What inputs, sequence of actions, or data condition triggered the behavior?
How you found the root cause — Which files did you look at? What was your navigation path? What moment made you confident you'd found the right place — not just a suspicious area, but the specific cause?
The root cause — In plain English, explain exactly what was wrong. Not "there was a bug in the streak logic" — explain the specific condition, comparison, or missing step that caused the problem.
Your fix and side-effect check — What did you change and why does that change fix the root cause? What related functionality did you check afterward to confirm you didn't break anything?
What a precise root cause looks like vs. a surface-level one:

❌ Surface-level: "The streak reset logic had a bug where it wasn't handling Sundays correctly."

✅ Precise: "Python's datetime.weekday() returns 6 for Sunday, but the streak code was checking weekday() == 0 to detect the start of a new week, which matches Monday instead. Any streak update on a Sunday was treated as a mid-week entry, so the streak never reset when the week turned over on Sunday nights. The fix was to change the comparison to isoweekday() == 7 (Sunday = 7 in ISO convention), which correctly identifies the week boundary."

The precise version names the exact function, explains what it returns vs. what the code assumed, and traces why that mismatch caused the visible bug.-->

### Fix A

1. **Issue number and title:** Issue 1. My listening streak keeps resetting

2. **How I reproduced it:** I ran the existing streak tests using `pytest tests/test_streaks.py`, which produced a failed test `test_streak_increments_on_sunday - assert 1 == 2`, proving that the bug exists involving a Sunday / consecutive-day increment.

3. **How I found the root cause:** My navigation path and the files I looked at are: `routes/songs.py` -> `listen` function -> `services/streak_service.py` -> `record_listening_event` function -> `update_listening_streak` function. I was confident when I compared the docstring streak rules against the code and spotted the extra `today.weekday() != 6` condition on the increment branch.

4. **The root cause:** `datetime.weekday()` returns 6 for Sunday. The streak increment condition was guarded by `days_since_last == 1 and today.weekday() != 6` so on Sundays, the condition was False even though the user listened on the app that Saturday, resetting the streak to 1. 

5. **My fix and side-effect check:** I removed the `and today.weekday() != 6` clause so the branch became `elif days_since_last == 1`. Then, I reran `pytest tests/test_streaks.py` and confirmed first-listen, same-day, and multi-day-gap cases still behave correctly.

### Fix B

1. **Issue number and title:** Issue 2. Friends Listening Now shows people from yesterday

2. **How I reproduced it:** Ran `seed_data.py` and called `GET /feed/listening-now/<nova_id>`. Friends whose most recent listen was several hours ago still appeared, alongside the ones from 10–20 minutes ago.

3. **How I found the root cause:** My navigation path and the files I looked at are: `routes/feed.py` -> `listening_now` -> `services/feed_service.py` -> `get_friends_listening_now`. Through the SQL filter `listened_at >= cutoff`, I looked at how `cutoff` is derived and examined the `RECENT_THRESHOLD` constant. I cross-checked against `seed_data.py`, whose comments state recent = past 30 minutes, and older events (2+ hours) should be excluded.

4. **The root cause:** `RECENT_THRESHOLD` was set to `timedelta(hours=24)`, so cutoff was 24 hours in the past. Any listen within the last day satisfied `listened_at >= cutoff` and appeared in a feed that is supposed to show only who's listening right now. Events from hours earlier ("yesterday") were therefore wrongly included.

5. **My fix and side-effect check:** Changed `RECENT_THRESHOLD` to `timedelta(minutes=30)`, matching the intended window documented in the seed data file. Re-seeded and confirmed only the sub-30-minute events appear. Verified get_activity_feed is unaffected because it intentionally applies no recency filter.

### Fix C

1. **Issue number and title:** Issue 5. The last song in a playlist never shows up

2. **How I reproduced it:** I ran `pytest tests/test_playlists.py`, as a result of which `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` failed; a 5-song playlist returned only 4 songs, with "Track 5" (the last position) missing.

3. **How I found the root cause:** Traced `routes/playlists.py` -> `get_songs` -> `services/playlist_service.py` -> `get_playlist_songs`. The query correctly selects and orders all entries, so I looked at how the result was used and saw the list comprehension iterating over `songs[:-1]` instead of just `songs`. the `[:-1]` slice always excludes the last element of the list.

4. **The root cause:** The return statement sliced the query result with [:-1], which in Python excludes the last element of a list. Because the songs were ordered ascending by position, this always dropped the highest-position (most recently added) song.

5. **My fix and side-effect check:** Changed `songs[:-1]` to `songs` so all songs are included. Re-ran `tests/test_playlists.py`. All tests pass, confirming both the correct count and position ordering. Verified the ordering clause and the other functions in the file were unaffected.

### Fix D

1. **Issue number and title:** Issue 3. The same song keeps showing up twice in search

2. **This is no longer a reproducible issue:** I investigated this issue but could not reproduce it, so I did not commit a fix for it. To confirm, I ran `pytest tests/test_search.py` and the seed script; all five search tests passed against the unmodified code, and searching for a 3-tag song ("Crown Heights Anthem") returned exactly one result. The root cause of the non-reproduction is that `requirements.txt` pins `sqlalchemy>=2.0.0` and the code uses the legacy `db.session.query(Song).all()` API, which deduplicates ORM entities by primary-key identity before returning them. So even though the join produces 3 raw rows, the ORM collapses them back to one `Song` object and no duplicate ever reaches `to_dict()`.

## `git log --oneline` Screenshot

![git log --oneline Screenshot with three fix commits](image.png)
