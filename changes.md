# SmartBuff changes

## r1.021226 - 2026-12-02

- Paladin assignment: secret `UnitClass` tokens are no longer used as table keys (`SMARTBUFF_PaladinAssignmentAllows` / class & role lookups), fixing Forever's "attempted to index a table that cannot be indexed with secret keys" error while scanning blessings.

## r1.011226 - 2026-12-01

- Raid missing buffs / No raid buffing: roster units are no longer dropped from scan lists when `GetRaidRosterInfo` short names disagree with realm-qualified `UnitName`; self detection uses `UnitIsUnit`. Secret `UnitIsPVP` on group members no longer skips them. `IsSpellInRange` nil on party/raid falls through to `UnitInRange` instead of silent out-of-range. 
- Warlock Create Healthstone: full-health check no longer compares secret `UnitHealth` values (login error spam).

## r1.301126 - 2026-11-30

- Paladin seals: duration corrected from 30 minutes to 30 seconds (`0.5`).
- Righteous Fury: duration corrected from permanent (`-1`) to 30 minutes.

## r1.291126 - 2026-11-29

- Fixed buffing in 10-man groups (e.g. UBRS): unit lists now follow live group shape (`IsInRaid` / `IsInGroup`) instead of template name alone, so party-instance raids no longer only see your subgroup. Party-instance autoswitch prefers Raid when already in a raid. Template dropdown and leaving combat rebuild unit lists.
- Paladin assignment sync: addon whispers skip offline group members (`UnitIsConnected`), avoiding "No player named ... is currently playing" spam.
- `IsLFGGroup` no longer calls `GetLFGMode()` without a category (Forever usage error).

## r1.271126 - 2026-11-27

- Forever Mage Comprehension scrolls: familiars (Rat / Frog / Cat), Scroll of Comprehension, and weapon imbues (e.g. Imbue Striking, Lesser Flame, Precision). Familiars share a link so one familiar covers the others. Imbues only apply to the correct weapon type (staff / dagger / sword) and detect via imbue spell name when the scroll icon does not match the weapon enchant icon.
- Magical Awareness from Arcane Censer (Alliance) and Elemental Attractor (Horde): 2-hour Unstable Magic detection buff.
- Non-English clients: shaman weapon imbues (Flametongue, Windfury, Rockbiter, Frostbrand) and other weapon buffs no longer depend on localized subtype/name strings. Equipped weapons are checked by item class/subclass ID; imbue presence uses spell ID (and full localized tooltip name) instead of English-only "Weapon" short-name matching. Generic "hand has an enchant" no longer skips casting the requested imbue.
- Weapon imbue detection: Forever enchant info has no spell ID, so presence is matched by enchant icon ↔ spell texture (all known ranks), then aura/tooltip. Stops re-apply spam after a successful cast on non-English clients. Shaman weapon imbue duration set to 60 minutes (Forever).

## r1.041126 - 2026-11-04 20:37

- Release for World of Warcraft: Forever. This is a big update in terms of file structure, functions, and so on, so it is strongly advised that you completely clear your SmartBuff WTF Lua files if you previously tried a Classic Era version on Forever. As always, join Discord and report any errors you encounter.

## r1.191026 - 2026-10-19 13:55

- Kings no longer treats Mark of the Wild or Gift of the Wild as the same buff. Wisdom no longer treats Arcane Intellect or Arcane Brilliance as the same buff. In Forever those auras stack, so the old links were skipping the cast. Each spell now links only to its own greater version.

## r1.191026 - 2026-10-19 14:02

- Spells that `C_Spell.IsSpellUsable` reports as not usable are no longer queued. The old test never ran because `not` bound tighter than `==`.
- Druid form checks compare spell names, so Moonkin can still buff and cat-only Track Humanoids is allowed only in Cat Form.
- Thorns uses rank levels 6, 14, 24, 34, 44, and 54 instead of always the highest rank.
- An aura with no remaining time is treated as ready to rebuff instead of having hours left.
- Sharpening stones and weightstones match the item name, and weapon subtypes match both singular and plural names. A missing weapon link no longer stops the buff check.
- The in-combat cast sequence is written while still out of combat and kept when combat lockdown blocks a new stamp.
- Conjured-item icons fall back to the item texture, and buff-timer resets no longer write a global `n`.

## r1.191026 - 2026-10-19 14:16

- Scroll zoom returns after a buff lands. An aura with no clock time was treated as expired, so every scroll still tried to cast it and the camera stayed locked. A real future expiration still uses the rebuff window.

## r1.191026 - 2026-10-19 14:24

- Scroll zoom works again after the first buff. The in-combat cast sequence was being written onto the scroll-wheel button while out of combat, so later scrolls ran that macro instead of zooming. The sequence is only stamped when combat starts. A wheel click that does not report key-down no longer keeps the camera locked.
