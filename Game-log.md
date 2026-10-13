# Game log (PR 4)

Open **☰ menu → 📜 Game log**. Code: `src/ui/gameLog.ts`.

**What gets captured:**
- uncaught errors (`window` *error*) and unhandled promise rejections
- `console.error` and `console.warn`. These are wrapped: the log records them and they're still forwarded to the browser console
- every notification, such as shortages, low cash, tier unlocks and population milestones
- save and load results, including failed saves (for example when storage is full), new city, and settings changes
- vehicle trips with no road route, which usually means a district isn't connected to the highway

Each entry has the real time, the game date, a severity (info, event, warn or error) and a message. The log is a **ring buffer of 1,000 entries**, so the oldest are dropped.

**Buttons:**
- Severity checkboxes filter the list.
- **📋 Copy log** copies plain text with a header (game version and git commit, save version, browser user agent). It uses the Clipboard API, and falls back to a hidden textarea with `execCommand('copy')`.
- **🗑 Clear** empties the log.
