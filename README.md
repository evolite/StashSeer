# StashSeer

Tampermonkey script for StashDB integration with Whisparr (v3 only) and/or Stash.

## What

Adds download/monitor/play buttons to StashDB scene pages. Auto-checks if scenes exist in local Stash or are available in Whisparr (v3 only). Works with either service independently — configure just one or both.

<img width="387" height="47" alt="image" src="https://github.com/user-attachments/assets/78c11c47-ca63-4d04-840a-c88a70dc0336" />

## Usage

Browse StashDB scenes, buttons show:
- **Play** - Scene exists in local Stash
- **Not in Stash** - Scene not found in Stash (shown when only Stash is configured)
- **Download** - Available to download via Whisparr
- **Monitor** - Enable monitoring (auto-triggers search)
- **Monitored** - Already being monitored
- **Downloading** - Currently in queue
- **Previously Added** - Scene was added to Whisparr but file was deleted in Stash (aslong as "Unmonitor Deleted Movies" is set) (click to re-monitor)
- **Not Configured** - Neither service is configured (click to open Settings)

   <img width="761" height="107" alt="image" src="https://github.com/user-attachments/assets/de1f687c-8fd8-470b-8115-2ffd15ab5803" />


## Requirements

- Tampermonkey browser extension
- Whisparr v3 (only v3 is supported) — optional
- Stash — optional
- At least one of the above must be configured

## Setup

1. Install Tampermonkey
2. Add `stashseer.js` to Tampermonkey
3. If using Whisparr: Settings → Media Management → File Management → Enable **Unmonitor Deleted Movies**
4. Visit StashDB.org → Click any scene
5. Click **Settings** button → Configure one or both services:
   - **Whisparr v3** URL + API key + Root Folder(s) (if multiple root folders, you'll be prompted to choose when adding scenes)
   - **Stash** URL + API key
   - Cloudflare Zero Trust credentials (if using):
     - CF-Access-Client-Id
     - CF-Access-Client-Secret
     - Enable Cloudflare for Whisparr and/or Stash as needed
6. If using Cloudflare Zero Trust, ensure your application settings allow stashdb.org in CORS settings


---

*Code is AI generated*
