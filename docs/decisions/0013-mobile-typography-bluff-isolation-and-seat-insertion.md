# 0013: Mobile Dynamic Typography Scaling, Canonical Bluff Isolation Sets, and Polar Seat Insertion

**Status:** Accepted · **Date:** 2026-11-28 · **Decided by:** Engineering Team & Playtest Feedback (Izuchi, Sergey, Ivan)

## Context

During field testing of `v0.3.5` on Android mobile devices (Samsung Galaxy S25 FE, viewport width ~390px) during live community play sessions, real-world user interaction revealed four critical UX and domain logic flaws:

1. **Mobile Typography Overflow:** The fullscreen big-text modal and night flashcards utilized static Tailwind sizing (`text-6xl sm:text-8xl`), which broke on character names containing 10+ characters (e.g. `WASHERWOMAN`, `INVESTIGATOR`). In viewport widths under 400px, words clipped horizontally or wrapped with awkward hyphenation in low light.
2. **Thematic Spoilers with "Demon Bluffs" Label:** Showing bluffs to a player or a *Lunatic* (who falsely believes they are the Demon) with an explicit header reading `DEMON BLUFFS` broke game immersion and violated canonical rules. Furthermore, the token flashcards lacked ability descriptions and appended an unwanted edition string `(Trouble Brewing)`.
3. **Contaminated Bluff Randomization Pool:** The auto-roll bluff picker only filtered out roles currently in the bag (`!bagRoles.includes()`), allowing characters already assigned to physical seats at the table or designated as the Drunk's disguise to be selected as "out-of-play bluffs".
4. **Rigid Seat Appending for Travellers:** In physical pub sessions, players arriving late (Travellers) sit down wherever there is an empty chair between existing players. The application previously restricted adding Travellers strictly to the final seat index ($N+1$) and moved all Travellers to the end during digital deals.

## Decision

### 1. Dynamic Font-Size Scaling Pipeline
Implement a responsive text-scaling heuristic based on string character count in both `BigTextModal` and `FullscreenFlashcard`:
- $\text{length} > 25$: `text-2xl sm:text-4xl md:text-5xl`
- $\text{length} > 15$: `text-3xl sm:text-5xl md:text-6xl`
- $\text{length} > 9$: `text-4xl sm:text-6xl md:text-7xl` (accommodating `WASHERWOMAN` and `INVESTIGATOR`)
- $\text{length} \le 9$: `text-5xl sm:text-7xl md:text-8xl`
Combined with `break-words`, `max-w-full`, and `px-2` to strictly prevent horizontal scrolling or clipping on mobile devices.

### 2. Canonical Game Master Vocabulary
Replace all occurrences of `DEMON BLUFFS` on flashcards with the official rulebook terminology:
- **Title:** `NOT IN PLAY`
- **Subtitle:** `These characters are NOT in play`
Provide a dedicated `Include character ability description` toggle in the messaging center to flash the official ability text, while removing leaky script descriptors `(${editionLabel})`.

### 3. Strict Set-Theoretic Bluff Isolation
Calculate out-of-play bluffs through strict exclusion:
$$\mathcal{S}_{\text{bluffs}} = \mathcal{S}_{\text{good}} \setminus \left( \mathcal{S}_{\text{bag}} \cup \mathcal{S}_{\text{seated}} \cup \{ \mathcal{R}_{\text{drunkDisguise}} \} \right)$$
Only characters absent from the bag, absent from all active seats, and not currently serving as a disguise are eligible for auto-roll and selection.

### 4. Arbitrary Polar Coordinate Seat Insertion
Add `handleInsertSeat(insertIndex, isTraveller)` allowing the Storyteller to insert a regular player or Traveller adjacent to any existing player (`+ Seat next` / `🧳 + Traveller next`). All subsequent seats are sequentially renumbered while preserving clockwise angular distribution.
Refactor `handleDigitalDeal` to deal shuffled bag roles exclusively into non-Traveller seats, **preserving Travellers at their physical table coordinates**.

## Consequences

### Positive
- Zero text clipping on narrow mobile viewports down to 360px width.
- 100% adherence to official Pandemonium Institute game master rules (safe for Lunatic and Legion).
- Zero false-positive bluff allocations.
- Real-world seating flexibility matching physical room constraints.

### Neutral / Trade-offs
- Slight increase in seat array manipulation overhead, offset by small player counts ($N \le 20$).

## Links
- [ADR 0008: PWA Web Architecture](0008-pwa-web-architecture.md)
- [ADR 0009: Ghost Votes and Undo History](0009-ghost-votes-and-undo-history.md)
- [ADR 0012: Mobile-First UI/UX Refactoring](0012-mobile-first-ui-ux-refactor.md)
