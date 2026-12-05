An unofficial build of [Plezy](https://github.com/edde746/plezy) by edde746, with one addition: **Merge Recently Added**, which folds the Recently Added rows of the libraries you pick into a single row on Home ([PR #3119](https://github.com/edde746/plezy/pull/3119)). Works with both Plex and Jellyfin servers.

It installs **next to** regular Plezy (it's called "Plezy Merged Rows") and doesn't replace or touch it. It does not check for or install Plezy updates.

**Which file?**
- Most phones and tablets: `plezy-merged-rows-phone-arm64.apk`
- Google TV Streamer, most Android TV boxes and older phones: `plezy-merged-rows-tv-and-older-phones-arm32.apk`
- Emulators / Chromebooks with Intel or AMD chips: `plezy-merged-rows-x86_64.apk`

**Turn it on:** Settings > Appearance > Merge Recently Added, then pick the libraries that should share the row. It's off until you do.

All credit for Plezy goes to edde746. Licensed GPL-3.0; the full source for this build is the commit this release points to. Please don't report bugs from this build to the official Plezy repo; reply on this fork's Discussions instead.
