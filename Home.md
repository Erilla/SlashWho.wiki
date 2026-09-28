# SlashWho

SlashWho is a guild tool for researching a World of Warcraft raid applicant. Give it one character and it assembles an **applicant dossier**: the characters linked to that one, their historic Mythic boss kills and wipes, Warcraft Logs parses, Cutting Edge achievements and guild history, each attributed to the character it came from.

It is unlisted, and it is not a public API, a searchable directory or a historical character archive. You don't need an account to search or to read a dossier.

## Start here

- [Searching for a character](Searching-for-a-character) covers what to paste into the search box.
- [Reading a dossier](Reading-a-dossier) walks through each section and what its labels mean.
- [Evidence states](Evidence-states) explains why a dash is not a zero and "no logs" is not "no attempt".
- [Managing connected characters](Managing-connected-characters) covers adding, excluding and hiding characters, and linking historic names.
- [Limits and limitations](Limits-and-limitations) covers rate limits, refresh and incomplete evidence.
- [API keys](API-keys) shows how to use your own Blizzard, Raider.IO and Warcraft Logs keys.
- [Accounts](Accounts) covers what an account is for and how to manage it.
- [Removal requests](Removal-requests) explains how to ask for a character to be removed.

## Where the data comes from

| Provider | Used for |
| --- | --- |
| [Raider.IO](https://raider.io) | Declared alts (account claims), rankings |
| [Warcraft Logs](https://www.warcraftlogs.com) | Mythic kills and wipes, parses, historic world ranks |
| Blizzard | Guild rosters and achievements, including Cutting Edge and achievement fingerprints for inferring linked characters |

Everything comes from public data. A dossier reflects the moment you load it: SlashWho never stores the assembled dossier, so treat it as a view of the moment, not a record you can cite later.

## For contributors

This wiki is written for people using SlashWho. The engineering documentation (architecture, decisions, runbooks and evidence semantics) lives in the repository and is reviewed with the code. See [Developer documentation](Developer-documentation).
