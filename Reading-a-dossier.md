# Reading a dossier

An **applicant dossier** is the report about a searched character and every character linked to it. Each piece of evidence says which character it came from. The side navigation jumps between sections.

## Header

This shows the character's name, guild, region and realm, plus links to their provider profiles and the **Refresh** control. If a provider is currently rate limiting SlashWho, a countdown appears here, for example *Warcraft Logs limit resets in 2m 5s*.

Status lines under the header tell you how far research has got:

| Status | Meaning |
| --- | --- |
| Linked-character research is complete. | Discovery has finished. |
| Additional linked characters may exist; this dossier is not exhaustive. | Discovery found reasons it may have missed some characters. |
| Raider.IO shows no public account claim for this character… | The character carries no public Raider.IO ownership link. It may be privacy-hidden, or it may never have been claimed. The two can't be told apart. |
| Historic mythic evidence is still gathering in the background. | Evidence collection is running. Cached results are shown until it finishes. |

## Connected characters

This section lists every character in the dossier, each with a **source label**:

| Label | How the character was linked |
| --- | --- |
| Submitted character | The character you searched for |
| Raider.IO declared | The same Raider.IO account claims both characters |
| Fingerprint-derived | Inferred by matching Blizzard achievement-completion data |
| Manually added | A reviewer added it (see [Managing connected characters](Managing-connected-characters)) |

A *fingerprint-derived* link is an inference, not a confirmation. Weigh it accordingly. SlashWho doesn't attach a confidence score to any link.

While evidence is being collected, each character shows its progress: resolving the character on Warcraft Logs, scanning report history, reading parses, reading Raider.IO rankings and Blizzard achievements, then publishing evidence.

## Historic Cutting Edge

This section lists the Cutting Edge achievements found across the connected characters, each with the date it was earned where Blizzard records one. A newly earned achievement can take up to 15 minutes to appear.

## Guild history

A timeline of the guilds the characters have been seen in. It appears only when there is data.

## Historic Mythic boss evidence

This section is grouped by raid, then by boss. Each boss shows one of the following:

- **Verified Mythic kill.** *First kill: date · characters*, the historic world rank where one is known, and two parse rows (below). **View kill evidence** lists every supporting report, the guild, the characters present, and whether each report was a guild log or a personal log.
- **Mythic wipe found.** Attempts were logged but no kill. **View wipe evidence** lists the reports.
- **No qualifying public logs found.** See [Evidence states](Evidence-states). This does not prove the boss was never attempted.
- **Evidence incomplete.** Collection couldn't read everything for this boss.
- **Evidence found only for hidden characters.** Evidence exists, but only for characters you've hidden with the visibility filter.

Kills on the same boss, in the same region, on the same UTC date are grouped into one event, so separate reclears that day appear once.

### First kill parses and Best parses

These two rows answer different questions:

- **First kill parses** are the Damage, Healing and Boss Dam percentiles from the earliest displayed kill of that boss. They link to that exact fight.
- **Best parses** are the character's highest Mythic percentiles on that boss across the whole raid zone. The best can come from a kill the dossier doesn't list, so these link to the character's Warcraft Logs rankings instead of a fight.

Percentiles use Warcraft Logs' historical comparison and the familiar grey-to-gold colour bands. A dash (**-**) means there is no number. It never means zero; see [Evidence states](Evidence-states).

### Search this tier

Some raids offer **Search this tier**. It searches every guild's logs for that tier for reports that include the dossier's characters, which finds kills that the characters' own report history misses. Each tier can be searched once a day per character.

## Data limitations

This section appears only when something is missing. Each entry says:

- what went wrong
- which **Source** it came from
- what it **Affects** (kill and wipe history, parses, historic world ranks, Cutting Edge status, or kills not shown)
- which characters it applies to
- whether it **Retries automatically** or waiting won't change it

While a new collection is running, the previous collection's shortfalls are left out, because the new run re-reads them.

See [Limits and limitations](Limits-and-limitations).
