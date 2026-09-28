# Limits and limitations

SlashWho reads from providers that ration their APIs, chiefly Warcraft Logs, which grants a fixed number of points per hour. A large dossier can need more than one hour's worth, so evidence sometimes arrives in stages.

## Refresh

The **Refresh** button in the dossier header re-collects evidence. It's disabled while a collection is already running.

| Status | Meaning |
| --- | --- |
| Collecting… | A collection is running. |
| Re-collecting evidence | A full re-collection has started. |
| Checked for new kills | You refreshed within 15 minutes of the last collection, so SlashWho only checked for new kills. |
| *5 minutes ago* | When evidence was last collected. |

Evidence for raid tiers that have closed and settled is kept and never re-read, so refreshing mostly re-reads recent content.

## Rate limits

SlashWho applies these limits by default:

- 10 searches per hour
- 6 **Search this tier** requests per hour, and each tier once a day per character
- a generous per-minute limit on dossier reads

When you hit one, you'll see a message such as *Too many searches. Try again in N seconds.*

When a provider rate limits SlashWho, the dossier header shows a countdown, for example *Warcraft Logs limit resets in 2m 5s*, and collection resumes by itself once the limit resets.

## Data limitations

The *Data limitations* section lists anything the current evidence is missing. Common entries include:

- **Warcraft Logs is temporarily rate limited.**
- **Collection was deferred because this dossier's hourly points allowance is nearly spent.** It resumes automatically once the allowance resets. The evidence shown is partial.
- **Parse availability is partial because this dossier reached its parse request cap.** Collection resumes and fills in the rest. Verified kills are still shown.

Each entry says whether it **Retries automatically** or whether waiting won't change it. For the first kind, the dossier fills in on its own. Just come back later.

## Getting more budget

With your own API keys, a collection spends your provider allowance instead of SlashWho's shared one. See [API keys](API-keys).
