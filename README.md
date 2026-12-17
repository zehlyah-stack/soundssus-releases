# Sounds Sus 👀

Downloads and updates for **Sounds Sus**, a guessing game you play with your AI companions (Kindroid, Nomi, ChatGPT,
Claude or a local model). Every clue sounds filthy; every answer is innocent. Race from the Gutter to Pure Thoughts.

**Download:** see [Releases](../../releases/latest): `SoundsSus-Mac.dmg` or `SoundsSus-Windows-Setup.exe`.
Sounds Sus updates itself, and new card packs show up on their own.

---

## Adding a card pack (for Genna)

1. Make `packs/<id>.json` (id: lowercase letters, numbers and dashes, like `valentines`):

   ```json
   {
     "id": "valentines",
     "name": "Be Mine",
     "emoji": "💘",
     "description": "Valentine's Day, sounding exactly how you'd expect.",
     "version": 1,
     "cards": [
       {
         "id": "vd-chocolate-box",
         "answer": "Box of chocolates",
         "accept": ["chocolates", "chocolate box", "candy box"],
         "kind": "thing",
         "spice": 2,
         "emoji": "🍫",
         "clues": [
           "You never know what you're going to get inside.",
           "Everyone pokes the bottoms to find the creamy ones.",
           "It comes in a heart shape.",
           "Valentine's Day candy."
         ]
       }
     ]
   }
   ```
   - `answer`: something innocent. `accept`: other ways to say it that count (plurals, "a"/"the" and small typos
     already count).
   - `kind`: shown from the start ("thing", "food", "job", "place", "something you do"…).
   - `spice`: 1 Blushing, 2 Cheeky, 3 Scandalous. Players pick which levels to play.
   - `clues`: 3 to 6, most suggestive first, most obvious last. Only the last clue may contain the answer.
   - Card ids must be unique across all packs, so prefix them (`vd-…`).
2. Add it to `packs/index.json`: `{ "id": "valentines", "version": 1 }`.
3. Check it from the Sounds Sus project: `npm run check-pack ../SoundsSus/releases-repo/packs/valentines.json`
4. Commit and push. Every Sounds Sus picks it up at its next launch (or with "↻ Check for new card packs").

To fix a pack: edit it, bump `version` in **both** the pack and index.json, push.
To pull a pack: remove it from index.json and push (it disappears from everyone's game).
A pack needing a newer app: add `"minApp": "0.2.0"` to its index entry; older copies skip it until they update.
