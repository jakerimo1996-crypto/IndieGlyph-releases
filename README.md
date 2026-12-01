# IndieGlyph Releases

This repository hosts **installers and automatic updates** for IndieGlyph testers.
The application source code lives in a private repository.

## For testers
- Install IndieGlyph once (download the installer from the latest release below, or use the flash drive you were given).
- After that, **updates arrive automatically inside the app** - you never need to come back here.
- The app is free for testers. When a new version is published, IndieGlyph will offer it to you on launch.

## For the maintainer
Publish a new version from the private source repository:
1. Bump `version` in `package.json`.
2. `$env:GH_TOKEN = (gh auth token)`
3. `npm run electron:publish`

That builds the Windows installer and uploads it (with `latest.yml`) to a new release here, which every installed copy picks up automatically.
