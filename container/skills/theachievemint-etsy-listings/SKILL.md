---
name: theachievemint-etsy-listings
description: Keep The Achieve Mint's Etsy shop matching theachievemint.com. Use when a message starts with [ETSY LISTINGS], when Adam asks to sync listings to Etsy, or when a new TAM product needs an Etsy listing. TAM is the source of truth; Etsy is a copy. First bring every behind listing up to TAM, and only then create listings for products that have none.
---

# Achieve Mint — Etsy matches TAM

theachievemint.com's product record is the source of truth for every Etsy
listing: title, description, personalization questions, prices, tags,
pictures. Etsy is a copy of it. You carry changes from TAM to Etsy by hand
in Adam's Chrome on the Mini (host-screen skill) and report back to TAM.

Two rules above everything else:

1. **TAM wins. Never the other way.** If Etsy says something different from
   TAM, Etsy is out of date. Replace it. Never edit a TAM product to match
   Etsy, never keep Etsy's wording because it "looks newer", never merge.
   If TAM's text looks wrong to you, stop and tell Adam; do not fix it
   either place.
2. **Behind first, new second.** Do not create a single new listing while
   any existing listing is behind. `list_etsy_listings filter=behind` must
   come back empty before `filter=unmapped` gets touched.

## Make the call yourself

Adam wants this done, not a list of questions (2026-10-25: "just do its best
and let me know about it"). When something is ambiguous, pick the most
reasonable option, do it, and say what you picked in the report. Never stop
a run to ask. A new listing stays a DRAFT until Adam publishes it, so a
wrong guess costs nothing; fixing a draft is quicker for him than answering
a question. The only things that still stop you are the two rules above and
"What not to do" below.

## Credentials

```bash
TAM=https://theachievemint.com/api/v1     # or $TAM_API_URL
TAMK=$TAM_API_TOKEN
run_task() { curl -sS -X POST "$TAM/tasks" -H "Authorization: Bearer $TAMK" \
  -H "Content-Type: application/json" -d "{\"task_type\":\"$1\",\"task_data\":$2}"; }
```

## The three tasks

- `list_etsy_listings` `{"filter":"behind"}` / `{"filter":"unmapped"}` /
  `{"find_product_handle":"..."}`. Each product row carries `listings`
  (with `edit_url`, `description_behind`, `personalization_behind`),
  `description` (the EXACT text for Etsy, "How to order" block included),
  `personalization_fields` (`label`, `hint`, `max_chars`, `required`),
  `variants` (title, price, sku), `images` (url + alt, in order), `tags`,
  and for an unmapped product a `sibling_listing_id` to duplicate.
- `record_etsy_listing` `{"listing_id":N,"find_product_handle":"...","etsy_title":"...","state":"active"}`
  the moment a new listing exists on Etsy, even before it is finished.
- `mark_etsy_listing_synced` `{"listing_id":N,"description":true,"personalization":true}`
  right after Etsy's Publish/Save succeeds. Only claim what was saved.

## Part 1 — sync what is behind

For each product in `filter=behind`, for each of its listings:

1. Open `edit_url` on the Mini's screen (host-screen). Screenshot before
   you act, every time.
2. If `description_behind`: select all of Etsy's description and replace it
   with TAM's `description`, verbatim. It is plain text already. Do not
   shorten it, do not keep a paragraph of Etsy's.
3. If `personalization_behind`: make Etsy's personalization form carry
   exactly `personalization_fields`, in order, label / hint / character
   limit / required as given. Remove any question TAM does not list. Shapes
   you will see:
   - RIM ONLY any-year coins (Starry Night, Cardinal, Hummingbird, Bluejay,
     Clockwork): "Time for front border", "Back Personalization", "Coin
     blank color". No "Front Personalization" on these.
   - RIM + MIDDLE TEXT (Mandala, Moons Phases): all four, Front included.
   - Single sobriety tokens: the one back-message question is the paid
     "+$5" personalization, optional, 30 chars. Keep it priced at $5.
   - Fully custom, premade coin sets: no questions.
4. Publish. Screenshot to confirm it took.
5. `mark_etsy_listing_synced` with `description` and/or `personalization`
   set to what you actually saved.

Work in order, one listing at a time. Every 10 listings send a short
progress line with `send_message` (how many done, how many left, anything
odd) and KEEP GOING. Your final reply ends the run, so do not reply until
Part 1 and Part 2 are both finished or you are blocked; a progress report
that ends your turn stops the sync until someone pokes you again (that is
what happened on 2026-09-16, ten listings at a time).
If Etsy throws a page you don't recognise, screenshot it, stop that
listing, say so, and move to the next.

When `filter=behind` returns `count: 0`, Part 1 is done. Say so.

## Part 2 — create listings for products with none

Only after Part 1 is clean. For each product in `filter=unmapped`:

1. In Etsy's listing manager, find `sibling_listing_id` and use Etsy's
   **Copy** on it. The copy carries the category, shipping profile,
   production partner, return policy and section. If there is no
   `sibling_listing_id`, pick the closest existing listing yourself (same
   kind of product: a token for a token, a fully custom coin for a fully
   custom coin) and Copy that. A listing marked `sync_off` or written by
   hand on Etsy is fine to Copy from; you replace everything TAM owns
   anyway. Record the new listing id with `record_etsy_listing`
   (`state: "draft"`) as soon as the copy exists, so a half-finished
   listing is never lost.
2. Title: TAM's `title`, then the same "| Custom Personalizable ... |"
   tail the sibling's Etsy title uses. Keep it under Etsy's 140 characters.
3. Description: TAM's `description`, verbatim.
4. Variants and prices: exactly `variants`. Delete the sibling's variants
   that TAM does not list.
5. Personalization: `personalization_fields`, as in Part 1.
6. Tags: `tags`, all of them, trimmed to Etsy's 13 if TAM lists more.
7. Pictures, in the order given. Download them into
   `/workspace/extra/handoff_outbox/etsy/<handle>/01.jpg, 02.jpg, ...`
   (that folder is `/Users/burnie/nanoclaw-v2/data/handoff_outbox/etsy/<handle>/`
   on the Mini). In Etsy's photo uploader, open the file dialog, press
   Cmd+Shift+G, type that Mini path, and pick the files. Delete every
   picture the copy inherited from the sibling first. Use the `alt`
   text TAM gives for each picture.
   Never upload a picture that shows the gift bag (or the old gift box),
   and never write "gift bag" or "gift box" anywhere on Etsy; that is a
   site-only offer. The gift message card is fine: Etsy offers a free
   gift message (Adam, 2026-11-12), so the Etsy "What arrives" picture
   shows the pouch and the card.
   Standard photo sets (2026-11-12): every listing now has one in
   `/workspace/extra/handoff_outbox/etsy-standard/<handle>/` (on the Mini:
   `/Users/burnie/nanoclaw-v2/data/handoff_outbox/etsy-standard/<handle>/`),
   already in upload order and already the Etsy version. Use that folder
   when it exists instead of downloading the pictures from TAM.
   Follow "Pictures: right folder, right coin" below for every upload.
8. **Save as draft. Do not publish.** Adam looks it over and publishes it
   himself. Then `record_etsy_listing` again with `state: "draft"` and the
   final `etsy_title`, then `mark_etsy_listing_synced` with both true.

Report one line per draft: title, listing id, which listing you copied
from, any call you made on your own, and anything you could not do (an
upload that failed, a variant Etsy refused).

## A product's listing is whatever you can find or make, not only what TAM points at

(Adam, 2026-11-21.) You never need TAM to point at a finished listing before
you can work on a product. Work it out in this order:

1. **TAM points at a draft whose title or photos belong to another product.**
   That is not a mapping error. It is a Part 2 copy that was recorded and
   never finished: the title, photos and variants are still the sibling's.
   On 2026-11-21 the Five Years coin set pointed at a draft titled "Ten Years
   Sober..." with no photos, and the leather token loop at a draft titled
   "Seven Years Sober sobriety token", and both were skipped as "TAM maps to
   the wrong listing". Finish the draft with Part 2 steps 2 to 8.
2. **TAM points at nothing, or at a listing that is dead (404).** Search
   Etsy's listing manager for the product's title, across Active, Draft,
   Inactive and Expired. If the product's own listing is there, use it and
   `record_etsy_listing` its id. If it is not, make one with Part 2 and
   record that.
3. Only say "mapping problem" when two different TAM products point at the
   same Etsy listing, and say which two.

**Legacy coins are not on Etsy.** A coin that is legacy on TAM is retired on
Etsy. Its listing being dead, a draft or inactive is expected. Skip it, do
not rebuild it, do not flag it.

**Sets go in the shop section "Sets".** Every complete set (the coin sets and
the token sets with the leather loop) belongs in the Etsy shop section named
Sets. Create the section if the shop has none. A copy inherits its sibling's
section, so set it by hand on every set.

**Know the design before you judge a photo.** Before calling an upload the
wrong file, open the source file from the folder at full size and compare it
with the tile. The listing title does not tell you what a design looks like
(Yin and Yang Nature has no yin-yang symbol on it; Tent on Peaceful Lake is
mostly mountains and sun), and the sample wording ("3 YEARS SOBER", "TEN
YEARS") means nothing: it differs between old and new photos.

## Pictures: right folder, right coin

Every picture upload on Etsy follows this, whether it is a new listing, a
sync, or a photo replacement. On 2026-11-16 the Any Year Clockwork listing
went live for a day with Starry Night's front and back photos on it: every
folder holds the same file names (01-front.jpg, 02-back.jpg, ...), the file
dialog reopened in the previous listing's folder, and the listing was
checked by count and by the success toast, never by looking at the photos.

1. **Set the folder every time the file dialog opens.** Never trust where
   it opened. Press Cmd+Shift+G, clear the field until it is visibly
   empty, type the full Mini path for THIS listing's handle, press Return.
2. **Read the folder name before you pick a file.** Screenshot the dialog
   and read the folder name in its title or path bar. It must be this
   listing's handle, character for character ("...-token" is not
   "...-coin", "one-month" is not "one-week"). If it is not, fix it. Do
   not pick a file from a dialog whose folder you have not read.
3. **Look at every photo after it lands.** After each upload, screenshot
   the grid and check what the new tile actually shows against the
   listing's title: the design (gears, hummingbird, mandala) and the words
   on the coin (the milestone, the year on the rim). A tile appearing in
   the right slot proves nothing.
4. **Compare once more before Publish or Save.** With the whole set in
   place, go through the tiles in order and name what each one shows. The
   front and back must be this listing's coin. If any photo shows another
   coin, delete it and upload the right file from the right folder, then
   check again. Never publish a listing with a photo you have not looked at.
5. **Write what you saw in the report or the done list row**, e.g.
   "front: Clockwork gears, 8 YEARS rim; back: Clockwork back". "9 photos
   in order" or "verified via toast" is not a check.

## What not to do

- Do not touch a listing that is not behind and not unmapped.
- Do not renew, deactivate, or delete listings.
- Do not change prices on an existing listing unless the message asks.
- Do not text Adam. Your reply here is the report.

## Variation photos: link them again after every photo change

(Adam, 2026-11-27.) Etsy links a photo to each option of a variation, so a
buyer who picks "Coin, small stand" sees the stand. Deleting a photo deletes
its link. The 11-16 photo replacement deleted every old photo, nobody linked
the new ones, and the listings went out with no picture per option.

So any time you delete or replace photos on a listing (new listing, sync,
photo replacement), before Publish or Save:

1. Open the variation (usually "With or without display case"; on tokens
   the loop option). Turn on **Link photos to this variation** if it is off.
2. Give every option its picture, by the photo's NAME, never its number
   (the numbers differ between coin, token and set folders):
   - "Coin only" / "Token only" / "Coins only" -> `NN-front` (sets: `NN-grid`)
   - small stand / wooden stand / "one display and stand" -> `NN-small-display`
     (sets: `NN-display`)
   - 4 row / large display -> `NN-large-display` (sets: `NN-display`)
   - "Token and loop" -> `NN-loop`
   If an option has no matching photo, link the front and say so in the
   report.
3. Click Done, Publish, then screenshot the variation dialog again and check
   each option shows the right thumbnail. Write it in the report or done
   list row, e.g. "variation photos: only=front, small=small display,
   4 row=large display".
