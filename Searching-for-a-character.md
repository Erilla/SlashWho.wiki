# Searching for a character

The search box is in the header of every page. Type or paste into **Character/URL**, then press the magnifier (**Research applicant**).

## What you can enter

| Input | Example |
| --- | --- |
| Raider.IO character URL | `https://raider.io/characters/eu/silvermoon/Ryii` |
| Warcraft Logs character URL | `https://www.warcraftlogs.com/character/eu/silvermoon/ryii` |
| Warcraft Logs character ID URL | `https://www.warcraftlogs.com/character/id/12345678` |
| A plain character name | `Ryii`, then choose **Realm** and **Region** |

- A pasted URL fills in the realm and region for you.
- When you type a name instead of a URL, **Realm** and **Region** fields appear. The region defaults to EU; US, KR and TW are also available.
- URLs must be `https` and must not carry a query string (`?…`) or a fragment (`#…`). Copy the plain profile address.
- A Warcraft Logs ID URL is looked up on Warcraft Logs first. If that lookup fails, enter the name and realm instead.

## What happens next

Searching opens the character's dossier straight away and starts research in the background. The dossier fills in as linked characters are discovered and evidence is collected. See [Reading a dossier](Reading-a-dossier).

The home page lists your **Recent searches**, each marked *In progress* or *Completed*.

## Error messages

| Message | Meaning |
| --- | --- |
| Enter a valid character URL, or character name, realm, and region. | The input isn't a recognised URL, or the realm or region is missing. |
| The character was not found. | No such character exists upstream, or it has been removed from SlashWho (see [Removal requests](Removal-requests)). |
| No Warcraft Logs character has that ID. | The ID in a `character/id/…` URL doesn't exist. |
| Warcraft Logs could not be reached. Enter the character's name and realm instead. | The ID lookup failed. Search by name instead. |
| Character data is temporarily unavailable. | A provider is having problems. Try again later. |
| Too many searches. Try again in N seconds. | You've hit the search rate limit. See [Limits and limitations](Limits-and-limitations). |
