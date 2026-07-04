# Mixtape - submission.md

## AI Usage

I used AI tools a lot during the codebase orientation section. I found it incredibly useful in explaining the core modules (`app.py` & `models.py`) and summarizing the route and service logic in `/routes` & `/services`. 

For example, I used the AI to explain the functionality of `models.py`. It explained that the module contained the SQLAlchemy models for all the relevant entities in the app (`User`, `Song`, `Playlist`, etc.) as well as the association tables we need for constructing relationships between entities (`friendships`, `playlist_entries`, and `song_tags`). I verified this by skimming through the code as well.

I also used AI to help trace the data flow that occurs when a user rates a song. It helped me to break down the entire workflow: from the endpoint being hit, to the service call, to the creation (or update) of the relevant Rating entry. This helped me to get an understanding of how I should be tracing the logic which helped me a lot during the root cause analysis.

However, I didn't use much AI for identifying the root cause. I just started from the symptom (i.e. the endpoint) and followed the function calls from the endpoint to the service which always eventually led me to the root cause.

After implementing my fix, I would use AI to validate it if necessary. For example, if the issue did not have an already targeted test case in `/tests`, I would have AI execute some HTTP requests to test the functionality. To ensure the tests were meaningful, I reviewed the requests that it was sending looking to see that it was testing the correct behavior and that the results were as expected.

As AI was mostly used for explaining and summarizing already existing code, I did not have any cases where I found the AI had incorrect or incomplete output. I mainly checked the AI's summaries and explanations by walking through the code myself, using the AI's output as a guide. I also found that because the bugfixes were small, AI code generation was either unnecessary or very simple (in which case, it didn't make a mistake). 

---

## Codebase Map

### Root Modules

**`app.py`**

This module contains the Flask app factory. It sets up the shared SQLAlchemy database instance, configures the app, and registers the four Flask blueprints in `/routes` under their respective URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`).

---

**`models.py`** 

This module defines the 7 SQLAlchemy models and 3 association tables used in the Flask app.

| Model | Description |
|---|---|
| `User` | An account: username, email, and streak-tracking fields (`listening_streak`, `last_listened_at`). It holds relationships to every other model (the songs a user has shared, ratings and listening events they've logged, notifications they've received, playlists they've created, and their friends). |
| `Tag` | A simple lookup table, just an id and a unique `name`, used to categorize songs. |
| `Song` | A shared track: title, artist, optional album/genre, who shared it (`shared_by`) and when, plus an optional free-text `share_note`. Linked to its `ratings`, `listening_events`, and `tags`. |
| `ListeningEvent` | A timestamped record that a specific user listened to a specific song. This is the row created on every "listen" action, and it's what streaks and feeds are both derived from. |
| `Rating` | A user's 1–5 score for a song, with a database-level unique constraint on (`user_id`, `song_id`) so a user can only have one rating per song (re-rating updates the existing row). |
| `Playlist` | A named playlist created by a user, optionally marked `is_collaborative` to allow other users to add songs. Its song list is ordered. |
| `Notification` | A notification for a user: a `notification_type` string, a human-readable `body`, and a `read` flag. Created as a side effect of other actions (e.g. someone adding your shared song to a playlist). |

| Association Table | Description |
|---|---|
| `friendships` | A symmetric many-to-many link between users, used for constructing the `User.friends` relationship. |
| `song_tags` | A many-to-many link between songs and tags, used to categorize songs with the tag names on `Song.tags`. |
| `playlist_entries` | A many-to-many link between playlists and songs, extended with `position` (to keep the song list ordered), `added_by` (who added the song), and `added_at` (when it was added). |

---

### `/routes`

The following are Flask blueprints that parse the HTTP request, call a service function, and return a structured JSON response. All service calls are wrapped in a `try/except ValueError` block, which allows the route to convert the domain errors into a `400` or `404` JSON error response.

| Module | Description |
|---|---|
| `users.py` | Endpoints for getting a user, getting a streak, listing a user's notifications, and marking a user's notification as read. |
| `songs.py` | Endpoints for searching songs, getting a song's details, rating a song, and recording a listening event. |
| `playlists.py` | Endpoints for creating a playlist, getting a playlist's details, listing a playlist's songs, and adding a song to a playlist. |
| `feed.py` | Endpoints for getting the friends' listening now feed, and the general activity feed. |

---

### `/services`

The following modules hold the app's business logic: querying and mutating models, enforcing business rules, and raising errors when a request can't be fulfilled. The routes call these service functions directly rather than touching the database themselves.

| Module | Used By | Description |
|---|---|---|
| `streak_service.py` | `users.py`, `songs.py` | Tracks and updates a user's listening streak. |
| `notification_service.py` | `users.py`, `songs.py`, `playlists.py` | Creates, lists, and marks notifications as read; also handles song ratings. |
| `playlist_service.py` | `playlists.py` | Creates playlists, retrieves their metadata and songs, and lists a user's playlists. |
| `search_service.py` | `songs.py` | Searches songs by title/artist and fetches song details. |
| `feed_service.py` | `feed.py` | Builds the friends' listening now and general activity feeds. |

---

### Example Data Flow: A user rating a song

When a user rates a song, they hit the `POST /songs/<song_id>/rate` endpoint in `routes/songs.py`. 

The endpoint parses the HTTP request for a `user_id` and `score` (returns 400 if either is missing), and uses the information to call `notification_service.rate_song()`. 

The `notification_service.rate_song()` function first validates input: checks the score (must be between 1 and 5), and ensures the song and the user exist. If the input is valid, it checks if the user has already rated this song before. If a rating exists, we update the existing rating, otherwise we create and insert a new rating to the database and commit. 

We return the new (or updated) rating as JSON with HTTP code `201`.

---

### Patterns

The following are some of the patterns I noticed in the codebase:

- **Layering:** All routes in the app call service functions. The routes handle the input parsing and response. The services handle all business logic and directly mutate and access the database. The routes never touch the database. 
- **Error Handling:** The service functions raise a `ValueError` when a request can't be fulfilled (a user is missing, a score is invalid, a playlist doesn't exist, etc.). The routes catch it in their `try/except` block and convert it to a `400` or `404` JSON response. 
- **Serialization:** A majority of the models define their own `to_dict()` method, so routes and services never hand-build response dictionaries. They just call `.to_dict()` on whatever model instance they have. 

---

## Root Cause Analysis

The following subsections are root cause analysis entires for a specific issue. 

Each entry contains the following information: issue number + title, bug reproduction, approach to identifying the root cause, the actual root cause, the bug fix + check for side effects.

---

### Issue \#1: My listening streak keeps resetting

**How I reproduced it:** 

I had ran the entire test suite when I was exploring the codebase to create the codebase map. I noticed the failing test `test_streak_increments_on_sunday` in `tests/test_streaks.py`, which pointed me to the bug. The test simulates a user listening on Saturday (streak becomes 1), then listening again on Sunday (streak should become 2, since Sunday is a consecutive day). Instead, the streak stayed at 1. I read through the test case's code and saw that this exactly reproduces the bug reported by the user. 

**How I found the root cause:**

I started at the `POST /<song_id>/listen` endpoint in `routes/songs.py`, which calls `record_listening_event()` in `services/streak_service.py`. I read through the function definition and saw that it calls `update_listening_streak()`. As I read through `update_listening_streak()`, I noticed the `if-elif-else` block that handles the streak logic, and found the root cause in the branch that handles incrementing the streak on consecutive-day listens.

**The root cause:**

The consecutive-day `elif` branch was guarded by an additional check: `today.weekday() != 6`. This extra check meant that if a user listened on a consecutive day and that day happened to be a Sunday (`weekday() == 6`), the streak would fall through to the `else` branch and reset the streak to 1 instead of incrementing. This condition serves no purpose and directly contradicts the function's docstring contract, which states the streak should simply increment when the user listened yesterday.

**My fix and side-effect check:**

To fix this bug, I removed the `and today.weekday() != 6` clause so the condition is simply `elif days_since_last == 1`, which matches the function's documented streak rules in the docstring. In order to validate the bug was fixed, I re-ran the `test_streak_increments_on_sunday` test case, which now passes. To ensure that my bugfix did not cause any side-effects, I re-ran the entire test suite and used the view all references function in VS Code to check what other functions use `update_listening_streak()`. The entire test suite passed, and no other functions besides `record_listening_event()` used `update_listening_streak()`, so I didn't need to check anywhere else for side-effects besides running the test suite.

---

### Issue \#4: I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** 

I first checked `darius`'s notifications by hitting their notification endpoint, which returned that they had 0 notifications. I then rated "Golden Hour" (a song shared by `darius`) as `nova` (`darius`'s friend). The rating request completed successfully, and I checked `darius`'s notification list again using the endpoint. It returned that `darius` had 0 notifications again, confirming that rating a friend's song doesn't produce a notification, exactly as the bug report by the user describes.

**How I found the root cause:**

I started at the `POST /<song_id>/rate` endpoint in `routes/songs.py`, which calls `rate_song()` in `services/notification_service.py`. I read through `rate_song()`'s function definition and saw that it validates the score, looks up the song and the rater, and creates or updates the `Rating` row, but never does anything related to notifications. To compare, I looked at `add_to_playlist()` (since the bug report mentions adding to a friend's playlist generates a notification). `add_to_playlist()` correctly notifies a song's sharers when their song is added to a playlist using a `create_notification()` call at the bottom after committing to the database. This function call is entirely missing from `rate_song()`. 

**The root cause:**

The notification was never created via a `create_notification()` function call. As I found by comparing `add_to_playlist()` and `rate_song()`, the root cause is the missing function call that creates the notification. The rating is correctly completed, but the notification that follows was never implemented.

**My fix and side-effect check:**

I added a `create_notification()` call at the end of `rate_song()`, guarded the same way as in `add_to_playlist()` so the sharer isn't notified about their own rating (`if song.shared_by != user_id`), using a `notification_type` of `"song_rated"`. I verified the fix by repeating the reproduction steps: I checked `darius`'s notifications before and after rating "Golden Hour" as `nova`, and this time saw a new notification appear after rating. I also re-rated the same song as `nova` and confirmed a second notification was recorded for the re-rating. To check for side effects, I ran the full test suite (all tests passed) and used the view all references in VS Code to confirm `rate_song()` is only called from the `/rate` route, so no other callers are affected by the change.

---

### Issue \#5: The last song in a playlist never shows up

**How I reproduced it:** 

To reproduce the bug, I created a playlist as one of the test users, added 3 songs to it via the `POST /<playlist_id>/songs` add-song endpoint, and then listed the playlist's songs using the `GET /<playlist_id>/songs` endpoint. The response only contained 2 songs instead of 3, exactly reproducing the bugged behavior described in the user's report.

**How I found the root cause:**

I started at the `GET /<playlist_id>/songs` endpoint in `routes/playlists.py`, which calls `get_playlist_songs()` in `services/playlist_service.py`. I read through `get_playlist_songs()`'s function definition and traced the query it builds: it joins `Song` against the `playlist_entries` association table, filters by `playlist_id`, and orders the results ascending by `position`, which all looked correct. At the end of the function definition, I found where the returned list is built which showed me the root cause.

**The root cause:**

The final line of `get_playlist_songs()` builds the response list with `[song.to_dict() for song in songs[:-1]]`. The `songs[:-1]` slice drops the last element of the ordered `songs` list before serializing, so no matter how many songs are in a playlist, the last one (by `position`) is always silently excluded from the response. This contradicts the function docstring which outlines that it should return all songs in the playlist.

**My fix and side-effect check:**

I removed the `[:-1]` slice so the function returns `[song.to_dict() for song in songs]`, serializing every song the query returns. I verified the fix by repeating the reproduction steps: creating a playlist, adding 3 songs, and listing its songs again. This time the response correctly contained all 3 songs in position order. To check for side effects, I ran the full test suite (all tests passed, including `tests/test_playlists.py`) and used the view all references function in VS Code to confirm `get_playlist_songs()` is only called from the `/<playlist_id>/songs` route, so no other callers are affected by the change.

---

## Git Log (bugfix/mixtape)

![git log --oneline commit history](gitlog.png)