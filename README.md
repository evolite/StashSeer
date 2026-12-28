# StashSeer

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/evolite/StashSeer/badge)](https://scorecard.dev/viewer/?uri=github.com/evolite/StashSeer) [![Quality gate](https://sonar.slashdir.net/api/project_badges/measure?project=StashSeer&metric=alert_status&token=sqb_3e485e7ea8412904a2955ed7912e1402a3686460)](https://sonar.slashdir.net/dashboard?id=StashSeer) [![Security rating](https://sonar.slashdir.net/api/project_badges/measure?project=StashSeer&metric=security_rating&token=sqb_3e485e7ea8412904a2955ed7912e1402a3686460)](https://sonar.slashdir.net/dashboard?id=StashSeer)

Tampermonkey script for StashDB integration with Whisparr (v3 only) and/or Stash.

Adds buttons to StashDB to download content with Whisparr. Auto-checks if scenes already exist in local Stash. Works with either service independently — configure just one or both.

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
  - [Whisparr v3](https://github.com/Tom-Estes/Whisparr-v3)
  - [Stash](https://github.com/stashapp/stash)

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
