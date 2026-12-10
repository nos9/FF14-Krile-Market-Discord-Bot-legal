# Privacy Policy

Last updated: 2026-12-10

> 한국어: [개인정보처리방침](./ko/privacy-policy)

## 1. Data We Process
To operate Discord interactions (such as slash commands, autocomplete, and button components), the Bot may temporarily process data provided by Discord, including:
- Discord user IDs
- Discord server (guild) IDs
- Discord channel IDs
- Command interaction metadata (e.g., timestamps and command options such as the item name or search keyword you enter)

The Bot does **not** read or store the content of messages sent in your server. It only requests the minimum Discord gateway access needed to receive its own commands, and does not have access to message content.

## 2. How We Use Data
The Bot uses the data described above solely to:
- Respond to commands and provide requested features
- Restrict interactive components (e.g., item search buttons) to the user who initiated them
- Maintain reliability and performance (e.g., short-lived caching, error handling, and rate-limit protection)

The Bot does not generate revenue and does not monetize user data.

## 3. Storage and Retention
All data is kept **in memory only**. The Bot does not use a database and does not write user data to files. All in-memory data is deleted whenever the Bot restarts.

- **Item search sessions** (`/아이템검색`): the initiating user's Discord user ID, the search keyword, and the search results are kept so that only that user can use the search buttons.  
  A session expires 3 minutes after the last button press and is then deleted.
- **Game data caches**: market prices, item icons, and the item name list are cached to reduce external API usage and improve performance.  
  These caches contain **game data only** and do not include any user data. Price data is kept for up to 1 hour; icons and the item name list are kept until the Bot restarts.
- **Operational logs**: the Bot records minimal operational logs (e.g., hourly usage counts, item IDs of failed lookups, and error details).  
  Logs do **not** include user IDs, server IDs, channel IDs, or search keywords. Logs are stored by the hosting provider and forwarded to a private channel accessible only to the developer, for troubleshooting purposes.

The Bot does not maintain a persistent record of user IDs and does not track users.

## 4. Data Sharing
The Bot does not sell, rent, or share user data with third parties.

- When looking up market data, the Bot sends **only item IDs** to third-party game data services (Universalis and XIVAPI). No user information is sent.
- Data is processed by Discord and by the Bot's hosting provider (Railway) as necessary to operate the Bot, in accordance with their own privacy policies.

## 5. User Rights
Because the Bot does not store user data persistently, there is normally no stored data associated with you. You may still request information about any data or request deletion by contacting the developer (see Section 7).

## 6. Changes to This Policy
This Privacy Policy may be updated at any time. Updates will be posted on this page with a revised "Last updated" date.

## 7. Contact
For questions or data removal requests, please contact the developer through the official Discord server:
[https://discord.gg/qfZ9kkeWAp](https://discord.gg/qfZ9kkeWAp)
