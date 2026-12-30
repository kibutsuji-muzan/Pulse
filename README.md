<p align="center">
  <img src="assets/banner.png" alt="Pulse 20.10 — The camera-locked Dynamic Island for Android" width="100%" />
</p>

<h1 align="center">Pulse 20.10 · Nothing OS edition</h1>

<p align="center">
  Android 11+ · <code>in.ank3r.pulse</code> · build 2010 · 100% offline · Independent test build
</p>

<p align="center">
  <a href="assets/pulse-launch.mp4">
    <img src="assets/pulse-preview.gif" alt="Pulse 20.10 launch video preview" width="88%" />
  </a>
</p>

<p align="center">
  <sub>Click the preview above to watch the full 1080p launch video with audio (<a href="assets/pulse-launch.mp4"><code>pulse-launch.mp4</code></a> · 20s · 3.4 MB)</sub>
</p>

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/onboarding.png" alt="Onboarding — Lives on your cutout" width="220" /><br /><sub><strong>Cutout hero</strong></sub></td>
    <td align="center"><img src="assets/screenshots/home.png" alt="Home screen" width="220" /><br /><sub><strong>Home &amp; Pip</strong></sub></td>
    <td align="center"><img src="assets/screenshots/music.png" alt="Music card" width="220" /><br /><sub><strong>Music &amp; seek</strong></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/transfer.png" alt="Transfer card" width="220" /><br /><sub><strong>Segmented transfers</strong></sub></td>
    <td align="center"><img src="assets/screenshots/glyph.png" alt="Glyph patterns" width="220" /><br /><sub><strong>Glyph patterns</strong></sub></td>
    <td align="center"><img src="assets/screenshots/tools.png" alt="Tools sheet" width="220" /><br /><sub><strong>Tools &amp; Pocket</strong></sub></td>
  </tr>
</table>

---

## Compact controls in 20.10

Use Space → Fit → Status bar only with Pulse Navigation enabled. Swipe horizontally on the compact pill to change activities without opening the card. Tap for details or hold for your shortcut. Swipe between activities in Space → Fit → Gestures controls swiping. Vertical drags cancel the tap.

The compact pill uses larger white numbers and one clear symbol per activity. The timer omits a leading zero for short calls. The compact pill draws its own numerals, colon and percent sign. Each readout scales uniformly to fit the available camera clearance. Long timers may appear smaller. Compact timers use Western digits. The larger handset has two signal arcs. The twelve small dots have been removed. A brief sweep and check mark indicate reported transfer completion. Music uses an illustrative animated dot pattern while playing. It does not sample audio.

The status preview shows simulated rows at 694 pixels wide. These are examples of separate activities. The call indicator supplied by Android may also appear on the left of your phone’s status bar.

The accompanying video renders the status pill with sample data and enlarged graphics. Motion follows Space → Motion and Android animation settings. The main card and ordinary below-bar pill remain available.

## Status pill in 20.10

Use Space → Fit → Status bar only with Pulse Navigation connected. On standby the small companion sits beside the camera. Each active card gets a black pill with its icon on the left and live information on the right. Tap to expand. Closing the expanded card keeps the pill while the activity remains. The companion returns after the last activity ends, provided standby is enabled.

Music uses artwork or a playback symbol and animated bars. Timers and calls with timestamps show time. Transfers and charging show percentages when available. A floating video window alone does not supply playback information. Pulse needs an accessible media session or notification. Enable notification access and System → Music & devices → Music cards. The preview uses simulated data.

The central area stays blank around the reported cutout. With a wide or off-centre cutout, insufficient status space or an unavailable accessibility service, Pulse falls back to the ordinary pill. The OS controls its own icons.

## Live cards

- Keep Android notification access and Display over other apps enabled. For a status button beside the camera, enable Pulse Navigation and Space → Fit → Status bar only. Open System → Notifications to choose which cards appear and when they expand. Music has a separate switch under Music & devices.
- Pulse can open one card briefly when a new call starts. The compact pill shows call information. Tap the button to reopen. A phone call can take priority over a recently opened activity. Android's own call indicator and controls remain available.
- Pulse recognizes Android call categories and CallStyle notifications. On devices reporting telephony audio mode, a generic call card is available without caller details. Android 12+ can report changes to this mode. Voice chat and video apps still need a recognizable notification. No new permissions are requested.
- New live activities can also auto-expand. These switches are on by default. A previously saved choice for other live activities is preserved. Existing activities at startup, repeated progress updates, quiet hours, Do Not Disturb, focus filters, muted apps, and another open card can suppress expansion. Tap to inspect a card and swipe for more.
- Transfers show a single segmented track. The app provides the numbers. A moving segment indicates unknown progress. With Hide non-music details enabled, the source app appears in place of the filename. Actions such as pause and cancel depend on the notification. Ride, score and delivery graphics stay available for recognized activities.
- To check the update, start a new call or download after leaving Pulse. Try both on the unlocked home screen. Verify the card opens once, collapses, and can reopen with a tap. For a sample transfer, swipe through Home previews and open Transfer.

## Camera animation

- The live card contracts toward the top camera cutout. If Android provides no usable top cutout, Pulse uses the middle of the status bar.
- In status bar mode an active card returns to its pill. Pip can emerge beside the camera on standby. The short drawing layer accepts no input. The button keeps its normal tap area. When status access is unavailable the ordinary pill reopens in place.
- The compact charging arc is gone. The percentage and estimate remain on the charging card. Small dots indicate additional cards.
- To see the animation, use Space → Motion, enable Smooth transitions and turn off Reduce motion. System animations must be enabled. To see the status button beside the camera, use Space → Fit → Status bar only with Pulse Navigation connected. The regular pill still works without that service.
- The preview uses simulated camera placement and sample battery data. Actual camera geometry, OS animation scale, and overlay behaviour depend on the device.

## Card controls

- Music keeps artwork, playback, progress and optional volume together. Tap the three dots for Speaker, Mic, Both, Track tools, Controls and Preferences. Done returns to the song.
- Charging uses a mint dial. The fill animation settles after 650 ms and respects Reduce motion. An estimate appears when Android provides one.
- Open the three dots for Pip and expanded Glyph graphics on music and charging cards when enabled. Back, Home and Recents appear there when Pulse Navigation is connected and enabled. Optional card-switching and collapse buttons still appear on the card.
- Find Live island on Home, Status bar only and Show tap grip in Space → Fit, Reduce motion in Space → Motion, and light matching under Glyph. Existing preference keys are retained.

## Start here

Install Pulse-20.10.apk over your signed 20.9, 20.8, 20.7, 20.6, 20.5, 20.4, 20.3, 20.2, 20.1, 20.0, 18.2N or 100.3 build. Keep your existing app installed to preserve Pulse Pocket and preferences. Export important files before updating. Open Home, grant Display over apps and Notification access if you want live cards, then enable the island. Notification access allows Pulse to read notification content and actions. Pulse uses them locally. Pulse has no Internet permission.

Use Home → Open live pill to enable the island, leave settings and open the real card. If there is no activity and idle mode is off, Pulse shows a short test card. Preview opens a sample card only. Tap outside to close.

If the pill does not respond, use Home → Pill not responding? → Apply. This moves the pill below the status bar, restores single-tap expansion, enables standby, sets clearance to 4 dp and turns off status-only mode, immersive expansion, double-tap music control and full-screen hiding. To restore your preferred position later, open Space → Fit. Leave Cinema mode before testing.

Return to the unlocked launcher. Tap the visible island. Swipe the expanded header to change activities and tap outside to collapse. Press and hold to open Timeline. Existing hold assignments are preserved. Choose a new one in Space → Fit → Gestures. The overlay hides while you are in Pulse settings.

## Four destinations

- Home shows activation, a preview and live access. Tools contains controls, Timeline, audio, timers, Pocket, modes, Court desk and diagnostics.
- Space → Fit handles camera alignment, screen clearance, gestures and optional status taps. Motion offers Pip, animations, accessibility options for motion and colour schemes. Style holds accent palettes and appearance.
- Glyph shows the device profile, a tappable light preview, activity matching, app patterns, Composer and flip actions. Open Glyph Studio for hardware tests and torch settings.
- System holds island health, permissions, automations, audio, notifications, privacy and reset. Use Island & permissions → Pulse tools → Pip & toys for personalities and theme codes. A theme code shares appearance choices only. It does not back up files, permissions or settings in full.

## Activity memory

Play music, switch to a download and receive a call. When the priority card leaves the active list, Pulse tries to restore the previous selection if still available. Open Timeline to pick a card. Auto order clears the manual preference. Turn off Return to previous activity in System to stop automatic restoration.

Recent activity is off initially. Turn it on to list up to 30 activity categories and times in memory. Leaving the island can mean a card expired or was filtered. It does not establish that a task completed. The log clears when disabled or when the listener stops. Notification text is not stored in the log. Open System → Priority alerts to prioritise apps or exact notification titles. Names are local text matches, not verified identities. Turning on Only priority alerts with an empty list hides all ordinary Pulse alerts. Android notifications remain in the shade.

## Camera and touch

In portrait, Pulse uses a camera-side button for the central standby layout when Pulse Navigation is connected and there is safe space. With Status bar only enabled the button also handles active cards. Without that service the regular pill appears below the system bar so its visible area can accept taps. Pip retains its transparent background. Use Space → Fit → Status bar only → Test status tap to check the optional button. If your phone reserves these touches, use the Home recovery option. The Quick Settings tile is available in Tools.

## Glyph and Flip to Pulse

Choose Glyph → On lift → Show a card. Leave the phone face down while unlocked and awake for at least 1.5 seconds. Receive a new eligible alert and lift the phone to see a count. The sensor stops when the screen sleeps or locks. Rear lights are opt-in. Use Test rear lights before enabling them. Light effects are short activity patterns. Music effects are animated patterns and do not sample playback audio.

The Phone (3a) profile uses light strips. The dot matrix on its display is a preview. Matrix toys require compatible Matrix hardware. Rear lights require device support and SDK access. This build uses the NothingKey test placeholder. If Nothing OS denies access, use the screen patterns. Per-app patterns override activity matching.

## Automatic expansion

1. Enable the live island, Display over apps and Notification access. Use Everyday mode for testing.
2. Open System → Music & devices. Keep Music cards and Open when playback starts on. Leave Pulse, unlock the phone and play a new track from a player that exposes Android media controls.
3. Pulse monitors active media sessions and compatible notifications. A newly playing session opens a card for about four seconds. Accessibility timeout preferences can extend this. A manual touch restores the normal close timer. Pause and resume if the player was running before Pulse connected. Routine playback updates and track changes within the same playing session do not reopen the card.
4. Enable Open other live activities in System → Notifications for new timers, file transfers, directions, charging and connected headphones. Their individual categories must also be enabled. Calls, system interruption filters, quiet hours and already-open cards take priority. The torch has its own setting in Glyph Studio.

If a card is missing, check for muted apps and disabled categories in System → Notifications. Focus modes can filter cards. Swipe across the expanded heading or use Home → Tools → Timeline to choose between cards. Ordinary audio without a media session may have no available controls. Pulse does not record playback.

## Music

Play a track and expand the island. Drag the waveform to seek when the player allows it. Use More options → Track tools to set a 15, 30, 45 or 60 minute sleep timer. The timer requests pause on that session only. Android sleep may delay it. Disconnecting Pulse cancels the timer. Home → Tools → Audio includes media, alarm, ring and notification levels. Android can link stream levels or prevent a change. In the music card the volume slider can target compatible remote sessions.

## Audio and screenshots

Play music in another app, expand Pulse and tap the three dots beside the track title. You can also open Home → Tools → Audio. Try player uses sample tracks but its volume slider and device switches affect real audio.

- Speaker opens Android’s output picker where available (Android 14+). If the picker is unavailable or your player is missing, use the output selector on the player’s Android media notification. Connected lists available hardware, which can include inactive devices.
- Mic selects a preferred device for an eight-second input check inside Pulse. Choose an input, tap Test mic and allow microphone access if prompted. Tap Test mic again after permission is granted. The meter shows the input Android actually routed. Stop the test or leave the screen to finish. The app discards samples without saving or sending them. It cannot choose the input for another app.
- Both requests a communication speaker with its matching microphone on Android 12+. An active call app may override the request. Check Current route and tap Use system default to release the request. On Android 11 use sound settings or the active call app.
- A local media session uses system media volume. A remote session uses the player’s volume when absolute control is supported. Locked controls require the host device or player. The standalone Audio screen adjusts local media volume.

Pulse permits screenshots and screen recordings of its own windows. This includes message text, Pulse Pocket and any visible codes. Check your screen before sharing. Android and other apps can still restrict capture.

## Pulse Pocket and memory

Open Pulse Pocket directly or use Android Share → Pulse Pocket. Enter a note, tap Paste deliberately, drop text, or select a PDF or a supported photo. Tap Save to confirm. The limit is 80 items, 12,000 characters per note and 8 MiB per attachment. One file per import. The file name field is editable. Notes default to Keep. Attached files default to 24 hours. Choose 1 hour, 24 hours, 7 days or Keep. Expiry is enforced when accessed and cleaned up on the next check. It does not remove copies already sent elsewhere.

Notes and files in Pulse Pocket use AES-GCM with a device Android Keystore key. Keep independent copies of important files. Clearing application data, losing the key or uninstalling may make items unrecoverable. Reset settings does not delete Pulse Pocket items. Delete them individually. The older Quick Note field in Controls uses ordinary private preferences. Use Pulse Pocket for encrypted notes.

Search by text or filename. Copy, Share, Open, Calendar and Delete are available according to item type. Android's share sheet may offer Quick Share or another device handoff. Receiving apps may keep copies. No background clipboard capture, automatic device sync or cloud backup is included.

## Testing and distribution

The enclosed tests use simulated Android API 35. They are not evidence of physical Android 17 or Nothing OS behaviour. Screen recording, camera, Android Keystore, overlay attachment, channel switches and third-party delivery need real-device testing. This is a test-signed update, not a Play release. Rear integration uses the Nothing developer kit. No physical LED or Matrix test has been performed.
