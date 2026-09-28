# API keys

By default SlashWho uses its own shared provider allowance. With your own keys, your collections use your allowance instead, which usually means evidence arrives sooner.

Open **Settings** from the menu. The page is headed **Your API keys**.

| Provider | What to enter | Where to get it |
| --- | --- | --- |
| Blizzard | Client ID and Client secret | [Blizzard developer portal](https://develop.battle.net/access/clients) |
| Raider.IO | Access key | Your Raider.IO account settings |
| Warcraft Logs | Client ID and Client secret | [Warcraft Logs API clients](https://www.warcraftlogs.com/api/clients) |

## Without an account

Enter the keys and press **Save**. They're stored **only in this browser** and sent with your requests so that SlashWho can use them for provider calls. **Clear all** removes them.

SlashWho never stores a browser key in plaintext. If a Warcraft Logs key has to wait in the queue for a background collection, it's held encrypted and only until that collection has run.

## With an account

Signed in, you can save a key to your account so it works in any browser. Enter the complete credential and press **Save account key**.

A saved key is encrypted and never shown again. The page only says *Saved in account* or *No account key saved*. Use **Replace account key** or **Remove account key** to change it.

If this browser already holds keys, the page offers to **Import browser copy**. Once you're signed in, browser-stored keys are no longer used.
