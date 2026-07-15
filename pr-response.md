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

**Reasoning:**

**Tradeoff acknowledged:**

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
