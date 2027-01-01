# Anthology — Changelog

## [Unreleased]
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.825-rc.020127-1048 · 2027-01-02
- Fix: The filter buttons on the sync review screen no longer run into each other.
- Fix: "Not Connected" stays on one line in a player's playlist list.
- Fix: Cancel and Save stay in view when editing song or album tags.
- Change: Player and headphone pages now match the rest of the app in their headings, buttons and fonts.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.824-rc.020127-1026 · 2027-01-02
- Change: The Anthology logo no longer sits on a black square in the side menu, the licence window and the start-up screen.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.823-rc.020127-1004 · 2027-01-02
- Change: The glow from artwork beside the sidebar is stronger.
- Change: Pages start a little closer to the sidebar, and rows of albums line up with their titles.
- Fix: Album covers under the sidebar no longer flash sharp as you move the pointer over the page.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.822-rc.010127-2053 · 2027-01-01

## v0.821-rc.010127-1831 · 2027-01-01
- Change: Rows of albums now scroll under the sidebar and show through it, blurred, and artwork beside it glows softly into it.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.820-rc.010127-1818 · 2027-01-01

- Fix: The search boxes in Podcasts show their hint text in full again, instead of two letters in the top corner
- Change: The sidebar is now see-through and holds the window buttons, and pages reach the top of the window.
- Change: Song checkboxes show only on the row you are pointing at, and on every row once you have picked a song.
- Change: Listening Stats on Home uses the same labels, text sizes and corners as the rest of the app.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.819-rc.010127-1755 · 2027-01-01
- Fix: Building a release no longer leaves an old version number behind in the project folder.
- Change: A calmer look across the app: neutral dark grey surfaces, one accent colour, a consistent set of text sizes and corner shapes, and shadows only under artwork, menus and dialogs.
- Change: The progress bar uses the accent colour, and buttons give a small press effect when clicked.
- Change: Pages now share one style of section heading, tabs, search box, artist picture, list and empty message. Search sits at the top right, and artists are shown as round pictures.
- Change: Listening History shows its totals in one line instead of four large cards.
- Add: View and Window menus, with Back, Sidebar and Full Player. Command F searches the page you are on.
- Add: Use the app from the keyboard: Tab moves between controls, arrow keys move between albums, artists and songs, and Return opens or plays them.
- Add: Anthology follows the Reduce Transparency and Increase Contrast settings in macOS.
- Change: The album page shows track number, title, time and favourite. Other columns can be switched on from the columns button.
- Change: The Back button only appears when there is somewhere to go back to.
- Change: "Preferences" in the app menu is now "Settings".
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.818-rc.010127-1433 · 2027-01-01
- Change: Listening Stats on Home has a cleaner design that matches the rest of the app, and clicking your top song now plays it.
- Add: Listening Stats now guides new users, and shows when you last listened if a period is quiet.
- Change: The All Time choice is gone from Listening Stats because it showed the same figures as Year.
- Fix: Switching Listening Stats periods quickly no longer shows figures from the wrong period.
- Fix: Home no longer warns that stats are out of date just because you have not listened for a few days.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.817-rc.010127-1331 · 2027-01-01

- Fix: IEM pictures no longer show oversized on the Gear match page in Insights.

## v0.816-rc.311226-1734 · 2026-12-31

- Add: Drag and zoom to position a picture before saving it: playlist covers, album art, artist photos, track artwork and gear pictures.

## v0.815-rc.311226-1728 · 2026-12-31

## v0.814-rc.311226-1446 · 2026-12-31
- Add: iPods can have their own picture too.

## v0.813-rc.241226-1527 · 2026-12-24
- Fix: Choosing a picture for a DAP or IEM now saves it reliably.
- Change: DAP and IEM pictures are round, like artist pictures.
- Fix: DAP and IEM pictures with a transparent background now show as circles too.

## v0.812-rc.241226-1518 · 2026-12-24
- Add: You can give each DAP, IEM and headphone your own picture. Open it in Gear and click the icon at the top. Pictures are included in backups.

## v0.811-rc.241226-1507 · 2026-12-24
- Change: The PEQ editor has a new, flatter design. The frequency graph and all ten bands fit on one screen, and you can drag points on the graph to shape the sound.
- Add: In the PEQ editor you can switch the EQ off to compare, undo changes, set a safe preamp level with one click, and import a text file.
- Fix: In the PEQ editor, saving over a profile and saving a new copy now do what their buttons say, and saving from the unsaved changes prompt keeps your edits.
- Fix: Closing the PEQ editor now returns you to the EQ you were listening to before, unless you saved a new one.
- Fix: Copying an EQ to a player no longer creates an extra profile each time.
- Fix: Saving an EQ with more than ten filters no longer drops the extra ones.
<!-- Claude Code: add entries here as changes are made during development -->
<!-- Format: `- Fix:` / `- Add:` / `- Change:` / `- Remove:` -->

## v0.810-rc.241226-1414 · 2026-12-24
- Add: a blind listening test on Insights > Gear match that plays your own music two ways, finds how much bass and treble you like, and can check whether its ranking agrees with your ears
- Add: For your music on Insights > Gear match shows what a playlist, genre or your most played songs are like, which IEM suits them, and lets you try an EQ for them
- Add: hear roughly how another IEM sounds while wearing one of yours, from Insights > Gear match, using your own IEMs or a squig.link address
- Add: Bass and Treble controls on Insights > Gear match, so scores and suggestions follow how you like your sound

## v0.809-rc.241226-1254 · 2026-12-24
- Change: Gear match now scores each IEM with a published model of what listeners prefer, instead of a match against your library that barely changed with your music
- Add: Gear match scores every nozzle and switch setting of an IEM and shows which one scores best
- Add: Gear match says when the top IEMs are too close to call
- Change: headphones are compared with a headphone target instead of an in-ear one
- Change: Gear match works straight away, without waiting for your music to be analysed
- Fix: Gear match descriptions no longer call an IEM close to the target when its voices are well off
- Fix: the With PEQ view now uses your best PEQ profile for each IEM, not just the first
- Fix: the extra bass suggestion shows the bass figure it was chosen on
- Fix: in the With PEQ view, the suggestions and warnings now follow your PEQ scores too

## v0.808-rc.241226-1250 · 2026-12-24
- Change: new in-ear monitor icon across Gear and Insights
- Fix: the build script no longer reports failure after a successful build, and restores your branch and uncommitted changes if a build stops partway

## v0.807-rc.241226-1233 · 2026-12-24
- Add: click a sound quality, decade, genre or sound group on Insights > Library to see those songs in Songs
- Add: Insights > Library shows the bit depth, sample rate, bitrate and formats behind each sound quality level

## v0.806-rc.241226-1126 · 2026-12-24
- Add: Pick by genre on Insights > Gear match suggests which IEM to use for the kind of music you want to play
- Change: Insights is rebuilt as three pages, Listening, Library and Gear match, that are quicker to read and let you act on what you see
- Add: Insights shows your top artists and songs, the genres you play, when you listen, and favourites you have not played, for any period
- Add: Insights lists what needs tidying (songs with no genre, artists spelled two ways, albums with no cover) and groups songs that sound alike, ready to play or save as a playlist
- Fix: gear match now updates when your music, earphones or PEQ profiles change
- Fix: the Unplayed Albums page now lists every unplayed album, not just the first 500
- Remove: the radar chart, heatmap, sonic map, format chart and analysis buttons from Insights
- Add: songs you play on an iPod or a Rockbox player now join your listening history when you connect it, and count towards Top picks; History shows which player each one came from (Settings > Playback > Count plays from your players)
- Fix: syncing an iPod no longer loses the play counts, last played dates and ratings waiting on it
- Add: the song you are playing now shows in Control Center with its artist, album and cover, and the media keys and headphone buttons work while another app is in front
- Fix: Continuous Play and Genius playlists no longer fail when your listening history includes songs that have left your library
- Add: Undo after you delete a playlist or remove songs from one; a deleted playlist comes back with its order, cover and details
- Add: music you add, change or remove in your music folder now shows up by itself within seconds, also after reconnecting its drive (Settings > Library)
- Change: checking your library before a sync only reads the files that changed, so it starts sooner
- Add: save the current queue as a playlist from the queue or from Up next in the full player
- Add: Smart Playlists that fill themselves from rules you set (genre, artist, year, plays, last played, date added, favourites and more) and stay up to date, also before a sync or export (New Playlist > Make it a Smart Playlist)
- Change: long notification messages now wrap onto more lines so you can read all of them, instead of being cut off

## v0.805 · 2026-12-23
- Fix: music no longer gets occasional clicks, pops or static every few seconds during playback; the podcast speed processor is now only loaded and used while a podcast plays faster or slower than normal
- Critical: removing or reordering songs in a playlist no longer drops songs that are temporarily missing, such as files you renamed or a drive that was partly readable
- Critical: a rescan of an empty or unreadable music folder no longer empties your library, and a clean rescan clears nothing when the drive is not connected
- Critical: web pages open in your browser can no longer reach Anthology to read your library or change your data
- Fix: editing one playlist no longer discards the song details that Resolve Playlist uses for your other playlists
- Fix: playlist changes made at the same moment no longer overwrite each other
- Fix: restoring a backup made by an older version of Anthology now takes full effect straight away, without quitting and reopening

## v0.804 · 2026-11-13
- Change: the RC and prod app builds now finish by checking which add-on versions are not published yet and asking whether to publish them

## v0.803 · 2026-11-02

## v0.802-rc.181026-0845 · 2026-10-18
- Fix: a very long audiobook (about 16 hours or more) converted for an iPod opened for a second and sent the iPod back to its main menu; converted books are now written in the form the iPod opens, at any length
- Fix: audiobooks converted for an iPod no longer play with a repeating scratching noise
- Change: audiobooks converted for an iPod are written by Anthology itself instead of ffmpeg's container, in the same layout iTunes uses
- Change: the license and privacy policy now refer to Anthology instead of a personal name and email address, and point to the feedback page for questions

## v0.801-rc.171026-2236 · 2026-10-17

## v0.800-rc.171026-2109 · 2026-10-17

## v0.799-rc.171026-2056 · 2026-10-17

## v0.798-rc.171026-2048 · 2026-10-17
- Fix: a player you reach through a folder, such as an Android player connected with a file transfer tool, can now be added; Anthology no longer says the device is "no longer connected" for a folder it did not detect as a drive

## v0.797-rc.171026-1742 · 2026-10-17
- Fix: after an iPod sync, podcasts and audiobooks you listened to on the iPod keep their place on the iPod (they used to be reset when the iPod's play counts were replaced), unless they came from outside Anthology and nothing handled them
- Fix: the iPod's recorded play times were read as UTC, so they came out hours off; they now use your Mac's time zone
- Add: audiobooks on an iPod now get the place you stopped in Anthology, like podcasts
- Fix: Audiobooks title and tools line up on one centre line on older Anthology builds too (plugin 0.2.0-rc.16)
- Fix: page titles and their tools now sit on one centre line on every page (Artists, Albums, Songs, Favourites, Gear, Podcasts and Audiobooks were off by up to 20px)
- Change: Songs search and the columns button moved up beside the page title, like the other library pages
- Change: Gear and Podcasts titles now use the same size as every other page title
- Change: Audiobooks keeps its search and tools on the title line on narrower windows instead of dropping them below it

## v0.796-rc.171026-1405 · 2026-10-17
- Change: page tools now share one look across Anthology: search, refresh, layout switch, filter pills, the columns button and header action buttons are the same 38px rounded controls on Artists, Albums, Songs, Favourites, Playlists, History and the playlist page
- Change: Playlists sort is now a labelled Sort menu that shows the current order

## v0.795-rc.171026-1324 · 2026-10-17

## v0.794-rc.171026-1159 · 2026-10-17
- Add: add-ons. Settings > Plugins now lets you install optional features without waiting for a new Anthology version. The first two are Podcasts and Audiobooks
- Add: Podcasts add-on: follow shows from a feed address, a search or an OPML file; episodes download, resume where you stopped and play at 0.7x to 2x with a sleep timer; copy episodes to a player or an iPod with your listening progress handed over both ways
- Add: Audiobooks add-on: a shelf for the DRM-free audiobooks you already have, with covers, chapters, series, progress and speed; books in several files play as one book; copy books to a click-wheel iPod, where they appear under Audiobooks and remember where you stopped
- Add: click-wheel iPod sync now includes its own converter, so FLAC songs and audiobooks the iPod cannot play are converted without installing ffmpeg
- Add: the iPod and player sync screens are redesigned with one list per media type (Songs, Playlists, Podcasts, Audiobooks), search across everything, and a footer showing what the sync needs
- Add: backups now include add-on data (podcast subscriptions, audiobook progress). On another Mac, restore the backup and install the add-on again to get it back
- Add: Home shows a one-time note that Podcasts and Audiobooks are available as add-ons
- Fix: very long audiobooks (more than about a day, such as a 32 hour book) no longer open on a click-wheel iPod and go straight back to the menu: they are now written at a lower sample rate while being copied
- Fix: add-on pages open at the top, and Back returns an add-on page (such as the Audiobooks shelf) to where you were scrolled
- Fix: two editions of one audiobook that are saved side by side are no longer joined into one double-length book that could not be copied to an iPod
- Fix: long notification messages are cut with an ellipsis instead of spilling out of their bubble
- Change: the privacy policy, license, Help and README now describe add-ons, what Podcasts contacts and what is stored on your Mac

## v0.793-rc.161026-1620 · 2026-10-16
- Change: search in the iPod and player sync reviews only looks inside the media type you have selected (Songs, Playlists, Podcasts, Audiobooks), and keeps its text when you switch type

## v0.792-rc.161026-1609 · 2026-10-16
- Change: the sync review location labels (Library only, To add, To remove) now use the library icon and a lighter arrow
- Change: series cards on the Audiobooks home now show a stacked-books series icon
- Fix: podcasts on your iPod no longer disappear from Music > Podcasts after you listen on the iPod and plug it into your Mac; while Anthology is open it now puts the podcast list back within a few seconds (Finder rewrites it every time)

## v0.791-rc.161026-1503 · 2026-10-16
- Fix: the Back button no longer jumps to a different spot on the sync review screens: it stays where it is on every other sync step

## v0.790-rc.161026-1455 · 2026-10-16
- Change: in the iPod sync review, a playlist that is already on the iPod and changed in Anthology since the last sync is ticked for update (with its new songs); a new playlist, or one that is not on the iPod, stays unticked until you choose it
- Change: in the iPod sync review nothing from your library is ticked for you: only what is already on the iPod is ticked, and you tick the songs and playlists you want to add. A playlist already on the iPod gets its new songs once you tick them all.

## v0.789-rc.161026-1442 · 2026-10-16
- Change: in the player sync review, podcast episodes are no longer ticked for you: nothing is added or removed until you tick or untick it, and episodes already on the player stay ticked

## v0.788-rc.161026-1430 · 2026-10-16
- Fix: in the player sync review, songs already on the player are grouped under their artist again instead of showing one group per song when a title contains a "/"
- Change: the player sync review header now shows the player's icon, name, folder, last sync and size, like the iPod screen

## v0.787-rc.161026-1313 · 2026-10-16
- Change: the iPod sync and player sync review screens are redesigned and now work the same way. One list per media type (Songs, Playlists, Podcasts, and Audiobooks for iPods) sits next to a rail that shows what will be on the device after the sync. A tick means "on the device after sync": untick something that is on the device to remove it, tick something that is only in your library to add it. Each row says where it is now and what the sync will do (On this iPod, Library only, To add, To remove).
- Add: search both screens across everything at once (songs, playlists, podcasts and audiobooks, in your library and on the device), and filter by On the device, Library only, or To add / remove
- Add: the review footer shows what is available, what the sync needs and what will be left, with a storage bar that marks what is kept, removed and added, plus switches for tag updates (and lyrics on a player)
- Add: songs and playlists that are already on a player and up to date now show in the player sync review, so they can be taken off the player from there; Anthology asks before deleting anything from the device
- Change: copying files that are only on your player back to your library is now one switch in the review footer instead of a choice on every file, and playlists and files can no longer be set to "don't ask again" from the review (you can still undo earlier choices under Ignored items and Skipped playlists)
- Change: the "1 / 5" step counter is gone from the sync screens

## v0.786-rc.161026-1224 · 2026-10-16

## v0.785-rc.161026-0933 · 2026-10-16

## v0.784-rc.161026-0914 · 2026-10-16

## v0.783-rc.161026-0843 · 2026-10-16

## v0.782-rc.151026-2332 · 2026-10-15

## v0.781-rc.151026-2300 · 2026-10-15
- Add: a spinner now shows next to "Comparing your library with this iPod…" while Sync checks what to add or change

## v0.780-rc.151026-2235 · 2026-10-15
- Add: Podcast listening hands over both ways with an iPod. A sync now writes where you stopped and what you have played in Anthology onto the iPod (resume position and the played mark), as well as bringing back what you did on the iPod. If only progress differs, the Podcasts tab offers a Listening progress update by itself.
- Add: add-ons can put audiobooks on a click-wheel iPod: they go to the iPod's Audiobooks menu, remember where you stop, and stay out of Shuffle Songs
- Fix: the tabs above the iPod sync lists (Songs, Playlists, Tags, add-on tabs) stay on one line instead of wrapping to a second row when an add-on adds a tab
- Add: audiobooks already on an iPod have their own Audiobooks tab under On this iPod now (they used to be listed as songs), with covers for books Anthology put there, and the Podcasts and Audiobooks tabs use their own icons
- Fix: removing an audiobook in the iPod sync reports it as an audiobook instead of a podcast
- Fix: audiobooks in HE-AAC format (Audible's 64 kbps books) no longer play as loud noise on a click-wheel iPod: they are converted to AAC-LC while being copied (needs ffmpeg)
- Add: add-ons can show a toast you can click, for example to open details
- Change: converting a long audiobook for an iPod is about 3 to 4 times faster: the book is converted on your Mac in parallel slices (at low priority, using at most half the cores), then copied to the iPod once
- Add: audiobook chapters appear in the iPod's Chapters menu, and chapters of books already on an iPod are kept when you sync again
- Change: podcast lists in the iPod and player sync steps are always sorted newest to oldest within each show; items marked for removal stay on top and the episodes picked for you stay visible
- Critical: removing songs, podcasts or audiobooks in the iPod sync could remove a different item when the iPod had changed since it was last scanned (for example after another sync); removals now follow each item's permanent id, and an item that is no longer on the iPod is skipped

## v0.779-rc.151026-2207 · 2026-10-15

## v0.778-rc.151026-1804 · 2026-10-15
- Add: Settings > Plugins has a refresh button to check for plugin updates without restarting the app

## v0.777-rc.151026-1647 · 2026-10-15
- Fix: after macOS (Finder) has processed an iPod, each show's first podcast episode could be carried into the next sync twice; episodes are now written once

## v0.776-rc.151026-1517 · 2026-10-15
- Fix: an iPod that had podcasts synced to it could no longer be opened by macOS ("The contents of the iPod could not be read"); the podcast list is now written in a form macOS accepts (and the iPod's own Podcasts menu still shows), and the next sync repairs an affected iPod

## v0.775-rc.121026-1641 · 2026-10-12
- Change: for audiobooks, the seek bar and time labels in the player bar and full player now show the chapter you are in (its elapsed and total time) and move on to the next chapter when it ends, instead of the whole book
- Add: a new Audiobooks icon in the sidebar and Help

## v0.774-rc.121026-1621 · 2026-10-12

## v0.773-rc.121026-1538 · 2026-10-12
- Add: add-ons can send you to their own entry in Settings > Plugins, which opens expanded and in view

## v0.772-rc.121026-1428 · 2026-10-12
- Add: the full player has a Chapters tab for podcasts and audiobooks that have chapters, with the current chapter highlighted and tap to jump
- Add: Previous and Next step through chapters for audiobooks, and the player bar shows the chapter you are in
- Change: playback times of an hour or more show as hours:minutes:seconds in the player

## v0.769-rc.121026-0758 · 2026-10-12
- Fix: podcast episodes already on your iPod now appear in the iPod sync review under a new Podcasts filter in "On this iPod now", grouped by show, and you can untick episodes to remove them

## v0.768-rc.121026-0746 · 2026-10-12
- Change: shows in the iPod sync review's Podcasts filter start collapsed
- Change: the Podcasts filter in the iPod sync review now starts with nothing selected, so you pick the episodes you want

## v0.767-rc.121026-0738 · 2026-10-12
- Change: iPod sync review is tidier. Section headings and filter tabs line up across both panels, the filter tabs stretch the full width of the search bar below them and are shorter
- Remove: the song and playlist totals at the top of the iPod sync review and the song, playlist, tag and podcast count lines in its footer

## v0.766-rc.111026-1702 · 2026-10-11

## v0.765-rc.111026-1656 · 2026-10-11

## v0.764-rc.111026-1436 · 2026-10-11
- Fix: Podcasts search boxes no longer show the hint text underneath what you type.
- Add: The player bar and full player show the episode release date on their own line when playing a podcast.

## v0.763-rc.111026-1339 · 2026-10-11
- Fix: The plugin update toast and Settings dot now appear at launch together with the app update check, instead of only after opening Settings > Plugins. Turning off automatic update checks also stops this check.

## v0.762-rc.111026-1316 · 2026-10-11
- Add: When a plugin has an update, a toast names it (click it to open Settings > Plugins) and a dot appears on the Settings button until you update.
- Fix: Plugin updates are checked a few seconds after launch instead of minutes later, so the notice no longer gets missed.

## v0.761-rc.111026-1302 · 2026-10-11

## v0.760-rc.111026-1239 · 2026-10-11
- Add: Click the show name in the player bar while a podcast plays to open that show's page.

## v0.759-rc.111026-1230 · 2026-10-11

## v0.758-rc.111026-1211 · 2026-10-11

## v0.757-rc.111026-0925 · 2026-10-11
- Change: In Settings > Playback the Output device row stays hidden until bit-perfect output is switched on.
- Change: The heart on the Support Anthology card in Settings is red.
- Fix: Settings > Plugins had a large gap between the intro line and the Installed list.

## v0.756-rc.111026-0913 · 2026-10-11
- Change: Settings now sits on the same page background, title size and left alignment as the rest of Anthology instead of a centred column.

## v0.755-rc.101026-2114 · 2026-10-10
- Fix: Bit-perfect output now detects mpv you installed yourself with Homebrew. The app used to ship its own copy of mpv that would not load on older macOS versions and hid yours.
- Fix: Install mpv in Settings no longer opens a second Anthology window, skips the install when mpv is already present, and shows the real reason when mpv cannot be loaded.
- Change: The app download is about 55 MB smaller now that it no longer includes its own mpv.
- Change: Shuffle is now a round icon button next to Play (like Apple Music) on artist, album, playlist, favourites and cover flow pages.
- Change: Add (+) buttons all use the Playlists look (Gear devices and IEMs, the PEQ editor, Podcasts), refresh buttons all use the Podcasts look (History, Insights, Podcasts), and delete buttons all use the History look, with the bin turning red on hover (Gear, iPod pages, Podcasts).
- Change: Gear > Listening Gear > Create PEQ uses the same equaliser icon as the player.
- Fix: The Check sync status icon on the Gear page was slightly off centre in its button, and the Gear header buttons were oval instead of round.
- Change: Settings has a new look. Every tab uses the same cards and rows, with clearer titles, hints and buttons.
- Change: The App tab is now two tabs. Diagnostics holds the health check, Restart, Activity logs and Test mode. About holds Support, Updates, Data and backup, and Help.
- Add: A Background tasks strip at the top of Settings shows library preparation, lyrics, artist images, ReplayGain tagging and the mpv install, with Pause or Cancel and a Show button that jumps to the setting.
- Add: Searching Settings groups results by tab, shows a match count on each tab and opens collapsed sections that contain a match.
- Change: Settings that save as you change them show a green Saved tick beside the control instead of a pop-up message.
- Change: When bit-perfect output is unavailable, Playback shows one short row with Retry detection and Set up bit-perfect, and Output device stays hidden until it works.
- Change: Recent bulk edits and Activity logs start collapsed. The library folder Save button only turns on after you change the path. Re-fetch all lyrics asks first.
- Change: Plugins rows open in place to show their settings and what they can do, and the health check shows its results as tiles with a one-line summary.

## v0.754-rc.101026-1939 · 2026-10-10

## v0.753-rc.101026-1937 · 2026-10-10

## v0.752-rc.101026-1927 · 2026-10-10

## v0.751-rc.101026-1757 · 2026-10-10
- Change: Many text buttons are now icons with a quick tooltip: Columns on every table, the Playlists header (Sort, Import, New playlist), the Gear header (Check sync status, Add, Create PEQ, Compare), Download M3U and Copy to DAP on Favourites, History refresh and delete, the song selection bar, the Sync review row actions and page arrows, PEQ band controls, and the folder Browse button next to path fields.
- Change: Icons across the app now come from one shared set, so the same action looks the same everywhere (eject, edit, delete, refresh, search and more in Gear, iPod and Duplicates).
- Add: Hovering an icon button shows its name after a short delay instead of the slow system tooltip.
- Change: In the equaliser editor, Turn all on and Turn all off are now a single power button that switches between the two.

## v0.750-rc.101026-1551 · 2026-10-10

## v0.749-rc.101026-1534 · 2026-10-10
- Fix: Settings > Plugins shows each plugin's icon before you install it, the button says Install instead of Install..., and the install window is wide enough to read without scrolling.
- Fix: On the iPod sync screen the Podcasts tab is no longer cut off, and the search there now finds podcast episodes.
- Fix: Two podcast episodes could end up with the same internal ID on an iPod. That showed a doubled entry in the Podcasts list, the wrong or missing cover art, and Next replaying the same episode instead of moving on. Each episode now gets its own ID.
- Change: The podcast list in iPod and player sync shows every episode of your shows, grouped by podcast. The newest five of each show are listed first and you can load more, and the search covers them all.
- Change: Synced podcast episodes in the player sync list no longer carry an Add label, only Remove where something will be taken off.
- Change: Podcasts home shows 10 new and saved episodes per page, with your shows first, then New episodes, then Saved.
- Fix: The search box on a podcast's page no longer shows a dark band across it.

## v0.748-rc.101026-1527 · 2026-10-10

## v0.747-rc.101026-1424 · 2026-10-10

## v0.746-rc.101026-1413 · 2026-10-10
- Add: Plugins. Settings > Plugins lists optional add-ons you can install, turn on or off, update and remove, each with a description of what it can do. A plugin can add its own item to the left menu and its own settings, and can be switched off or removed without restarting the app.
- Add: Updating a plugin keeps what it saved. A newer version installed over an older one, from the list or from a file, updates it in place.
- Add: Removing a plugin keeps the data it saved unless you choose to delete it, and says plainly how much there is, so installing it again picks up where you left off. Your library and your devices are never touched.
- Change: Plugin cards and settings in Settings > Plugins use the same rows and colours as the rest of Settings, with Remove on each plugin's row.
- Add: Plugin build and publish tooling, so a plugin can be released and updated on its own without a new app build.
- Add: Plugins can add their own cards to Home (Pinned and Jump back in) and use the same scrolling rows Home uses.
- Add: The player can play audio supplied by plugins, such as podcast episodes. For that audio the shuffle and repeat buttons give way to back and forward 30 second buttons, a playback speed menu (0.7x to 2x, remembered) and a sleep timer. Anthology changes the speed itself, so voices keep their natural pitch and stay clean. It resumes from a saved position, keeps the audio out of your listening history, Home and favourites, and shows an episode's show notes in the full player in place of lyrics. Music is unchanged.
- Change: Starting a podcast switches shuffle and repeat off, and starting music again puts them back. The favourite star is hidden while a podcast plays.
- Add: The sleep timer now works for songs too. Stop after 5 to 60 minutes, a custom time, or at the end of the track, or at the end of the album or playlist you are playing. End of album and End of playlist also appear after you reopen the app.
- Change: The player ribbon has a cleaner layout: speed, sleep timer and equaliser open as matching popovers, the favourite star sits next to the title, and the equaliser and sleep timer have new icons.
- Fix: Podcasts already on an iPod are no longer turned into ordinary songs when Anthology syncs it. They used to drop out of the Podcasts menu, forget where you had stopped, and start showing up in Shuffle Songs.
- Add: iPod sync can carry plugin content too. A plugin can add its own tab to the iPod review step, for example podcast episodes for the iPod's Podcasts menu, with where you stopped listening coming back at the next sync.
- Add: Sync Music can now carry plugin content to a player. A plugin that supports it adds its own group to the review step (for example podcast episodes), counted in the storage total and the summary at the end.
- Add: The Help Center explains plugins and podcasts.
- Fix: After an update the app could keep running a cached older copy of its player, styles or screens, so new features did not appear. Every script and stylesheet now reloads whenever it changes.

## v0.745-rc.081026-1624 · 2026-10-08
- Fix: Lyrics in the full player no longer run behind the music, and they now glide smoothly from line to line instead of ticking.

## v0.744-rc.081026-1609 · 2026-10-08
- Fix: Stray pink marks that could appear around blurred lyric lines in the full player are gone.
- Change: The full player's playback controls are now plain glyphs on the backdrop instead of a filled play button, in the style of Apple Music.

## v0.743-rc.081026-1456 · 2026-10-08
- Add: Full player. Click the album art in the player bar to open a full-page player with large artwork, a blurred artwork backdrop, transport controls, a seek bar, volume and EQ, with lyrics or Up next beside it. Press Esc or the arrow at the top left to go back.
- Add: Lyrics in the full player follow the song line by line and fade out the lines further away. Click a line to jump to it. The blur can be turned off in Settings under Playback.
- Add: The full player also shows lyrics saved inside a song's tags (synced or plain), not only .lrc files next to the songs.
- Add: Up next in the full player lists what plays next. Click a song to play it, drag to reorder, or clear the queue.
- Change: The album art in the player bar now darkens with an arrow when you hover it or tab to it, and opens the full player.

## v0.742 · 2026-10-07

## v0.741-rc.071026-1530 · 2026-10-07
- Critical: Checking for updates works again. On most Macs it failed with a certificate error on every channel, and the same problem could stop artwork downloads and squig.link imports.
- Fix: On the Dev channel, an available update no longer shows a download button that led to a missing file.

## v0.740 · 2026-10-04

## v0.739-rc.041026-1454 · 2026-10-04

## v0.738-rc.041026-0907 · 2026-10-04
- Critical: Songs now play with sound again. Playback could go silent while the seek bar kept moving, and every second song could be silent.
- Fix: Songs no longer stall when starting, and Continuous Play and the queue now move to the next song right away instead of getting stuck.
- Fix: The song length on the seek bar now updates when the next song starts, instead of keeping the previous song's length.
- Fix: Continuous Play and the queue now move on within a fraction of a second after a song ends. Before, the next song could take 20 seconds or never start.
- Fix: Seeking to the very end of some FLAC files no longer freezes the player.
- Fix: Pausing in the middle of a crossfade now stops all audio instead of letting the next song keep playing.
- Fix: When the music folder is offline, playback now stops after a few failed songs instead of skipping through the queue forever.
- Fix: Adding a song to the queue now keeps the next song ready, so it starts without a gap.
- Fix: If the system blocks playback, the Play button no longer shows Pause while nothing is playing.
- Fix: The queue no longer pre-loads the song that is already playing when it is the only one left.
- Fix: Removing the last song from the queue or clearing it no longer shows a "Playback error" message.
- Fix: If macOS interrupts the audio output (for example when the output device changes), playback now recovers on its own instead of staying silent while the progress bar keeps moving.

## v0.737 · 2026-10-04
- Fix: The Back button no longer jumps to Artists when you press it right after opening the app.

## v0.736-rc.031026-2338 · 2026-10-03
- Add: The sidebar can now collapse to a slim icon rail with the new button next to Settings, or with Control+Command+S. Anthology remembers your choice.
- Change: The Back button now sits over the page and hides when you scroll down, then comes back when you scroll up or move the mouse to the top-left corner. Command+[ and the mouse back button also go back.
- Change: The Help Center moved from the sidebar to Settings, under App.
- Fix: Collapsing and expanding the sidebar is now quick and smooth, including on large Artists and Albums pages.

## v0.735-rc.031026-2241 · 2026-10-03
- Add: You can now hide and show the sidebar with the new button next to Back, or with Option+Cmd+S. Hiding it gives pages the full window width, and Anthology remembers your choice.
- Change: The sidebar is now slightly see-through and frosted, and Home carousels slide underneath it like in Apple Music.

## v0.734 · 2026-10-03

## v0.733-rc.031026-1753 · 2026-10-03
- Change: Anthology is about 75% smaller. The app now takes 189 MB instead of 743 MB, and the download is 58 MB instead of 158 MB. Library analysis uses a lighter engine and gives the same results.
- Change: The one-time analysis model download is about 170 MB instead of 330 MB, and the old model file is deleted automatically, freeing about 310 MB.
- Fix: Library analysis now runs in its own background process. It no longer leaves 1 to 2 GB of memory in use after it finishes, and a damaged music file can no longer crash Anthology.
- Fix: Release candidate and test builds are now offered the stable release once it is newer than their own version, instead of being left behind.
- Add: Anthology now gets your library ready for Top picks and Moods in the background. Progress shows in the sidebar, on Home and in Settings under Library, and it keeps going where it left off if you quit the app.
- Add: You can pause library preparation from Settings, and it waits on its own while your Mac runs on battery power (you can turn that off).
- Change: Moods no longer need you to run Analyse Library in Insights first. The tone and energy pass now runs automatically after the listening pass.
- Change: Cancelling analysis from Insights now pauses it until you resume it in Settings, instead of starting again by itself a minute later.
- Critical: Fixed library analysis permanently skipping songs when your music drive was disconnected or asleep, which left Top picks and Moods incomplete.
- Fix: The safety backup of your library database made before an update was being deleted straight away, so it was never available to restore.
- Fix: Library analysis now reads only the parts of each song it needs. It runs more than twice as fast, especially from an external drive, and uses about a third of the memory.
- Fix: Moving or renaming songs with File Organisation no longer makes Anthology analyse them again from scratch.
- Fix: The one-time analysis model download now resumes after an interruption, checks the file for damage, and tells you if there is not enough disk space or no internet connection.
- Fix: Top picks and moods now refresh on Home as soon as analysis finishes.
- Add: M4A and AAC songs can be analysed when ffmpeg is installed.
- Fix: Update downloads for release candidate builds now use the correct link.

## v0.732-rc.021026-1358 · 2026-10-02
- Change: Top Picks cards no longer have a big name over the artwork, so the image shows cleanly. Mood cards now say which mood they are in the small label.

## v0.731-rc.021026-1311 · 2026-10-02

## v0.730-rc.021026-1259 · 2026-10-02
- Change: The Home row "Top Picks For You" is now just "Top Picks".
- Remove: The Hi-res picks card in Top Picks.
- Change: Top Picks cards now show a large artist photo or album cover that blends into a colour taken from the image. The image is picked at random from the mix each day, and the card name moves to the top.
- Change: Top Picks cards no longer repeat their name, and the small label and description sit at the same height on every card.

## v0.729-dev.021026+b577d7f · 2026-10-02
- Change: Home now shows straight away when you open the app. The Top picks row fills in a moment later (usually already there) instead of making the whole page wait for it.

## v0.728-dev.021026+1e3347f · 2026-10-02
- Add: Moods are now detected from the audio itself (happy, sad, tender, exciting, angry, vocal or instrumental, acoustic), so Chill, Late night, Feel good, Pump up, Heavy, Focus and Acoustic mixes are much more accurate. The first launch analyses your library once in the background (about 40 minutes for 5,000 songs, with a progress count in Insights), and new songs are analysed automatically after that.
- Fix: Back for more no longer jumps to a different album or playlist the moment you click it. It stays the same for the whole day.
- Change: Home loads much faster. Top picks are prepared in the background when the app starts, and playing a song no longer makes the next Home visit wait for them to be rebuilt.

## v0.727-dev.021026+6e151b0 · 2026-10-02
- Change: Top picks for you cards now use a smaller, lighter title on their covers so the artwork and card text read more clearly.
- Change: Top picks for you now learns from your favourites and playlists as well as what you play, so one artist no longer dominates your mixes.
- Add: Mood card in Top picks for you (Chill, Late night, Feel good, Pump up, Heavy, Focus or Acoustic). It picks a new mood at random through the day, and Late night only shows in the evening and at night.
- Change: Top picks for you mixes now play as soon as you click the card. Click the title to open the song list instead.
- Change: Discovery now suggests songs you have never played that sound like your music, grouped by album, including artists similar to ones you love.
- Change: Made for you is now "Your usual", a blend of what you play most, songs you have not heard in a while, and a few new finds.
- Change: Listen again is now "Back for more" and shows your last finished album or playlist.
- Change: New music now ranks recent additions by how well they fit your taste, and looks back further when there is little new.
- Change: Friendlier names across Top picks for you, such as "Fresh in the library", "Hiding in your library" and "Been a while".
- Remove: The genre mix card in Top picks for you, replaced by moods.

## v0.726-dev.021026+9271960 · 2026-10-02
- Fix: Top picks cards now use the same play button and hover effect as the other Home cards, without hover tooltips.

## v0.724-dev.021026+9428b79 · 2026-10-02
- Fix: Home cards keep their original play button, hover effect and scrolling. Only the card size and the new Top picks row changed.

## v0.723-dev.021026+781abef · 2026-10-02
- Add: Top picks for you on Home, a row of mixes built from your listening: your station, new music, discovery, listen again, a genre mix, hi-res essentials, deep cuts and what you played a month ago. Tap play to start one, or open it to see the songs.
- Change: Refreshed Home layout with smaller cards, so more fit on screen, and cleaner section headers with previous and next buttons.
- Change: Slimmer sidebar with lighter help and settings icons, giving the main area more room.

## v0.722-rc.021026-0822 · 2026-10-02
- Fix: Importing songs with "Overwrite existing" no longer shows duplicate songs and albums until the next library rescan.
- Fix: Deleted albums and playlists no longer linger in Home > Jump back in.
- Add: Save all button in Insights > Edit Missing Tags saves every track you've filled in at once, instead of one row at a time. Leaving the page with unsaved edits now asks before discarding them, and using Edit selected or Edit Tags no longer clears edits you haven't saved yet.

## v0.721-rc.290926-1245 · 2026-09-29
- Add: Tag editors now suggest existing Artist, Album Artist, Album, Genre and Composer values from your library as you type, so edits reuse the same spelling. Works in Edit Tags, album tag editing, artist rename, and Insights > Missing Tags (row and bulk edits). Use the arrow keys and Enter or Tab to pick one, or keep typing a new value.

## v0.720 · 2026-09-28
- Add: Unmount button on the iPod detail page (Gear > iPods) to safely eject a connected iPod.
- Add: "Eject and disconnect" shortcut in the Up next panel when an iPod sync finishes, matching DAP syncs.
- Fix: An iPod can no longer be ejected while its library is being scanned.

## v0.719-rc.280926-1032 · 2026-09-28
- Critical: Playlists already on an iPod no longer lose all their songs the next time you sync. Previously every sync after the first emptied existing iPod playlists, which then disappeared from the Playlists menu on the device. Re-sync affected playlists once to restore them.

## v0.718-rc.250926-1504 · 2026-09-25
- Fix: Reveal in Finder in Duplicate Tracks now works for files whose path contains an apostrophe, such as "Don't Fear" or "Sinead O'Connor".

## v0.717-rc.250926-1400 · 2026-09-25
- Fix: Changing a device's filename character rules in Scan Issues now only renames files whose names the rule actually changes. Files kept at an older path for other reasons (for example after an artist or album tag edit) are no longer offered as renames, and files whose names only look different because of how accented letters are stored are no longer moved.

## v0.716-rc.240926-2115 · 2026-09-24

## v0.715-rc.240926-2111 · 2026-09-24
- Fix: "Clear logs" in Settings > App > Logs now clears exactly what's currently filtered, including bulk edit history when the type filter is set to Bulk edit (previously bulk edit entries could never be cleared this way, even when explicitly filtered to). Clearing bulk edit history removes the ability to undo those specific edits, which is called out before you confirm. With no type filter selected, bulk edit history is still left alone by default.

## v0.714-rc.240926-1330 · 2026-09-24
- Fix: Settings > App > Logs no longer hides the filter controls when a filter matches nothing, so you're never stuck unable to change it back.
- Add: A "Clear logs" button in Settings > App > Logs clears library scan, device sync, and app warning history. Bulk edit history is kept separately so it can still be undone.
- Change: The Logs section in Settings > App moves to the bottom of the page and is collapsed by default.
- Change: Bulk edit and library scan error details now show the track's title, artist, album, and track number where available, instead of just an id or file path.
- Change: Clicking a row in Settings > App > Logs now opens a larger details view that fits more on screen and wraps long text instead of scrolling sideways.

## v0.713-rc.240926-0830 · 2026-09-24
- Add: New Settings > App > Logs section. Library scans, device syncs, bulk tag edits, and app warnings now show together in one filterable, sortable table with status colours, column show/hide/resize, and a details view for each entry.
- Add: Bulk tag edits (editing several tracks, a whole album, or renaming an artist) are now recorded with a pass/fail summary, matching CSV import.
- Add: App warnings and crashes (failed backups, failed device syncs, ReplayGain problems, iPod database write failures) are now recorded and visible in Settings > App > Logs instead of only appearing in the terminal.
- Change: The "Sync Logs" list on DAP and iPod device pages is replaced by a "View sync logs" button that opens the new unified Logs section, filtered to that device.
- Change: The "Scan history" list under Settings > Library is replaced by a "View scan logs" button that opens the new unified Logs section.

## v0.712-rc.230926-1429 · 2026-09-23
- Change: Character fixes in Scan Issues no longer edit the tags in your music files. Instead each device gets its own filename rules (for example ":" becomes " - "), which only change file and folder names on that device. Playlists exported to the device use the same names.
- Add: Songs already on a device are renamed in place when you change its filename rules, without copying them again.
- Change: The "Tags Updated" group in sync review is now "Updated", and also lists songs being renamed on the device.
- Remove: The Scan Issues option to rewrite tags in bulk. Earlier tag fixes can still be undone from Scan Issues.

## v0.711-rc.230926-1356 · 2026-09-23
- Critical: Fixed songs being copied to your device a second time after their tags or file locations changed. The old copy is now replaced instead of being left behind, and it is no longer offered to be copied back into your library.
- Change: When a song's tags change its file name on the device (for example after fixing characters in Scan Issues or renaming an artist), sync now moves it to the new name and removes the old copy once the new one is safely copied. These show under Tags Updated with the old file listed.
- Fix: Moving files with File Organisation no longer makes sync lose track of songs already on your devices, including iPods.
- Fix: Tag edits made in Anthology now reach the device even for songs that were first copied to it by another app.
- Change: Scan Issues now opens as a large window with wrapped text, so long file and album names are readable without scrolling sideways. Issue descriptions are shorter and each one says exactly which character or tag is the problem, with it highlighted.
- Add: Bulk character fixes in Scan Issues. For each character your device can't use in file names (like ":" or "/"), pick a replacement (for example ":" to " - "), preview the result, choose which tags to include, and fix them all at once.
- Add: Every bulk fix is logged in a Fix history list inside Scan Issues and can be undone in one click.
- Change: After applying or undoing a fix, the device is rescanned automatically and Scan Issues reopens with whatever is left.

## v0.710-rc.230926-1117 · 2026-09-23
- Fix: Scan Issues kept listing every song with a special character in its tags even after everything was already synced, with nothing left to do. Issues now only show up for songs actually part of the current sync.

## v0.709-rc.230926-1102 · 2026-09-23
- Fix: A sync warning about missing artist/album metadata could never actually appear, even when a track genuinely had no artist or album tag. It now correctly flags these.
- Add: Scan Issues rows now include a fix action. A row about a file with special characters or missing metadata gets an "Edit Tags" button that opens the real tag editor for that song, focused on the field that needs attention. A path collision between two songs gets an "Edit Tags" button for each side.
- Add: When the same Artist or Album Artist tag causes the special-character warning across many songs at once, those rows collapse into one with a "Rename Artist" shortcut that fixes every affected track in one action, instead of editing each song individually.

## v0.708-rc.230926-0933 · 2026-09-23
- Critical: Fixed a rare case where starting a device sync twice in quick succession (for example from two open windows) could corrupt a file on the device. Only one sync per device can start at a time now.
- Fix: A background sync status check could undo progress from an in-progress sync, making already-synced songs look out of sync again on the next scan.
- Fix: A sync that got stuck partway through (for example an unresponsive device) previously required restarting the whole app to clear. It can now be reset after about two minutes of no progress.
- Fix: Reopening Sync no longer throws away a completed scan you hadn't started yet. It now picks back up where you left off.
- Fix: A harmless file-attribute copy issue on some SD cards (exFAT-formatted) no longer marks a song that copied successfully as failed.
- Fix: The default Poweramp playlist folder now matches where Poweramp (and the in-app Help) actually expects playlists to be.
- Fix: Deleting a playlist no longer leaves orphaned export records behind on your DAPs.
- Add: The Sync wizard's scanning step now has a working Cancel button.
- Add: Sync now shows a warning banner if any files were skipped or renamed while scanning (for example, two songs mapping to the same destination path), with a "View all issues" table listing every affected file.
- Add: "Don't ask again" for a file on a device that isn't in your library, plus a way to view and restore anything you've ignored for that device.
- Add: Playlists can be skipped from a specific device's sync going forward, with a way to bring a skipped playlist back into rotation.

## v0.707-rc.230926-0837 · 2026-09-23
- Fix: Duplicate Tracks checkboxes (select all, select individual groups) were invisible due to a missing theme colour. They're visible again.
- Add: "Ignore" now works for duplicates found on a connected DAP, not just the local library, including a way to review and restore ignored groups per device.
- Add: A moving/deleting/ignoring duplicates action now shows a progress toast ("Moving to Trash 4/12", etc.) that keeps running and updating even if you navigate away from the Duplicate Tracks screen. Click it to jump back.

## v0.706-rc.220926-2220 · 2026-09-22
- Fix: Removing or moving duplicate tracks from a connected DAP now also removes any album/artist folders left empty and any matching lyrics (.lrc) file, matching what already happens for the local library.
- Add: Duplicate Tracks has a "Not a duplicate" action on each copy in a group, for tracks that were grouped together by mistake. Marked tracks show up under a new "Not Duplicate" panel with a Restore option.
- Fix: "Ignore" and "not a duplicate" decisions in Duplicate Tracks now stick across rescans, instead of silently resetting if a new matching copy shows up later.
- Fix: If a duplicate delete or move fails in the background after its 10-second Undo window closes (for example, a DAP was disconnected), you now see an error toast instead of the item silently staying untouched.
- Fix: Tracks with a duplicate blank tag left behind by a re-tagging tool (for example an empty Album or Year alongside the real value) were reading as blank instead of using the real value, both in the library scanner and the file import/organize preview.

## v0.705-rc.220926-2145 · 2026-09-22
- Fix: Removing or moving duplicate tracks now automatically removes any album/artist folders left empty, instead of leaving orphaned empty folders behind.

## v0.704-rc.220926-2049 · 2026-09-22
- Fix: Duplicate Tracks — "Scan for duplicates" is now disabled while sources are still loading.
- Fix: Duplicate Tracks — expanding a group's detail no longer jumps the page back to the top when the list is scrolled.

## v0.703-rc.220926-1910 · 2026-09-22
- Add: Duplicate Tracks has been rebuilt end to end. Pick a source (library or a connected player) and scan criteria first, then browse one dense row per duplicate group instead of a giant stacked table.
- Add: Each duplicate group now shows a recommended copy to keep, based on a configurable rule chain (bitrate, lossless format, filename pattern, path, size, newest, with shortest path as the tie-breaker) — editable from a "Keep rules" panel.
- Add: Search, folder filter, difference filter, and sort options for browsing large duplicate lists.
- Add: Select multiple duplicate groups at once and delete, move to a folder, or ignore them together, instead of one group at a time.
- Add: Every delete, move, or ignore action shows a 10-second Undo before anything actually happens on disk.
- Add: Optional "Audio fingerprint" matching finds duplicates with mismatched tags by comparing the actual audio content (requires chromaprint: `brew install chromaprint`).

## v0.702-rc.220926-1510 · 2026-09-22
- Fix: "Open in Finder" on a DAP duplicate now reveals the correct file instead of failing silently.
- Change: DAP duplicate scans are dramatically faster on repeat runs — only files that changed since the last scan are re-read.

## v0.701-rc.220926-1417 · 2026-09-22

## v0.700-rc.210926-2235 · 2026-09-21

## v0.699-rc.210926-2222 · 2026-09-21

## v0.698-rc.210926-2205 · 2026-09-21
- Critical: Fixed DAP duplicate detection (Settings > Duplicate detection > DAP) never finding any duplicates. It was comparing every device file against the wrong music folder, so every file failed silently and the scan always came back empty.

## v0.697-rc.210926-2155 · 2026-09-21

## v0.696-rc.210926-2141 · 2026-09-21

## v0.696-rc.210926-2136 · 2026-09-21

## v0.695-rc.210926-2124 · 2026-09-21

## v0.694-rc.210926-1926 · 2026-09-21

## v0.693-rc.210926-1920 · 2026-09-21

## v0.692-rc.210926-1814 · 2026-09-21
- Add: New Settings toggle, "Keep converted ALAC files after sync" (Data and backup section), lets you stop iPod sync from keeping a local cache of FLAC-to-ALAC conversions, freeing up disk space at the cost of re-converting tracks on every future sync. A "Clear Cache" button reclaims space already used by the cache.
- Add: Sync Logs — a "Sync Logs" section on each DAP and iPod's Gear detail page now shows the last 5 syncs for that device, including files added, updated (due to tag or content changes), removed, or failed (with the reason), plus playlist results, data transferred, and device space after the sync. Single-playlist "export to device" actions are logged too.
- Add: "View activity log" on the Sync wizard's final step now shows this same per-device sync history (not just the run that just finished), and is now also available on the iPod sync flow, which previously had no way to review a sync afterward.
- Add: Clicking "Update now" or the update-available notification now opens an "Update Anthology" summary first, showing what's changed since your current version before you download, instead of going straight to the download link.

## v0.691-rc.190926-1011 · 2026-09-19

## v0.690-rc.190926-0936 · 2026-09-19

## v0.689-rc.190926-0932 · 2026-09-19

## v0.688-rc.190926-0850 · 2026-09-19

## v0.687-rc.190926-0821 · 2026-09-19

## v0.686-rc.190926-0810 · 2026-09-19

## v0.685-rc.190926-0802 · 2026-09-19

## v0.684-rc.190926-0736 · 2026-09-19
- Change: The app is renamed from TuneBridge to Anthology — new app icon, window/menu titles, and macOS bundle identity (`com.anthology.app`). If you already have TuneBridge installed, your library, playlists, and settings are copied over automatically the first time you open Anthology; your old TuneBridge data and app are left untouched, so nothing is lost and you can remove TuneBridge yourself whenever you're ready.
- Change: The project's GitHub home moves from `hashansr/tunebridge` to `hashansr/anthology` (releases from `hashansr/tunebridge-releases` to `hashansr/anthology-releases`). Existing installs will keep finding updates automatically — nothing to do on your end.
- Fix: "Eject and disconnect" on the Sync wizard's final step actually ejects the device now, instead of just closing the wizard without ejecting anything.
- Fix: "View activity log" on the Sync wizard's final step now shows the full list of changes made during that sync, instead of navigating to unrelated listening history.
- Fix: The app window no longer flashes a bright white titlebar strip above the dark "Starting Anthology…" loading screen on launch (visible when macOS is in Light Mode) — the app's native chrome is now always pinned to dark, matching Anthology's own theme.

## v0.683 · 2026-09-14
- Fix: TuneBridge no longer shows a hard "failed to start" error the first time it's slow to come up right after a Mac restart (e.g. when macOS reopens it automatically) — it now shows a brief loading screen and gives the backend up to 45 seconds (was 15) before giving up, and startup progress is now logged to `~/Library/Application Support/TuneBridge/startup.log` for diagnosis if it ever does time out.
- Fix: Syncing to an iPod Classic, Nano 3G, or Nano 4G no longer always fails with "HASH58 requires a firewire_id and none was provided" — TuneBridge now reads the device's FireWire ID automatically during a scan.
- Add: If the FireWire ID can't be auto-detected for one of those iPods, you can now paste it in manually from the iPod's detail page (Configuration section) as a fallback.

## v0.682-rc.090926-1230 · 2026-09-09
- Change: Cleaned up em dashes throughout the app's UI text (messages, tooltips, labels) and native error dialogs, replacing them with plainer punctuation or separators.

## v0.681-rc.090926-1207 · 2026-09-09
- Add: The Sync wizard now warns you upfront, on the device picker (step 1), if a connected DAP or iPod's storage is mounted read-only — showing a "Read-only" chip on the device and an explanation banner — instead of only surfacing the problem after a failed sync.

## v0.680 · 2026-09-09
- Fix: The Sync wizard's final "Done" screen no longer shows a green "up to date" success state when files actually failed to copy (e.g. a read-only or disconnected SD card) — it now shows a clear failure/warning state, lists exactly which tracks failed and why, and warns before you disconnect the device.

## v0.679-rc.210826-1245 · 2026-08-21
- Add: Playlist import now supports Apple Music/iTunes XML playlist exports (e.g. from SongShift), not just M3U/M3U8.
- Fix: Toast messages for playlist import errors were too long and got clipped by the toast pill — shortened to fit on one line.

## v0.678-rc.210826-1219 · 2026-08-21
- Fix: Importing a playlist file that has no tracks in it now shows a clear message explaining the file looks empty, instead of silently opening the import screen with 0 matched songs.
- Fix: Importing a completely empty file (0 bytes) is now caught immediately with a clear message, before TuneBridge even tries to analyse it.
- Fix: If creating a playlist during import succeeds but adding its tracks fails, you now get an error message instead of the failure happening silently.
- Add: The import screen now tells you when only some unmatched tracks are shown (e.g. "showing first 30 of 40") instead of leaving the rest unexplained.

## v0.677-rc.200826-1650 · 2026-08-20
- Fix: Sync's required-space estimate for DAPs no longer counts tag-only updates against the space needed, since those just overwrite an existing file in place and shouldn't have inflated the "Required" figure.

## v0.676-rc.200826-1631 · 2026-08-20
- Fix: Home's Recently Added carousel now updates as soon as a library scan finishes, instead of waiting up to 30 seconds.

## v0.675-rc.200826-1545 · 2026-08-20
- Fix: Adding untagged songs from a brand-new artist no longer files them under generic "Unknown Artist/Unknown Album" folders — TuneBridge now reads the artist and song title from the filename (e.g. "Artist - Title.flac") and names the folders after them, per your chosen structure.

## v0.674 · 2026-08-19

## v0.673-rc.160826-1411 · 2026-08-16

## v0.672-rc.140826-1534 · 2026-08-14

## v0.671-rc.140826-1502 · 2026-08-14

## v0.670-rc.140826-1418 · 2026-08-14
- Add: Settings now has a search box that filters every tab to matching options as you type, so you no longer have to guess which tab a setting lives on.
- Fix: The "Support TuneBridge" card no longer jumps to the top of the App tab ahead of Updates, Backup, and Troubleshooting.
- Fix: Removed an empty, non-functional "Appearance" heading left behind in Settings after the Cover Flow toggle moved to the Albums view.
- Fix: The Settings health check's idle placeholder now shows all 6 checks (including iPod Sync) instead of 5, matching the result after running it.
- Change: Cleaned up wording in the Bulk Tag Editing section of Settings and renamed its heading to "Bulk tag editing" for consistency with the rest of Settings.

## v0.669-rc.140826-1324 · 2026-08-14

## v0.668-rc.140826-1201 · 2026-08-14

## v0.667-rc.140826-1145 · 2026-08-14

## v0.666-rc.140826-1123 · 2026-08-14
- Change: Starting Track Radio, playing an album/playlist, or clicking a new song now clears the old queue instead of letting it pile up — but anything you explicitly added via "Add to Queue" or "Play Next" is kept and plays right after, in its own "Play Next" section, even with shuffle on.

## v0.665-rc.140826-0854 · 2026-08-14
- Fix: Inspired-by playlists no longer contain multiple versions of the same song (e.g. a live recording alongside the studio version).
- Fix: Opening an Inspired-by playlist now always shows it in its original, intentional order, even if another playlist's sort order was active.
- Fix: The seed song in an Inspired-by playlist's preview can no longer be accidentally removed before saving.

## v0.664-rc.140826-0810 · 2026-08-14
- Fix: Track Radio / Continuous Play no longer queues multiple versions of the same song (e.g. a live recording and the studio version back-to-back) in one session.
- Fix: Track Radio / Continuous Play now spreads the queue across more artists instead of one artist dominating it.

## v0.663-rc.140826-0803 · 2026-08-14

## v0.662-rc.130826-2350 · 2026-08-13
- Change: The background sonic analysis progress toast no longer shows a "Loading model" step — it now stays quiet until analysis actually starts, then reads "Sonic analysis in progress NN%", finishing with "Sonic analysis complete".

## v0.661-rc.130826-2326 · 2026-08-13

## v0.658-rc.130826-2301 · 2026-08-13
- Add: Sonic analysis (which powers Inspired by, Track Radio, and Continuous Play) now starts automatically in the background whenever new songs are added — via a library scan or the Import feature — with a progress toast, and resumes on its own next time the app opens if it was interrupted.
- Fix: Inspired by no longer builds a confusing one-song "playlist" when there isn't enough sonic analysis data yet for a song — it now shows a clear "not enough analysed tracks" message instead.
- Fix: Continuous Play now explains why it stopped adding songs (e.g. missing sonic analysis for the current track) instead of silently going quiet.

## v0.657-rc.130826-2231 · 2026-08-13
- Add: Sonic Profile now includes a "Sonic Map" — a 2D visualisation grouping your library into sonic clusters by deep audio similarity, with a legend showing each cluster's dominant genre and track count. Includes its own "Analyse" action to build the map.
- Change: Gear Compatibility Analysis now groups untagged tracks (no genre metadata) by sonic similarity instead of lumping them all into one generic "unknown" bucket, giving more meaningful genre-match breakdowns for libraries with incomplete tagging. Tracks that already have genre tags are unaffected.

## v0.656-rc.130826-2142 · 2026-08-13
- Change: "Library Mix" is now called "Inspired by" — the right-click "Create Inspired Playlist" menu item, its modal, and the playlist type badge are renamed to match, and playlists saved from it are now named "Inspired by <song>" instead of "Library Mix · <song>".

## v0.655-rc.130826-1847 · 2026-08-13
- Change: The right-click "Create Track Radio" menu item, its modal, and the playlist type badge are now called "Library Mix" instead.
- Change: "Related Tracks" is now called "Track Radio" and no longer opens a pop-up — right-clicking a song and choosing "Track Radio" immediately queues that song together with its sonically related tracks and starts playing.
- Fix: Distributable app (DMG) build no longer fails with a disk-space error during packaging.
- Fix: The bundled distributable app was silently missing two dependencies required for Genius Playlist / Continuous Play's sonic analysis, which would have crashed the first time anyone used the feature — now correctly included.
- Change: Distributable app and DMG download size reduced (app ~19MB smaller, DMG ~35% smaller) by removing an unused dependency and switching to better DMG compression.

## v0.660-dev.130826+0122c66 · 2026-08-13
- Change: "Genius Playlist" is now called "Track Radio" throughout the app (the right-click "Create Track Radio" menu item, the modal, the playlist type badge, and the default name given to saved playlists).

## v0.656-dev.130826+d8bcc64 · 2026-08-13
- Add: Foundation for a new sonic-similarity engine (Genius Playlist / Continuous Play, in progress) — a background "Analyse Sonic Profile" pass computes a deep audio embedding per track, with a "Related Tracks" option on any song's right-click menu to preview its closest sonic matches while the rest of the feature is built out.
- Add: Genius Playlist — right-click any song → "Create Genius Playlist" to build a 25/50/75/100-track playlist that opens on the seed song and travels through a musical arc (familiar neighbours → wider exploration → rediscovered tracks → back to the seed's sound), with Play, Refresh, and Save.
- Add: Genius Playlist gained a Familiar / Balanced / Explore discovery slider that shifts the mix toward songs you already know vs. underplayed and forgotten tracks in your library, and now refuses to recommend a track just because it's unheard — a track has to already sound right for the playlist before its novelty counts in its favour.
- Change: "Auto Play" is now "Continuous Play" throughout the player — it's been rebuilt on the same sonic-similarity engine as Genius Playlist, so what plays next is chosen by how it actually sounds compared to your recent listening, not just genre/energy matching. It now also builds a real session as you listen: it leans on the song that started your session early on, gradually lets the sound drift further as you keep accepting what it plays, snaps back toward something safer after a couple of skips, and never stacks more than two exploratory picks in a row.
- Remove: "AI Mix" and rule-based "Smart Playlists" have been retired now that Genius Playlist covers both use cases — building a mix from a seed song, or filtering by genre/year/format. Existing playlists created by either are untouched and still play normally; only the generation tools themselves are gone. The sidebar's "AI Mix" and "Smart Rules" quick-action buttons have also been removed.

## v0.653-rc.040826-1526 · 2026-08-04
- Fix: On a narrower window, the click-wheel iPod sync review screen hid the "Songs on iPod"/"Playlists on iPod" labels (leaving two bare numbers) and let the footer's storage summary push the Sync button off the edge of the screen. Both now reflow onto their own row instead of overlapping or disappearing.

## v0.652-rc.040826-1306 · 2026-08-04

## v0.651-rc.040826-1128 · 2026-08-04
- Fix: A song already on a click-wheel iPod would permanently fail to match its local library counterpart — and so could never be detected as "tags changed" — if a "feat. X" credit had been reformatted or moved out of the artist/title since it was first synced (e.g. by the recent artist-grouping cleanup). It's now matched even when that credit differs, unless doing so would be ambiguous with a genuinely different track.

## v0.650-rc.040826-1046 · 2026-08-04
- Fix: Duplicate track detection (Settings and the per-DAP duplicate scan) required titles, artists, and albums to match exactly, so real duplicates with slightly different tagging — different whitespace or bracket punctuation, a truncated album tag, a collaboration credit added to one copy — were invisible to it. Detection is now tolerant of that kind of drift while still requiring an exact title match, so it won't merge genuinely different songs or versions.

## v0.649-rc.040826-0952 · 2026-08-04
- Fix: Starting a sync (DAP, SD card, or iPod) compared your device against whatever the library last looked like as of the last manual rescan, which could be stale if a track's tags had been edited outside TuneBridge since then. Sync now refreshes the library first, so it always compares against what's actually on disk.
- Change: Polished the click-wheel iPod sync review screen — added a "Refresh" button next to Rescan, shortened panel titles, reordered the tabs, and reworked the bottom summary into three aligned columns so each storage figure sits above its related count. Also added keyboard focus outlines and a search focus ring that were missing on this screen.

## v0.648-rc.040826-0755 · 2026-08-04

## v0.647-rc.030826-2131 · 2026-08-03

## v0.646-rc.030826-2111 · 2026-08-03

## v0.645-rc.030826-1708 · 2026-08-03
- Fix: Updated ID3/FLAC tags (e.g. Artist, Album Artist) on songs already synced to a DAP or SD card were silently never re-copied, no matter how the tags were edited — a bug in how DAP settings were saved was quietly erasing the sync history needed to detect the change on every sync. Tag changes are now detected reliably and offered for re-sync under a new "Tags Updated" section in the sync review screen.
- Add: Click-wheel iPod sync now detects when a song already on the device has had its tags edited locally, and updates the on-device entry accordingly (no re-transcoding needed) — shown under a new "Tags Changed" tab when reviewing what to sync.

## v0.644 · 2026-08-03
- Fix: The "Sync in progress" toast showed the raw, unrounded progress number (e.g. "68.21743388834476%") instead of a clean whole percentage.

## v0.643 · 2026-08-03

## v0.642-rc.030826-1119 · 2026-08-03
- Fix: Reopening Sync while a click-wheel iPod sync was still running in the background used to show the device picker instead of the in-progress sync, effectively losing track of it. It now resumes straight into the running sync screen, matching how this already worked for DAPs.
- Add: A live toast now appears whenever you navigate away from an active sync (DAP or iPod), showing its progress percentage and updating as it proceeds. Click it to jump straight back to the sync screen.
- Fix: Quitting TuneBridge while a click-wheel iPod sync was in progress closed the app immediately with no warning, unlike DAP syncs which already prompted first. Quitting mid-sync for either device type now shows the same confirmation before closing.

## v0.640 · 2026-08-03

## v0.639 · 2026-08-03

## v0.638 · 2026-08-03

## v0.637 · 2026-08-03

## v0.636-rc.030826-0820 · 2026-08-03
- Fix: Album art on a click-wheel iPod would only show on the "Now Playing" screen for one song per album, even though every song had a correctly-linked cover - because when several songs shared the exact same picture, they were all made to share one internal artwork record too, and the device only displays "Now Playing" art for whichever one song that shared record still remembers as its owner. Every song with art now gets its own record (still reusing the same image data underneath, so this doesn't use extra space), so "Now Playing" art now shows correctly for every song, not just one per album.

## v0.635-rc.030826-0815 · 2026-08-03

## v0.634-rc.030826-0806 · 2026-08-03

## v0.633-rc.030826-0740 · 2026-08-03
- Fix: The delete and edit/rename buttons on a DAP, IEM, or iPod's detail page no longer stay pinned to the top of the screen while scrolling — they now sit next to the device name at the top of the page like everything else.
- Fix: Songs synced to a click-wheel iPod from 24-bit FLAC sources could stutter or skip unpredictably during playback, because they were transcoded to ALAC keeping the original 24-bit depth, which these devices only support through an unreliable on-device workaround. Audio transcoded for these devices is now always converted down to 16-bit, and the resulting files are also restructured the way iTunes always produced them for these devices, which may further reduce skipping/start-up delay. Songs already synced before this fix need to be removed and re-added once to pick up the corrected audio.
- Fix: The bitrate reported for songs on a click-wheel iPod (and used by the device to size its playback buffer) was carried over unchanged from the original FLAC file even after transcoding to ALAC, so it could read far higher than the ALAC file's real bitrate, especially for hi-res sources - contributing to the stutter/skip issue above. It's now measured from the actual transcoded file, and that file is also correctly marked as variable-bitrate (how ALAC actually works) instead of constant-bitrate.
- Fix: Album art for click-wheel iPod sync was pulled independently from each individual song's own file tags, so songs on the same album could inconsistently end up with or without a cover depending on which files happened to have embedded art. It now reuses the same shared album art the rest of the app already shows consistently, falling back to the song's own file only if that's missing - and a song still missing art after both is now called out in the sync summary instead of silently having none.

## v0.632-rc.020826-0958 · 2026-08-02
- Change: Standardised close ("X"), checkmark, search, chevron, and delete icons across the app to consistent shapes, sizes, and stroke weights that were previously drifting between screens.

## v0.631-rc.020826-0938 · 2026-08-02

## v0.630 · 2026-07-31

## v0.629-rc.310726-1604 · 2026-07-31
- Fix: Songs from hi-res FLAC albums (96kHz/176.4kHz/192kHz remasters) would silently skip during playback after syncing to a click-wheel iPod, since they were transcoded to ALAC at their original high sample rate, above what the device can decode. These are now downsampled to a safe rate before transcoding, and a failed/out-of-range transcode is now caught and reported as a sync error instead of being written to the device silently. Albums already synced before this fix need to be removed and re-added once to pick up the corrected audio.
- Fix: Removing and re-adding the same song to an iPod in one sync (the exact step needed to fix the hi-res skip issue above) could leave that song pointing at a file that no longer existed on the device, so it would vanish from playback entirely instead of being repaired. The device-side sync no longer confuses a file that's about to be deleted with a reusable leftover from an interrupted sync.
- Fix: Album artwork was never showing up on click-wheel iPods for any track. Every already-on-device song was silently losing its permanent artwork link on each sync, because the sync was writing that song's temporary on-device slot number into the field that's supposed to hold its permanent ID - so on the very next sync, its cover art could no longer be found. Existing songs affected by this need one more sync (which will now keep their permanent ID stable) before their artwork reappears.
- Fix: Storage numbers in the sync wizard (and elsewhere) read noticeably smaller than what Finder shows for the same device, e.g. a device Finder calls 255.7 GB appeared as 238.1 GB - both were correct byte counts, just computed with two different meanings of "GB". Now computed the same way Finder/macOS does, so the numbers match.

## v0.628-rc.310726-1501 · 2026-07-31

## v0.627-rc.310726-1418 · 2026-07-31
- Add: Syncing a playlist to an iPod now warns first if any of its songs have been moved, renamed, or removed from your library, and lets you choose to sync anyway (skipping just those songs), skip the affected playlists, resolve them right there (same replace/remove flow as Playlist › Resolve Playlist), or cancel.
- Fix: Cancelling an in-progress iPod sync used to delete every song already copied during that run and write nothing to the device, discarding potentially hours of transcoding work. Cancelling now keeps everything already copied/decided and writes the device library with just that, so nothing already done is lost - only the remaining, not-yet-reached songs and playlists are skipped.
- Fix: New builds were failing a design-system check because the "some tracks are no longer in your library" sync warning wasn't registered as one of the dialogs allowed to use the compact confirm-dialog style.

## v0.626-rc.300726-2129 · 2026-07-30
- Fix: iPod playlists that had one or more tracks previously removed from the library no longer fail to sync entirely — they now sync with just those tracks skipped, and the sync summary calls out what was skipped instead of blocking the whole playlist forever.

## v0.625-rc.300726-2052 · 2026-07-30

## v0.624-rc.300726-1541 · 2026-07-30

## v0.623-rc.300726-1532 · 2026-07-30

## v0.622-rc.300726-1436 · 2026-07-30

## v0.621-rc.300726-1104 · 2026-07-30

## v0.620-rc.300726-1037 · 2026-07-30

## v0.619-rc.300726-1021 · 2026-07-30

## v0.618-rc.300726-1018 · 2026-07-30

## v0.617-rc.300726-1010 · 2026-07-30

## v0.616-rc.300726-1001 · 2026-07-30

## v0.615-rc.300726-0947 · 2026-07-30

## v0.614-rc.280726-2045 · 2026-07-28

## v0.613-rc.280726-1546 · 2026-07-28

## v0.612-rc.280726-1526 · 2026-07-28

## v0.611-rc.280726-1446 · 2026-07-28
- Fix: Show a loading spinner while devices load on the Sync screen's device picker, instead of a blank gap

## v0.610-rc.280726-1435 · 2026-07-28

## v0.609-rc.280726-1350 · 2026-07-28

## v0.608-rc.280726-1323 · 2026-07-28

## v0.607-rc.280726-1312 · 2026-07-28

## v0.606-rc.280726-1305 · 2026-07-28

## v0.605-rc.280726-1259 · 2026-07-28

## v0.604-rc.280726-1244 · 2026-07-28

## v0.603-rc.280726-1238 · 2026-07-28

## v0.602-rc.280726-1237 · 2026-07-28

## v0.601-rc.280726-1219 · 2026-07-28

## v0.600-rc.280726-1157 · 2026-07-28

## v0.599-rc.280726-0835 · 2026-07-28
- Change: DAPs and iPods are now added through a single "Add device" button that first asks which type of device you're adding, then shows the matching form, instead of two separate add buttons.
- Change: The Gear page now shows DAPs and iPods together in one combined "Devices" list instead of two separate sections, with iPods marked with an "iPod" tag.

## v0.598-rc.270726-2118 · 2026-07-27

## v0.597-rc.270726-2109 · 2026-07-27
- Fix: The Done button on the iPod sync completion screen looked enabled but couldn't be clicked.

## v0.596-rc.270726-2034 · 2026-07-27
- Change: The iPod sync completion screen now matches the one shown after syncing other devices, with a summary of what was added/removed/synced, a breakdown of changed tracks and playlists, and current storage space.
- Add: An Eject button on the iPod sync completion screen safely ejects the device.

## v0.595-rc.270726-1938 · 2026-07-27

## v0.594-rc.270726-1748 · 2026-07-27
- Remove: The redundant confirm-the-counts screen before an iPod sync starts. Clicking Continue on the review screen now starts the sync directly, matching how syncing works for other devices.
- Fix: The iPod review screen's Continue button now waits for the library comparison to finish before it can be used, instead of allowing a sync to start with an incomplete list of what's missing.
- Fix: The Back button on a failed or cancelled iPod sync screen did nothing; it now correctly returns to the review screen.

## v0.593-rc.270726-1659 · 2026-07-27
- Add: iPod sync now shows real-time progress, including a live progress bar, item counts, time remaining, a "now processing" row (with a visible FLAC to ALAC conversion step), a phase checklist, and a feed of recently completed items, matching the detail already shown for DAP syncing.
- Add: iPod syncs can now be cancelled while in progress; cancellation is safely refused once the on-device library write has begun.
- Add: iPod sync now shows a summary screen on completion, including a list of any songs that failed to sync.
- Fix: A background refresh after finishing an iPod sync could overwrite the "Done" button with stale "Continue" text from the previous screen.
- Fix: The iPod sync screen's title no longer shows a "Sync" prefix and stray dash; it now matches the plain device name shown on the previous step.

## v0.592-rc.270726-1616 · 2026-07-27

## v0.591-rc.270726-1556 · 2026-07-27

## v0.590-rc.270726-1549 · 2026-07-27

## v0.589-rc.270726-1512 · 2026-07-27

## v0.588-rc.270726-1433 · 2026-07-27
- Change: SortableJS and Chart.js are now bundled with the app instead of loaded from a CDN at startup, so drag-and-drop and charts keep working offline and no longer contact a third party on every launch.
- Add: Settings health check now detects ffmpeg (required for syncing FLAC to click-wheel iPods) and offers a one-click "Install ffmpeg" button, matching the existing mpv check.
- Fix: Syncing to a click-wheel iPod now fails fast with one clear message if ffmpeg is missing, instead of a confusing per-track error.
- Fix: Reconciled the license and privacy text shown in-app, in the README, and in the Privacy Policy so contact details, copyright year, and disclosed network requests (including update checks and listening history) match everywhere.

## v0.587-rc.270726-1413 · 2026-07-27

## v0.586-rc.270726-1359 · 2026-07-27

## v0.585-rc.270726-1222 · 2026-07-27

## v0.584-rc.270726-1157 · 2026-07-27

## v0.583-rc.270726-0854 · 2026-07-27

## v0.582-rc.270726-0848 · 2026-07-27

## v0.581-rc.270726-0835 · 2026-07-27

## v0.580-rc.260726-1838 · 2026-07-26

## v0.579-rc.260726-0931 · 2026-07-26
- Add: iPod Sync wizard now shows live available/required/remaining storage space as you check and uncheck songs and playlists, including a capacity bar on the device picker — the same storage summary already shown for regular DAP syncs. Continuing is blocked if your selections would exceed the iPod's free space.
- Change: The iPod Sync wizard's browse/select step now uses the same filter-chip layout as the DAP sync review screen (All / Songs / Playlists / Songs to add / Playlists to add) instead of two grouped sections, and card headers now show total size alongside track counts.

## v0.578-rc.260726-0907 · 2026-07-26
- Change: The iPod Sync wizard step now separates what's on the device from what's not into two clearly labelled sections ("Currently on this iPod" and "In your library, not on this iPod"), with clearer titles, empty-state messages, and instructions, and drops the extra progress-card chrome so it matches the regular device sync review screen even more closely.

## v0.577-rc.250726-1902 · 2026-07-25

## v0.576-rc.250726-1756 · 2026-07-25
- Fix: Pagination controls in the Sync wizard's review cards (iPod and regular device sync alike) stayed visible even when a card was collapsed, since the pager sits outside the part of the card that's supposed to hide.

## v0.575-rc.250726-1657 · 2026-07-25
- Fix: The Playlists list in the iPod Sync wizard step had no pagination controls, unlike Artists, since a typical playlist count fell right at the (invisible) page-size threshold. Lowered the shared page size so pagination now shows for both.
- Add: The iPod Sync wizard step now also shows what's in your library but not yet on the device — "Songs to add" and "Playlists to add", with the same browsable, checkable cards as the on-device Playlists/Artists sections. Anything already on the iPod is left out automatically. Continuing syncs everything you've kept, removed, and added in one pass.

## v0.574-rc.250726-1144 · 2026-07-25
- Change: The iPod Playlists/Artists review screen in the Sync wizard now matches the look of the regular device sync review screen — same cards, checkboxes, artwork thumbnails, and pagination style throughout.

## v0.573-rc.250726-1117 · 2026-07-25
- Add: The Sync wizard's device picker now lists iPods alongside DAPs, in separate "DAPs" and "iPods" sections, so you no longer need to go to Gear to sync an iPod.
- Add: After scanning an iPod in the Sync wizard, its Playlists and Artists (grouped by Album) are browsable in a collapsible accordion, with paging for long lists, and a checkbox on every playlist, artist, album, and song lets you choose what to keep on the device. Continuing takes you to a dedicated sync step that adds anything missing and removes anything you unchecked, in one pass.
- Fix: Scanning an iPod's library on a built/installed app failed with "No module named iopenpod" — a vendored dependency wasn't being packaged into distributable builds.

## v0.572-rc.250726-1036 · 2026-07-25

## v0.571-rc.250726-1006 · 2026-07-25

## v0.570-rc.250726-0951 · 2026-07-25
- Add: The Sync wizard's device picker now lists iPods alongside DAPs, in separate "DAPs" and "iPods" sections. Selecting an iPod opens a quick scan/sync-now panel right inside the wizard, so you no longer need to go to Gear to sync an iPod.
- Add: After scanning an iPod in the Sync wizard, its Playlists and Artists (grouped by Album) are now browsable in a collapsible accordion, with paging for long lists.

## v0.569-dev.240726+32d54a6 · 2026-07-24

## v0.568 · 2026-07-24
- Change: Settings → Scan history now always loads with the latest scan collapsed; click to expand.
- Fix: Sync Music's eject button on the final step no longer gets stuck on "Ejecting…" after the device is safely ejected — it now shows "Ejected" once the eject completes.

## v0.567 · 2026-07-24
- Fix: Music import with "Overwrite existing" conflict handling no longer fails silently. The overwritten file's tags weren't being refreshed in the library because of an internal database conflict — the file itself was replaced on disk, but the catalogue entry stayed stale.
- Fix: Albums view no longer forces itself back into Cover Flow on every app launch. A leftover one-time migration was re-applying an old Cover Flow flag on every startup, overriding your actual saved Grid/List preference each time.

## v0.566-rc.190726-1512 · 2026-07-19

## v0.565-rc.190726-1507 · 2026-07-19
- Add: DAP detail page now shows a count of tracks whose tags were edited locally since the last sync to that device, so tag changes made outside a full library rescan aren't missed.
- Fix: IEM Match scores were unrealistically high across the board (every IEM showing 80%+ "strong fit" for every genre, with no real differentiation). The scoring curve is now steeper, so genuinely mismatched IEMs (e.g. bass-heavy sets against a mid-forward library) correctly score lower instead of blending into the same "strong fit" band as well-tuned ones.

## v0.564-rc.190726-1433 · 2026-07-19
- Change: IEM Match accuracy overhaul: new Presence band (1.5-3 kHz) closes a scoring gap in the pinna-gain region, audio analysis now uses a true stereo downmix, match scores use non-overlapping core bands so bass and treble are no longer over-weighted, and genre fingerprints are computed in the loudness domain with genre-family consolidation. Requires a one-time library re-analysis.
- Add: Harman IE 2019 built-in scoring target, now the default for IEM Match. A target selector in the IEM Match header switches between Harman, Flat, and any saved baselines.
- Fix: PEQ-adjusted match scores shown in the UI now use the same formula as the server, so summary percentages match exactly.
- Fix: Multi-genre tracks no longer count multiple times in library match weighting and coverage percentages.

## v0.563-rc.190726-0925 · 2026-07-19

## v0.562-rc.180726-1928 · 2026-07-18
- Add: Bulk tag update via CSV — export your library catalogue, edit tags in a spreadsheet, and re-import to update matching tracks. Includes column mapping, a full change preview with per-row selection, and one-click undo from Settings (Library → Bulk Tag Editing → Advanced).
- Add: CSV export now includes every tag TuneBridge can edit (Comment, Composer, Compilation) plus a Track ID column, and always includes Track ID/File Path so exports can be re-imported cleanly.
- Change: Rescanning your library now also reads Comment, Composer, and Compilation tags.

## v0.561-rc.180726-1808 · 2026-07-18

## v0.560-rc.180726-1317 · 2026-07-18

## v0.559 · 2026-07-18

## v0.558-rc.300626-1147 · 2026-06-30

## v0.557-rc.300626-1055 · 2026-06-30

## v0.556-rc.300626-1048 · 2026-06-30

## v0.555-rc.300626-1030 · 2026-06-30
- Fix: Tracks stored directly in the artist folder (no album subfolder) no longer appear under "Unknown" in the sync preview tree

## v0.554-rc.270626-1833 · 2026-06-27

## v0.553-rc.270626-0849 · 2026-06-27

## v0.552 · 2026-06-27

## v0.551-rc.270626-0003 · 2026-06-27

## v0.550-rc.260626-2355 · 2026-06-26

## v0.549-rc.260626-2333 · 2026-06-26

## v0.548-rc.260626-2312 · 2026-06-26

## v0.547-rc.260626-2301 · 2026-06-26

## v0.546-rc.260626-2247 · 2026-06-26

## v0.545-rc.260626-2222 · 2026-06-26

## v0.544-rc.260626-1855 · 2026-06-26
- Fix: Library scan no longer skips album folders whose names begin with `...` (e.g. `...ish`, `...Nothing Like The Sun`)

## v0.543-rc.260626-1717 · 2026-06-26

## v0.542 · 2026-06-26

## v0.541-rc.260626-1502 · 2026-06-26

## v0.540-rc.260626-1452 · 2026-06-26

## v0.539-rc.260626-1441 · 2026-06-26

## v0.538-rc.260626-1435 · 2026-06-26

## v0.537-rc.260626-1420 · 2026-06-26

## v0.537-rc.260626-1416 · 2026-06-26

## v0.536-rc.260626-1409 · 2026-06-26

## v0.535-rc.260626-1405 · 2026-06-26
- Add: Cover Flow remembers the last selected album across navigation — returning to Albums picks up where you left off
- Change: Cover Flow actions menu now uses the standard album context menu (matching grid/list right-click), with "Show in library" and "Show artist" as additional navigation items

## v0.534-rc.260626-1358 · 2026-06-26

## v0.533-rc.260626-1354 · 2026-06-26
- Fix: Artist detail now has its own independent grid/list layout preference, separate from the main Albums view
- Fix: Cover Flow button no longer appears in Artist detail — it is only available on the main Albums screen
- Fix: Albums no longer go blank in Artist detail when Cover Flow was the active mode on the Albums screen
- Fix: Album cover placeholder is now a small centred icon instead of a full-size fill

## v0.532-rc.260626-1349 · 2026-06-26
- Fix: Albums search no longer loses focus or drops spaces while typing in Cover Flow mode
- Fix: No-results empty state now hides the Cover Flow carousel correctly when search yields no matches
- Add: Cover Flow is now a 4th layout toggle button on the Albums toolbar (alongside the two grid and list buttons)
- Remove: Cover Flow toggle removed from Settings — use the Albums toolbar button instead

## v0.531-rc.260626-1320 · 2026-06-26

## v0.530-rc.260626-1310 · 2026-06-26

## v0.529-rc.260626-1016 · 2026-06-26

## v0.528-rc.260626-0940 · 2026-06-26

## v0.527-rc.260626-0921 · 2026-06-26

## v0.526-rc.260626-0909 · 2026-06-26

## v0.525-rc.260626-0846 · 2026-06-26

## v0.524-rc.260626-0837 · 2026-06-26

## v0.523-rc.260626-0748 · 2026-06-26
- Change: Cover Flow v2 -- tighter iPod-style card stacking, steeper perspective angles, Play and Info action buttons replace nav arrows, track count in album meta, double-click to play, Enter plays album, missing-artwork placeholder

## v0.522-rc.250626-2221 · 2026-06-25
- Add: Cover Flow album browser -- enable in Settings > App to replace the albums grid with a classic 3D carousel with reflections, glow, and smooth navigation; supports keyboard arrows, mouse wheel, and scrubber

## v0.521-rc.250626-2155 · 2026-06-25

## v0.520-rc.250626-2118 · 2026-06-25

## v0.519-rc.250626-2059 · 2026-06-25

## v0.518-rc.250626-2051 · 2026-06-25

## v0.517-rc.240626-1338 · 2026-06-24

## v0.516-rc.240626-1332 · 2026-06-24

## v0.515-rc.240626-1322 · 2026-06-24

## v0.514-rc.240626-0940 · 2026-06-24
- Change: Help Center converted from a modal to a full Settings-style page with three tabs (Getting started, How it works, Paths & files); reachable via the ? button, closeable via back orb

## v0.513-rc.240626-0741 · 2026-06-24

## v0.512 · 2026-06-23

## v0.511-rc.230626-1358 · 2026-06-23

## v0.510-rc.230626-1011 · 2026-06-23

## v0.509-rc.230626-0838 · 2026-06-23

## v0.508-rc.230626-0806 · 2026-06-23
- Fix: PEQ copy to DAP failed with 500 when peq_folder was stored as a device-relative absolute path (e.g. `/.rockbox/eqs/`) — resolved correctly against the device mount root

## v0.507-rc.230626-0715 · 2026-06-23

## v0.506-rc.220626-2153 · 2026-06-22
- Add: Rockbox DAP PEQ copy — converts APO filters to Rockbox `.cfg` format (integer-encoded freq/Q/gain, `eq peak filter` syntax) and saves to `/.rockbox/eqs/` on the device; unsupported filter types (LPQ, HPQ, etc.) are reported as skipped in the confirmation message
- Add: Rockbox model preset now auto-fills the PEQ folder to `<mount>/.rockbox/eqs` when selected in the DAP modal

## v0.505-rc.220626-2134 · 2026-06-22

## v0.504-rc.220626-2126 · 2026-06-22
- Add: Sync > Playlists — checking a playlist now auto-selects its missing songs in "New Songs"; unchecking removes them (unless manually chosen); playlist rows show "N songs not on device" count; auto-added songs show a "via playlist" badge

## v0.503 · 2026-06-22

## v0.502 · 2026-06-22

## v0.501-rc.220626-1553 · 2026-06-22

## v0.500-rc.220626-1128 · 2026-06-22

## v0.499-rc.220626-1113 · 2026-06-22

## v0.498-rc.220626-0949 · 2026-06-22

## v0.497-rc.220626-0833 · 2026-06-22

## v0.496-rc.200626-1449 · 2026-06-20

## v0.495-rc.200626-1439 · 2026-06-20

## v0.494-rc.200626-1431 · 2026-06-20

## v0.493-rc.200626-1423 · 2026-06-20

## v0.492-rc.200626-1414 · 2026-06-20

## v0.491-rc.200626-1359 · 2026-06-20

## v0.490-rc.200626-0919 · 2026-06-20

## v0.489-rc.200626-0854 · 2026-06-20

## v0.488-rc.200626-0848 · 2026-06-20

## v0.487-rc.200626-0841 · 2026-06-20

## v0.486-rc.200626-0839 · 2026-06-20

## v0.485-rc.200626-0823 · 2026-06-20

## v0.484-rc.200626-0810 · 2026-06-20

## v0.483-rc.190626-1738 · 2026-06-19

## v0.482-rc.190626-1722 · 2026-06-19

## v0.481-rc.190626-1712 · 2026-06-19
- Add: Export Library Catalogue — Settings > Library now has an "Export CSV…" button that lets you choose which columns to include (Title, Artist, Album, Year, Format, Bit Depth, Sample Rate, Bitrate, Genre, Duration, Date Added, and more) and saves a UTF-8 CSV spreadsheet via the native macOS Save dialog (or browser download in dev mode)

## v0.480-rc.190626-1702 · 2026-06-19

## v0.479-rc.190626-1648 · 2026-06-19
- Fix: Resolve Playlist now shows track name, artist, album and artwork for missing tracks; previously showed "Unknown Track" when metadata was unavailable
- Fix: Library rescan now records removed tracks so Resolve Playlist can identify them in future sessions

## v0.478-rc.190626-1618 · 2026-06-19

## v0.477-rc.190626-1600 · 2026-06-19
- Add: Resolve Playlist — right-click any playlist to surface missing tracks (IDs no longer in library), see suggested replacements matched by title/artist/album (edition tags like Remastered/Deluxe ignored), and apply replacements or removals in one step

## v0.476 · 2026-06-19

## v0.475 · 2026-06-19

## v0.474-rc.180626-1656 · 2026-06-18

## v0.473-rc.180626-1651 · 2026-06-18

## v0.472 · 2026-06-18

## v0.471-rc.180626-1306 · 2026-06-18

## v0.470-rc.180626-1142 · 2026-06-18

## v0.469-rc.180626-1100 · 2026-06-18

## v0.468 · 2026-06-18

## v0.467-rc.120626-1036 · 2026-06-12
- Add: Import Step 5 now lists every file that failed to copy, showing the filename and reason so users know exactly what went wrong

## v0.466-rc.120626-1012 · 2026-06-12
- Fix: Import Step 4 now correctly detects tracks that already exist in the library using metadata comparison (artist + album + title), catching cases where track number padding or title sanitisation differences caused path-based checks to silently miss duplicates
- Fix: Import conflict badge now shows a specific reason — "File exists", "In library", or "Duplicate" — instead of a generic "Exists" label

## v0.465-rc.100626-1713 · 2026-06-10

## v0.464-rc.100626-1254 · 2026-06-10

## v0.463-rc.100626-0922 · 2026-06-10

## v0.462-rc.100626-0847 · 2026-06-10

## v0.461-rc.100626-0825 · 2026-06-10

## v0.460-rc.100626-0816 · 2026-06-10

## v0.459-dev.100626+4a65c2c · 2026-06-10

## v0.458-dev.100626+4a65c2c · 2026-06-10
- Change: File Organisation view replaced with a 5-step guided wizard (Task → Source → Structure → Preview → Apply) — replaces the previous tab-based layout
- Add: Structure step includes an inline pattern editor with atomic field chips (Album Artist, Artist, Album, Title, Track #, Disc #, Year, Genre), separator buttons, and a live path preview showing how files will be named
- Add: Stepper header shows progress across all 5 steps with clickable back-navigation to visited steps
- Add: Wizard footer is persistent and always visible above the player bar, showing the active structure name and a context-sensitive Next/Apply button

## v0.457-dev.090626+4a65c2c · 2026-06-09

## v0.456-dev.060626+3d5aeda · 2026-06-06
- Change: File Organisation moved from three Settings modals to its own dedicated page with Templates / Organise Library / Import Songs tabs
- Add: Safety validation warns when a template would produce path segments starting with "." (hidden files on macOS/Linux) — shown as a live warning in the template editor, an amber banner in the preview step, a per-row "⚠ hidden" badge, and a disabled Apply button until the template is fixed

## v0.455-rc.050626-1619 · 2026-06-05

## v0.454 · 2026-06-03

## v0.453-rc.310526-1635 · 2026-05-31
- Change: IEM compare limited to exactly 2 IEMs; non-selectable cards dim once both slots are filled
- Fix: FR comparison graph no longer appears squashed — dialog widened from 680px to 920px giving a proper 2:1 aspect ratio
- Fix: FR region-band overlay controls moved out of the modal title row into their own dedicated row
- Fix: selection highlight on IEM rows in compare mode now applies correctly

## v0.452-rc.310526-1608 · 2026-05-31

## v0.451-rc.310526-1554 · 2026-05-31

## v0.450-rc.310526-1544 · 2026-05-31

## v0.449 · 2026-05-31

## v0.448-rc.310526-1051 · 2026-05-31

## v0.447-rc.310526-1031 · 2026-05-31

## v0.446 · 2026-05-31

## v0.445-rc.310526-1011 · 2026-05-31

## v0.444-rc.310526-1005 · 2026-05-31

## v0.443-rc.310526-1003 · 2026-05-31
- Fix: Audio output switching no longer kills active playback — the watcher now detects when CoreAudio has already rerouted audio to the new device and skips the unnecessary mpv reinit that caused the brief-playback-then-pause symptom
- Add: Device-switch diagnostic log available at GET /api/player/dsw_log — captures the full event sequence (device change, mpv state, branch taken, resume) for debugging audio routing issues

## v0.442-rc.310526-0949 · 2026-05-31

## v0.441-rc.310526-0920 · 2026-05-31
- Fix: Switching the macOS audio output mid-song (plugging in headphones or changing via system settings) now seamlessly resumes playback on the new device from the same position — no pause, no restarting from the beginning

## v0.440-rc.310526-0850 · 2026-05-31
- Fix: Play button no longer blinks back to Play when starting a track — the pause event fired by audio loading was incorrectly resetting playback state
- Fix: Double-clicking a track or clicking Play All now correctly clears the startup-restore guard, preventing silent playback failures when no track was playing at launch
- Fix: mpv HTTP errors on play (e.g. 404 track not found, 503 mpv unavailable) now show a toast and reset the button instead of silently reverting
- Fix: Stale audio device UID no longer silently blocks all playback — if the configured output device is no longer available, the player automatically resets to Auto and continues
- Fix: Playing a track immediately after changing the macOS audio output now uses the new device (previously there was up to a 3-second window where the old device was used)

## v0.439-rc.300526-1606 · 2026-05-30

## v0.438-rc.300526-1550 · 2026-05-30
- Fix: Auto audio output now reliably resumes playback on the new device after switching — the watcher previously used an unreliable seek method; it now uses the same loadfile+start= approach as normal playback
- Fix: Device switch notification now appears even when the player is idle (not playing)
- Add: Toast notification when macOS system audio device changes while TuneBridge is on "Auto" output — shows the name of the device that was activated
- Add: Output popover shows the resolved physical device in parentheses when "Auto" is active (e.g. "Auto (BuiltInSpeakerDevice)")

## v0.437-rc.300526-1349 · 2026-05-30
- Fix: Audio output now follows the macOS system default device when set to "Auto". Previously, switching the output via the macOS menu bar had no effect — mpv kept streaming to the device it opened with. A background watcher now detects system default changes and reinitialises the player automatically, resuming playback on the new device.
- Change: Playlist cover art is now copied both next to the .m3u file and to the Pictures/ folder on the device, so DAP apps that look for art alongside the playlist (Poweramp, Hiby, etc.) pick it up correctly. Applies on every export, device copy, and sync.

## v0.436-rc.290526-1235 · 2026-05-29

## v0.435-rc.290526-0823 · 2026-05-29

## v0.434-rc.290526-0818 · 2026-05-29

## v0.433-rc.280526-2245 · 2026-05-28

## v0.432-rc.280526-2226 · 2026-05-28

## v0.431-rc.280526-2224 · 2026-05-28

## v0.430-rc.280526-2202 · 2026-05-28

## v0.429-rc.280526-2137 · 2026-05-28

## v0.428-rc.280526-2125 · 2026-05-28

## v0.427-rc.280526-1734 · 2026-05-28
- Add: Album artwork in the single-track tag editor — shows the current album art thumbnail with a "Change" button to upload a new image, which is embedded directly into the source file
- Add: Sort tags (ARTISTSORT, ALBUMSORT, ALBUMARTISTSORT, TITLESORT) to the tag editor, collapsed under a "Sort Fields" toggle — written to source files for all formats (FLAC, MP3, M4A, WAV)
- Add: Clear/remove tag fields by leaving them empty in the editor — sends null to explicitly delete the tag frame from the file (all fields except Title)
- Change: Track tag editor now accepts arbitrary track selections for batch editing — previously required all selected tracks to share the same album and artist
- Fix: FLAC tag clear (remove) now correctly deletes the tag frame from the file — was failing silently due to a VorbisComment API incompatibility

## v0.426-rc.280526-1257 · 2026-05-28

## v0.425-rc.270526-1356 · 2026-05-27
- Fix: Enabling Autoplay now automatically turns off Repeat, preventing the album-restart bug where Repeat All would loop the queue instead of handing off to Autoplay
- Fix: Autoplay button shows a dimmed "conflicted" state when Repeat is on, with tooltip "Autoplay paused — Repeat is on"
- Fix: Queue drawer Autoplay section now shows "Autoplay is paused while Repeat is on." instead of the misleading "Autoplay will add similar songs at the end." message
- Change: Cycling Repeat now immediately updates the Autoplay button state and re-renders the queue drawer to reflect any conflict

## v0.424-rc.270526-1306 · 2026-05-27

## v0.423-rc.270526-1241 · 2026-05-27

## v0.422-rc.270526-1226 · 2026-05-27
- Fix: Compact player (<=900 px) -- Queue button now stays permanently visible outside the overflow menu; EQ and Favourite move into the overflow menu only
- Fix: Compact player overflow menu and PEQ popover now appear above the player bar correctly (resolved stacking context issue caused by player bar's fixed positioning)
- Fix: Overflow menu icon alignment and typography corrected -- icons and labels now properly aligned in a flex row with consistent sizing and font rendering

## v0.421-rc.270526-1141 · 2026-05-27
- Change: Player bar facelift — Variant B "Integrated Premium": 96 px two-row layout with full-width scrubber on row 2, balanced 1fr auto 1fr three-column controls row, tonal play-button circle, visible scrubber thumb with accent halo, vertical divider before volume, compact ≤900 px collapse to ··· overflow menu

## v0.420-rc.270526-0839 · 2026-05-27

## v0.419-rc.260526-2318 · 2026-05-26

## v0.418-rc.260526-2310 · 2026-05-26

## v0.417-rc.260526-2254 · 2026-05-26

## v0.416-rc.260526-2221 · 2026-05-26
- Add: Drag-to-reorder pinned items on Home — grip handle appears on card hover; right-click context menu unaffected
- Change: Startup update checks now show a clickable download toast instead of opening Settings directly to the App tab.
- Change: Settings App update action is now labelled "Update Now".
- Fix: Settings App update notifications now use the standard TuneBridge toggle styling with tighter label spacing and default to enabled.
- Change: Startup update notifications now carry through to Settings App by showing the available version plus Update Now action.

## v0.415-rc.260526-2154 · 2026-05-26
- Remove: Drag-to-reorder on pinned items removed — interaction was awkward on the horizontal card rail

## v0.414-rc.260526-2148 · 2026-05-26
- Fix: Right-click context menu on pinned cards no longer disappears when moving the mouse to click an option

## v0.413-rc.260526-2145 · 2026-05-26

## v0.412-rc.260526-1725 · 2026-05-26

## v0.411-rc.260526-1715 · 2026-05-26
- Add: Drag-to-reorder pinned items on Home — drag cards left/right to set your preferred order, persisted across sessions

## v0.410-rc.260526-1624 · 2026-05-26

## v0.409 · 2026-05-26
- Add: Notify me about updates toggle in Settings that silently checks for updates at startup and shows a badge on the settings button when one is available
- Change: Prod DMG is now distributed as a GitHub Release asset, enabling download counting via the GitHub API
- Add: Pin button in artist, album, and playlist hero sections — outline when not pinned, filled accent blue when pinned
- Change: Pin icon updated to thumbtack design throughout (context menus and hero buttons)
- Fix: Pinned artist cards on Home now show the artist portrait instead of a placeholder

## v0.408-rc.260526-1520 · 2026-05-26
- Add: Pin artists, albums, and playlists to the Home screen for quick access via right-click context menu

## v0.407-rc.260526-1004 · 2026-05-26

## v0.406-rc.260526-0906 · 2026-05-26
- Change: Redesigned all confirmation dialogs with new anatomy — bare tinted icon glyph + title in header, flush-left body, horizontal footer with proper button hierarchy (ghost / secondary / primary or danger)
- Add: Five dialog kinds (danger, warning, prompt, info, success) each with distinct icon and tint colour
- Add: Three-button footer for unsaved-changes prompts (Discard ghost, Cancel, Save/action)
- Change: Rewrote all confirmation dialog copy to be clearer and less formal

## v0.405-rc.260526-0752 · 2026-05-26

## v0.404-rc.260526-0739 · 2026-05-26

## v0.403-rc.250526-1757 · 2026-05-25

## v0.402 · 2026-05-25

## v0.401 · 2026-05-25

## v0.400 · 2026-05-25

## v0.399 · 2026-05-25

## v0.398-rc.250526-1521 · 2026-05-25

## v0.397-rc.250526-1444 · 2026-05-25

## v0.396-rc.250526-1332 · 2026-05-25

## v0.395-rc.250526-1323 · 2026-05-25

## v0.394 · 2026-05-25

## v0.393-rc.250526-1151 · 2026-05-25

## v0.392-rc.250526-1140 · 2026-05-25

## v0.391 · 2026-05-25

## v0.390-rc.250526-1006 · 2026-05-25

## v0.389 · 2026-05-25
- Add: Native macOS menu bar — TuneBridge, File, Edit, Play, Help menus with keyboard shortcuts
- Add: Dock icon right-click menu with Play/Pause, Next Track, Previous Track controls

## v0.388-rc.250526-0933 · 2026-05-25

## v0.387-rc.250526-0931 · 2026-05-25
- Fix: "See All" in the Recently Added home section now opens Songs sorted by date added (newest first) instead of the Albums view
- Fix: "See All" in the Listen Next home section now opens the Discover (unplayed albums) view instead of the Artists view

## v0.386-rc.250526-0825 · 2026-05-25

## v0.385-rc.250526-0807 · 2026-05-25

## v0.384-rc.250526-0746 · 2026-05-25
- Fix: Sidebar now shows "Library Offline" when the music drive is not connected, instead of falsely reporting "Library Ready"

## v0.383 · 2026-05-22

## v0.382-rc.220526-1129 · 2026-05-22

## v0.381-rc.220526-1117 · 2026-05-22

## v0.380-rc.220526-0954 · 2026-05-22

## v0.379-rc.220526-0941 · 2026-05-22

## v0.378-rc.220526-0911 · 2026-05-22

## v0.377 · 2026-05-22

## v0.376-rc.220526-0832 · 2026-05-22

## v0.375-rc.220526-0824 · 2026-05-22
- Fix: Discover page new-album dot now uses relative recency (within 30 days of the most recently added album in the set) instead of a fixed window from today; replaced the "New" pill badge with a minimal pulsing blue dot

## v0.374-rc.220526-0739 · 2026-05-22

## v0.373-rc.220526-0732 · 2026-05-22

## v0.372-rc.220526-0730 · 2026-05-22

## v0.371-rc.220526-0725 · 2026-05-22

## v0.370-rc.220526-0719 · 2026-05-22
- Change: Insights > Unplayed Albums redesigned as "Discover" — 5-column album grid, cascading filter rail (Genre / Artist / Decade), Sort (Newest · Oldest · A–Z · Z–A · Release year · Random), Save to playlist / Play all / Surprise me actions, procedural gradient artwork fallback, and New badge for recently added albums

## v0.369 · 2026-05-21

## v0.368 · 2026-05-21

## v0.367-rc.210526-1816 · 2026-05-21
- Add: Lyric Health tool in Settings › Library — scans for orphaned .lrc sidecar files with no matching music file and moves them to Trash

## v0.366-rc.210526-1809 · 2026-05-21

## v0.365-rc.210526-1806 · 2026-05-21

## v0.364 · 2026-05-21

## v0.363-rc.210526-1525 · 2026-05-21

## v0.362-rc.210526-1522 · 2026-05-21

## v0.361-rc.210526-1506 · 2026-05-21
- Add: "Sync in progress..." toast with animated dots appears when navigating away during an active sync; changes to "Sync complete" when finished
- Fix: "Go Back" in the sync close-guard dialog now correctly keeps the app open instead of closing it; dialog buttons renamed to "Go Back" and "Quit App"

## v0.360-rc.210526-1424 · 2026-05-21
- Add: Sync nav button pulses blue while a scan or copy runs in the background (off the sync screen)
- Fix: Navigating away during a sync scan and returning no longer restarts the scan from scratch
- Add: Current file path shown below the progress bar during sync copy, with a per-file progress bar
- Change: Sync file copies are now chunked (4 MB blocks) so cancel takes effect mid-file and per-file progress is visible
- Fix: Partially-written files are cleaned up automatically if a copy is cancelled or fails mid-transfer
- Add: Step 3 (review) shows the device folder structure template under the "New Songs" group header
- Add: Amber warning in step 3 when many device files don't match the library (possible folder structure mismatch)
- Add: Step 4 shows an amber caution bar reminding users not to eject the device or close the app during sync
- Add: Browser tab shows a "Leave site?" dialog if user tries to close while a sync copy is running
- Add: TuneBridge.app shows a native macOS confirmation dialog if the window is closed during an active sync
- Fix: Scan error card now clears correctly on Retry — normal scan progress UI is restored instead of staying stuck
- Fix: Navigating away during an active sync (step 4) now pulses the Sync Music button as a background indicator
- Fix: Returning to the Sync view while a copy is in progress now resumes at step 4 instead of showing the device picker
- Fix: Returning to the Sync view after a copy finishes while away now shows the done screen instead of the device picker

## v0.359-rc.210526-1338 · 2026-05-21

## v0.358-rc.210526-1303 · 2026-05-21

## v0.357-rc.210526-1254 · 2026-05-21

## v0.356-rc.210526-1250 · 2026-05-21

## v0.355-rc.210526-1233 · 2026-05-21

## v0.354-rc.210526-1205 · 2026-05-21

## v0.353-rc.210526-1155 · 2026-05-21

## v0.352-rc.210526-1127 · 2026-05-21
- Change: Sync Music Step 3 now groups new songs by Artist > Album > Song with selectable artist, album, and individual song checkboxes.
- Change: Sync Music Step 3 song hierarchy now expands progressively from artists to albums to songs instead of opening every level at once.
- Change: Sync Music Step 3 now applies the same artist/album/item hierarchy to lyrics, improves indentation, adds circular artist portraits, and removes song connector marks.
- Change: Sync Music Step 3 footer now shows available device space, selected sync size, and remaining or over-capacity storage as users change selections.
- Change: Sync Music Step 3 now shows aggregate file sizes at section, artist, and album levels, and displays small lyric file sizes in KB instead of rounded MB.

## v0.351 · 2026-05-20

## v0.350-rc.200526-1817 · 2026-05-20

## v0.349-rc.200526-1812 · 2026-05-20

## v0.348-rc.200526-1756 · 2026-05-20

## v0.347-rc.200526-1654 · 2026-05-20
- Change: Updated edit, eject, and delete icons to new solid fill style across the app

## v0.346-rc.200526-1555 · 2026-05-20

## v0.345-rc.200526-1537 · 2026-05-20
- Fix: Sync Music Step 1 now shows the latest completed music sync time instead of falling back to older playlist export timestamps.

## v0.344-rc.200526-1534 · 2026-05-20

## v0.343 · 2026-05-20
- Add: Safely eject connected DAPs from within TuneBridge — eject icon button on connected Gear rows, Eject button in DAP detail view, and Eject button on the Sync wizard Done step

## v0.342-rc.200526-1451 · 2026-05-20

## v0.341-rc.200526-1336 · 2026-05-20

## v0.340-rc.200526-1152 · 2026-05-20

## v0.339-rc.200526-0903 · 2026-05-20

## v0.338-rc.200526-0900 · 2026-05-20

## v0.337-rc.200526-0849 · 2026-05-20

## v0.336-rc.200526-0844 · 2026-05-20

## v0.335-rc.200526-0840 · 2026-05-20
- Fix: Page transitions now fade in smoothly instead of blinking on navigation.
- Fix: Stale artist/album cover art no longer flashes when navigating between artist or album views.

## v0.334-rc.200526-0823 · 2026-05-20

## v0.333-rc.200526-0817 · 2026-05-20
- Fix: Sync Music now resolves duplicate library files that render to the same DAP path by choosing the largest local source, so upgraded library files do not repeatedly appear as size mismatches.

## v0.332-rc.200526-0800 · 2026-05-20
- Change: Sync Music Step 3 now shows collapsed accordions with a down chevron and expanded accordions with an up chevron, with matching expand/collapse labels.
- Add: Sync Music Step 3 now separates `.lrc` sidecar files into a `New Lyrics in Library` review section while renaming the song section to `New Songs In Library`.

## v0.331-rc.200526-0744 · 2026-05-20

## v0.330-rc.200526-0734 · 2026-05-20

## v0.329-rc.200526-0719 · 2026-05-20

## v0.328-rc.190526-1746 · 2026-05-19

## v0.327-rc.190526-1709 · 2026-05-19

## v0.326-rc.190526-1705 · 2026-05-19

## v0.325-rc.190526-1656 · 2026-05-19

## v0.324-rc.190526-1137 · 2026-05-19

## v0.323-rc.190526-1131 · 2026-05-19

## v0.322 · 2026-05-19

## v0.321-rc.190526-0832 · 2026-05-19

## v0.320-rc.190526-0819 · 2026-05-19
- Add: Replay Gain master toggle in Settings → Playback — off by default; prompts to tag the library on first enable
- Change: Replay Gain mode (Track/Album) and ReplayGain Tags management moved from the PEQ popover and Library settings into Settings → Playback → Replay Gain
- Add: Clickable warning toast after library rescan if tracks are missing Replay Gain data and RG is enabled — clicking navigates directly to the Replay Gain section in Settings

## v0.319-rc.190526-0757 · 2026-05-19

## v0.318-rc.190526-0745 · 2026-05-19

## v0.317-rc.190526-0738 · 2026-05-19
- Fix: Player bar no longer overflows its container when the window is narrower than 1040px — height is now auto-sized to fit all three stacked rows cleanly
- Fix: Bulk action bar (multi-select floating bar) was hidden behind the player bar at narrow widths; bottom offset corrected
- Add: Sidebar collapses at ≤860px window width; a hamburger button appears in the nav bar to slide it back in as an overlay with a dimmed backdrop
- Fix: Play history no longer shows false entries for the first track in a playlist when crossfade is enabled — after each crossfade the active history track is now correctly updated to the new track

## v0.316-rc.190526-0725 · 2026-05-19

## v0.315-rc.180526-1645 · 2026-05-18
- Fix: First-launch Apple Music / media library TCC permission prompt no longer appears — default library path changed from `~/Music` to empty, so the library scanner no longer accesses `~/Music` before the user configures a path

## v0.314-rc.180526-1332 · 2026-05-18

## v0.313-rc.170526-2117 · 2026-05-17

## v0.312-rc.170526-2059 · 2026-05-17
- Fix: Play history no longer creates duplicate play events when the page reloads while mpv is playing (empty session_id caused each heartbeat to insert a new row instead of updating the existing one)
- Fix: Tracks restored at a non-zero seek position are no longer counted as valid listens on page close if the user never pressed Play

## v0.311-rc.170526-2049 · 2026-05-17

## v0.310-rc.170526-2004 · 2026-05-17

## v0.309-rc.170526-1958 · 2026-05-17

## v0.308-rc.170526-1928 · 2026-05-17

## v0.307-rc.170526-1859 · 2026-05-17

## v0.306-rc.170526-1818 · 2026-05-17

## v0.305-rc.170526-1811 · 2026-05-17

## v0.304-rc.170526-1627 · 2026-05-17

## v0.303-rc.170526-1621 · 2026-05-17

## v0.302-rc.170526-1214 · 2026-05-17

## v0.301-rc.170526-1205 · 2026-05-17

## v0.300-rc.170526-1157 · 2026-05-17

## v0.299-rc.170526-1140 · 2026-05-17

## v0.298-rc.170526-1111 · 2026-05-17

## v0.297-rc.160526-2306 · 2026-05-16

## v0.296-rc.160526-1841 · 2026-05-16

## v0.296-rc.160526-1830 · 2026-05-16
- Fix: Ko-fi and bug report links now open in the system browser via pywebview js_api (window.open and fetch-to-Flask are both unreliable in WKWebView)

## v0.295-rc.160526-1801 · 2026-05-16
- Add: First-launch license and privacy policy modal — users must agree before the app loads
- Add: Ko-fi donation popup appears at launch milestones (2nd, 5th, 15th, 25th session) with contextual messages; dismissable and suppressable
- Add: Support card in Settings → App with Ko-fi donation button and bug report link to GitHub Issues
- Add: LICENSE and NOTICES files bundled with the app for legal compliance and third-party attribution

## v0.294-rc.160526-1744 · 2026-05-16

## v0.293-rc.160526-1545 · 2026-05-16
- Fix: "Because You Listened" no longer surfaces albums you consistently skip — skip rate and completion rate now factor into recommendation scoring
- Fix: Genre gap discovery now measures how many albums you've explored in a genre, not total listening time — one long session no longer hides 19 unexplored albums
- Add: History view now shows three charts — Plays per Day timeline, Time of Day distribution, and Day of Week distribution
- Add: Home stats show a period-over-period delta badge (e.g. +45% vs last month) next to your listening minutes
- Add: Home stats show your current listening streak when you've listened on consecutive days
- Add: "Because You Listened" cards now show "Because you play [Artist]" when a specific artist drove the recommendation

## v0.292-rc.160526-0922 · 2026-05-16

## v0.291-rc.160526-0917 · 2026-05-16

## v0.291-rc.160526-0917 · 2026-05-16

## v0.290-rc.160526-0859 · 2026-05-16
- Add: "Because You Listened" now surfaces unplayed albums that match your recent genre taste alongside familiar picks
- Add: Each "Because You Listened" card now shows a reason line explaining why it was recommended
- Fix: "Because You Listened" carousel now rotates daily so the same albums no longer stay pinned between sessions

## v0.289-rc.160526-0757 · 2026-05-16

## v0.288-rc.160526-0755 · 2026-05-16

## v0.287-rc.150526-2015 · 2026-05-15

## v0.286-rc.150526-1946 · 2026-05-15
- Change: "Listen to Next" rail now drives discovery — replaced most-played artist list with a mixed artist/album rail: unplayed albums from loved artists, dormant favourites with "Last heard N months ago" labels, under-explored genre picks ("Explore Jazz"), and never-played library artists ("In your library")

## v0.285-rc.150526-1928 · 2026-05-15

## v0.284-rc.150526-1923 · 2026-05-15

## v0.283-rc.150526-1921 · 2026-05-15

## v0.282-rc.150526-1912 · 2026-05-15
- Change: Reduced Album, Artist, and Playlist hero section height from ~312px to ~220px — heroes now occupy ~27% of usable screen height, matching Spotify/Apple Music proportions and giving more room to track lists

## v0.281-rc.150526-1905 · 2026-05-15

## v0.280-rc.150526-1852 · 2026-05-15

## v0.279-rc.150526-1756 · 2026-05-15

## v0.278-rc.150526-1748 · 2026-05-15

## v0.277-rc.150526-1729 · 2026-05-15

## v0.276-rc.150526-1713 · 2026-05-15
- Fix: Search results now rank original studio recordings above tribute, cover, karaoke, and live versions — exact title matches surface first, with play history and metadata completeness used as tiebreakers

## v0.275-rc.150526-1700 · 2026-05-15

## v0.274-rc.150526-1647 · 2026-05-15

## v0.273-rc.150526-1636 · 2026-05-15

## v0.272-rc.150526-1624 · 2026-05-15

## v0.271-rc.150526-1602 · 2026-05-15
- Change: Search results redesigned to Apple Music-style layout — Top Results 4-column grid (2 songs, 2 albums, 2 artists, 2 playlists), Songs tabular view (art + title + artist + album, top 5), Albums carousel, circular Artists grid, Playlists carousel; empty sections hidden automatically
- Add: Album search in global search — albums now returned as a separate category with artist-name matching
- Change: Sidebar search bar moved down from logo with tighter gap to nav items

## v0.270-rc.150526-1515 · 2026-05-15
- Add: Global search bar in sidebar (above Home) — searches artists, songs, and playlists in one view; Cmd+K or / to focus; debounced with 260ms delay; × to clear and return home

## v0.269-rc.150526-1407 · 2026-05-15

## v0.268-rc.150526-1402 · 2026-05-15

## v0.268-rc.150526-1348 · 2026-05-15

## v0.267-rc.150526-1344 · 2026-05-15

## v0.266-rc.150526-1338 · 2026-05-15

## v0.264-rc.150526-1330 · 2026-05-15

## v0.263-rc.150526-1323 · 2026-05-15

## v0.262-rc.150526-1312 · 2026-05-15

## v0.261-rc.150526-1305 · 2026-05-15

## v0.260-rc.150526-1248 · 2026-05-15

## v0.259-rc.150526-1232 · 2026-05-15

## v0.258-rc.150526-1200 · 2026-05-15

## v0.257-rc.150526-1042 · 2026-05-15

## v0.256-rc.150526-0840 · 2026-05-15

## v0.255-rc.150526-0833 · 2026-05-15

## v0.254-rc.150526-0825 · 2026-05-15

## v0.253-rc.150526-0823 · 2026-05-15

## v0.252-rc.150526-0814 · 2026-05-15

## v0.251-rc.150526-0802 · 2026-05-15

## v0.250-rc.150526-0757 · 2026-05-15

## v0.249-rc.150526-0752 · 2026-05-15

## v0.248-rc.150526-0741 · 2026-05-15

## v0.247-rc.150526-0736 · 2026-05-15

## v0.246-rc.150526-0727 · 2026-05-15

## v0.245-rc.150526-0719 · 2026-05-15

## v0.244-rc.150526-0714 · 2026-05-15

## v0.243-rc.150526-0635 · 2026-05-15

## v0.242-rc.150526-0628 · 2026-05-15

## v0.241-rc.150526-0613 · 2026-05-15

## v0.240-rc.140526-2128 · 2026-05-14

## v0.239-rc.140526-2126 · 2026-05-14

## v0.235-rc.140526-1804 · 2026-05-14
- Change: Sync Music replaced with 5-step inline wizard (device select, scan, review, sync, done); sidebar and player bar remain accessible throughout
- Add: Device capacity and last-sync-at fields on GET /api/daps/<id> via statvfs

## v0.234-rc.140526-1759 · 2026-05-14

## v0.233-rc.130526-1522 · 2026-05-13

## v0.232-rc.130526-1448 · 2026-05-13

## v0.231-rc.130526-1436 · 2026-05-13

## v0.230-rc.130526-1402 · 2026-05-13

## v0.229-rc.130526-1358 · 2026-05-13

## v0.228-rc.130526-1342 · 2026-05-13

## v0.227-rc.130526-1329 · 2026-05-13

## v0.226-rc.130526-1323 · 2026-05-13

## v0.225-rc.130526-1304 · 2026-05-13

## v0.224-rc.130526-1255 · 2026-05-13

## v0.223-rc.130526-1237 · 2026-05-13

## v0.222-rc.130526-0842 · 2026-05-13

## v0.221-rc.130526-0837 · 2026-05-13

## v0.220-rc.130526-0829 · 2026-05-13

## v0.219-rc.130526-0827 · 2026-05-13

## v0.218-rc.130526-0822 · 2026-05-13

## v0.217-rc.130526-0818 · 2026-05-13

## v0.216-rc.130526-0806 · 2026-05-13

## v0.215-rc.130526-0755 · 2026-05-13

## v0.214-rc.130526-0737 · 2026-05-13

## v0.213-rc.130526-0715 · 2026-05-13

## v0.212-rc.120526-1534 · 2026-05-12
- Change: Unified all empty states to use a consistent icon-circle + title + subtitle + optional CTA button pattern across every view
- Fix: Artists, Albums, and Songs filter empty states now show a "Clear search" button and filter-specific copy instead of generic "scan your library" text
- Fix: Playlist filter empty state now shows "Clear filter" CTA; empty playlist shows "Browse library" CTA; correct icons replace wrong DAP media-player icon
- Add: Empty state for Album Tracks view when an album has zero tracks
- Fix: Invisible mask-icon SVGs on dark backgrounds replaced with inline SVGs inside visible icon circles
- Change: History and Lyrics empty states updated to the new unified pattern

## v0.211-rc.120526-1156 · 2026-05-12

## v0.210-rc.120526-1141 · 2026-05-12

## v0.209-rc.120526-1131 · 2026-05-12

## v0.208-rc.120526-1100 · 2026-05-12

## v0.207-rc.120526-1050 · 2026-05-12

## v0.206-rc.120526-0845 · 2026-05-12

## v0.205-rc.120526-0837 · 2026-05-12

## v0.204-rc.120526-0826 · 2026-05-12

## v0.203-rc.120526-0821 · 2026-05-12

## v0.202-rc.120526-0817 · 2026-05-12

## v0.201-rc.120526-0806 · 2026-05-12

## v0.200-rc.120526-0756 · 2026-05-12

## v0.199-rc.120526-0750 · 2026-05-12

## v0.198-rc.110526-2249 · 2026-05-11

## v0.197-rc.110526-2239 · 2026-05-11

## v0.196-rc.110526-2232 · 2026-05-11

## v0.195-rc.110526-2221 · 2026-05-11

## v0.194-rc.110526-2215 · 2026-05-11

## v0.193-rc.110526-2207 · 2026-05-11

## v0.192-rc.110526-2203 · 2026-05-11

## v0.191-rc.110526-2201 · 2026-05-11

## v0.190-rc.110526-2158 · 2026-05-11

## v0.189-rc.110526-2154 · 2026-05-11

## v0.188-rc.110526-1610 · 2026-05-11

## v0.187-rc.110526-1425 · 2026-05-11

## v0.186-rc.110526-0954 · 2026-05-11

## v0.185-rc.110526-0840 · 2026-05-11
- Change: Gear view redesigned from card grid to tabular row layout — eyebrow section headers with live counts and pending badge; DAP rows show connection status dot and sync detail inline; IEM rows show type tag and PEQ profile count; hover reveals Edit/Delete actions per row
- Add: "Gear" page title header consistent with all other views
- Change: Standardise Gear view typography — remove monospace from status labels, counts, and PEQ text; all gear text now uses body font (--tb-font-sans); icon sizes reference --tb-icon-inline token; add --tb-font-mono and --tb-font-sans as canonical design tokens

## v0.184-rc.110526-0833 · 2026-05-11

## v0.183-rc.110526-0715 · 2026-05-11

## v0.182-rc.110526-0711 · 2026-05-11

## v0.181-rc.100526-2251 · 2026-05-10

## v0.180-rc.100526-2244 · 2026-05-10

## v0.179-rc.100526-2236 · 2026-05-10

## v0.178-rc.100526-2206 · 2026-05-10
- Change: Phase 2 icon refresh — nav icons (Home, Artists, Songs, Gear, Insights, History), close buttons, chevrons, search, warning, shuffle, accordion, pencil/edit, camera, upload/download, plus, info, checkmark, and dots now use the unified filled SVG family

## v0.175-rc.100526-1838 · 2026-05-10
- Change: Player play/pause button now a ghost icon (26px white icon, no filled circle); PEQ pill border removed

## v0.174-rc.100526-1815 · 2026-05-10
- Change: Player bar buttons now use ghost icon style — removed backgrounds and borders, icons scale on hover, matching Apple Music aesthetic

## v0.173-rc.100526-1806 · 2026-05-10

## v0.172-rc.100526-1757 · 2026-05-10

## v0.171-rc.100526-1744 · 2026-05-10

## v0.170-rc.100526-0839 · 2026-05-10

## v0.169-rc.090526-2252 · 2026-05-09

## v0.168-rc.090526-2204 · 2026-05-09

## v0.167-rc.090526-2155 · 2026-05-09

## v0.166-rc.090526-2052 · 2026-05-09

## v0.165-rc.090526-1841 · 2026-05-09

## v0.164-rc.090526-1803 · 2026-05-09

## v0.163-rc.090526-1611 · 2026-05-09

## v0.162-rc.090526-1554 · 2026-05-09

## v0.161-rc.090526-1541 · 2026-05-09

## v0.160-rc.090526-1536 · 2026-05-09

## v0.159-rc.090526-1526 · 2026-05-09

## v0.158-rc.090526-1457 · 2026-05-09
- Fix: New app launches no longer reuse an older TuneBridge server on port 5001; mismatched builds now start on a fallback local port so the UI and backend come from the same app bundle.
- Fix: The legacy local app builder now writes the current TuneBridge version into the macOS app metadata instead of hard-coding 1.0.

## v0.157-rc.090526-1416 · 2026-05-09

## v0.156-rc.090526-1313 · 2026-05-09

## v0.155-rc.090526-1247 · 2026-05-09

## v0.154-rc.090526-1236 · 2026-05-09

## v0.153-rc.090526-1234 · 2026-05-09

## v0.152-rc.090526-1219 · 2026-05-09

## v0.151-rc.090526-1215 · 2026-05-09

## v0.150-rc.090526-1203 · 2026-05-09

## v0.149-rc.090526-1155 · 2026-05-09

## v0.148-rc.090526-1145 · 2026-05-09

## v0.147-rc.090526-1136 · 2026-05-09

## v0.146-rc.090526-1100 · 2026-05-09

## v0.145-rc.090526-0959 · 2026-05-09

## v0.144-rc.070526-1757 · 2026-05-07

## v0.143-rc.070526-1755 · 2026-05-07
- Change: Lyrics badges now appear after song titles and use a smaller, subtler visual treatment.

## v0.142-rc.070526-1738 · 2026-05-07
- Add: Library scan now tracks same-basename `.lrc` lyric sidecars and shows a restrained lyrics badge beside songs with lyrics.

## v0.141-rc.070526-1724 · 2026-05-07

## v0.140-rc.070526-1717 · 2026-05-07

## v0.139-rc.070526-1651 · 2026-05-07

## v0.138-rc.070526-1533 · 2026-05-07

## v0.137-rc.070526-1518 · 2026-05-07

## v0.136-rc.070526-1446 · 2026-05-07

## v0.135-rc.070526-1353 · 2026-05-07

## v0.134-rc.070526-1333 · 2026-05-07

## v0.133-rc.070526-1151 · 2026-05-07

## v0.132-rc.070526-0852 · 2026-05-07

## v0.131-rc.070526-0755 · 2026-05-07

## v0.130-rc.060526-2126 · 2026-05-06

## v0.129-rc.060526-1703 · 2026-05-06

## v0.128-rc.060526-1656 · 2026-05-06

## v0.127-rc.060526-1651 · 2026-05-06

## v0.126-rc.060526-1553 · 2026-05-06

## v0.125-rc.060526-1545 · 2026-05-06

## v0.124-rc.060526-1529 · 2026-05-06

## v0.123 · 2026-05-06

## v0.123 · 2026-05-06

## v0.122-rc.060526-1434 · 2026-05-06

## v0.121-rc.060526-1318 · 2026-05-06

## v0.120-rc.060526-1133 · 2026-05-06

## v0.119-rc.060526-1109 · 2026-05-06

## v0.119-rc.060526-0936 · 2026-05-06

## v0.118-rc.060526-0931 · 2026-05-06

## v0.117-rc.060526-0925 · 2026-05-06

## v0.116-rc.060526-0915 · 2026-05-06

## v0.115-rc.060526-0856 · 2026-05-06

## v0.114-rc.060526-0831 · 2026-05-06

## v0.113-rc.050526-1528 · 2026-05-05
- Fix: Sync modal no longer stalls at Step 2 (scanning) — `_syncScannedAt` was used but never declared, causing a ReferenceError that prevented the preview phase from loading

## v0.112-rc.050526-1524 · 2026-05-05

## v0.111-rc.050526-1511 · 2026-05-05

## v0.110-rc.050526-1509 · 2026-05-05
- Fix: Sync manifest no longer updated at scan time for files queued for copy — prevents failed copies from being silently marked as synced on the next scan
- Fix: Device→local copy now skips files where a different local file already exists at the destination path, with a clear error instead of a silent overwrite
- Fix: Path collision warnings now name all colliding local tracks and the winning track's reason notes the collision, instead of a generic warning with no track info
- Fix: Space pre-check before sync execute now re-stats source and destination files for fresh sizes, avoiding stale net-byte estimates from scan time
- Fix: sync_execute now validates that the requested DAP ID matches the scanned DAP, preventing a race where a second tab could trigger a copy to the wrong device
- Add: Device→local direction now has its own space check — selecting files to import from the DAP shows local disk free/needed and blocks sync if local storage is insufficient
- Fix: Dead duplicate sync function definitions removed (renderSyncPreview, syncSelectionChanged, executeSync, _syncApplySectionCollapse, toggleSyncSection, syncScanAgain, syncToggleAll)
- Fix: Sync modal "Scan Again" is now unblocked after a copy error — _syncScanInFlight was not being reset on error, requiring a modal close/reopen to retry

## v0.109-rc.050526-1441 · 2026-05-05

## v0.108-rc.050526-0906 · 2026-05-05

## v0.107-rc.050526-0840 · 2026-05-05

## v0.106-rc.050526-0828 · 2026-05-05

## v0.105-rc.050526-0826 · 2026-05-05

## v0.104-rc.050526-0822 · 2026-05-05
- Add: Home screen redesign — fixed 140px album art cards with centred play overlay, "Jump Back In" / "Listen Next" / "Recently Added" horizontal scroll rails, "See All" links, blue-gradient stats hero, inline dot-separated library summary
- Change: Home screen section spacing tightened (24px between sections), "Home" title enlarged to 28px/800 to distinguish from section headers
- Fix: First card in horizontal scroll rail no longer clips on hover due to scale transform

## v0.103-rc.050526-0803 · 2026-05-05

## v0.102-rc.050526-0753 · 2026-05-05

## v0.101-rc.050526-0749 · 2026-05-05

## v0.100-rc.050526-0737 · 2026-05-05

## v0.99-rc.040526-1914 · 2026-05-04

## v0.98-rc.040526-1857 · 2026-05-04
- Change: All table views (Tracks, Songs, Playlist, Favourite Songs, Edit Missing Tags) now render filter, sort, and column controls inside the table shell with a border-bottom separator — replaces the old separate pill-style toolbar above each table
- Add: Filter input added to the Tracks view and Favourite Songs view
- Add: Sort chips added to Tracks (#/Title/Album/Artist/Duration), Songs (Original/A–Z/Artist/Album/Year), and Favourite Songs (My Order/Recently Added/A–Z/Album) toolbars
- Change: Multi-disc albums render disc labels as inline section-header rows within a single table instead of separate tables per disc
- Fix: Filter clear button across all views now uses class-based visibility instead of inline display style

## v0.97-rc.040526-1617 · 2026-05-04

## v0.96-rc.040526-1600 · 2026-05-04

## v0.95-rc.040526-1511 · 2026-05-04
- Change: Tables across the web/macOS app now share a centralized TuneBridge table pattern for consistent row heights, headers, hover/selected states, toolbars, and column controls.

## v0.94-rc.040526-1447 · 2026-05-04
- Change: Page title typography and spacing now use shared TuneBridge title tokens across the web/macOS app for more consistent headers.

## v0.93-rc.040526-1404 · 2026-05-04

## v0.92-rc.040526-1354 · 2026-05-04

## v0.91-rc.040526-1330 · 2026-05-04

## v0.90-rc.040526-1316 · 2026-05-04

## v0.89-rc.040526-1250 · 2026-05-04
- Change: Left sidebar refreshed to the final minimal nav spec, with whitespace-separated groups, softer active states, promoted Sync Music CTA, and redesigned Library Status/Scan footer

## v0.88-rc.040526-1210 · 2026-05-04
- Fix: Play event elapsed time no longer inflated after app restore — if a track was paused mid-way in a previous session, resuming and stopping shortly after would record the restored seek offset as listening time; _startPlay() now anchors the session clock to the current playback position

## v0.87-rc.040526-1205 · 2026-05-04

## v0.86-rc.040526-1153 · 2026-05-04
- Change: Sync Music is now presented as a standalone promoted sidebar CTA above library scan status, separate from Library, Gear, and Insights navigation
- Change: History moved from Library section to Insights section in the sidebar
- Fix: History event rows no longer shift text on hover — delete button now uses visibility:hidden so it always reserves space without affecting layout
- Change: History view UI refreshed — stats rendered as individual cards, header integrated with controls, consistent padding and spacing with the rest of the app
- Change: "Clear ▾" button renamed to "Delete history" with trash icon; dropdown now shows a label ("Delete entries from…") and a separator before the destructive "Delete all history" option

## v0.85-rc.040526-1128 · 2026-05-04
- Fix: Listening History "Could not load history" error — undefined `_fmtDur` helper caused a silent ReferenceError in the event row template
- Fix: History view now defaults to 7-day period matching the active pill in the UI
- Add: Artist and album names in Listening History rows are now clickable navigation links
- Add: Per-row delete button (hover to reveal ✕) to remove individual history events
- Add: "Clear ▾" dropdown in History view to delete events from the last 7/30/90 days or all time
- Add: Listening charts in History view — plays-per-day bar chart and top artists list
- Add: Play count badges on album and songs view track rows showing how many times each track has been played

## v0.84-rc.040526-1120 · 2026-05-04

## v0.83-rc.040526-1108 · 2026-05-04

## v0.82-rc.040526-1041 · 2026-05-04

## v0.81-rc.040526-1023 · 2026-05-04

## v0.80-rc.030526-2101 · 2026-05-03

## v0.79-rc.030526-2003 · 2026-05-03
- Fix: Restore and Undo buttons in the Skipped & Not Duplicates section now work — WKWebView silently drops the request body on HTTP DELETE, causing the undo call to fail with a 400 error; both actions now use POST to dedicated endpoints.

## v0.78-rc.030526-1558 · 2026-05-03

## v0.77-rc.030526-1552 · 2026-05-03

## v0.76-rc.030526-1550 · 2026-05-03
- Change: "Skipped & Not Duplicates" section redesigned as a unified table — Type badge (Ignored / Unique), Title, Artist, Album columns with fixed widths; replaces the two separate flat div lists.

## v0.75-rc.030526-1536 · 2026-05-03

## v0.74-rc.030526-1533 · 2026-05-03

## v0.73-rc.030526-1529 · 2026-05-03
- Change: "Move to folder" destination in the Duplicates action modal is now remembered across uses — the last chosen path is pre-populated and "Move to folder" is pre-selected next time the modal opens.

## v0.72-rc.030526-1519 · 2026-05-03
- Fix: Consolidate/Remove action modal radio labels and descriptions no longer overflow and get clipped — removed conflicting `.modal` class from the shell element (it set a narrow 360px width and double-padding that overrode the 560px shell width), and gave the option body `flex:1` so it fills available space correctly.

## v0.71-rc.030526-1505 · 2026-05-03
- Fix: "Open in Finder" and "Unique" buttons in the Duplicates view now work correctly — all duplicate-related API calls were double-encoding their JSON bodies, causing 500 errors; body arguments are now passed as plain objects so the shared api() helper handles serialisation once.

## v0.70-rc.030526-1454 · 2026-05-03
- Fix: "Open in Finder" button now reliably calls the backend — path is stored in data attributes instead of an onclick string, eliminating any HTML-encoding edge cases.
- Fix: Duplicate group table columns no longer overlap — column widths are set via inline style on col elements (the only reliable method for table-layout:fixed) and all non-path columns use white-space:nowrap so headers stay on one line.
- Change: Action column widened (190px) to fit all three pills (Keep/Remove/Unique) without clipping; Finder column widened (136px) to fit "Open in Finder" text; Duration header shortened to "Dur" to fit the narrow column.

## v0.69-rc.030526-1417 · 2026-05-03
- Fix: "Open in Finder" button now correctly reveals the file — previously passed the track ID instead of the file path to the backend.
- Change: Duplicate view action column is now a 3-way pill per row — Keep, Remove, and Unique (was separate radio + checkbox + standalone "Not a duplicate" button). Selecting Unique immediately removes the track from the group; Keep/Remove are applied when clicking Delete marked or Consolidate.
- Change: "Remove marked" renamed to "Delete marked"; "Consolidate" renamed to "Consolidate &amp; fix playlists" — both buttons now carry descriptive tooltips explaining their behaviour.
- Change: Duplicate group table uses fixed-width columns so the path cell truncates with an ellipsis instead of expanding the table; full path visible on hover.

## v0.68-rc.030526-1401 · 2026-05-03

## v0.67-rc.270426-2021 · 2026-04-27
- Change: Duplicates view track selection redesigned — each row now has a unified Keep / Remove pill selector instead of separate radio and checkbox columns, preventing a track from being simultaneously marked as both keep and remove.
- Add: "Open in Finder" button on each duplicate track row — reveals the file in macOS Finder without leaving the app.
- Add: "Not a duplicate" button per track row in the Duplicates view — marks a track as excluded from its group; excluded tracks are remembered and no longer counted when determining duplicates.
- Add: Skipped & Not Duplicates section at the bottom of the Duplicates view — shows all ignored groups and individually excluded tracks with Restore/Undo buttons to reverse either action.
- Add: Sidecar file cleanup — when a music file is deleted or moved, associated `.lrc` lyric files and macOS `._filename` AppleDouble resource forks are automatically removed alongside it.
- Add: Empty folder cleanup — after deletion or move, TuneBridge detects directories that became empty and presents a checkbox list so you can remove them in one step.

## v0.66-rc.270426-1530 · 2026-04-27
- Add: Duplicate Tracks tool in Settings → Library — finds tracks with identical title, artist and album tags, groups them with format/bitrate/size/path columns, and lets you Ignore, Remove (Trash or move to folder preserving Artist/Album structure), or Consolidate (keep one copy, remap all playlist references) per group.
- Add: DAP duplicate scan — switch to DAP tab in the Duplicates view to scan a mounted player for duplicate files and delete them directly.
- Add: Sync integration — tracks deleted via the Duplicates tool are recorded in a `deleted_tracks` log; the sync engine automatically classifies matching DAP-only files as "Library deleted" instead of "device only", preventing deleted files from being copied back.

## v0.65-rc.270426-1342 · 2026-04-27
- Fix: Sync Step 3 footer alignment now matches modal standards more reliably by forcing full-width footer rails, anchoring summary width to modal content, and keeping the action cluster pinned to the bottom-right.

## v0.64-rc.270426-1324 · 2026-04-27
- Fix: Sync Step 3 footer no longer renders the extra dark gradient layer behind the summary/CTA area; footer now uses transparent background styling.
- Change: Sync Step 3 summary copy now follows the agreed format:
  `Tracks: <to add> • <to remove> • <skipped> • <playlists synced>`
  and
  `Space: <available> • <needed> • <available after sync>`.
- Change: Sync Step 3 action rail alignment was tightened so Back + Start Sync remain right-aligned in the footer.

## v0.63-rc.270426-0945 · 2026-04-27
- Change: Sync modal Step 2 now runs as a pure scanning phase with no `Back` / `Review Changes` action buttons; it advances to preview when scan reaches ready state.
- Change: Sync modal header typography spacing was loosened (step label, title, subtitle) for cleaner readability across all sync steps.
- Change: Sync Step 3 collapsed section headers now keep title/caret content vertically centered for more consistent accordion alignment.
- Change: Sync Step 3 row icons were simplified to a smaller flat style (removed glassy tile treatment), and playlist rows now use the playlist icon instead of the music-note icon.

## v0.62-rc.260426-2156 · 2026-04-26

## v0.61-rc.260426-2143 · 2026-04-26

## v0.60-rc.260426-2123 · 2026-04-26

## v0.59-rc.260426-2100 · 2026-04-26

## v0.58-rc.260426-2046 · 2026-04-26
- Fix: Sync Music Step 3 now opens with all sections collapsed by default, keeps the summary + action rail persistent at the bottom while content scrolls, and aligns `Start Sync` hover behavior with shared primary button interactions.
- Change: Sync modal step indicator is now unified across phases with a single consistent bottom rail (same size/position as Step 1), including Step 3 layout refinements for stable footer behavior.
- Fix: Prevented sync-state reset while a scan/copy job is already running; opening Sync during an active run now shows a clear in-progress message instead of risking inconsistent state.
- Add: Sync Music now includes `.lrc` lyric files in scan/diff/copy operations, so sidecar lyrics can be synced alongside audio files.

## v0.57-rc.260426-1917 · 2026-04-26
- Change: Sync Music Step 3 polish pass — removed `Unknown track -` prefixes from DAP-only titles, removed section header icons for cleaner accordion headings, improved Step 3 scroll behavior with expanded sections, and rewrote the bottom summary copy for clearer readability.

## v0.56-rc.260426-1847 · 2026-04-26
- Change: Sync Music Step 3 review rows refined — section headers now use normal-scale typography and left alignment, row paths now show full available file paths, `Skip` button labeling is standardized, size-mismatch copy is reduced to `Size difference` only, and expanded accordion content now scrolls reliably within the modal.

## v0.55-rc.260426-1735 · 2026-04-26
- Change: Sync Music Step 2 scan screen refined for cleaner focus — removed `To Device`/`To Local`/`Playlists` summary cards, centered the scan loader layout, and reduced `Scanning library data...` text size.
- Change: Sync Music Step 3 review screen typography and spacing were rebalanced to match app-wide modal scale, row actions were converted to proper pill buttons (`Sync` / `Skip` / `Delete from Device`), track rows now use the default empty-song icon, and DAP-only `Unknown track` rows now fall back to filename without extension.

## v0.54-rc.260426-1644 · 2026-04-26
- Change: Sync Music Step 3 (Review Changes) now follows the new mock styling with card-based discrepancy rows, refined section headers/icons/count pills, corrected text/action alignment, clearer action labels (`Sync`, `Skip`, `Delete from Device`), and updated footer CTA flow (`Back` + `Start Sync`) while preserving existing sync decision logic.

## v0.53-rc.260426-1535 · 2026-04-26

## v0.52-rc.260426-1533 · 2026-04-26
- Change: Sync Music Step 2 (Scanning Library) now matches the new mock structure with phase-specific header icon, warning-style progress banner, large scan progress ring, live summary stat cards (`To Device`, `To Local`, `Playlists`), and a dedicated Step 2 footer action row (`Back` + `Review Changes`) with left-aligned step rail.

## v0.51-rc.260426-1509 · 2026-04-26
- Change: Sync Music Step 1 section labels now read `Connected` and `Not Connected`; close button styling now matches the shared app-wide modal close control.
- Change: Sync modal shell sizing is now consistent across all sync steps (removed Step 1-only size overrides to prevent step-to-step resizing).

## v0.50-rc.260426-1029 · 2026-04-26
- Change: Sync Music Step 1 refined to match the finalized Stitch mock more closely with a tighter phase-specific shell, denser header/device-row spacing, `Connected`/`Not` device grouping, and compact footer rail/button alignment.
- Change: Step 1 DAP status chips now support three explicit states — `IN SYNC`, `OUT OF SYNC`, and `CHECK STATUS` — with corresponding pill styling.

## v0.49-rc.260426-0818 · 2026-04-26
- Change: Sync Music Step 1 modal refined to a tighter footprint and smaller typography for better alignment with app-wide modal scale; footer step indicator now sits inline with action buttons, the device connect hint row was removed, and device status chips now show `IN SYNC` / `OUT OF SYNC`.

## v0.48-rc.250426-1359 · 2026-04-25
- Change: Sync modal Step 1 (device selection) now aligns to the Stitch mock with grouped device sections (`Recommended` / `External Storage`), refined card density and status chips, updated dashed connect row, and Scan-first footer CTA styling.

## v0.47-rc.250426-1316 · 2026-04-25
- Change: Completed modal migration pass for insight/media/utility families by standardizing modal root overlays (`tb-modal-overlay`) and shared shell tiers (`tb-modal-shell` + size classes) across remaining non-onboarding modals.
- Add: Modal guardrail enforcement expanded from sync-only to app-wide modal contract checks (overlay class + shell tier validation, with explicit documented exceptions) in `scripts/check_modal_design_system.py`.
- Change: Design-system migration policy and audit matrix updated to mark Pass 1 + Pass 2 complete, with exceptions tracked for onboarding full-screen and custom IEM compare dialog shell.

## v0.46-rc.250426-1243 · 2026-04-25
- Add: Design System V1 contract docs (`docs/design-system/design-system-v1.md`) with canonical `--tb-*` tokens, semantic alias rules, and shared primitive usage guidance.
- Add: Modal governance docs (`modal-system-policy.md`, `modal-migration-audit-matrix.md`) including mandatory checklist and phased migration tracking.
- Add: Automated modal guardrail checker (`scripts/check_modal_design_system.py`) and build-time enforcement in `build_app.sh` to block non-compliant modal changes.
- Change: Sync modal now consumes shared modal primitives (`tb-modal-*`) and refreshed tokenized styling (compact shell, tighter spacing, bottom step rail retained, and Stitch-aligned header/icon hierarchy).
- Change: Core action/form modals now mount on shared modal shell tiers (`tb-modal-shell` + size variants) to centralize future design-system updates.

## v0.45-rc.250426-0837 · 2026-04-25

## v0.44-rc.250426-0802 · 2026-04-25

## v0.43-rc.250426-0800 · 2026-04-25
- Fix: ReplayGain tagger no longer stalls mid-run (e.g. stuck at 4 of 10); each file is now read inside a fresh daemon sub-thread with a 60-second timeout, bypassing macOS I/O priority throttling that blocks long-running daemon threads indefinitely on large FLAC reads
- Add: ReplayGain tagger progress banner now shows the filename currently being read and a "Waiting for drive…" message when a file stall is detected
- Change: Sync modal compactness pass — reduced shell dimensions and tightened Step 1 device-picker density (card spacing, sizing, and typography) for a less oversized presentation.

## v0.42-rc.240426-1633 · 2026-04-24
- Add: Smart Rules playlists — declarative rule builder (genre, artist, year, play count, never played, last played, energy, brightness, and more) with AND/OR matching, limit, sort, and 6 built-in templates (Unheard Library, Forgotten Favorites, Recently Added Unheard, High Energy Unheard, FLAC Only, Old Deep Cuts)
- Add: Smart playlists auto-refresh on open; "Smart" badge shown in playlist header
- Add: Warning banner when sonic rules (energy/brightness) are active but some tracks lack audio analysis
- Add: AI Mix generator now supports listening history filters — "Unheard only" and "Not heard in last 30/60/90 days" in Advanced options
- Add: History view — chronological play log grouped by date with stats bar (plays, hours, unique tracks, top artist) and valid-listens-only toggle
- Add: Library Coverage in Insights — heard/total progress bars for albums and artists, unheard album grid with one-click "Add to Playlist"
- Add: Database schema v6 with `smart_playlist_rules` table for persistent rule storage
- Add: New API routes: POST /api/playlists/smart/preview, POST /api/playlists/smart, GET/PUT /api/playlists/&lt;pid&gt;/smart, POST /api/playlists/&lt;pid&gt;/smart/refresh, GET /api/history, GET /api/insights/coverage

## v0.41-rc.240426-1607 · 2026-04-24
- Change: Sync modal header refinement — enlarged phase icon and centered it against the step/title/subtitle text block for cleaner visual alignment.
- Add: Playlist generation preview now supports play-history filters (exclude heard, heard-within-days, and min/max play count) via track play-stat lookups.

## v0.40-rc.240426-1352 · 2026-04-24
- Change: Sync modal layout refined again for tighter footprint and cleaner hierarchy: removed header/body separator lines, moved step indicator to a bottom dot/pill rail, and reduced modal width/height/padding across desktop and responsive breakpoints.

## v0.39-rc.240426-1311 · 2026-04-24
- Add: Sync Review Changes V2 data model with persistent per-DAP ignored discrepancy state (`sync_ignored_discrepancies`) keyed by normalized rel path + discrepancy type.
- Change: Sync scan payload now classifies actionable Step 3 buckets explicitly (`to_device_add`, `library_deleted_on_source`, `device_only_not_in_library`, `playlists_out_of_sync`) and separates filtered `ignored_tracks`.
- Change: Sync execute contract upgraded to action-specific lists (`add_to_device_paths`, `copy_to_local_paths`, `delete_on_device_paths`, `ignore_upserts`, `ignore_removals`, `playlist_ids`) while preserving playlist export behavior.
- Add: Safe device delete guardrails in sync execution to ensure deletions remain constrained to the configured DAP music root.
- Add: New ignored-discrepancy APIs (`GET/POST/DELETE /api/sync/ignored`) for Step 3 skip/unskip workflows.
- Change: Sync Step 3 UI redesigned to action-based sections with per-row decision controls, skipped-tracks section, rescan-required gating after un-ignore, and destructive delete confirmation preflight.

## v0.38-rc.240426-1059 · 2026-04-24

## v0.37-rc.240426-1056 · 2026-04-24
- Change: Sync modal refined to match latest UX mock (phase-specific header icons, cleaner separators, richer step-2 scan progress with verbose status and summary counters, and new bottom dot step indicator) with no functionality changes

## v0.36-rc.240426-1028 · 2026-04-24
- Change: Sync Music modal UI refreshed across all 5 steps (header hierarchy, step rail, progress visuals, section cards/lists, CTA styling, and responsive polish) without changing sync functionality

## v0.35-rc.240426-1012 · 2026-04-24

## v0.34-rc.240426-0931 · 2026-04-24

## v0.33-rc.240426-0919 · 2026-04-24
- Fix: Album Detail multi-disc tables now support multi-select correctly (including row highlight refresh and shift-range selection using global album row order across all discs)

## v0.32-rc.240426-0904 · 2026-04-24
- Change: Insights → IEM Fit scores now recalculate from the selected PEQ profile; section average pills and top IEM score update live when PEQ changes
- Add: Insights → IEM Fit now shows a `With PEQ` pill beside the IEM title when a PEQ profile is active
- Add: Insights → IEM Fit UI state persistence (expanded accordion, selected PEQ/source/genre overlay) now survives navigation and app relaunch
- Change: Insights → IEM accordion visual merge refined so expanded header and detail panel blend into one seamless card
- Add: Single-track tag editor now includes Disc #, Composer, and Comment fields (previously required Mp3tag for these)
- Add: "Edit Tags" entry in track right-click context menu — opens the single-track editor directly
- Add: "Edit Tags" button in the bulk action bar — select multiple tracks in Songs/playlist view then batch-edit shared fields
- Add: Insights stale banner — after any tag edit, a warning appears on the Insights page prompting re-analysis with a one-click "Analyse now" button

## v0.31-rc.230426-1901 · 2026-04-23
- Change: Home → Listening Stats typography and spacing refined to match app-wide scale (smaller stat values/labels, tighter card padding, and improved top-track row balance for long titles)

## v0.30-rc.230426-1805 · 2026-04-23

## v0.29-rc.230426-1742 · 2026-04-23

## v0.28-rc.230426-1547 · 2026-04-23
- Fix: ReplayGain tagger no longer deadlocks at 0% on cancel+restart; removed the I/O semaphore that caused new threads to block indefinitely waiting for a cancelled thread still inside sf.read()

## v0.27-rc.230426-1525 · 2026-04-23

## v0.26-rc.230426-1519 · 2026-04-23
- Fix: ReplayGain tagger now skips M4A/AAC files (and other formats soundfile cannot decode) entirely — they no longer appear in the track count or progress, preventing the tagger from stalling at 0%

## v0.25-rc.230426-1510 · 2026-04-23
- Fix: ReplayGain tagger "Tag Missing Tracks" button is now disabled while tagging is in progress, preventing accidental double-starts
- Fix: Clicking Cancel during ReplayGain tagging now immediately hides the progress banner
- Fix: ReplayGain tagger no longer stalls at "1 of N" after a cancel+restart; a global I/O semaphore serialises file reads so a still-running cancelled thread cannot starve the new thread's drive access

## v0.24-rc.230426-1441 · 2026-04-23
- Fix: Startup mute restore now requires explicit user mute intent (`muteExplicit`) before applying persisted `muted=true`; stale legacy mute flags no longer force muted startup on new RC launches.
- Fix: App shutdown now hard-stops playback on both window `closing` and `closed` events, with a macOS failsafe exit timer, preventing audio from continuing after the window is closed.
- Fix: Home → Jump Back In now resolves cards against current library metadata after tag edits/renames, preventing stale artist/album values and dead/blank navigation targets.
- Fix: Tag edit APIs now invalidate Home + metadata caches immediately so Home rails refresh with updated artist/album values without waiting for cache TTL.
- Fix: Artist tag edits now auto-update `album_artist` when both previously matched, so Home rails (Jump Back In/Recently Added) stop showing stale old-artist album cards.
- Fix: Home album cards now include a fallback `track_id` resolution path, so opening/playing cards still works even if artist/album labels changed after metadata edits.
- Change: Home → Listening Stats redesigned to match the new compact card-grid layout (hero + plays/albums/artists + top artist/album/track + days active/top genre) using current design system styling.
- Change: Home → Listening Stats listening time is now displayed in minutes (`min`) for all periods.

## v0.23-rc.230426-0854 · 2026-04-23
- Add: In-app ReplayGain tagger — Settings → Library now shows tag coverage (X of Y tracks tagged) and a "Tag Missing Tracks" button that measures EBU R128 loudness and writes REPLAYGAIN_* tags directly to FLAC, MP3, and M4A files in the background; audio streams are never re-encoded
- Add: ReplayGain tagging runs as a cancellable background task with live progress bar; tracks are grouped by album so album gain is computed accurately alongside track gain
- Add: After a library scan completes, a toast notification appears if any tracks are missing ReplayGain tags, with a prompt to tag them in Settings
- Add: pyloudnorm dependency added to requirements.txt and PyInstaller build for .app / DMG packaging

## v0.22-rc.230426-0832 · 2026-04-23

## v0.21-rc.230426-0808 · 2026-04-23
- Add: Gapless playback — next track is pre-buffered into the standby audio element while the current track plays; when crossfade is off, tracks transition with zero gap or silence
- Add: ReplayGain support — reads REPLAYGAIN_TRACK_GAIN / REPLAYGAIN_ALBUM_GAIN / REPLAYGAIN_TRACK_PEAK / REPLAYGAIN_ALBUM_PEAK tags from FLAC, MP3, and M4A files during library scan
- Add: ReplayGain mode toggle (Off / Track / Album) in the PEQ popover; gain applied via Web Audio GainNode — lossless float32 multiplication, no re-encoding; clipping guard ensures output never exceeds measured peak
- Change: DB schema v4 — four new nullable ReplayGain columns added to tracks table; existing libraries migrated automatically on startup

## v0.20-rc.220426-1457 · 2026-04-22
- Fix: Insights Sonic Profile analysis banner no longer re-appears on every navigation after a successful run; it shows for 10s after completion then stays hidden until the user explicitly triggers a new analysis
- Fix: Analysis error state now stays persistent (no auto-hide) until a successful run clears it

## v0.19-rc.220426-1310 · 2026-04-22

## v0.18-rc.220426-1146 · 2026-04-22

## v0.17-rc.220426-1138 · 2026-04-22

## v0.16-rc.220426-1120 · 2026-04-22

## v0.15-rc.220426-1027 · 2026-04-22

## v0.14-rc.220426-0937 · 2026-04-22

## v0.13-rc.220426-0914 · 2026-04-22

## v0.12-rc.220426-0848 · 2026-04-22
- Add: Insights Tag Health now includes a Track # completeness pill alongside Title, Artist, Album, Year, and Genre
- Change: Insights Sonic Profile now shows Library Tonal Demand chart before the Spectral Centroid and Dynamic Energy histograms
- Change: Insights Sonic Profile histogram charts renamed to Spectral Centroid Distribution and Dynamic Energy Distribution with explanatory subtitles; RMS stat row now shows relative spread percentage instead of raw floats
- Change: Insights IEM match scores now include a small modifier (max 8%) from the 5 derived dimensions (soundstage, timbre, masking, layering, tonality), making the list scores consistent with the radar chart
- Change: Insights Library Overview stat card badges updated to Music Library, Unique Albums, Unique Artists, and Genre Distribution; section description removed as self-explanatory
- Change: Insights IEM match section description rewritten; score legend (green/amber/red thresholds) added above IEM list; Blindspot Detector renamed to Weak Genre Coverage
- Fix: Removed all em dashes from user-facing Insights copy
- Fix: Tag Health card footer gap tightened; section description formatting cleaned up
- Change: Insights IEM detail FR chart controls reordered to Source, Genre overlay, PEQ, Overlays for a more natural flow
- Fix: Insights → Edit Missing Tags row save now accepts Track # inline edits (including `N/M` format) and correctly keeps Track # in missing-tag validation
- Change: Unified global page rail alignment so back button uses equal top/left inset and Home/Insights/Gear content aligns to the same left gutter as back navigation
- Change: Refined global nav spacing: back-button top/left rail now targets ~25px on desktop, with larger gap between back button and page titles for cleaner hierarchy
- Change: Finalized app-wide nav/content spacing to match UI spec: 15px back-button top/left inset, 15px back-button-to-title vertical gap, and 35px content left inset
- Change: Applied 15/15/35 nav spacing tokens globally across Home, Insights, Gear, and shared views so back navigation and content rail stay visually consistent
- Fix: Startup restore now remains paused until user intent; restore-time file-load errors are muted (no playback-error toast / auto-skip on launch)
- Fix: Album Detail `Track #` sort now prioritizes explicit disc tags and avoids conflicting path-based disc heuristics when disc tags are present
- Fix: Album Detail sort logic now applies disc ordering only for true multi-disc albums; single-disc/no-disc albums sort as one flat table by the selected column/order
- Change: Sync Music Step 3 playlists section now supports the same collapse/expand accordion behavior as track sections
- Change: Increased Player PEQ popover surface opacity/contrast (panel + controls) for better readability over artwork backgrounds
- Fix: Hardened queue handoff between collections by clearing standby prebuffer on Play All/collection shuffle and validating gapless standby source before swap (prevents wrong-track playback/UI mismatch)
- Fix: Player startup mute restore now parses persisted booleans safely (e.g., string `\"false\"` no longer restores as muted); first launch defaults to unmuted unless last state explicitly saved mute on
- Fix: Album Detail `Track #` sort now prioritizes explicit disc tags and avoids conflicting path-based disc heuristics when tags are present (prevents incorrect mixed ordering)

## v0.11-rc.220426-0741 · 2026-04-22

## v0.10-rc.210426-2136 · 2026-04-21

## v0.9-rc.210426-2125 · 2026-04-21

## v0.8-rc.210426-1554 · 2026-04-21

## v0.7-rc.210426-1531 · 2026-04-21

## v0.6-rc.210426-1508 · 2026-04-21

## v0.6-rc · 2026-04-21
- Fix: Songs table header/data alignment issue by removing duplicate Genre cell and restoring correct column order (Time/Favourite/Genre/Year)
- Change: Track-table row action hover states are now icon-color only (blue for standard actions, red for delete) with no circular hover background
- Fix: Table headers now consistently use single-line labels to prevent wrap-related drift and readability regressions
- Fix: Album Detail multi-disc grouping now recognizes additional disc metadata aliases and filename/path multi-disc patterns for more reliable per-disc table rendering
- Add: Album Detail column chooser now exposes the full ID3/audio column set (matching Songs), including Disc #, Album Artist, Format, Bitrate, Sample Rate, Bit Depth, Date Added, and Filename
- Fix: Album Detail multi-disc section heading (`Disc N`) spacing and typography for cleaner separation above each disc table
- Fix: Album Detail multi-disc tables now use per-disc horizontal scroll wrappers to prevent header/data overlap when many columns are enabled
- Fix: Album Detail track tables now use responsive wide-table sizing (`max-content` + horizontal scroll) to avoid column compression with extended ID3 fields
- Fix: Library scanner now extracts Disc # metadata for FLAC/MP3/M4A/WAV and persists it in SQLite, so `Disc #` column and album disc grouping are driven by actual tags (with path heuristics as fallback)
- Add: Core tabular views now support drag-to-resize column widths from table headers, with per-table width persistence
- Change: Table cell content in core library/playlist/favourites track tables is now left-aligned for consistent readability
- Change: Table column visibility is now stored per view context (Songs, Album/Artist Detail, Playlist, Favourite Songs) to support view-specific defaults and behavior
- Change: Album Detail first-load visible columns are now: Track #, Title, Artist, Album, Genre, Favourite, Actions
- Fix: Album Detail disc grouping now prioritizes true `disc_number` metadata values before path/folder fallback; disc headings updated to match app typography scale/style
- Fix: Album Detail track tables now use the same responsive width behavior as Songs (`max-content` + `min-width:100%`) so table width adapts when columns are shown/hidden

## v0.6-rc · 2026-04-21

## v0.6-rc · 2026-04-21

## v0.6-rc · 2026-04-21
- Change: Table column control is now an icon-only button that matches the app’s compact toolbar style
- Fix: Column selector popover now repositions to stay inside the viewport (prevents right-edge cutoff on album detail)
- Fix: Column selector now shows context-relevant columns per table, so toggles apply predictably in Album Detail, Songs, Playlist, and Favourite Songs views
- Add: Album Detail table now separates multi-disc albums with `Disc N` divider rows when sorted by track number
- Add: Songs table column selector now includes additional ID3/audio fields: Disc #, Format, Bitrate, Sample Rate, Bit Depth, Date Added, and Filename
- Change: Album Detail layout tightened by reducing vertical gap between hero section and table controls
- Change: Multi-disc Album Detail now renders dedicated per-disc tables (`Disc 1`, `Disc 2`, etc.) while single-disc albums keep the current single-table layout
- Fix: Album Detail row actions are now consistently visible (with hover emphasis) to avoid missing action controls
- Change: Added explicit `Actions` header label across core song/track tables globally
- Fix: Multi-disc Album Detail grouping now uses stronger detection (disc tag + folder-aware fallback) so multi-disc albums reliably split into per-disc tables
- Fix: Player startup now always enters paused state on launch (prevents unintended auto-play after fresh build/session restore)
- Fix: Suppressed restore-time playback error toast when a restored/preloaded track is inaccessible at startup

## v0.6-rc · 2026-04-21
- Add: Songs table now includes inline `Edit tags` action icon for quicker metadata updates
- Add: New shared `Columns` visibility picker for Songs, Tracks, Playlist Detail, and Favourite Songs tables (persisted per user)
- Change: Songs/Favourites/Actions table headers are streamlined (no redundant text on icon-only action columns)
- Fix: Prevent header label wrapping on core track tables for cleaner, stable table layout

## v0.6-rc · 2026-04-21
- Change: Missing Tags editor now uses the universal navigation back flow and removes the duplicate in-page back button
- Add: Inline per-row tag editing in Missing Tags table with in-place save for missing fields (title/artist/album/year/genre)

## v0.6-rc · 2026-04-20
- Fix: App crash (SIGSEGV in libmpv) during crossfade — eliminated use-after-free race between mpv property reads and instance teardown by holding locks for full read duration
- Add: Gear → DAP detail now includes “Sync All Playlists” to export all out-of-sync playlists in one action
- Add: Sync Music step 3 now includes out-of-sync playlist selection, allowing tracks and playlists to be synced in one workflow

## v0.6-rc · 2026-04-20
- Fix: AP80 sync scan now canonicalizes Unicode/diacritics/apostrophes in path matching to prevent false “present on device only” results (e.g. `Mötley` vs `Motley`, `C’mon` vs `Cmon`)

## v0.6-rc · 2026-04-20
- Fix: Playlist empty-state icon now renders centered in full-cover mode in both playlist grid and detail views
- Change: Increased empty-state SVG scale for playlist and album placeholders to better match card proportions

## v0.6-rc · 2026-04-20
- Add: Backend crossfade via dual mpv instances — EQ and crossfade now stay on the lossless mpv path instead of falling back to Web Audio
- Add: Gapless playback between tracks when mpv is active and exclusive mode is off
- Add: HI-RES badge tier — shows when exclusive mode is on with lossless source and DSP (EQ or volume change) active
- Add: Native macOS media key integration for Play/Pause, Next, and Previous controls
- Add: Dedicated Insights "Missing Tags" page with filterable track table and navigation from Tag Health
- Add: Bulk tag editing for missing metadata (multi-select + batch apply for artist/album/album artist/year/genre)
- Change: Crossfade no longer forces a switch to the Web Audio API — lossless output is preserved throughout
- Change: Web Audio AudioContext now matches the source sample rate to avoid browser resampling of hi-res files
- Change: Playlist empty-state art now uses the square add icon style and larger placeholder visual scale
- Change: Empty-state artwork icons across album/artist/song/playlist are larger for improved readability
- Fix: Media key Next/Previous handling on macOS by supporting additional hardware key mappings and safer dispatch fallback
- Fix: Playlist empty cover fallback now renders consistently in playlist grid/detail contexts
- Fix: Insights tag health year coverage and missing-tags workflow reliability
- Fix: Genre normalization now treats naming variants consistently (e.g., Hip-Hop/Hip Hop, Nu-Metal/Nu Metal) across analysis paths

## v0.5-rc · 2026-04-19
- Fix: bash 3.2 incompatibility in build script (replaced ^^ with tr)
- Add: CHANGELOG.md published to tunebridge-releases with every DMG build
- Add: Release notes prompt during interactive build menu

## v0.4-dev · 2026-04-19
- Fix: Version display showed "unknown" in bundled app — version.json now bundled via PyInstaller
- Fix: All app modes (dev server + built app) now share the same App Support database — no more missing favourites/listening history
- Fix: App no longer errors with "Another TuneBridge instance" when a server is already running on port 5001
- Add: Update channel picker (Dev / RC / Prod) in Settings → App
- Add: In-app update check — shows available version, auto-checks on channel switch
- Add: Channel-aware update checks and downloads (each channel has its own version file and DMG)
- Add: Interactive build menu — run `bash build_app.sh` with no flags for a numbered prompt
- Add: All DMG builds (dev/rc/prod) now publish to tunebridge-releases with per-channel filenames
- Add: version_full field in version.json (e.g. 0.4-dev, 0.4-rc, 0.4)

## v0.3-prod · 2026-04-19
- Initial versioned release
- Build channels: dev / rc / prod auto-detected from git branch and tag
- Distributable DMG via PyInstaller with bundled Python deps
