# StashSeer

Tampermonkey script for StashDB integration with Whisparr (v3 only) and/or Stash.

## What

Adds download/monitor/play buttons to StashDB scene pages. Auto-checks if scenes exist in local Stash or are available in Whisparr (v3 only). Works with either service independently — configure just one or both.

## Usage

Browse StashDB scenes, buttons show:
- **Play** - Scene exists in local Stash (Opens Stash)
- **Add Scene** - Adds Scene to Whisparr (auto-triggers search)
- **Monitored** - Already added by Whisparr, being monitored for a suitable release
- **Downloading** - Currently in queue
- **Previously Added** - Scene is Unmonitored in Whisparr. We assume it was added to Whisparr but file has since been deleted in Stash. (click to re-monitor) (Requires that "Unmonitor Deleted Movies" is set)

## Requirements

- Tampermonkey browser extension
- At least one of the following
  - Whisparr v3
  - Stash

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
