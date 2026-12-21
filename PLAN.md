# Plan: an accessible radio and podcast app for Android

Written on 2026-12-21. This is a plan only. No code exists, nothing has been built, and nothing in it has
been tested. The app has no name yet; this file calls it "the app" (decision D1).

## Contents

1. How to use this plan
2. What the owner asked for
3. The app on one page
4. Rules that always apply
5. Decisions the owner must make
6. Facts read on 2026-12-21
7. The parts of the app
8. How the code is laid out
9. Phases and sessions
10. Testing
11. What is not verified, and the risks
12. Not in this plan
- Appendix A: what the app says
- Appendix B: the actions, place by place
- Appendix C: the accessibility checklist for every screen

## 1. How to use this plan

This plan is written for Claude sessions that build the app, and for the owner, who decides.

- **Read first, every session:** `CLAUDE.md`, then sections 1 to 5 of this file, then the phase you are working
  on in section 9, then `STATUS.md` (made in Phase 0).
- **One session does one numbered session of one phase.** It is done only when its "Done when" line is true.
- **No code before Phase 0 is done.** Phase 0 is the owner's decisions, the accounts, the terms and the tools.
- **"Read" means read on the day.** Open the page, and write the address and the date into `STATUS.md`. The
  facts in section 6 were read once, on 2026-12-21, by research passes run for this plan. They are a starting
  point. A session reads a page again before it relies on it, and never writes an API, a version, a gesture or
  a term of use from memory.
- **"Ask the owner" means ask in the chat** and write the answer into `STATUS.md` in his own words, with the
  date. A decision without his answer is not made.
- **At the end of every session:** tick what is done here, write into `STATUS.md` what was built, what was
  tested and how, and what was not tested; then tell the owner in the chat what to do next in plain steps, and
  print the prompt for the next session whole in the chat, with a Claude model and a thinking effort that is
  never the maximum.
- **Say what was tested and how.** "It builds" and "the tests pass" are not "it works with TalkBack".

## 2. What the owner asked for

His words, 2026-12-21:

> I want something similar to simulcast. I want configurable actions. I want it to say station x added to
> favorites. I want it to say station x deleted from favorites when it is deleted. I want it to have the ability
> to pick up a station and give you the ability to swipe to a station and have the drop before and drop after
> actions. I want shazam I want tune in and i Heart directories built in this includes searching. I want radio
> browser as a directory as well. I want song history I want add to apple music, Add to spotify, search the web
> where it goes and finds the particular song on things like YouTube and you can click on it in a web browser.
> I want plenty of configurable actions. They should have their own category. Speak artist and title if the
> station displays the meta data. Speak the Shazam result after the song is found. also add podcast support.
> must use picker boxes for sleep timers like on IOS and they must be accessible.

And: "claude must follow latest google accessibility guidelines at all times and integrate talkback actions
into the app."

### What Simulcast is

Read on 2026-12-21 in its developer's thread on AppleVis, all four pages:
https://www.applevis.com/forum/developer-announcements/simulcast-new-ios-macos-tvos-podcast-app

- Simulcast is a podcast and radio player for iPhone, Mac and Apple TV by one blind developer. On that day it
  was still a TestFlight beta, close to its first App Store release.
- Its developer says an Android version is not planned.
- What the thread names: podcasts from Apple's directory and from Podcast Index; OPML import and export; an
  inbox, a queue and playlists; iCloud and gPodder sync; speed control, silence skipping and a voice boost;
  chapters, and sleep timers that can end with a chapter; statistics; settings for every podcast; a choice of
  what is read for each row; internet radio from Radio Browser and iHeartRadio; Previous station and Next
  station; the station and then the song spoken when the track changes; Shazam; Apple Music search; Siri and
  Shortcuts; and, in the developer's words, "more than 10 categories of fully customisable rotor actions".
- The thread does not name TuneIn, a song history, Add to Spotify, a web search for a song, or pick up and drop.
  The owner asked for these himself, so they are built from his words, not from Simulcast.

This app is an Android app of its own with features of that kind. It is not a port and not a copy: it has its
own name, wording, sounds, icon and code, and nothing of Simulcast's is taken.

## 3. The app on one page

A blind person works every part of the app with TalkBack: by swiping, by the Actions list of each item, and by
hearing what happened. A sighted person, a person with a switch, a keyboard, a braille display or Voice Access
can work every part of it too.

- **Favorites.** The user's stations, in the user's own order, in folders if wanted. A station is added or
  deleted with one action, and the app says "Station X added to favorites." or "Station X deleted from
  favorites." A station is moved with Pick up, then a swipe to another station, then Drop before or Drop after.
- **Directories.** Radio Browser, TuneIn and iHeartRadio, each browsed and searched, and one search over all of
  them. A station is also added by its address.
- **Now playing.** The station, the artist and the title where the station sends them, spoken when they change
  if the user wants that. Identify song (Shazam) on what the station is playing, with the result spoken.
- **Song history.** Every song identified, and every song a station announced if the user wants that. From each
  song: Add to Apple Music, Add to Spotify, Search the web, Search YouTube, copy, share.
- **Podcasts.** Search, subscribe, play, download, a queue, speed, chapters, show notes, transcripts, OPML.
- **Sleep timer.** Set with picker wheels for hours and minutes, as on iOS, each wheel one adjustable control.
- **Settings**, with a category of its own, **Actions**: which actions each kind of item has and in which
  order, what happens by itself when something changes, and what the buttons of the notification and of a
  headset do.

## 4. Rules that always apply

### Accessibility comes first

1. **Google's current accessibility guidance is followed at all times.** Before each phase, the session reads
   the pages named in that phase again (section 6 has the addresses) and writes the date into `STATUS.md`. Where
   this plan and a newer page of Google's differ, the newer page wins and this plan is corrected.
2. **Every screen is specified before it is built:** its title, its headings, what each row reads, each row's
   actions, what is said after each action, and where the focus is afterwards. The checklist is Appendix C. A
   screen that does not pass the checklist is not done.
3. **Every action is in one registry** (section 8). The TalkBack Actions list, the visible More actions menu,
   the long-press menu, the keyboard shortcuts and the notification's buttons are all made from that registry
   and from the user's settings. No action may exist on one of these and be missing from the others.
4. **Everything said goes through one Announcer** (section 7.2). `announceForAccessibility` and
   `TYPE_ANNOUNCEMENT` are not used: Android 16 deprecated them, and a screen reader may ignore them.
5. **Nothing is told only by colour, only by a sound, only by a picture or only by where it is on the screen.**
6. **No gesture without another way.** A drag, a swipe on an item or a long press always has an action that does
   the same.
7. **The app does not fight TalkBack.** It adds no gestures of its own on top of TalkBack's, it does not speak
   over TalkBack where TalkBack can say the thing itself, and it never moves the focus without a reason the
   user can name.
8. **Wording is plain.** An action is a short verb phrase ("Add to favorites", "Drop before"). A label says
   what a thing is for, never what it looks like, and never the kind of control: the control's role says that.

### How the work is done

9. **Read, never remember.** APIs, versions, TalkBack gestures and terms of use are read on the day.
10. **One small step, then check it.** A piece is built, tested by code, then tried with TalkBack, before the
    next piece is built on it.
11. **The owner tests with TalkBack, and his ears decide.** A test script says what should be heard and asks
    what was heard. It never assumes a yes.
12. **Secrets never go into the repository:** not a developer token, not a private key, not an API key or
    secret, not a signing key. They are kept outside the folder and given to the build from there.
13. **No service's terms are broken without the owner's recorded decision** (D2, D4, D5). Where a service says
    no to programs like this one, the plan's way is to ask the service, not to work around it.
14. **Privacy.** No advertising, no analytics and no tracking. The microphone is used only when the user asks
    to identify a song around them, and never to identify what a station plays. What leaves the phone, and to
    whom, is written in the help and in the privacy text.
15. **Nothing is deleted without a way back.** Deleting a station, a song or a subscription can be undone at
    once; deleting everything of a kind is always asked about first.
16. **This is not Simulcast.** Its name, wording, sounds and artwork are never used.

## 5. Decisions the owner must make

Phase 0 is not done until each has his answer in `STATUS.md`. Each has a recommendation; he decides.

- **D1. The name of the app, and its package name.** The package name cannot be changed after the first
  release. Recommendation: choose the name before Phase 1; check that it is free on Google Play and is no
  one's trademark.
- **D2. TuneIn and iHeartRadio.** Neither has an open public API. Both have endpoints that answer without a key
  and that open-source players use, but each service's terms, as read on 2026-12-21, limit use to its own apps
  and sites, and Google Play's policy names apps that use a service against its terms. The choices:
  1. Ask first. Write to TuneIn (partner-cert@tunein.com) and to iHeartMedia for permission, and build each
     directory when its owner says yes.
  2. Build both now behind a switch, release outside Google Play, and take them out of any Google Play build
     until permission is given.
  3. Build both now for every build, and accept that a service may block the app and that Google Play may
     remove it.
  Recommendation: 1 and 2 together. The directories are built as parts that can be switched off, the letters
  are sent in Phase 0, and a Google Play build carries only what is permitted.
- **D3. An Apple Developer Program membership.** ShazamKit for Android and a real "Add to Apple Music" both need
  one (a yearly fee), with a media identifier and a private key. Does the owner have one, or will he get one?
  Without it: song recognition needs another service that costs money per use (AudD or ACRCloud), and Add to
  Apple Music opens the song in Apple Music for the user to add there.
- **D4. Song history and Shazam's terms.** Apple's agreement limits copying and displaying what ShazamKit
  returns, and asks for a link to Apple Music where a song is shown. Whether a lasting history of identified
  songs is allowed could not be confirmed; an Apple engineer called it a question for a lawyer. The choices:
  ask Apple in writing; keep the history with the Apple Music link beside every entry, as the agreement asks
  where content is shown; or keep in the history only what the station itself announced. Recommendation: ask
  Apple, and meanwhile build the history so that an entry always carries its Apple Music link.
- **D5. Add to Spotify.** Spotify's Web API lets an app add a song to a user's library, but an app owned by a
  person without a registered business may serve only its owner and five named users. Spotify's developer
  policy also restricts products that mix Spotify with another service's streams. The choices:
  1. "Add to Spotify" opens the song in the Spotify app, and the user adds it there with one more action.
  2. As 1, and an advanced setting where a user enters a Spotify client ID of their own, which makes the
     one-step add work for that user.
  3. Register a business, apply for Spotify's Business tier, and offer the one-step add to everyone.
  Recommendation: 1 for the first release; decide on 2 or 3 after reading Spotify's policy again.
- **D6. Where the app speaks.** Recommendation: through TalkBack while the app is on the screen, and with the
  app's own voice (Android's text to speech) when the phone is locked or another app is in front, so that
  "speak artist and title" works with the phone in a pocket. The user can change this.
- **D7. How the app is given out:** Google Play, files on GitHub, or both; free or paid; open source or not,
  and under which licence. This decides D2's choices and where keys may live (Podcast Index does not allow its
  credentials in an open-source project).
- **D8. The oldest Android version supported.** Recommendation: Android 9 (API 28), to be checked in Phase 0
  against what ShazamKit, Media3 and the current TalkBack need.
- **D9. The owner's test devices:** which Android phone, which Android version, which TalkBack version, and
  whether a braille display, a keyboard or a switch is at hand. Nothing can be called tested without a real
  phone running TalkBack.
- **D10. Development tools on the owner's computer.** Building needs a Java development kit and Android's
  command-line tools, installed only with his yes. Recommendation: command-line builds only; no Android Studio
  is needed.
- **D11. Podcast directories.** Apple's podcast search needs no key. Podcast Index needs a free key and forbids
  embedding it in open source. Recommendation: Apple's search first; Podcast Index when D7 is settled.
- **D12. Sync and backup.** Recommendation: a backup file the user saves and restores, and OPML; gPodder sync
  later; no account of the app's own.
- **D13. The Apple developer token** (if D3 is yes). A token lasts at most six months and any token inside an
  app can be taken out of it. The choices: a token made at build time from a key kept outside the repository,
  with a release at least every five months; or a small token service the owner runs. Recommendation: the
  first, to begin with.
- **D14. Whether to tell Simulcast's developer** about this app before it is released. A courtesy; the
  owner's choice.

## 6. Facts read on 2026-12-21

These were read by research passes run for this plan. The session that builds a part reads its pages again
first (rule 9). "Not verified" items are gathered in section 11.

### Android, Google Play and the libraries

- Android 17 (API 37) has been stable since June 2026; Android 18 is in beta.
  https://android-developers.googleblog.com/2026/06/Android-17.html
- Google Play: new apps and updates must target API 36 since 31 August 2026; API 37 is expected in August 2027.
  https://developer.android.com/google/play/requirements/target-sdk
- Compose BOM 2026.12.00 (Compose UI 1.13.1, Material 3 1.5.0).
  https://developer.android.com/develop/ui/compose/bom/bom-mapping
- Media3 1.11.2. https://github.com/androidx/media/releases
- Kotlin 2.5.0 (https://kotlinlang.org/docs/releases.html); Android Gradle Plugin 9.5.3 with Gradle 9.6.0
  (https://developer.android.com/build/releases/gradle-plugin).
- TalkBack 17.2 is the newest. https://support.google.com/accessibility/android/answer/19025811

### Google's accessibility guidance

- The pages: https://developer.android.com/guide/topics/ui/accessibility/apps ,
  https://developer.android.com/guide/topics/ui/accessibility/principles ,
  https://developer.android.com/guide/topics/ui/accessibility/testing , and for Compose
  https://developer.android.com/develop/ui/compose/accessibility with its pages on API defaults, semantics,
  traversal order, scalable content, merging and clearing, inspecting and debugging, and testing.
- Touch targets are at least 48 by 48 dp.
- Contrast is at least 4.5 to 1 for text under 18 sp (or bold text under 14 sp), and 3 to 1 for larger text.
- A label says the purpose, leaves out the kind of control (the role says it), and is unique among the items
  of a list. Decorative items are hidden from accessibility.
- Headings are marked with `heading()`. A row is merged into one item with `mergeDescendants`; the children's
  text is not put together by hand.
- Reading order is changed only with `isTraversalGroup` and `traversalIndex`.
- A state is told with `stateDescription`; a screen or pane with a unique `paneTitle`.
- A live region is Polite in most cases, Assertive rarely, and never on content that changes often, such as a
  countdown.

### Custom actions and TalkBack

- Compose: `Modifier.semantics { customActions = listOf(CustomAccessibilityAction(label) { ...; true }) }`.
  For a list, Google's pattern is to put the actions on the row and to clear the semantics of the row's child
  buttons. https://developer.android.com/develop/ui/compose/accessibility/semantics
- `onClickLabel` changes what TalkBack says a double tap does.
  https://developer.android.com/develop/ui/compose/accessibility/api-defaults
- Google gives no formal rule for wording an action; its examples are short verb phrases.
- TalkBack: since 13.1, Actions is one of the reading controls. It appears only where the item in focus has
  actions. The user chooses the reading control with a three-finger swipe (or one finger up then down), swipes
  up or down through the actions, and double-taps. The TalkBack menu (a three-finger tap, or down then right)
  lists them too. https://support.google.com/accessibility/android/answer/13208602 and
  https://support.google.com/accessibility/android/answer/6151827

### Announcements

- Android 16 (API 36) deprecated `announceForAccessibility` and `TYPE_ANNOUNCEMENT`; a screen reader may ignore
  them. https://developer.android.com/about/versions/16/behavior-changes-all
- Google names instead: a window or pane title for a change of screen, a live region for an important change
  (to be used sparingly), and the error state for an error.
- Compose has no "announce" function of its own.

### Reordering

- Google's guidance: where something is done by dragging, offer another way through custom actions.
  https://developer.android.com/guide/topics/ui/accessibility/principles
- The platform's own drag actions (`ACTION_DRAG_START`, `ACTION_DRAG_DROP`, `ACTION_DRAG_CANCEL`, API 32) are
  made for the View toolkit; Compose's drag and drop documents no accessibility support, and Compose has no
  official reordering for lists. So Pick up, Drop before and Drop after are the app's own custom actions.

### Adjustable controls and picker wheels

- TalkBack changes a slider with a swipe up or down, or a double tap and hold followed by a drag; versions up
  to 12.1 used the volume keys. https://support.google.com/accessibility/android/answer/6006598
- A control is adjustable to TalkBack through `progressBarRangeInfo` with `setProgress`, and says its value
  with `stateDescription`.
- Material 3 1.5.0 has a wheel: `ScrollField`, used by `TimePickerDisplayMode.Scroll`. Its items may be any
  content, and its accessibility description must say the range, because the wheel wraps around.
  https://developer.android.com/reference/kotlin/androidx/compose/material3/ScrollField.composable

### Playing in the background

- A `MediaSessionService` or `MediaLibraryService` with the foreground service type `mediaPlayback`; Media3
  makes the media notification itself. https://developer.android.com/media/media3/session/background-playback
- Android 17: playing, audio focus and volume changes in the background need a visible activity or a proper
  foreground service, and fail silently otherwise; an app targeting API 37 must start that service while it is
  visible or because of something the user did. https://developer.android.com/about/versions/17/changes/bg-audio
- Android Auto: a `MediaLibraryService`, at most four tabs at the root, and a voice search that also handles an
  empty request. https://developer.android.com/training/cars/media

### What a station says is playing

- Media3 asks progressive streams for ICY metadata by itself. `IcyInfo` carries the raw stream title and sets
  only the title, so the app splits artist from title itself. `IcyHeaders` carry the station's name and genre.
  It arrives in `Player.Listener.onMediaMetadataChanged`.
  https://developer.android.com/media/media3/exoplayer/retrieving-metadata
- HLS streams carry timed ID3 metadata; `TIT2` is the title and `TPE1` the artist.
  https://developer.android.com/media/media3/exoplayer/hls

### Radio Browser

- Documentation: https://docs.radio-browser.info/ and https://api.radio-browser.info/
- A server is chosen from `https://all.api.radio-browser.info/json/servers` (or by DNS), in random order, with
  the next one tried when one fails. A descriptive User-Agent is asked for (the app's name and version).
- Search: `/json/stations/search` with name, tag, country code, language, codec, bitrate, order, offset, limit
  and `hidebroken`. Top lists: `/json/stations/topclick` and `/json/stations/topvote`.
- A play is reported with `/json/url/{stationuuid}`; a vote with `/json/vote/{stationuuid}`.
- A station is known by its `stationuuid`; `url_resolved` is the stream after playlists and redirects.
- The data is in the public domain and the API may be used by any software. Answers are cached for up to ten
  minutes.

### TuneIn

- No open public API. TuneIn's developer portal describes a partner agreement, with partner-cert@tunein.com as
  the contact. https://developer.tunein.com/cfp_login
- The older OPML endpoints at `https://opml.radiotime.com/` (`Browse.ashx`, `Search.ashx`, `Describe.ashx`,
  `Tune.ashx`, with `render=json`) answered on the day without a partner ID. This is unofficial use. They carry
  stations, the name of the current show, and podcasts. Some stations return a "not compatible" recording
  instead of their stream.
- TuneIn's terms of service allow personal, non-commercial use through TuneIn's own apps and sites.
  https://privacy.tunein.com/policies/en/?name=end-user-license-agreement-terms-of-service
- Open-source players that use the endpoints today: Music Assistant, mopidy-tunein.

### iHeartRadio

- No official developer programme was found.
- Endpoints that answered on the day without a key (unofficial use): `https://api.iheart.com/api/v2/content/liveStations`,
  `/api/v3/search/all`, and `/api/v3/live-meta/stream/{id}/currentTrackMeta`, which gives the title and artist
  now playing. Stations carry a country; the service is meant for the United States.
- iHeart's terms of use limit use to its own sites and software and forbid other access.
  https://www.iheart.com/content/terms-of-use/

### Google Play policy

- Apps that use a service or an API against its terms are not allowed.
  https://support.google.com/googleplay/android-developer/answer/9888379
- Another company's name or logo must not suggest that the app is theirs or approved by them.
  https://support.google.com/googleplay/android-developer/answer/9888374

### Podcasts

- Apple's search: `https://itunes.apple.com/search?media=podcast&term=` and `/lookup?id=`, no key, about 20
  requests a minute. https://performance-partners.apple.com/search-api
- Podcast Index: a free key; requests carry a key, a date and a SHA-1 of key, secret and time; attribution is
  required; credentials may not be embedded in open-source projects. https://podcastindex-org.github.io/docs-api/
- Podcasting 2.0: `podcast:transcript` and `podcast:chapters`.
  https://github.com/Podcastindex-org/podcast-namespace
- Downloads: Media3's `DownloadService` and `DownloadManager`.
  https://developer.android.com/media/media3/exoplayer/downloading-media
- Feeds are refreshed with WorkManager, no more often than every 15 minutes.

### Identifying a song

- ShazamKit for Android 2.1.1 is offered by Apple as a library file to download with an Apple developer
  account. https://developer.apple.com/shazamkit/android/
- It needs a developer token: a signed token made from a media identifier and a private key, valid for at most
  six months, which needs Apple Developer Program membership.
- **It accepts sound from any source,** as 16-bit mono PCM at 48,000, 44,100, 32,000 or 16,000 Hz. So the app
  can identify what a station is playing from the player's own sound, with no microphone.
- A match gives title, artist, ISRC, an Apple Music ID and link, artwork, a Shazam web link and more; each may
  be missing.
- Apple's agreement (section 3.3.6 E): where a matched song that is on Apple Music is shown, a link to it in
  Apple Music is required, following Apple's identity guidelines; copying and displaying the content is limited.
  https://developer.apple.com/support/downloads/terms/apple-developer-program/Apple-Developer-Program-License-Agreement-English.pdf
- No limit on the number of recognitions is documented.
- Other services: AudD (https://docs.audd.io/) and ACRCloud (https://docs.acrcloud.com/), both paid by use.

### Apple Music

- MusicKit for Android signs the user in through the Apple Music app and gives a music user token.
  https://developer.apple.com/musickit/
- Add to the library: `POST https://api.music.apple.com/v1/me/library?ids[songs]=<id>`. Add to a playlist:
  `POST /v1/me/library/playlists/{id}/tracks`. Find a song by its ISRC:
  `GET /v1/catalog/{storefront}/songs?filter[isrc]=<ISRC>`. https://developer.apple.com/documentation/applemusicapi
- A song's Apple Music link opens the Apple Music app on Android (`com.apple.android.music`) where it is
  installed.

### Spotify

- Search by ISRC: `GET /v1/search?q=isrc:<ISRC>&type=track`. Save to the library:
  `PUT /v1/me/library?uris=spotify:track:<id>`. Add to a playlist: `POST /v1/playlists/{id}/items`. The older
  endpoints were removed in February 2026. https://developer.spotify.com/documentation/web-api
- Tiers: Personal (the owner, who needs Premium, and five users added by hand) and Business (everyone; needs a
  registered business and approval). https://developer.spotify.com/documentation/web-api/concepts/access-tiers
- The developer policy restricts products that combine Spotify with another service's streams.
  https://developer.spotify.com/policy
- Sign-in on Android uses PKCE and the library `com.spotify.android:auth`.
- `https://open.spotify.com/track/<id>` opens the Spotify app where it is installed.

### Links and the web

- The song.link (Odesli) API was retired in July 2026. It is not used.
- `Intent.ACTION_WEB_SEARCH` with plain text starts a web search in the user's own search app or browser.
  https://developer.android.com/reference/android/content/Intent#ACTION_WEB_SEARCH
- To know whether Spotify, Apple Music, YouTube or YouTube Music is installed, the app declares those packages
  under `<queries>`. https://developer.android.com/training/package-visibility/declaring

### Testing tools

- TalkBack, Switch Access and Voice Access by hand; TalkBack's developer setting that shows what it speaks.
- Accessibility Scanner; the Google Play pre-launch report; Android lint.
- Compose tests with `enableAccessibilityChecks()` from `ui-test-junit4-accessibility`, which catch missing
  labels, low contrast, small targets and a wrong reading order.
  https://developer.android.com/develop/ui/compose/accessibility/testing

## 7. The parts of the app

### 7.1 Actions

An **action** is one thing that can be done with an item: a station, a search result, the player, a song in the
history, a podcast, an episode, an entry of the queue.

**How the user reaches an item's actions.** All of these lead to the same actions:

1. **TalkBack's Actions list.** Each row is one item to TalkBack, with its actions as custom actions, in the
   order the user chose. The last action is always "More actions", which opens the full menu.
2. **The More actions menu.** A plain list of every action for the item, opened by "More actions", by a long
   press (with TalkBack: a double tap and hold), and by a visible More actions button on the row.
3. **A double tap** does the item's main action. Which action that is, is the user's choice.
4. **The keyboard:** Enter does the main action, a key named in the help opens More actions.

The visible More actions button is hidden from TalkBack while TalkBack is on, so that each station is one swipe
and not two. Phase 1 checks this with Switch Access and Voice Access, and changes it if either cannot reach the
actions.

**The Actions category in the settings.** The owner asked that configurable actions have their own category.
It has three parts.

1. **Actions on items.** For each kind of item (Appendix B lists them):
   - which actions are in TalkBack's Actions list, and in which order (reordered with Pick up and Drop, like
     everything else);
   - which action a double tap does;
   - which action a long press does (More actions unless changed);
   - Restore the defaults for this kind of item.
2. **What happens by itself.** For each event, the things the app does, each one on or off:
   - *When a station's song changes:* speak artist and title; add the song to the history.
   - *When a song is identified:* speak the result; add it to the history; open its actions.
   - *When a station starts playing:* say the station's name.
   - *When a station is added to or deleted from favorites:* say so (on unless turned off); play a sound.
   - *When a station cannot be played:* say why; try the next address; go to the next station.
   - *When the sleep timer is about to end:* say how long is left, at the times the user picks.
   - *When a new episode arrives:* notify; download; add to the queue.
3. **Buttons and shortcuts.**
   - the buttons of the notification and the lock screen (for example Identify song, Add to favorites, Sleep
     timer, Speak artist and title, Previous station, Next station);
   - what a headset's double press and triple press do while a station plays (next and previous favorite) and
     while a podcast plays (skip forward and back);
   - the search places for a song (section 7.11), which the user can add to and reorder;
   - Quick Settings tiles and home screen shortcuts (Phase 10).

**Also configurable, in a part of its own, What each row reads:** for each kind of row, which facts are read
and in which order. For a station: name, what is playing, genre, country, bit rate, codec, directory. The name
is always first.

**Rules for actions.**

- An action's label is a short verb phrase and is unique among the actions of its item.
- An action that changes something is followed by one announcement that says what happened (Appendix A).
- An action that cannot be used now is not offered: "Add to favorites" on a station that is no favorite,
  "Delete from favorites" on one that is.
- The settings can be exported and imported with the backup.
- By default no item has more than eight actions in TalkBack's list; the rest are in More actions.

### 7.2 What the app says: the Announcer

Every sentence the app says by itself goes through one part, the Announcer. An announcement has a text and a
kind: an answer to something the user just did, or something that happened by itself.

**Where it goes.**

- **Through TalkBack**, while the app is on the screen and a screen reader is running: the text is put into
  one status line of the screen, which is a polite live region. TalkBack speaks it in the user's own voice,
  and a braille display shows it.
- **With the app's own voice**, Android's text to speech with the user's own engine and voice: while the phone
  is locked or another app is in front, or always if the user chooses so. While it speaks, the station is made
  quieter, paused or left alone, as the user chooses.
- **As a short message on the screen**, for everyone, for as long as Android recommends for the user
  (`getRecommendedTimeoutMillis`).
- **As a sound or a vibration**, if the user turns that on. Never as the only sign.

**The setting "Speak announcements with":** Automatic (TalkBack on the screen, the app's voice otherwise;
suggested), TalkBack only, the app's own voice always, or nothing spoken.

**Rules.**

- The exact sentences are in Appendix A. They are resources, so that they can be translated, with the
  station's or the song's name put in.
- "Say the last announcement again" is an action on the player and in More actions everywhere.
- The same announcement twice in a row must be spoken twice (adding a station, deleting it, adding it again).
- Nothing that changes often is a live region: not the time left, not buffering, not a progress bar.
- A song is spoken only when it really changed, is not empty and is not just the station's name, and not more
  often than the user's shortest gap (10 seconds unless changed). Nothing is spoken while a call is active.
- **Phase 1 decides how the TalkBack route is made, by trying it on a real phone:** a status line as a live
  region, a Material snackbar, and a pane title, each tried after a custom action, after a button press and
  while TalkBack is reading something else. What was heard is written into `STATUS.md`, and the one that was
  heard every time is used.

**Splitting artist and title.** A stream's title is one text. Plain code splits it at the first " - " into
artist and title. Where there is no such mark, the whole text is spoken. A station that writes the title first
gets the action "Swap artist and title for this station". Where a directory gives artist and title apart
(iHeartRadio, HLS), those are used.

### 7.3 Pick up, Drop before, Drop after

One part, used by every list the user orders: favorites, folders, the queue, playlists, the search places, and
the lists of actions in the settings.

**With TalkBack:**

1. On a station, the action **Pick up**. The app says "Picked up Station A." The first time it adds: "Swipe to
   another station, then choose Drop before or Drop after."
2. The user swipes to any other station. While something is picked up, every other row's first two actions are
   **Drop before** and **Drop after**, so that they are one swipe away in the Actions list. The picked-up row
   says "picked up" as its state, and its first action is **Cancel move**.
3. After the drop the app says "Station A moved before Station B. Position 3 of 12."
4. Going back, or leaving the screen, cancels the move and says "Move cancelled."

**Also:**

- **Move up, Move down, Move to top, Move to bottom** as actions, for a short move.
- **Drop into folder** on a folder's row; **Move to folder** as an action that lists the folders.
- A line at the top of the list says "Moving Station A" with a Cancel button, for people who see the screen
  and for Switch Access.
- With a keyboard: a key for Pick up, the arrow keys to move, Enter to drop, Escape to cancel.
- By touch without TalkBack: a long press and a drag on the row's handle.
- A list sorted by name or by last played cannot be reordered; there Pick up is not offered, and the Sort
  menu says how to get back to "My order".
- Rows keep stable keys, so that TalkBack's focus stays on the row the user is on after a move. Where the
  focus lands is checked on a phone in Phase 1 and written down.
- A list tells TalkBack its size and each row its position (collection semantics).

### 7.4 The sleep timer and its picker wheels

- The sleep timer opens as a sheet titled "Sleep timer", with two wheels, **Hours** (0 to 12) and **Minutes**
  (0 to 59), as iOS has them, then Start, and Cancel timer when one is running.
- **Each wheel is one item to TalkBack**, never sixty. TalkBack reads its name and value, "Minutes, 30
  minutes", and treats it as adjustable: a swipe up or down changes it by one and speaks only the new value.
- Each wheel also has the actions **Add 5**, **Subtract 5** and **Type the value**, which opens a number field.
- With a keyboard: Up and Down change it by one. With Switch Access: the same actions through its menu.
- The wheel is Material 3's `ScrollField` if, tried on a phone with TalkBack, it does all of the above. If it
  does not, the app has its own wheel with `progressBarRangeInfo`, `setProgress`, a `stateDescription` and the
  actions above. Its description says the range.
- **When the time is up:** stop, or fade out over a time the user picks and then stop. For a podcast also: at
  the end of this episode, at the end of this chapter.
- The time left is shown in the player and is not a live region. "Say the time left" is an action. The app
  says the time left at the moments the user picked ("5 minutes left"), and the notification has "Add 5
  minutes".
- The timer runs inside the player's service, so that it ends on time while the screen is off.
- The last times used are offered as buttons above the wheels, if the user turns that on.

### 7.5 Directories and search

- **One shape for every directory:** browse its categories, search it, turn a station into the address that
  plays, and, where it can, say what is playing now. Radio Browser, TuneIn, iHeartRadio and "By address" are
  four of these. Each can be turned off in the settings, and each can be left out of a build (D2).
- **Search:** one search field. The results are grouped under a heading for each directory, so that TalkBack's
  heading navigation jumps from one directory to the next; the order of the directories is the user's. When
  the results arrive, the app says how many were found, once. Filters: country, language, genre, bit rate.
- **A favorite keeps its own copy** of the station's name, addresses, directory and identifier, so that it
  still plays when its directory is turned off. "Refresh from the directory" is an action.
- **Radio Browser:** a server chosen as its documentation asks, the app's name and version as User-Agent, a
  play reported with each start (the help says so; the user can turn it off), "Vote for this station" as an
  action, broken stations hidden unless asked for.
- **TuneIn and iHeartRadio:** as D2 decides. A station that the service does not give to other apps, or does
  not play in the user's country, is said in words, never as a silent failure. Their names are used only to
  say where a station is from, never in the app's name, icon or store listing.
- **By address:** a stream's address, or a `.pls` or `.m3u` playlist file, typed or shared to the app.

### 7.6 Playing

- Media3's player in a `MediaLibraryService`, started while the app is visible or by the user's own action, as
  Android 17 asks.
- The notification and the lock screen show the station, artist and title, and the buttons the user chose.
- Audio focus, a call, headphones pulled out, Bluetooth: handled as Android's guidance says.
- A stream that drops is tried again a few times; "Reconnecting" is said once, not at every try. A station
  that cannot be played is said with the reason in plain words.
- **Previous station** and **Next station** go through the favorites in the user's order.
- What is playing comes from the stream itself first, then from the directory where it has that (asked gently,
  and only while that station plays). Where neither says it: "This station does not say what is playing. You
  can use Identify song."
- TalkBack's own gesture for play and pause works because the app has a proper media session; Phase 2 checks it.

### 7.7 Identify song

- **From the station's own sound.** While a station plays, the player's sound is copied aside, turned into
  16-bit mono at a rate ShazamKit takes, and given to ShazamKit until it answers or about 20 seconds pass. No
  microphone, so it works with headphones and in a noisy room.
- **Identify what is playing around me** uses the microphone. Permission is asked only when the user chooses
  this action, and the help says that this is the only use of the microphone.
- When it starts, a short sound and "Listening." When it ends, the result is spoken: "Shazam found Title by
  Artist." or "Shazam found no match." (the automatic action is on unless turned off).
- The result opens as a small sheet with the song's actions, and goes into the history if that is on.
- Behind one shape, so that another service (AudD, ACRCloud) can take ShazamKit's place if D3 is no.
- The Shazam and Apple Music names, links and badges are used only as Apple's guidelines say; Phase 6 reads
  them first.

### 7.8 Song history

- An entry: title, artist, when, on which station, where it came from (Shazam, or the station's own words),
  and its links.
- A list by day, with a heading for each day, and a search field.
- "Keep songs the station announces": always, only when I ask (the action "Add this song to the history"), or
  never.
- The same song again on the same station within a few minutes is one entry.
- Delete one entry (with Undo); delete all (asked first); export as a text or CSV file; a limit the user sets.

### 7.9 Add to Apple Music

- **Without an account in the app:** the song's Apple Music link is opened, in the Apple Music app where it is
  installed, else in the browser, and the user adds it there. The app says "Opened in Apple Music."
- **With D3:** the user signs in once through MusicKit. Then "Add to Apple Music" finds the song by the ID or
  the ISRC that Shazam gave, adds it to the library, and says "Title added to your Apple Music library."; and
  "Add to an Apple Music playlist" lists the user's playlists.
- A song from a station's own words has no ID: it is searched by artist and title, and where the match is not
  certain the user chooses among what was found.
- The user's token is kept with Android's keystore, and "Sign out of Apple Music" removes it.

### 7.10 Add to Spotify

- **Without an account in the app:** the song is opened in the Spotify app (by its link where one is known,
  else as a search for artist and title), and the user adds it there. The app says "Opened in Spotify."
- **The one-step add,** only as D5 decides: sign-in with PKCE, a search by ISRC, then the save to the library
  or to a playlist, and "Title added to your Spotify library."
- Where Spotify is not installed, the web page opens in the browser.

### 7.11 Search the web

- **Search the web** hands "Artist Title" to the user's own search app or browser, where YouTube and other
  results can be opened.
- **Search places** are a list the user can change. Each is a name and an address with the artist and title
  put in. To begin with: the web, YouTube, YouTube Music, lyrics. The user can add, rename, delete and reorder
  them, and each is an action on a song.
- A link opens in the app made for it where there is one, else in the user's own browser, where their screen
  reader is set up as they like it. A setting can keep links inside the app instead.
- **Copy artist and title** and **Share** are always there.

### 7.12 Podcasts

- **Find:** Apple's podcast search; Podcast Index (D11); a feed's address; an OPML file.
- **Library:** subscriptions in the user's order or by name, in folders if wanted. Subscribing and
  unsubscribing are said aloud, as for stations.
- **Episodes:** newest or oldest first for each podcast; filters (not played, downloaded); what each row reads
  is the user's choice.
- **Play:** resume where it stopped; speed from 0.5 to 3 times, with the time left worked out for that speed;
  skip back and forward by times the user sets; skip silence; a queue with Play next and Add to queue; go on
  to the next episode or not.
- **Chapters:** listed, with Next chapter and Previous chapter as actions; the sleep timer can end with one.
- **Show notes** as real text with real headings and links that TalkBack can reach one by one.
- **Transcripts,** where the feed gives one, are read in the app.
- **Downloads:** one episode, all of a podcast, automatically for chosen podcasts; a limit on how many are
  kept; over Wi-Fi only unless changed.
- **New episodes:** feeds refreshed in the background; a notification if wanted.
- **Later, not in the first release:** gPodder sync, statistics, playlists made by rules.

### 7.13 The screens

Five places at the bottom of the screen: **Favorites, Browse, Podcasts, History, Settings.** Above them a small
player, one item to TalkBack: "Now playing: Station, Artist, Title", with the player's actions.

Settings, in this order: Actions; Announcements; What each row reads; Directories; Playing; Sleep timer;
Podcasts; Song services (Shazam, Apple Music, Spotify, search places); Appearance; Backup and restore; Help;
About and privacy.

Each screen is written out against Appendix C in the phase that builds it, before it is built.

## 8. How the code is laid out

To be confirmed in Phase 1 against what the libraries are on that day.

- **Kotlin, Jetpack Compose, Material 3, one activity.** Media3 for playing, sessions and downloads. Room for
  what is kept (stations, folders, songs, podcasts, episodes, the action settings). DataStore for simple
  settings. WorkManager for feeds. OkHttp and kotlinx.serialization for the directories.
- **Parts:**
  - `access`: the Announcer, the action registry, the reorderable list, the wheel picker, the row that reads
    what the user chose. Everything else uses these and never makes its own.
  - `player`: the service, the notification, metadata, the sleep timer.
  - `directories`: the shape of a directory, and Radio Browser, TuneIn, iHeartRadio and By address.
  - `songs`: identifying, the history, Apple Music, Spotify, the search places.
  - `podcasts`: feeds, the library, downloads, the queue.
  - `settings` and `app`.
- **The action registry.** Each action is declared once: its identifier, its label, the kinds of item it
  belongs to, when it is offered, what it does, the announcement that follows, and whether Undo is offered.
  Every place where actions appear is made from the registry and the user's settings (rule 3).
- **Plain logic is kept apart from Android** wherever possible (splitting a stream's title, the order after a
  drop, which route an announcement takes, which actions an item has), so that it is tested with plain tests.
- **Builds:** from the command line. Versions are pinned. Proprietary parts (ShazamKit, MusicKit) and the
  directories of D2 can each be left out of a build.

## 9. Phases and sessions

### Phase 0: decisions, terms, accounts, tools. No code.

- [ ] **0.1** The owner answers D1 to D14. Each answer goes into `STATUS.md` in his words with the date.
- [ ] **0.2** Every item of section 11 is read again or given a phase that tests it on a phone. The terms of
  TuneIn, iHeartRadio, Apple (ShazamKit, MusicKit), Spotify, Podcast Index and Radio Browser are read in full,
  and what each allows is written into `STATUS.md` in plain words.
- [ ] **0.3** Letters to TuneIn and iHeartMedia asking for permission are drafted. The owner sends them himself.
- [ ] **0.4** With the owner's yes: the Java development kit and Android's command-line tools are installed;
  the phone is connected with USB debugging; `adb devices` lists it; its Android and TalkBack versions are
  written down.
- *Done when:* every decision has an answer, the letters are with the owner, and a phone answers to `adb`.

### Phase 1: the skeleton and the four building blocks

Read first: the accessibility pages of section 6, the TalkBack help pages, the Compose semantics reference.

- [ ] **1.1** The project: the parts of section 8, pinned versions, lint with accessibility findings as
  errors, a build on GitHub that produces an app file, `docs/TESTPLAN.md` begun, `.gitignore` for every secret.
- [ ] **1.2** The Announcer, with a test screen that says a sentence by each route. Tried on the phone:
  after a custom action, after a button, twice in a row, with the screen locked. The route that was heard every
  time is chosen and written down (section 7.2).
- [ ] **1.3** The action registry and a row with custom actions, More actions and a main action, on a test
  list. Tried with TalkBack, Switch Access, Voice Access and a keyboard.
- [ ] **1.4** The reorderable list: Pick up, Drop before, Drop after, Cancel move, Move up and down. Where
  TalkBack's focus lands after a drop is written down.
- [ ] **1.5** The wheel picker: `ScrollField` tried against section 7.4; the app's own wheel if it fails.
- [ ] **1.6** A way for Claude to read what TalkBack said (TalkBack's developer setting and `adb logcat`), so
  that a session can check an announcement without the owner listening each time. If it does not work, that is
  written down and the owner's ears stay the only check.
- *Done when:* the owner has tried the test app with TalkBack and says each of the four blocks does what
  sections 7.1 to 7.4 say, and what he found is fixed.

### Phase 2: playing stations, and favorites

Read first: Media3's pages on background playback, sessions and metadata; Android 17's background audio page.

- [ ] **2.1** The player's service, the notification, audio focus, reconnecting, errors said in words.
- [ ] **2.2** Favorites: add by address, delete, rename, folders; "Station X added to favorites." and "Station
  X deleted from favorites." with Undo.
- [ ] **2.3** The player screen and the small player; artist and title from ICY and from HLS; the action
  "Speak artist and title" and the automatic one; Swap artist and title.
- [ ] **2.4** Favorites reordered with Pick up and Drop; Previous station and Next station.
- *Done when:* the owner adds, plays, reorders and deletes stations with TalkBack only, hears every sentence of
  Appendix A that belongs to this phase, and hears artist and title with the phone locked.

### Phase 3: Radio Browser and search

- [ ] **3.1** Radio Browser as the first directory: servers, search, filters, top lists, play reports, votes.
- [ ] **3.2** The Browse screen and the search screen with headings and result counts; add to favorites from a
  result.
- *Done when:* the owner finds a station by name and by country, plays it and adds it, with TalkBack only.

### Phase 4: the Actions category

- [ ] **4.1** Actions on items: lists, order, main action, defaults, for every kind of item that exists so far.
- [ ] **4.2** What happens by itself: every event that exists so far.
- [ ] **4.3** Buttons and shortcuts: the notification's buttons, the headset's presses.
- [ ] **4.4** What each row reads.
- *Done when:* the owner changes the actions of a station row, hears the new order in TalkBack's Actions list,
  and restores the defaults.

### Phase 5: the sleep timer

- [ ] **5.1** The timer in the player's service: stop, fade, the time left, Add 5 minutes.
- [ ] **5.2** The sheet with its two wheels; the announcements of the time left.
- *Done when:* the owner sets 1 hour 30 minutes with swipes up and down on the two wheels, hears each value,
  and the station stops on time with the screen off.

### Phase 6: Identify song, and the song history

Read first: ShazamKit's Android pages, Apple's agreement section 3.3.6, Apple's identity guidelines. Needs D3
and D4.

- [ ] **6.1** The player's sound copied aside and turned into what ShazamKit takes; a match from a playing
  station, with no microphone.
- [ ] **6.2** The result spoken and shown with its actions; "Identify what is playing around me".
- [ ] **6.3** The song history: entries from Shazam and from stations, the list by day, search, delete, export.
- *Done when:* the owner identifies a song on a playing station with headphones on, hears the result, and
  finds it in the history.

### Phase 7: Add to Apple Music, Add to Spotify, Search the web

Read first: Apple Music's API pages; Spotify's Web API, tiers and policy; Android's package visibility page.
Needs D3 and D5.

- [ ] **7.1** Search the web and the search places, with the user's own places.
- [ ] **7.2** Add to Apple Music: the link, then the signed-in add if D3 is yes.
- [ ] **7.3** Add to Spotify: the link, then the one-step add if D5 says so.
- *Done when:* from a song in the history the owner opens a web search and reaches a YouTube result in his
  browser, and adds the song to Apple Music and to Spotify by the ways that were decided.

### Phase 8: TuneIn and iHeartRadio

Needs D2, and the services' answers to the letters of 0.3.

- [ ] **8.1** TuneIn as a directory: browse, search, the address that plays, the current show.
- [ ] **8.2** iHeartRadio as a directory: stations, search, artist and title now playing.
- [ ] **8.3** One search over every directory; each directory switched on or off; the build without them.
- *Done when:* the owner searches all three directories at once and plays a station from each, or, where D2
  left one out, the app says in words that it is not part of this build.

### Phase 9: podcasts

- [ ] **9.1** Search, subscribe, the library, episode lists, playing with resume and speed.
- [ ] **9.2** Downloads, the queue, new episodes in the background, notifications.
- [ ] **9.3** Chapters, show notes, transcripts, OPML, settings for each podcast, the sleep timer's podcast
  endings.
- *Done when:* the owner imports an OPML file, plays an episode at his speed, downloads one, reorders the
  queue with Pick up and Drop, and reads show notes link by link.

### Phase 10: around the app

- [ ] **10.1** Android Auto and voice requests ("play Station X").
- [ ] **10.2** Quick Settings tiles and home screen shortcuts (Identify song, Sleep timer, the last station).
- [ ] **10.3** Backup and restore of everything the user made.
- [ ] **10.4** The help, written as a user guide: what each part does, how to ask for it, what it says.
- *Done when:* a backup made on the phone restores everything after the app's data was cleared.

### Phase 11: the audit and the release

- [ ] **11.1** Every screen against Appendix C, by TalkBack, Switch Access, Voice Access, a keyboard, a braille
  display if one is at hand, the largest font, dark and high contrast, animations off.
- [ ] **11.2** Accessibility Scanner on every screen; the Google Play pre-launch report; battery and data use.
- [ ] **11.3** The privacy text and Google Play's data safety form, from what the app really sends.
- [ ] **11.4** The release, as D7 decided.
- *Done when:* the owner has walked through `docs/TESTPLAN.md` on his phone, and what is not done is written
  in the release notes.

## 10. Testing

- **Plain tests** for plain logic: the split of artist and title, the order after every kind of drop, the
  route of an announcement, the actions of an item under each setting, the sleep timer's arithmetic.
- **Compose tests with accessibility checks on** for every screen, and tests that ask the semantics: every row
  has its actions, no two rows of a list have the same label, every screen has a title and its headings, each
  wheel is one adjustable item.
- **The directories are tested against saved answers,** never against the live services, except in a script
  run by hand.
- **`docs/TESTPLAN.md`:** numbered checks for the owner, each saying what to do and what should be heard. He
  says what he heard. A check is ticked only by a real run on a real phone with TalkBack.
- **No test opens the microphone, signs in to an account or adds to anyone's library.** Those are tried by
  hand, with the owner's yes at that moment.
- A fault the owner finds becomes a test that fails on the old code, before it is fixed.

## 11. What is not verified, and the risks

Not verified on 2026-12-21. Phase 0 reads each again, or names the phase that tries it on a phone.

- Whether TalkBack speaks a live region reliably right after a custom action, and what it does with the same
  text twice (Phase 1.2).
- Whether a live region is spoken while the app is in the background or the screen is off. The plan assumes it
  is not, and uses the app's own voice there (Phase 1.2).
- How `ScrollField` behaves with TalkBack, Switch Access and a keyboard (Phase 1.5).
- Where TalkBack's focus lands after a row is moved or deleted in a Compose list (Phase 1.4).
- Whether TalkBack says that an item has actions, and in which words.
- Whether TalkBack reads the names of the notification's own buttons.
- Whether the Apple Music app must be installed for MusicKit's sign-in.
- Whether a lasting history of Shazam results is allowed (D4), and ShazamKit's limits on use.
- Whether `https://open.spotify.com/search/...`, YouTube's and YouTube Music's search addresses open their
  apps. They are not documented by their owners (Phase 7).
- Whether iHeartRadio's streams are blocked outside the United States.
- Whether HLS streams ever carry ICY metadata in Media3.
- Whether the old Android versions of D8 can run the current TalkBack.
- Android's limits on how long a download service may run; read before Phase 9.2.

Risks.

- **TuneIn and iHeartRadio may say no, or may block the app.** The directories can be switched off and left
  out, and favorites keep their own copy of a station.
- **Google Play may remove an app that uses a service against its terms.** D2.
- **Apple may change or withdraw ShazamKit for Android.** Identifying sits behind one shape, so that another
  service can take its place.
- **Spotify's rules for developers change often** (twice in 2026). The link always works; the one-step add is
  extra.
- **A token inside an app can be taken out of it.** D13.
- **One person's phone is one phone.** What works with one TalkBack version may not with another; the release
  notes say what was tried.

## 12. Not in this plan

- Recording a station.
- Playing the sound of YouTube videos. It is against YouTube's terms and will not be built.
- Skipping advertising, and anything that needs a model of artificial intelligence.
- An iPhone, Windows, watch or television version. Tablets and foldables get a layout that works, not one of
  their own, in the first release.
- An account of the app's own, and any server of the app's own beyond what D13 may need.

## Appendix A: what the app says

The station's, song's or podcast's name stands where X, Title and Artist are. Each sentence is a resource.

Favorites and moving:

- "Station X added to favorites."
- "Station X deleted from favorites."
- "Picked up X." The first time: "Picked up X. Swipe to another station, then choose Drop before or Drop after."
- "X moved before Y. Position 3 of 12." and "X moved after Y. Position 4 of 12."
- "X moved to the top." and "X moved to the bottom."
- "X moved to folder Y."
- "Move cancelled."
- "Undone." after Undo, followed by what is back: "Station X is in favorites again."

Playing:

- "Playing X." (when a station starts, if that automatic action is on)
- "Artist, Title." or "Title by Artist." or "X: Artist, Title." (the user chooses the form)
- "This station does not say what is playing. You can use Identify song."
- "Reconnecting." and "X cannot be played: " followed by the reason in plain words.

Identify song:

- "Listening."
- "Shazam found Title by Artist."
- "Shazam found no match."
- "Title by Artist added to the song history."

Songs:

- "Opened in Apple Music." and "Title added to your Apple Music library."
- "Opened in Spotify." and "Title added to your Spotify library."
- "Copied: Artist, Title."
- "Song deleted from the history."

Sleep timer:

- "Sleep timer set for 1 hour 30 minutes."
- "5 minutes left." and "Sleep timer ended."
- "Sleep timer cancelled."

Search and podcasts:

- "12 stations found." and "No stations found."
- "Podcast X added to subscriptions." and "Podcast X deleted from subscriptions."
- "Episode added to the queue." and "Episode downloaded."

## Appendix B: the actions, place by place

The first actions of each list are the suggested ones for TalkBack's Actions list; the rest are in More actions
until the user moves them. "More actions" is always last and is not repeated here.

**A station in Favorites:** Play; Delete from favorites; Pick up; Move up; Move down; Speak artist and title
(while it plays); Start the sleep timer; Station details. Then: Move to top; Move to bottom; Move to folder;
Rename; Change the address; Refresh from the directory; Open the station's website; Share; Copy the address;
Vote for this station (Radio Browser); Swap artist and title for this station; Add to the home screen.
While something is picked up, first: Drop before; Drop after (on the picked-up row: Cancel move).

**A station in a directory or in search results:** Play; Add to favorites, or Delete from favorites; Station
details. Then: Open the station's website; Share; Copy the address; Vote for this station.

**A folder:** Open; Pick up; Rename; Drop into folder (while something is picked up); Delete folder.

**The player and the small player:** Pause, or Play; Identify song; Speak artist and title; Add to favorites,
or Delete from favorites; Next station; Previous station; Sleep timer. Then: Add this song to the history; Add
to Apple Music; Add to Spotify; Search the web; Copy artist and title; Share this song; Say the time left; Say
the last announcement again; Audio output; Stop. For a podcast also: Skip forward; Skip back; Speed; Next
chapter; Previous chapter; Show notes; Mark as played.

**A song in the history, and an identified song:** Add to Apple Music; Add to Spotify; Search the web; Search
YouTube; Copy artist and title; Delete from the history. Then: every other search place; Open in Shazam; Share;
Play the station it was heard on; Song details.

**A podcast in the library:** Open; Play the newest episode; Pick up; Unsubscribe; Podcast settings. Then:
Refresh; Mark all as played; Download all; Move to folder; Share.

**A podcast in search results:** Open; Subscribe, or Unsubscribe; Share.

**An episode:** Play; Play next; Add to queue; Download, or Delete the download; Mark as played, or Mark as not
played; Show notes. Then: Chapters; Transcript; Share; Episode details.

**An entry of the queue:** Play; Pick up; Remove from the queue; Move to top; Move to bottom. While something
is picked up, first: Drop before; Drop after.

**A row in the settings' own lists** (actions, search places, directories): Pick up; Move up; Move down;
Remove from this list, or Add to this list. While something is picked up, first: Drop before; Drop after.

## Appendix C: the accessibility checklist for every screen

A screen is done when every line holds, tried by tests and with TalkBack on a phone.

1. The screen has a title of its own, and TalkBack says it when the screen opens.
2. Each section has a real heading.
3. Every control has a label that says what it is for, without the kind of control, and a role.
4. No two rows of a list have the same label.
5. A row is one item to TalkBack. Its actions are custom actions. Its child buttons are not separate stops.
6. A double tap does the row's main action, and TalkBack says what a double tap does.
7. On, off, selected, picked up, playing, downloaded: each state is said in words.
8. A list tells its size and each row its position.
9. Every touch target is at least 48 by 48 dp.
10. Text and its background have a contrast of at least 4.5 to 1 (3 to 1 for large text), in light, dark and
    high contrast.
11. Nothing is told only by colour, a picture, a sound or its place.
12. The reading order is the order of meaning.
13. After an action the focus is where the user expects: after a row is deleted, on the next row; after a
    sheet closes, on the control that opened it.
14. What happened is said once, through the Announcer.
15. Nothing that changes often is a live region.
16. A short message stays as long as Android recommends for this user, and nothing important is only in it.
17. Text is in scalable units, and the screen works at the largest font and display size without cut-off text.
18. The screen works upright and on its side.
19. Animations stop when the user turned animations off.
20. Everything can be reached and worked with a keyboard, and the focus can be seen.
21. Everything can be reached with Switch Access; nothing depends on timing or on a held or drawn gesture.
22. What Voice Access shows as a name is the visible text.
23. Loading, empty and error states are text that can be reached and that say what to do.
24. An error says what is wrong and what to do, in words.
25. Compose's accessibility checks and Accessibility Scanner find nothing on the screen.
