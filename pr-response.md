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

**Why:**

**How I verified:**

## Comment 3 — Missing Test
**What I did:**

**Why:**

**How I verified:**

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
