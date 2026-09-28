# Evidence states

SlashWho deliberately keeps "we have a number", "we couldn't get a number" and "a number doesn't apply" apart. Mixing them up is the easiest way to misread an applicant.

## Parse values

| What you see | Meaning |
| --- | --- |
| A percentile, including **0** | Warcraft Logs returned that value. A 0 is a real result. |
| **-** (dash) | There is no value to show. Either SlashWho couldn't safely obtain it (*unavailable*), or the metric doesn't apply to the character's role on that fight (*not applicable*, e.g. Healing for a DPS). |
| A spinner (*Loading parse*) | Collection is still running and the value may yet arrive. |

**A dash is never a zero.** Don't read one as a bad parse.

A parse is only attributed to a character when the report, fight, boss, Mythic difficulty, region, realm and the character's Warcraft Logs identity all agree. A name match alone is never enough.

## Boss evidence

| What you see | Meaning |
| --- | --- |
| Verified Mythic kill | A public log shows the kill. |
| Mythic wipe found | Public logs show attempts but no kill. |
| No qualifying public logs found | Nothing public was found. **This does not prove the boss was never attempted.** Logs may be private, never uploaded, or under a name SlashWho doesn't know about (see *historic aliases* in [Managing connected characters](Managing-connected-characters)). |
| Evidence incomplete | Collection didn't finish reading this boss. Check [Data limitations](Limits-and-limitations). |

## Partial results never remove kills

When a collection runs out of budget or hits a provider error part-way through, SlashWho shows what it verified and records a limitation for the rest. A partial parse result never removes a kill that has already been verified.

## Linked characters

- **Raider.IO declared** links come from the Raider.IO account that claims both characters.
- **Fingerprint-derived** links are inferred from Blizzard achievement-completion data. They're a strong hint, not proof.
- A character with **no public Raider.IO account claim** may have hidden it or may never have claimed it. SlashWho can't tell the difference, so it keeps researching fingerprint matches either way and warns that the list may not be exhaustive.
