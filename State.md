# State: pttv

Branch `pttv/v2.0`, created on 18 November 2026 from `pttv/v1.5` (it was called `pttv/v1.6` until the owner made this release 2.0 everywhere). GitHub Pages serves `https://pttv.abdeen.uk/` from this branch from 18 November 2026; before that it served `pttv/v1.5`, whose last Pages build (August 2026) had failed.

Files (since 31 December 2026): `index.html` is the TV (Emerald look) and `iaiom-emerald.html` the website widget (Emerald). Older entries below also mention `index-classic.html`, `index-emerald.html`, `index-emerald-v3.html` and `iaiom.html`, which were removed that day. Each file carries `<meta name="version" content="2.0">`. `.nojekyll` makes Pages serve the files as they are.

## Done on this branch

### `index.html` and `index-emerald.html` (TV display)

* **Special prayers** from the new `prayerTimes/specialPrayers` document appear in the Special Prayers list ("Today 13:30", "Tomorrow 02:00", or a date), count down as the next event on their date, and get the event screen at their time. They update live (Firestore listener) when the admin adds or deletes one. If the document is missing or unreadable, the page behaves exactly like the old one.
* **Layout**: daily prayers never shrink. If special prayers do not all fit, the admin-added ones furthest in the future are left off the TV (the app and website still list them). Long names shrink and are limited to two lines.
* **Reliability**: no more hourly full-page reload. Data refreshes every 30 minutes and just after midnight; if a refresh fails, the screen keeps what it shows. Today's last good data is saved in the browser, so a start-up without network shows it with a small "Offline" marker. One reload a day at 03:00, only when online.
* **Bug fixes**:
  * The highlighted next prayer is re-checked every minute (it used to stay stale until the hourly reload).
  * The event badge says PRAYER TIME at the start time and ADHAN between adhan and iqama (it said NOW PRAYING for everything).
  * English text no longer uses the Arabic font: the old selector `*[class*="ar"]` matched any class containing "ar" (card, large, bar). Arabic uses Arabic Typesetting where installed, otherwise Noto Naskh Arabic from Google Fonts.
* **Security**: every Firestore value is HTML-escaped before display.
* **Gentle animations**: cards fade up on first load, the next prayer's border breathes slowly, the countdown takes a warm tint in its last five minutes, the normal and event screens crossfade, and a newly added special prayer fades in. All are switched off when the device asks for reduced motion.
* **Tomorrow's times**: once the day's last event has passed (normally Isha's iqama), the list switches to tomorrow's times under the amber title "Tomorrow · Thu 19 Nov", and the countdown runs to tomorrow's first event. Just after midnight it goes back to "Daily Prayers". If tomorrow's times cannot be loaded, the page behaves as before.

### `iaiom.html` and `iaiom-emerald.html` (website widget)

* Special prayers shown under Special Prayers while visible.
* The next prayer is highlighted, with the same slow breathing border.
* Refreshes every 30 minutes and just after midnight, so a page left open stays correct.
* HTML escaping, the same gentle entrance animation, and the reduced-motion switch.
* **Today | Tomorrow switch** beside the Daily Prayers title. Tomorrow shows the next day's times under "Tomorrow · Thu 19 Nov", without the next prayer highlight. The page returns to Today just after midnight. The switch stays hidden if tomorrow's times cannot be loaded.

### Emerald look (owner decision, 18 November 2026)

* Published as separate files so the Classic pages stay as they are. Same data, same behaviour; only the look changes.
* TV: deep teal background, one row per prayer with Begins, Adhan and Iqama labelled once, and the next event inside a ring that fills from the previous event to the next. On short screens (under 820 pixels high) the ring is smaller and the settings strip is hidden.
* Website: teal header with a small ring showing the next prayer and the time left, then one row per prayer.

All pages: `?emulator` on localhost uses the local Firebase emulators and shows an "EMULATOR" badge.

## Tested (18 November 2026)

* End to end in headless Edge against the local emulators: special prayers appear, update live, hide when they should, injected markup is shown as text, fonts and highlight are correct, no script errors.
* Against live data (read only): both v2 pages load with no errors and show the same special prayers as the live pages, because no admin-created ones exist yet.
* Screenshots checked at 1920 by 1080 and 1366 by 768.
* Emerald pages (live data, read only): no script errors; the ring matches the time between events (13:30 is 19.5% of the way from Dhuhr's iqama at 13:25 to Asr at 13:51); nothing overflows at 1920 by 1080 or 1366 by 768; the widget works at phone width.
* Tomorrow, with the page clock moved (emulator and live data): at 15:00 the TV shows today; at 21:00 it shows "Tomorrow · Thu 19 Nov" with Thursday's times (Fajr 05:44, Maghrib 16:14) and counts down to Fajr. The widget's switch shows Thursday's times and switches back to exactly the same Today list. No script errors.

## Published (18 November 2026)

* GitHub Pages now serves this branch. The TV keeps opening `https://pttv.abdeen.uk/` (Classic); to use Emerald on the TV, open `https://pttv.abdeen.uk/index-emerald.html` instead.
* Website: the site's admin copies `iaiom.html` (Classic) or `iaiom-emerald.html` (Emerald) into the site.
* To go back: in the repository's Pages settings, choose the branch `pttv/v1.5` again.

## Open

* The website widget's Hijri date comes from Aladhan, while the TV computes it in the browser (improvement plan C4).
* Related branches: app `iom/release/v2.0`, backend `iombe/v2.0`, Wear OS watch `v2.0`.

## 19 November 2026: QR fix and event preview (branch `pttv/v2.0-qr-fix`, merged into `pttv/v2.0` with the owner's approval)

* `index-emerald.html` (live): the "Download our app" QR codes size by height as well as width and have a white quiet zone; if the right panel still runs past the bottom, `fitRightPanel()` shrinks the ring by exactly the missing height. Unchanged at 1080p and 4K. Only windows wider than about 3:1 still clip. The Classic `index.html` has the same problem on short screens; the owner chose not to fix it for now.
* `index-emerald-v3.html` (review copy): the same fix plus an event screen preview. Open it with `?preview=event` to see the event screen now, stepping through today's real events every 15 seconds (`&type=APT`, `MAT`, `MIT` and so on for one kind). An orange "PREVIEW" tag shows. The normal address is unaffected.

## 19 November 2026: event screen progress bar (branch `pttv/v2.0-event-bar`, review copy only)

* `index-emerald-v3.html`: under the "Next event" countdown on the event screen, a bar fills from the previous event to the next one, the linear twin of the main screen's ring (both use the same progress value). It turns warm (`#FFE08A`) in the last five minutes, like the countdown; no transition with reduced motion.
* Screens under 820px tall: the event screen's text now sizes by height too, so the "Next event" card and the bar stay on screen (before this, 1366x768, 1280x720 and 1536x730 cut off the bottom and the title touched the clock box). Taller screens are unchanged.
* Checked in Edge with live data and `?preview=event`: bar equals the ring (89.71%), warm at 12:02 before Dhuhr 12:05 (clock shifted in the test), fits at ten sizes from 1024x768 to 3840x2160, no page errors.
* Not yet in the live `index-emerald.html`; the Classic `index.html` is not changed.

## 19 November 2026: bigger event bar (branch `pttv/v2.0-event-bar-big`, review copy only)

* Owner asked for a more visible bar: it moved out of the "Next event" card to a full-width 3D bar (`#eventBar`) between the event time and the bottom cards. Emerald normally, amber (`warn`) under 3 minutes, red (`urgent`, gently glowing) under 1 minute. The countdown text still turns gold at 5 minutes, as before.
* The event text sizes now follow the height as well as the width on every screen (they were only in the short-screen rule), so the bar fits; at 1080p the text sizes are unchanged.
* Checked in Edge: the bar equals the ring; amber at 2 min 25 s and red at 25 s before Dhuhr (clock shifted in the test); fits at twelve sizes from 1024x768 to 3840x2160, including 1851x1046; no page errors.

## 19 November 2026: amber and red everywhere on the Emerald pages (branch `pttv/v2.0-ring-colours`, published with the owner's approval)

* Same rule as the event bar: amber under 3 minutes, red under 1 minute before the next event.
* `index-emerald.html` (live) is now identical to `index-emerald-v3.html`: QR fix, big 3D event bar, ring colours and the `?preview=event` switch.
* `iaiom-emerald.html` (website widget): the small ring turns amber and red too (it now refreshes every 5 seconds so the colours change on time). The masjid website only changes when its admin copies the file in.
* `index.html` and `iaiom.html` (Classic) are untouched, by the owner's instruction.


## 25 November 2026: Emerald becomes the main TV page (branch `pttv/v2.0-emerald-live`, merged into `pttv/v2.0` with the owner's approval)

* `index.html` is now the Emerald TV (a copy of `index-emerald.html`, only the title differs), so the masjid TV, which opens `https://pttv.abdeen.uk/`, switches to Emerald without anyone touching it.
* The old Classic TV is kept as `index-classic.html`. `index-emerald.html` stays as it is, so links to it keep working.
* Both pages use the same saved data (`pt_tv_cache_v2`), so the offline start-up keeps working across the switch.
* When the TV changes: the page reloads itself once a day at 03:00 (only when online). GitHub Pages caches for 10 minutes, so the TV picks up Emerald at the next 03:00 reload, or straight away if it is restarted or refreshed.
* To go back: copy `index-classic.html` over `index.html`, or choose the branch `pttv/v1.5` in the Pages settings.

## 30 December 2026: fullscreen button (branch `pttv/v2.0-fullscreen-button`, published with the owner's approval)

* `index.html`, `index-emerald.html` and `index-classic.html`: a "Full screen" button at the top centre, on the normal and event screens. It is hidden in fullscreen (by the button, F11 or kiosk mode) and on devices that do not support fullscreen.
* Checked in Edge with live data: hides and returns correctly with the button and with browser fullscreen; covers no text from 1024x700 to 3840x2000 (event screen checked on Emerald only); no page errors.
* Known limit: the daily 03:00 reload ends fullscreen started with the button (browsers do not let a page restore it without a click). Browser fullscreen survived a reload, so the masjid TV should use F11 or kiosk mode.
* The TV picks it up at its next 03:00 reload, or straight away if it is refreshed.

## 31 December 2026: limit on the adhan event screen (branch `pttv/v2.0-event-limit`, published with the owner's approval)

* `index.html` (reviewed first as `index-v3.html`): when a daily prayer's adhan to iqama gap is longer than 20 minutes, the event screen shows for 15 minutes after the adhan, then the normal screen counts down to the iqama. Gaps up to 20 minutes are unchanged, so the normal screen never appears for only a minute or two.
* Jumu'ah and Jumu'ah 2 are exempt: their event screen still stays up from the adhan until the iqama.
* Checked by running the page's own event code minute by minute with gaps of 10, 15, 17, 20, 21 and 45 minutes, and a Friday; also in Edge with live data and a shifted clock (Dhuhr adhan 12:23, iqama 13:25: event screen until 12:38, normal screen until 13:25, then the iqama screen for 5 minutes), with no page errors.
* The owner now cares only about `index.html`, and wants `iaiom.html` kept for future work. With the owner's approval, `index-classic.html`, `index-emerald.html`, `index-emerald-v3.html` and `iaiom-emerald.html` were deleted.
* To get an old page back: `git checkout 37afba8 -- index-classic.html` (or another of the four). To undo the limit, take `index.html` from the same commit.

## 31 December 2026: Emerald widget restored (branch `pttv/v2.0-restore-emerald-widget`, published with the owner's approval)

* The owner's screenshot of the masjid website shows it uses the Emerald widget, so `iaiom-emerald.html` was restored unchanged from commit `37afba8` and the Classic `iaiom.html` was deleted instead. This corrects the entry above.
* To get the Classic widget back: `git checkout 37afba8 -- iaiom.html`.

## 31 December 2026: adhan event screen limit is now 5 minutes (branch `pttv/v2.0-event-limit-5`, published with the owner's approval)

* `index.html`: the limit went from 15 to 5 minutes, and gaps of up to 10 minutes (was 20) are still shown whole. Jumu'ah and Jumu'ah 2 stay exempt. This replaces the numbers in the entry above.
* Checked in Edge with live data and a shifted clock: Dhuhr, Isha and Fajr today, and both Jumu'ah prayers with the clock on Friday 1 January; no page errors.
* Known: when the start time and the adhan are the same minute, the "Start Time" screen wins. Its 5 minutes now cover the whole limit, so after a long gap (Dhuhr today) the "Adhan" title is not shown. Not changed; offered to the owner.
