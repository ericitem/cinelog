# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Completed at the end of the project — see final section below. -->

## Comment 1 — Rename
**What I did:**
Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` (definition) and updated the two call sites in `routes/watchlist/watchlist.py` (the import and the call in `add_film()`).

**Why:**
CineLog's naming convention, documented in `CONTRIBUTING.md` under "Naming Conventions" and demonstrated by `add_to_collection()` / `remove_from_collection()` / `get_collection()` in `services/collection_service.py`, is `verb_to_noun`. `save_to_watchlist` broke that pattern and was inconsistent with its sibling service.

**How I verified:**
Ran `git grep -n "save_to_watchlist"` before and after the change — before, it showed 3 matches (1 definition, 1 import, 1 call site); after, 0 matches. Ran `git grep -n "add_to_watchlist"` to confirm the same 3 locations were correctly updated. Ran the full suite (`pytest tests/ -v`) — all 4 existing collection tests still pass, confirming the rename didn't break imports elsewhere in the app.

## Comment 2 — Deduplication
**What I did:**
Added an `AlreadyInWatchlistError` exception to `services/watchlist_service.py` and made `add_to_watchlist()` query for an existing `WatchlistEntry` (`filter_by(user_id=user_id, film_id=film_id).first()`) before creating a new one, raising `AlreadyInWatchlistError` if one exists. Also updated `routes/watchlist/watchlist.py`'s `add_film()` to catch `FilmNotFoundError` → 404 and `AlreadyInWatchlistError` → 409, matching `routes/collection.py`'s `add_film()` exactly (which previously had no error handling at all — a nonexistent film or duplicate call would have raised an unhandled exception and returned a bare 500).

**Why:**
`services/collection_service.py::add_to_collection()` already solves this exact problem for the collection feature: query first, raise a dedicated exception on a match, don't rely on the DB unique constraint to fail loudly. I matched that pattern instead of inventing a new one (e.g. upsert-and-ignore, or a DB-level `UniqueConstraint` like `CollectionEntry` has) because CONTRIBUTING.md says new functions should follow established patterns, and a differing dedup strategy between `collection` and `watchlist` would be a surprising inconsistency for anyone maintaining both. Note: unlike `CollectionEntry`, `WatchlistEntry` has no DB-level `UniqueConstraint(user_id, film_id)` — the check is purely at the service layer. I left that as-is since adding a DB constraint wasn't part of this comment's scope and would be a separate, deliberate schema change.

**How I verified:**
`pytest tests/ -v` (4/4 existing tests still pass) and manual app import check (`create_app()` boots without errors). Comment 3's new test suite (`tests/test_watchlist.py`) adds `test_add_to_watchlist_duplicate_raises`, which directly exercises this path and confirms only one entry persists.

## Comment 3 — Missing Test
**What I did:**
Created `tests/test_watchlist.py`, reusing the exact fixture pattern from `tests/test_collection.py` (`app`, `sample_user`, `sample_film` — in-memory SQLite, `create_app()`/`db.create_all()`/`db.drop_all()` lifecycle). Added three tests for `add_to_watchlist()`: `test_add_to_watchlist_creates_entry` (happy path), `test_add_to_watchlist_duplicate_raises` (Comment 2's dedup behavior), and `test_add_to_watchlist_nonexistent_film_raises` — the specifically-requested test, modeled directly on `test_add_to_collection_nonexistent_film_raises`, including reusing its `"00000000-0000-0000-0000-000000000000"` fake-ID convention.

**Why:**
The reviewer asked for the nonexistent-film case specifically, but `CONTRIBUTING.md`'s Tests section requires three cases for any new service function (happy path, duplicate/conflict, nonexistent ID) and points at `test_collection.py` as the reference. Writing only the one requested test would leave `add_to_watchlist()` under-covered relative to `add_to_collection()` and inconsistent with the project's own stated bar — so I covered all three in one pass rather than doing this piecemeal across multiple review rounds.

**How I verified:**
Reverted `services/watchlist_service.py` and `routes/watchlist/watchlist.py` to their pre-Comment-2 (`ea3dc05^`) versions in the working tree and ran a standalone script that called `add_to_watchlist()` twice with the same `user_id`/`film_id`: it raised no exception and left 2 `WatchlistEntry` rows in the DB, confirming the exact bug Comment 2 fixes and that `test_add_to_watchlist_duplicate_raises` would fail against that code. Restored both files to their committed (post-fix) state afterward and confirmed via `git status`/`git diff --stat` that only `pr-response.md` showed as modified. With the real fix in place: `pytest tests/test_watchlist.py -v` → 3/3 passed. `pytest tests/ -v` → 7/7 passed (4 collection + 3 watchlist), confirming no regressions in the collection suite.

## Comment 4 — Default Visibility
**My position:**
`WatchlistEntry.public` should default to `False` (private), and `add_to_watchlist()` / `POST /watchlist/<user_id>/add` should accept an explicit `public` flag so a user can opt in. I changed `models.py` from `default=True` to `default=False`, added a `public=False` parameter to `add_to_watchlist()`, and wired the route to read an optional `"public"` key from the request body (defaulting to `False` if omitted).

**Reasoning:**
Before this change, `WatchlistEntry.public` defaulted to `True` at the model layer, but the route never exposed a `public` field on the request body at all — meaning every caller was made public *without ever being asked*. That's the core problem: a default only represents a real choice if the caller had the option to choose otherwise. Here, nobody had that option, so `public=True` wasn't really "the user's default preference," it was a silent, unavoidable side effect of calling the endpoint.

A watchlist entry also carries different privacy weight than a `CollectionEntry`. Collection represents a completed, past action ("I watched this and can rate it") — it's a factual record. A watchlist entry represents *intent* ("I'm curious about this and haven't committed to it yet"), which can expose more about a user's taste, curiosity, or the topics they're privately considering before they've decided whether to associate themselves with that film publicly. Defaulting the more sensitive, less-finalized signal to public is the riskier direction to default in.

CineLog also has no frontend yet (per `README.md`, the API is consumed via `curl`/tests only) and this feature has not shipped to real users — it's still in PR review. That makes this the cheapest possible moment to choose the safer default: there's no existing public consumer relying on `public=True`, so there's no backward-compatibility cost to fixing it now, whereas shipping `public=True` first and flipping it later would silently change the visibility of data that real users already created.

**Tradeoff acknowledged:**
The strongest argument against my position: CineLog is explicitly a *community* film-tracking app, and defaults are sticky — most users never change them. If watchlist entries default to private, the feature may end up functionally private for nearly everyone, which undercuts the social-discovery value (seeing what your friends want to watch) that a "community" app is supposed to provide. I'm accepting that tradeoff deliberately: I'd rather under-deliver on discoverability at launch (a product/growth problem, fixable later with onboarding prompts, a "make your watchlist public" nudge, or a changed default backed by real usage data) than over-expose users' unconfirmed intent by default (a trust problem that's much harder to walk back once it happens once).

## Comment 5 — Sort Order
**My position:**

**Reasoning:**

**Engagement with the reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**

**How I resolved it:**

**How I verified that no conflict remains:**

## Stretch Features
<!-- Include only completed stretch work -->

## PR Description
<!-- Complete before submission -->
