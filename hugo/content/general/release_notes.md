---
layout: default
title: Release notes
nav_order: 206
---

# Release notes


**Keep track of the latest improvements, new features, and bug fixes in Sleep as Android.**

You can download any older version from [our website here](https://sleep.urbandroid.org/more/download/).

---


## Latest version 20261206

* Fixes in Spotify authentication
* New Piano CAPTCHA and Art Puzzle CAPTCHA


## 20261201

* New Jetpack Sheep CAPTCHA
* Redesigned Maze CAPTCHA
* Philips HUE V2 Bridge support
* Translation of the Wear OS app

## 20261125


* Fix for recording error stopping recording for the rest of tracking
* Menu drawer, shortcut card, settings design tweaks
* Status bar startup animation
* Fix in Wake up check
* Fixes graph edit screen in landscape
* Experimental support for Bedside radio tracker


## 20261006

* Fix for audio ads in free version
* Experimental alpha version of SleepSync service
* Automatic reconnect for Polar SDK
* Improved formatting for AI outputs
* Table formatting for AI outputs
* Fix for last noise card
* Fix for a crash in HealthConnect sync service


## 20260923

* Filtering formatting marks from AI Assistant text to speech
* Fix for score layout in sleep details
* Fixed exception handling in Google Home integration
* Fix for a collision of BT HR services when using Polar SDK for tracking
* Several icons in Settings improved
* Nicer layout of Tutorial card


## 20260916

* Native IKEA Dirigera support Settings → Service → Smartlight
* Fixes for HR and HRV on Pebble to get data from whole night
* Pause lullaby volume down when tracking is paused


## 20260901

* Targeting Android 16 APIs

## 20260828

* New Documentation website
* More visual fixes in score pies
* Fixes in Garmin integration

## 20260816

* Health Connect sync in foreground, handling the new history data permission
* Only asking to rate sleep if you did not already
* Latest Gemini AI models for Sleep assistant
* Pebble app build for Pebble Time 2, Round 2 and Duo
* Warning to turn off Pebble Watch > Settings > System > Stand-by when using Pebble tracking
* Latest Billing and Ads library
* Fix for loophole in Math CAPTCHAs
* Fix for crash in alarm ringtone selection
* Fix for too dense hear rate data - crash in export
* Fix for adding and deleting awake intervals in graph detail

## 20260616

* Fix for recent AND regression


## 20260609

* Animated Bedtime droid and Owl/Lark avatar
* More fixes in Garmin integration
* Fix for analytics consent bug in Tutorial

## 20260604
* Less intrusive animations in Math CAPTCHA - we hear you!
* Fixes in setting backup dir


## 20260530

* Animations in tutorial, wearable connect, sleep tracking, alarm and goal
* Fix for RePebble (new Pebble) HR tracking
* HTTPS for all online radios


## 20260519

* Please update to [Sleep Garmin NEW app on the IQ Connect Store](https://apps.garmin.com/apps/a20548cf-647d-4171-b4b0-68ea002748b4)
* Report any issue and let us know if everything is working in reviews or via Report a bug (Left ≡ menu → Support → Report a bug, from the main app)
* The NEW app should improve reliability, battery use and should work well on more models
* If you have troubles with Garmin please double check the legacy add-on app is uninstalled!
* Fix for starting sleep tracking after Garmin watch app



## 20260429

* New Garmin watch app with many fixes and improvements
https://apps.garmin.com/apps/a20548cf-647d-4171-b4b0-68ea002748b4
* Experimental App functions to Start tracking and Create an alarm (should be available on Pixel 10)
* Fixes on Google Calendar settings screen
* Fix for awake times calculation
* Fix in sleep estimate date format
* Fixes in Garmin app on specific firmwares
* Overall Sleep score is now based on 3 worst measures to make it more comparable

## 20260326

* Major libraries updated to latest version
* Build definition update to latest standards
* Project refactor
* Hopefully not much will break, please report any new issues

## 20260313

* Markup formatting for AI responses
* Greater freedom in panning and zooming of charts
* Voice input for AI follow up questions


## 20260225

* **Pebble is back!** Support for repebble.com - new Pebble watches! Tested with Pebble 2 Duo
* Integration of new PebbleKit2 for apps from apps.repebble.com
* Legacy PebbleKit with GadgetBridge or Rebble.io
* Fix for discounted yearly subscription products
* Fix for Health Connect on Tiramisu and older devices
* Fix for a service starting crash on Android 14+


## 20260121

* Wake up check - better notification settings, warns on alarm screen
* Many fixes in Philis HUE PRO bridge integration
* Fix for powernap alarm postpone
* Fix for one day delay in goal barchart
* Fix in daily repeating alarms
* Fix for Captcha CAPTCHA
* Adding favourite noises to Media Store album is not optional
* More interactive onboarding tutorial - like / dislike
* This is used to prepare a Setup finish card
* Fix for rare issue with silent alarm
* Anti snoring notification channel fix
* Rare crashing bug fixes
* Fix for reverting volume in Sonar sensor test
* New promotion system


## 20251203

* Support for Philips HUE Bridge PRO (feedback appreciated)
* Many new translations (if you find any mistakes, please contact support@urbandroid.org, or use Contact us from the Left ≡ menu → (?) Support)
* Vertical pan for most charts
* Updated user install info - 31M users
* Fix for Jumping sheet CAPTCHA on lock screen
* Fix for backup alarm crash
* New shortcut icons
* Widget UI tweaks

## 20251124

* New playback controls in noise playback
* Expressive icon set
* Rounded font
* Week start on Wednesday and Thursday options
* Fixes for DND reversal with Sleep mode

## 20251107

* Fix for 2 o'clock alarms when DLS ends
* Fix for next alarm card name in morning screen
* Fix in not speaking in the DND
* Fix in reverting DND to specific previous state


## 20251024

### Material 3 Expressive UI elements

* Progress
* Sliders
* Toggles

### Locale

* Fix for locale issues on Android 15
* Option in personalization to change language of app on Android 13+

### Health Connect

* Background permission

### Other

* Respecting DND mode for text to speech
* Fix for resetting mute alarm timeout when finding a sleeping sheep



## 20250926

* Introducing [LifeWatch](https://play.google.com/store/apps/details?id=com.urbandroid.lifewatch) - our new app to track and improve your longevity
* Introducing [AirCraft](https://payhip.com/aircraft) - our new DIY air cleaner for clear air in your bedroom

### Sleep Assistant

* using latest Gemini model
* reverting the use of on-phone Nano model because of insufficient results

### Health Connect

* Fix in reverted timezone sign
* Fix for SPO2 and HR import
* Support for HR / Resting HR writes and reads
* Fix heart rate permission
* Fix for asking for permission at start up

### Other

* Build with latest API and build tools
* New library versions
* Fix for AI card layout
* Fix for duplicate Before alarm notification channel name
* Fixing issue with force English and some locale problems
* Fix for keeping all time period selection in charts
* Fix for edge to edge in Captcha cheating permission screen
* Fixing issue with force English and some locale problems
* Fix in DND mode reversal
* Fix for graph widget regularity

## 20250909

* Fix for frequent geo locations not being updated
* Fix for Health Connect and Samsung Health timezone in New Zeeland and similar (GMT+12 and GMT-12)
* Fix Health Connect import in Menu > Backup > Download from Health Connect
* Jet-lag prevention automation events
* Latest API level target requirement for Wear OS
* Visual fixes
* Fix for the day in future toast
* Potential fix for weather reloading
* Fixes in documentation links in settings


## 20250903

* New Bamboo lullaby (addon update needed)
* Support for vertical zoom in some charts
* Edge to edge fixes
* Status bar shade on dashboard screen
* Transparent navigation bar for 3-button
* Fix for Charts - Actigraph bar width
* Fixes for alarm sort by time rendering
* AI Sleep assistant is only allowed on versions from Play Store
* Adjust tag button width


## 20250818

* Bedtime mode warning for battery optimized option
* Fix for Bar chart with changing with scrolling
* Fixes in wake up chart
* Fix for weekday chips background


## 20250806

* Fixes in wake up chart
* Fix for weekday chips background


## 20250707

* Improved daily view in goal bar chart - now scrollable
* Y-axis lines for bedtime and fall asleep charts
* Fix for fonts in chips
* Updated links to new documentation


## 20250620

* Delete last character in Memoji CAPTCHA
* Do not show watch started notification
* Graph axis to work better with round corners

## 20250606

* Try the NEW Memoji CAPTCHA to test memory in morning, and Wake the Droid and Maze tasks
* Check out the revamped CAPTCHAs: Smile, Zombie, ShakeIt and Sheep
* Original tasks are still available in the [free CAPTCHA addon](https://play.google.com/store/apps/details?id=com.urbandroid.sleep.captchapack)
* Bedtime droid images redesign
* Redesign of the Sleep assistant screen
* Garmin integration is now part of the main app, please uninstall the Garmin add-on app
* Starting tracking from watch may no longer working on Android 15+

## 20250522

* Switching to Mulish font for cleaner look (similar to Google Product font)
* Charts redesign
* Goal redesign
* Cleaner menu drawer
* More accessible Set button when setting alarm times
* Many UX and design tweaks across the app
* Search bar and toolbar redesign
* Read more for policy rationale
* Privacy policy link on Health Connect rationale

## 20250505

* Fix for repeated wake up check
* Fix for a crash in nap selection
* Improved automatic tracking reliability
* Fix for Play Store ownership reporting inconsistency
* Permission rationale screens
* Fix for Wear OS text overlaps
* Fix for add sleep buttons under the 3-button navbar


## 20250411

* Permission rationale screens
* Fix for Wear OS text overlaps
* Fix for add sleep buttons under 3-button navbar


## 20250330

### News

* Anti-snoring notification (Enable in Settings > Noise recording)
* New tutorial assets

### Fixes

* Fix for NFC tag scanner closing
* Fix for looping samples in anti-snoring
* Fix for phases percentage to total at 100% with missing data
* Fix for not showing sensor data for sleep without activity data
* Rare crash after tracking fixed


## 20250308

### News

- Gemini 2.0 model upgrade for AI Sleep assistant
- Rate sleep later notification shown only for sleeps longer than 50 minutes
- Gregorian monk lullaby (update lullaby add-on)

### Fixes

- Fix for last alarm button overlap
- Fix for edge to edge in landscape with 3 button navigation


## 20250220

### News

* Lullaby playlist: play X last used lullabies in order
* 12 NEW and 11 RENOVATED high quality lullabies in the lullaby pack
* Wake up time chart (menu > Charts > Trends)
* Rate sleep later notification (Settings > Personalization > Morning screen)
* Goal success screen
* 1 week goal option

### Fixes

* Fix for add sleep before and after button on sleep edit screen
* Fix for FAB offset in tabs on Android 10-
* Fix for buttons in shortcut edit screen
* Fix for Spotify lullaby description
* Fix for lullaby volume down with lullaby playlist
* Fix for tracking restart after alarm dismiss on Wear OS 2.5 and lower (update on your watch)
* Fix for menu drawer scrolling on some phones

## 20250124

### News

* Edge to edge support (Android 11+)
* BETA Google Home API integration:
  * Smartlight BETA (max 100 user limit)
  * Google Home API Automation - turn a device on at bedtime, alarm or wake up
  * BETA: max 100 user limit
* Wake up check automation event
* Setup instructions on smartwatch connect screen
* Advice for HR changes and thresholds
* Option to reset noise storage path

### Fixes

* Fix for Polar SDK missing values at end of track
* Fix for Galaxy Watch missing values at end of track (update of Wear OS app needed)
* Fix for one day inconsistency in sleep debt in charts vs. stats
* Graphs color palette option made more clear
* Fix for charts keeping previous values
* Fix for goal progress appearance


## 20241122

* New Sleep score measure: Sleeping HR (night’s median heart rate) and Low HR (minimal HR)
* Sleeping HR and Low HR charts and tag-based analysis
* HR and HRV Gain cards on the dashboard
* Sleep score measure order has been reset (sorry)
* Wake up check notification can be swiped away (in addition to be tapped) to confirm you are awake
* Sonar sensor test screen refresh
* Spotify connect onboarding in ringtones
* Polar SDK: device selection dialog and SDK updated
* Updated pricing model and discounts
* Smaller bug fixes across the app
* Fixes in Sleep assistant


## 20241024

* NEW Phases card in sleep detail and morning screen (shows percentages for different sleep phases)
* Fix for no audio recording when starting from watch and phone screen is off
* Fix for lullaby volume not limited by settings for some lullabies
* Fix for a rare crash in noise playback
* Automation: updating state of alarm with id

## 20240922

* Configurable Wake up check repeat limit, default: 2x
* Tags vs. HRV Gain and Respiratory disturbance analysis
* Several smaller fixes

## 20240906

### Features

* AI Sleep Assistant BETA. Ask AI about your sleep:
  * Summary of your sleep score results
  * Today sleep compared to sleep score
  * Compare long / short sleep trends
  * Compare your sleep to others in your country
  * Ask follow up questions about your sleep
* Four new lullabies Magic, Strings, Fantasy, Megalith (update the lullaby addon too)
* Wake up check notification:
  * is hidden at alarm start
  * disabled when notifications are off

### Fixes

* Patch for incompatibility of PebbleKit lib with Android 14
* Fix for wake up check with "delete after ringing" alarms
* Better explained Free vs. Premium
* Fix to show new add sleep screen for everyone
* Fix for Y-axis in Tag charts
* Fix for a crash when starting lullabies
* Fix for a missing permission related service type crash
* Fix for adding sleep date selection in some timezones
* Showing overlap times when adding sleep
* Fix for purchasing life-time premium
* Fix for Notify for Xiaomi support
* Fix for Health Connect binding error

## 20240808

* Targeting Android 14 (API 34)

### Features

* Experimental Polar SDK support for Polar 360, Polar Vantage V3, Polar Pacer and Pacer Pro, Polar Ignite 3, Grit X2 Pro
* WAKE UP CHECK feature for severe sleepyheads
  * After alarm dismiss your are asked if you really are awake
  * If not confirmed withing set time window alarm will ring again
  * Wake up check can be configured for each alarm
* EDITABLE SHORTCUTS: Define your own shortcuts for starting sleep tracking, adding alarms and lullabies
* NO ALARM BEDTIME: Bedtime notification even when no alarm is scheduled
* Option to always force dark theme in morning briefing screen
* Redesign of adding sleep screen with latest material time/date pickers
* Better landscape look for tracking screen and lullabies
* Alarms only will turn off automatic tracking and sleep time estimates
* CAPTCHA settings made cleaner
* Check that delayed sound start is smaller then alarm timeout
* Default settings button on per-alarm CAPTCHA option
* Tasker Plug-in action to skip next alarm
* New automation broadcasts SKIP_NEXT_ALARM_ACTION_AUTO and SKIP_NEXT_ALARM_ACTION to skip alarm with/out CAPTCHA
* ShakeIt CAPTCHA remembers progress for a short time

### Fixes

* Fix for hiding navigation bar during screen dim in sleep tracking
* Fix for ad card height
* Fix for missing sleep score on historic data when transitioning from Free to Premium
* Vibration mode is set to alarm rather then media
* Fix for auto start lullaby when tracking ends
* Fix for a crashing regression in last BETA when setting up an alarm
* Fix for visible fallback button in NFC Captcha
* Fix for saving comments when screen turns off
* Blind fix attempt for Spotify Login problems
* Asking for new Full screen intent permission


## 20240701

### News

* Material V3 Sliders
* Detailed explanation of FREE vs. Premium plan
* Changes in on-boarding tutorial
* Latest Play review libraries
* Many New translations
* Updated library dependency
* Update in Spotify API

### New lullabies

* Bath
* Scenic noise
* Bubble wrap ASMR
> [!NOTE]
> You must also update the **Lullaby Add-on** to access these new tracks.

### Fixes

* Fix for lullaby pausing
* Fix for stopping lullaby from quick settings tile
* Fix for recoverable auth error in Google Calendar
* Fix for a rare crash in time picker
* Fix for repetitive smart alarms during a single sleep tracking
* Fix in MQTT making clientId not mandatory
* Fix for goals falsely marked as failed
* Fix in location selection screen when location permission is not granted
* Fix for score chart gap


## 20240424

### Redesign of Widgets

* Material design, resizable, dynamic layouts (on Android 12+)
* More info and features
* Sleep graph widget now contains: duration, regularity, depth, efficiency

### Features

* Noise card will show noises for the displayed period chronologically

### Fixes

* Fix for fallback CAPTCHA for NFC if tapped from NFC Scanner screen
* Fix for weather text to speech on morning screen
* Fix to keep editing when adding tags
* Fix for a crash when adding new tags
* Fix for ambient light graph title
* Fix for entering Bedtime goals for 12-hour am/pm times
* Fix for rare overlaps of sleep time estimates with tracking
* Fix for repeating alarms made disposable when turned into naps
* Fix for asking to enable overlay permission when flip to snooze is enabled
* Fix for single point advice rendering
* Fix for a rare crash in Morning screen
* Fix for showing Morning screen when phone is locked
* Deleting a section of graph will unzoom

## 20240220

### Redesign

* Sleep detail, Graph edit and Morning briefing screen
* Sleep detail and Morning screen is now presented in a dashboard style with removable and pinnable cards
See https://sleep.urbandroid.org/personalized-sleep-detail-and-morning-briefing/
* Time pickers both analog and digital and switching to naps

### Features

* Improved sharing from Detail, Edit, Morning screen, Stats and Charts
* Search screen graphics

### Fixes

* Timeline for pinned cards
* Improved goal target typing
* Sleep variance is now called Irregularity where SRI is Regularity
* Several UX fixes


## 20240129


### New features

* Noise list facelift
* Use of vector drawables for action icons for smaller APK
* On tabs Add Alarm button moved from toolbar to alarm list
* Implementing UMP consent gathering as required by GDPR legislation
* Adding consent management into _Settings → Personalization → Privacy_
* Adding AdMob ads - better integrated with the app
* Sending alarm details to ALARM_RESCHEDULED automation event
* Adding Notify for Xiaomi App Gallery support
* Better validations for typed goal targets

### Fixes

* Fix for negative values in Snooze chart
* Fix for entering Regularity goal values by typing
* Fix for recent regression - crash in stats list
* Fix for chronotype calculation for sleeps over midnight
* Fix for nearby devices permission for pair tracking on Android 13+
* Fix for inconsistent sleep score on sleep dashboard card and sleep detail
* Fix for color of total score progress on score card
* Fix for missing regularity on sleep dashboard card
* Fix for missing regularity in Stats days
* Fix for missing home screen shortcuts
* Fix for suspending vibrations in CAPTCHA with silent alarm
* Fix for shortcut ideal sleep + half of smart period

## 20240111

### News

* Noise playback screen redesign
* News card to promote Achievements

### Fixes

* Fix for volume with gentle volume increase set to 30 seconds

## 20231221

### Sleep regularity index

* Default Regularity measure in Sleep Score
* Now also used in Goals
* Default in Chart card

### New Goals

* Goal type selection screen
* Goal charts to better indicate progress
* New goal progress calculation
* Redesign of Goal target and Goal detail screens
* Redesign of goal card on dashboard

### Achievements

* New motivation to explore features in the app and earn badges
* Dashboard card

### Charts

* Different Bedtime and Fall asleep time charts
Settings
* Nicer awake detection and sound recognition settings screens
* Smartlight settings reorganized
* New Gentle wake up settings screen

### Fixes

* Fix for a glitch in noise cards layout
* Fix for Spotify volume jump in case of Gentle volume 30 seconds up to device volume

## 20231023

### Features

* Sleep Regularity Index (SRI) now accounts for any awake intervals withing sleep records
* You can choose start day for non-weekly Alarm schedules
* Support for HRV calculation from RR intervals on supported Wear OS watches, tested on TicWatch 5 (Wear OS app update needed)
* Now you can get HR, HRV and SPO2 tracking at the same time on TicWatch 5 see https://bit.ly/46YZBnp
* Detailed explanation on subscription free trial period
* Per-alarm sleep duration goal is used for goal shortcut for alarm scheduling
* New Gentle wake up settings screen for alarms
* In charts we distinguish between Bedtime and Fall asleep time
* Adding support for [Notify & Fitness for Xiaomi](https://play.google.com/store/apps/details?id=com.mc.xiaomi1): Mi Band 8, Mi Band 8 Pro, Xiaomi Watch S1, Mi Band 7 Pro, Redmi Band 2, Redmi Watch 3, Redmi Watch 2


### Bug fixes

* Fix for sleep time estimated notification being shown with automatic save mode
* Fix for disabled Snooze after alarm time
* Fix for Jumping sheep CAPTCHA speed on new phones (CAPTCHA pack update needed)
* Fix for a resent regression in noise record batch delete
* Fix for Alarm repeat mode sync when taping on weekdays
* Fix for starred recordings not shown on sleep graph
* More Sleep Regularity Index fixes
* Fix for native Health Connect on Android 14
* Fix for a crash when Health Connect service is not available
* Fix for HRV regression on TicWatch 3 Pro
* Fix for rare repeating alarms after dismiss in smart period
* Fix for automation event parameters when alarm snooze is canceled
* Many different Garmin integration fixes in add-on and in the watch app (please update the addons)
* Fix for Garmin add-on problems to connect to phone
* Fix for tracking screen dimming after snooze
* Fix for crash in Automation service
* Per-alarm sleep duration goal is used for goal shortcut for alarm scheduling



## 20231001

### NEWS

* Experimental Sleep Regularity Index calculation: Sleep Score card, Charts and Advice (Many thanks to Jeff Huang, Ji Won contribution)
* Health Connect Android 14 migration

### New sound noise files features
* Storing AAC noise recordings in M4A container which allows adding meta data
* Tagging sleep noises stored in media library with metadata: author, album… (both OGG and M4A)
* Sleep as Android Album art for M4A and OGG
* You can find your newly starred noises is the “Best of Noises” album by “Sleep as Android” in your favorite music player
* Migration of older starred noises to the new album can be done manually by removing star and re-adding
* Migration to new phone: backup of Android Media Store through Google One, or manual copy of /Music/Sleep


### Fixes and updates
* Fix for a regression in IKEA Tradfri integration
* Fix for Drive, Dropbox backup not working when local storage backup is off in: [Settings - Privacy]
* Fix for a sleep score rendering glitch on the Sleep Score card

## 20230810

### NEWS

* Targeting Android 13 API level
* Support for per-app language settings on Android 13+
* Migration to latest build tools

### Fixes and updates

* Next alarm is shown above weather on the morning screen
* Fix in MQTT and potentially other automation tasks, if more tasks were triggered at once some may have got missing
* Fix for a regression in MQTT because of new build tools
* Fix for sleep tracking button when long pressing quick settings tile in tabbed home screen
* Fix for using per-alarm smart wake up for “not before ideal” smart wake up feature
* Analog time picker for one-time alarm time changes
* Fix for inactive notification dismiss button on Android 11-
* Fixed in ringtone picker - playlist vs. single mode
* Auto-refreshing device default alarm ringtone every 8h
* Fix for missing Indonesian
* Fix for last used lullaby not updated
* Hiding WiFi control settings on Android Q+ as this is no more possible, thanks Google!

## 20230621

### NEWS

* Day of month alarm scheduling (e.g. alarm every 5th day of the month)


### Fixes and updates

* Hiding WiFi control settings on Android Q+ as this is no more possible, thanks Google!
* Fix for alarm dismiss from notification on Android 12+
* Twitter V2 support - without media
* Fixes in Health Connect API
* Potential fix for last used lullaby not updating
* Fixed in ringtone picker - playlist vs. single mode
* Auto-refreshing device default alarm ringtone every 8h
* Fix for progress indicator on Tutorial screens
* Fix for Bedtime card shown in case of short duration goals
* Fix in Weather on morning screen to properly ask for location
* DND missing permission warning on tracking screen
* On-boarding for the full screen alarm option for better alarm usability


## 20230505

### NEWS

* HealthConnect SPO2 and HR sync
* Allow up to “repeat every 16 days” for non-weekly schedules to support 4×4 DuPont system
* Selection Wear OS 3+ watches does not require a particular companion app
* New online radio lullaby icon
* Specific Lullaby album art in notification
* Support for 3 new lullabies (Requires latest BETA version of Lullaby Add-on):
 ** Humming
 ** Candy ASMR
 ** Reading ASMR

### Fixes

* Fix to update smart period if changed after sleep tracking start
* Health Connect fixes, permissions indicator, edit button leads to Health Connect configuration
* Fix for purchasing the yearly plan
* Keep sleep tracking and alarm notification persistent even on Android 13

## 20230415

- Material 3 Status bar scrim when scrolling
- Better power dialog hiding in CAPTCHA anti-cheating
- Fix for rare top bar issue in sleep tracking screen
- Tags above the comment field on morning screen
- Fix for regression in Charts - Graphs - activity
- Added support for MacroDroid Tasker plugins
- Fixed bar spacing for Graphs trend in charts
- Fix in weather location precision
- Fix for broken Adjust alarm time - postpone / prepone in rare situations
- Fix for a crash on graph detail screen
- Fix for score pie view color
- Fix for sleep score discrepancy when rating sleeps
- Fix for crashing bug when changing orientation on graph screen
- Better graphics in case of no advice
- Fix for graph day picker
- Fix for missing breath rates
- Fix for back stack when using new day picker on graph screen
- Many thanks Thomas!
- Charts redesign: period adaptive axis and chart type
- Fixes in Garmin and Gear Wearable add-ons - updating to latest API level

## 20230303

### Sleep score

- Score quality percentage calculated from all sleep dimensions
- Pie chart redesign
- Sleep score also on graph detail and on morning briefing screen
- Sleep score color option in _Settings > Personalization > Stats > Sleep Score > Color palette_


### Other design changes

- Charts redesign: period adaptive axis and chart type
- Bedtime settings redesign to better explain how it works
- Navigation to next and previous sleep graph
- Morning screen settings screen in Settings > Personalization with four option (Morning briefing, tracked graph, dashboard or nothing after tracking)
- Captcha preview dialog on alarm screen

### Fixes

- Fixes in Garmin and Gear Wearable add-ons - updating to latest API level
- Fix for Polar accel readings after new firmware update
- Fix in incorrect duration calculation “Sleep day cutoff” different then midnight
- Fix for weather on morning screen with no location permission
- Smooth scrolling of alarm name title
- Fixes in translations

## 20230119

### Alarm screen redesign

- Repeat days selection directly on alarm detail screen
- Card look for sound and smart period in alarm and app settings
- New adjustment controls fro next alarm time
- Alarm label edit in alarm title

### Lullabies + Spotify updates

- Support for Spotify liked songs in Lullabies and ringtones for Premium users
- Fix for recent nature lullaby update
- Refresh of Spotify songs every time on lullaby screen
- Closing Lullaby screen after select when starting from tracking
- Color-coding for Spotify lullabies without album art and for radios
- Fix for lock screen in lullabies

### And more…

- Aerated UI tweaks on most screens
- Fix in navbar color in tabbed view with custom color palette
- Fix for a crash in Estonian language when creating alarms
- Changes in Premium screen, adding Yearly plan option
- Many new translations

## 20221101

- If you are using odd / even week alarms, they may have got reversed due to a bug, please double check your alarm schedules
- Pixel Watch support: new wearable option for Wear OS 3.0+
- Fix for a crashing bug and importing sessions from Health Connect
- New CAPTCHA - Jumping sheep in the CAPTCHA pack
- Material V3 Time picker - default (can be changed in Settings - Personalization)
- Material V3 Date picker for alarm day and repeat
- Typed match CAPTCHA resets edit field when answer is wrong
- Smart light hint now respects max intensity setting
- Fix for start sleep tracking from bedtime notification if draw over other apps is not granted
- Fix for status and navbar colors on Rating screen
- Fix for Bangle.js integration
- Support for standard Android Dismiss nad Snooze actions for Automation
- Dream diary stores text when CAPTCHA is left
- Fix for a problem when switching Tabs and Dashboard
- Fix in Arabic Syrian crashing bug
- Fix for accessing fallback in QR or NFC code scanning CAPTCHAs from the scanner screen
- Making steps more obvious for settings sliders
- Unite switch component coloring
- New background image for media session controls
- Exact Bedtime time info in Bedtime notification on newer Androids also
- Original alarm time for postponed alarms shown on alarm card
- Dynamic color tweaks for Material YOU in dark theme
- Fix for a rare issue when postponed or disabled alarms still ring, this only happens max once after update to new version of the app
- Fix in graph section toggles
- Potential fix for short alarm at full volume after dismiss
- Fix in Sleep Phasers when new Android 12 BT permissions are not granted
- Fix for crashes in graphs in landscape view on tablets
- Fix for for graph selection in landscape
- Fix for regression in noise playback landscape
- Search transitions
- Playback screen design refresh
- Collapsing bar in new alarm screen
- Collapsing toolbars
- Search bar in alarm list


## 20220830

- Android 12 target API level
- Toggleable graph legend: allows you to select exactly the view of your data you want
- More Material Design V3: app settings, menu drawer, alarm settings, dialogs, text fields, fonts
- Design tweaks in alarm card and alarm list and more
- Improved graphs in landscape mode
- Better graphs on tablets
- Fix for CAPTCHA cheating protection + Accessibility + Lock screen on Android 13
- Settings category contextual help (?)
- Sleep tracking settings less bloated
- Fix in recent regression in chart period
- Showing data in Sleep score or Charts even with recent gap in data
- Fix for not immediately terminating tracking when tapping sleep tracking notification
- Fix for charging requirement in automatic sleep tracking when sonar as well as wearable is connected
- Gentle vibration on PineTime
- Slovak and Greek translations

## 20220707

- Experimental PineTime (https://www.pine64.org/pinetime/) support (InfiniTime 1.9.0+ firmware is required)
- PineTime supports: accel sleep tracking, heart rate, lucid dreaming and anti-snoring, alarms
- Health Connect integration under Settings > Services > Health Connect
- Improved Meditation support in Settings > Lullabies
- Option to only automatically start tracking when on charger (this is by default always ON for Sonar)
- Fix for gentle volume increase for Spotify with the Last song option
- Stop and Pause / Resume actions from sleep tracking notification
- Option to skip rating screen after tracking in Settings > Stats
- Option backup files in a shared directory in Settings > Privacy > Local backup > Storage path
- Fix for a recent regression which bring Sleep to the front when dismissing an alarm from notification
- Fix for a recent regression in webhooks
- Option to allow basic authentication in webhooks automation
- Stop action on sleep tracking notification stops and saves tracking directly
- Fix for crash in barcode scanning
- Better handling of gesture navigation on rating screen
- Sleep duration goal in home screen shortcuts now triggers without bedtime notification time
- Fix for alarm widget to show day when at least 24 hours ahead
- Fix for odd/even weeks confusion
- Lis10 meditations now support top 10 world languages

## 20220609
- EXECUTIVE SUMMARY: Better Spotify and Meditation lullaby
- New Spotify integration using remote play: more reliable, works for Spotify Premium users, should always play the selected playlists
- To use new Spotify remote play you need to re-authenticate in Settings > Service > Spotify or tapping on tethe news card
- News card about new Spotify integration
- Integration with our app Lis10 to add guided fall asleep meditation to your lullabies
- You can enable meditation in Settings > Lullaby > Meditation
- Fix for Spotify login for Facebook users
- Fixing volume indicator in alarm when directly accessing system volume (e.g. Spotify)
- Workaround for CAPTCHA cheating protection crash on some Samsung Android 12 devices related to accessibility service

## 20220516
- HOTFIX release for recent crashes on Android 12L and 13 - Android BETA program
- Fix for CAPTCHA cheating protection to use full potential of Accessibility Service
- New material design time picker for 12-hour locales
- Support for Notify and Fitness on Huawei phones
- Fix for some colors in dark mode

## 20220322
- Fix for a widget size regression
- Preview dialog for CAPTCHA
- Calendar integration: Fix for reschedule alarm notification texts
- Fix for Dropbox and Drive automatic sync
- Fix for a rare crash when Unlocking the app
- Test button for IFTTT and related fixes
- Various smaller bug fixes
- Updates in Swedish, French, Portuguese, Spanish…Many thanks!

## 20220222
- Visual improvements in on-boarding screens
- More color aligned backgrounds and images
- Nicer droid images
- Pause +5 min option in sleep tracking screen when not using noise recording
- Media Session support for lullaby playback - can be controlled from the quick settings, Wear OS watches, the assistant..
- Show year info even for shorter period chart views
- Fix for white edit field on note dialog in sleep tracking screen on older devices
- Fix for crashing bug in hindi locale
- Fix for Spotify lullaby playback crash
- Several other smaller bug fixes

## 20220118
- Improve CAPTCHA cheating protection though Accessibility Service
- New walk-through tutorial for CAPTCHA cheating permissions
- If you want to prevent any cheating of CAPTCHA please enable Settings > Accessibility service > Sleep as Android
- Remembering the last open tab in the Tabbed home screen mode
- Fix for Settings > Alarm > Disable screen orientation changes setting
- Improved look of alarm screen in landscape on phones
- More privacy friendly analytics, most of the default analytics features are now turned off, we basically just use custom events to track usage patterns important for us to improve user experience
- Fallback for backup export, in case the only option is scoped storage
- Fix for Sonar not reverting volume if sleep tracking is hard killed by the system and restarted
- Fix for inconsistent “skip next” text in alarm list
- Improved lullaby volume adjusting with Sonar
- Fixes in Swedish translation errors
- More smaller bug fixes
- Fix for predefined alarms ringtone - not being application settings
- Fix for permission names in Czech
- Fine tuning apnea alarm thresholds
- Fix for mute ringtone when using lucid dreaming
- Option to turn off weather information in morning in Settings > Privacy
- Use of coarse location for weather
- Fix for MET Norway forecasts
- Not closing lullaby dialog when playing lullaby in preview

## 20220114
- Fix for Settings > Alarm > Disable screen orientation changes setting
- Improved look of alarm screen in landscape on phones
- Improve CAPTCHA cheating protection though Accessibility Service
- New walk-through tutorial for CAPCTHA cheating permissions
- If you want to prevent any cheating of CAPTCHA please enable Settings > Accessibility service > Sleep as Android
- Fix for Sonar not reverting volume if sleep tracking is hard killed by the system and restarted
- Fix for inconsistent “skip next” text in alarm list
- Temporarily removing the weather feature on the rating screen (Data Safety Form)
- Improved lullaby volume adjusting with Sonar
- Fixes in Swedish translation errors
- Remembering the last open tab in the Tabbed home screen mode
- More smaller bug fixes
- Fix for predefined alarms ringtone - not being application settings
- Fix for permission names in Czech
- Fine tuning apnea alarm thresholds
- Fix for mute ringtone when using lucid dreaming

## 20211216
- Material V3 Bottom navigation in Home screen: Tabs and in Charts
- Try out new visual for Tabs, use menu drawer > Home screen > Tabs and let us know!
- New way to select available tabs (menu drawer > Home screen > Tabs > Pencil)
- Experimental version of Non-weekly alarms in alarm details > Repeat > Non-weekly (Please report any issues)
- Big update in translations: Hindi, Japanese, Portuguese, Russian, Spanish, Swedish
- Visual tweaks in Main screen, Graphs, Charts, Alarms
- Many fixes in Charts, mostly visual
- Fix for slow start of the app with a lot of SPO2 data
- Many functional nad visual fixes in Charts
- Fix broken noise recording on Samsung Galaxy S21 by fallback to OGG
- Fix for app being opened after alarm dismiss
- Fix for wearable bug report not showing
- Better restoring of alarms in case of reboot - when cheating CAPCTHA or when phone reboots during the night
- Fix for Tag bar charts not showing all tags
- Waiting for connectivity to sync Google Calendar
- Fix for tomorrow day indicated when creating a new alarm
- Long press to dismiss is now clearly indicated
- Fix for restarting of alarm screen on 1+
- Fix for Body sensor permission cannot be granted
- Fix for toasts showing time of next alarm in case of choosing a date in future
- Samsung + Android 12 use Vorbis instead of ACC because of codes issues
- Waiting for connectivity to health services
- Fix for rating reset when getting to graph detail from rating screen
- Menu drawer headers used for Android 12 Material YOU now used also for older versions
- Fix for missing tracking screen when snoozing alarms
- Material V3 boxier shape for action button
- Fix for persistent delete undo snackbar
- Nigh owl and morning lark icons better suited for changing themes
- Better Material YOU adjusted Lark and Owl badges
- Fix for Wear OS app backward compatibility with Wear OS 1.0 devices
- Bedtime info on next alarm again showing minutes for bedtimes
- Fixes for Multi CAPTCHA + CAPTCHA Cheating protection (please update CAPTCHA pack as well)
- Gentle volume increase - disabled option reverted to minimal volume up with an addition of 30 seconds option up to current system volume
- Better Bedtime info formatting in Japanese
- Fix for not requiring body sensors permission
- Changes in lullaby turn off time propagates into currently running lullaby
- Notification when alarms won’t trigger in case of app being background restricted

## 20211012
- Fix for add/remove awake buttons menu color in graph detail
- Lullaby is back in the menu drawer and removed from shortcuts, many thanks for your feedback on this
- NFC and QR Code CAPTCHA fallback when you loose the code/tag now depends on set difficulty and starts at 50 sheep
- Small parametric changes in actigraphic sleep phase detection
- Material You button shapes on Android 12
- Option to force scoped storage in Settings > Privacy > Backup
- Potential fix for unresponsive buttons on rating screen
- Fix for notification icons styling with Material You
- Styling of alarm dismiss button on rating screen
- Fix in online radio alarm regression
- Fix for some import export issues with scoped storage
- Fix for backup of OGG noise files into Media Store
- Fix for add-ons still showing when already installed
- Menu drawer headers used for Android 12 Material YOU now used also for older versions
- Better Material YOU adjusted Lark and Owl badges
- Fix for Wear OS app backward compatibility with Wear OS 1.0 devices
- Bedtime info on next alarm again showing minutes for bedtimes <4 hours
- Gentle volume increase - disabled option reverted to minimal volume up with an addition of 30 seconds option up to current system volume
- Better Bedtime info formatting in Japanese

## 20211001
- Google Fit Fix: Quick fix for missing sensitive scope permission after Google Fit privacy update
- Privacy policy dialog before connecting to Google Fit
- Some Google Fit features such as profile sync or automatic #sport tag has been reverted due to Google privacy requirements
- Support for alarm on arbitrary day
- Clean up of the menu drawer - clean and simple
- Report a bug and release notes are now under the menu > Support dialog
- Fix for m4a noise recordings not uploading to Android’s MediaStore
- Better home screen picker dialog
- Gentle volume increase: Disabled - this option now includes a short 30s volume increase period but still respects your system’s alarm stream volume
- Alarm default settings vs. Individual alarm settings made more explanatory
- Fix for changing noise storage location on Android 11+
- Option to import backups from arbitrary location
- Delayed sound start now resets to beginning of the alarm song
- Dialog asking for update to latest version of the app has been removed

## 20210910
- Galaxy Watch 4: dedicated option in Settings > Wearables
- SPO2 on Galaxy Watch 4 is currently not possible 🙁 see
https://shorturl.at/hvNR8
- Wear 3.0 (read GW4) support: Ongoing tasks, Custom Tile, Battery improvements
- More Wear OS 3.0 features - next alarm time, pause time indicator, long press to resume
- Option to add awake or delete awake in a specific selection on the graph
- Prevent Sonar volume increase when headphones are connected
- All the different wearable options for legacy Gear / Galaxy watches put into a single entry
- Option to skip alarm till arbitrary date
- Ordering tags by occurrence in stats and charts
- Fix for a crash when starting FitBit tracking
- Fix for day indicator for skipped alarms
- Attempt to allow HR (not HRV) and SPO2 data both from TicWatch
- Option for a custom Wearable add-on package for own sleep tracker hobby projects
- Configurable ringtone and vibration for low breath rate alarm
- Tag drop down in Charts only shows tags available for selected time period
- Automation bedtime event is not send when tracking is already running
- Fixed glitches in bottom sheet on tracking screen

## 20210808
- Android 12: Material YOU Theme using system colors from wallpaper (Force other colors in Settings > Personalization > Color palette)
- Android 12: Splash Screen API implemented with animated sun/moon
- Card round corners (Material You style)
- New image resources to work well with Material YOU
- Targeting Android 11 APIs (please report any issues e.g. issues with otehr apps interoperability)
- Partnering with Sleep Master Solutions for medical grade Apnea testing at home - Only in US
- Sonar can be used even when your device is connected to a BT phone system (Calls over wearables…)
- Fix for an issue when paused sleep takes the whole session
- Fix for a bug which does not allow to add second estimated sleep segment
- “Smart wake up > Not before sleep goal” now accounts for awakes (BETA only)
- 90 minute snooze option added
- Fixes in location retrieval for Sleep records
- Fix for the battery optimized settings desync with the settings checkbox
- Fixes in Wear OS if connectivity drops you still get all your data
- Fix for heart rate export to Google Fit
- Potential fix for very rare crash in Settings screens
- Bigger update in Latin Spanish translation

## 20210616
- use on non-sensitive scopes for Google Calendar Sync (Setting > Services > Google Calendar)
* fixes the “App is blocked” issue for new users
* instead of the “Sleep” calendar now data will be stored in the app created “Sleep as Android” calendar
- Best of noises card now support also laughter, cough and sneeze and baby crying
- Fix for #light tag being added even when there wasn’t significant light most of the night
- Fix for rare crash in slider preferences - e.g. on the set alarm screen
- Fix for slider values not being persisted if selected form the drop down menu
- Fix for 1 minute precision differences in sleep duration on graphs list vs. graph detail
- Better handling of tapping on the last sleep card to showing last graph detail
- Fix for already owned error when purchasing CAPTCHA wagers
- Tag filter drop down on Stats screen now shows tag counts
- Fix for disabled slider color
- Big update in Spanish localization (many thanks!)

## 20210525
- Material Components theme - improved visual appearance of many default components - more Material look
- New material design time picker (needs enabling in Settings > Personalization > Material Time Picker)
- Rounded corners for dialogs
- Fix for SPO2 measurement on Wear OS when starting from
- Open time picker when accessing alarm from quick settings
- Consistent styling of dialogs and menus with theme colors
- Use of condensed fonts in several places e.g. card titles or times
- Fix for sleep score pie charts with large fonts on some devices
- Fix for default alarm fallback when Wifi is off with online radio ringtone
- Potential fix for an issues with missing SPO2 when starting sleep tracking from Wear OS watch
- Better coloring of postpone time on alarm cards
- Lullaby Stop is now a dialog button
- Fixes in Automatic sleep tracking when using Google Sleep API
- Fine-tuning confidence levels for automatic sleep tracking when using Google Sleep API
- Fix in Sleep Score pie views in extremely large font settings
- Updates in German, Italian and Albanian translation (big thanks!)

## 20210517
- Material Components theme - improved visual appearance of many default components - more Material look
- New material design time picker
- Consistent styling of dialogs and menus with theme colors
- Use of condensed fonts in several places e.g. card titles or times
- Fix for sleep score pie charts with large fonts on some devices
- Fix for default alarm fallback when Wifi is off with online radio ringtone
- better coloring of postpone time on alarm cards
- Lullaby Stop is now a dialog button
- Fixes in Automatic sleep tracking when using Google Sleep API
- Fine-tuning confidence levels for automatic sleep tracking when using Google Sleep API
- Fix in Sleep Score pie views in extremely low DPI screens
- Updates in German, Italian and Albanian translation (big thanks!)

## 20210505
- Other people stats updated with latest data from 2020 and 2021
- News card promoting Other people stats
- Fix for rare cases when Unlock app is not recognized
- Link to updated app video
- Fix for rate ANRs when starting services
- New automation event will trigger 1 hour before scheduled alarm
- Fix for faster loading for dashboard
- Better contrast for sleep score description text
- Faster loading of main screen fix
- Big update in Hungarian and Romanian (Big thanks to Dora)

## 20210430
- 4th generation of sound recognition neural networks: Networks are an order bigger with higher success rare in problematic environments and on problematic devices
- More improvements in new sound classification - fixes for some breath types being misclassified as snoring
- Charts > Advice shows efficiency bars in addition to deep sleep and rating
- Fix for syncing Cloud and Health services when connectivity is available
- Fix hor HRV gain pie chart not shown when gain is negative
- Stats screen redesign:
* filtering by tags
* compare your data with others in your country or in the world - list of all countries
- Fix for rare ANR issue related to sleep item estimation using Sleep API
- Fix for sleep time suggestions being shown again
- Several minor bug fixes
- Fix for showing actigraph markers better at the edge of the graph
- More smaller color palette tweaks
- Bigger update in Hungarian (many thanks)


## 20210423
- Teal color palette (aka Color palette: Theme) is now default option
- Color platte (Settings > Personalization) now affect more UI elements
- Different Color themes are now more fine-tunes
- Color theme tutorial and news cards
- Advice regressions are back in a better shape (less likely to over-fit) and with efficiency added
- Fix for zero progress shown as 50% in sleep score pie charts
- Sleep API threshold adjustments, for cases when automatic sleep tracking does not start
- Sleep API sleep time estimates only shown if sleep is in a probable range
- Google Sleep API opt-out option in Settings > Sleep tracking > Automatic sleep tracking > Use Google Sleep API
- Fix for light based awake detection when there is no location
- Showing nap smart wake up time properly..
- Hint on pie views scroll-ability in sleep detail view
- HRV pie chart adjustment - now shows HRV Gain in the middle and HRV before wake in the bottom
- Fix for dismiss button on rating screen
- Screen Score radar chart updated to show all sleep score measures
- Warning on Sonar sensor test about headphones being plugged
- Fixes in last sleep record card on Dashboard in case of short graphs
- Automation event Before Smart Period for those who need to turn their thermostat earlier
- New shortcut to start track for target sleep duration + before bedtime offset
- Fix for fine location requirement when using SleepPhaser on new Android versions to make BT devices visible
- Chinese translations (big thanks!)

## 20210419
- Teal color palette (aka Color palette: Theme) is now default option
- Color platte (Settings > Personalization) now affect more UI elements
- Different Color themes are now more fine-tunes
- Color theme tutorial and news cards
- Fix for zero progress shown as 50% in sleep score pie charts
- Sleep API threshold adjustments, for cases when automatic sleep tracking does not start
- Sleep API sleep time estimates only shown if sleep is in a probable range
- Google Sleep API opt-out option in Settings > Sleep tracking > Automatic sleep tracking > Use Google Sleep API
- Hint on pie views scroll-ability in sleep detail view
- HRV pie chart adjustment - now shows HRV Gain in the middle and HRV before wake in the bottom
- Fix for dismiss button on rating screen
- Screen Score radar chart updated to show all sleep score measures
- Warning on Sonar sensor test about headphones being plugged
- Fixes in last sleep record card on Dashboard in case of short graphs
- Automation event Before Smart Period for those who need to turn their thermostat earlier
- New shortcut to start track for target sleep duration + before bedtime offset
- Fix for fine location requirement when using SleepPhaser on new Android versions to make BT devices visible
- Chinese translations (big thanks!)

## 20210403
- Redesign of Stats, Charts and SleepScore
- Integration with new Google Sleep API for more precise sleep time estimates and automatic sleep tracking with minimal battery impact
- Fix for “Force English” in combination with be-weekly alarm schedules. If you use both options, please check your alarms!!!
- Experimental Google Assistant app actions added (open/start/stop tracking, alarms, dashboard)
- Google Fit/S Health data download/import with process bar notification
- BETA Only: New sleep noise classification neural network - an order larger network with advance architecture for better noise classification
- Option to rename tags in menu - Graphs - long press - Rename tag
- Fix for binaural beats not playing
- Support for unlocking premium through monthly subscription - an alternative to Lifetime license
- Default theme on Android R+ is follow system - fix main screen brought to front by system during theme switching
- Option to set different sleep duration goals for each alarm to support polyphasic schedules
- Ideal sleep duration renamed to Sleep duration goal
- Better normalization of noise chart to handle extreme values
- Support for latest Ads SDK
- New splash screen
- Fix for Snooze snackbar not going away from the alarm screen when dismissed
- Sleep Mask intensity settings is respected
- Support for experimental Wearables e.g. O2Ring, Go2Sleep, Maxim Integrated by ChakaponDen to provide SPO2 and HR data in parallel to another wearable providing activity - this requires the Settings > Wearables > Automatic option
- Reduction in permission for Google Fit
- Default DND mode on Android Q+ is now priority mode
- Fix in walking tag from Samsung Health
- Fix for MQTT freezing during sending events
- Fix for HRV -/+ chart
- Fix for not awake automation event NOT_AWAKE and TRACKING_STARTED
- Warning about NFC CAPTCHA and CAPTCHA cheating protection incompatibility when lock screen is enabled
- Workaround to stop CAPTCHA cheating protection when NFC CAPTCHA is on and screen is locked
- Two-phase bridge search for Philips HUE should work better to find your bridge in some network setups
- Fixes in automation Smart period event
- Silent option in Backup alarm settings is the first prominent option
- Fix in automation starting of foreground service
- Fixes in Ad card to not show multiple Ads at once
- Fix for Goal screen showing up even goal is not finished
- Fix for blurry times on the goal chart
- Fix for a rare crash in Google Fit sync screen
- Automatic sleep tracking tutorial card
- Fixes in selection graph intervals with typing
- Adding deep sleep duration chart to Dashboard
- Adding smart light bridge and lights flow made more clear with an OK button
- Option to enable / disable Oximeter tracking on Smart watches such as Tic Watch 3 Pro (Wear OS), the Wear OS app needs tobe updated to support this
- Sleep tracking button on alarm list now shows when tracking is running
- Support for more efficient messaging with FitBit watches
- Fix crash in app startup in Belorussian localization
- Update in Arabic, Norwegian, Danish, German, Indonesian and more (Many thanks)


## 20210226

- Integration with new Google Sleep API for more precise sleep time estimates and automatic sleep tracking with minimal battery impact
- Experimental Google Assistant app actions added (open/start/stop tracking, alarms, dashboard)
- Google Fit/S Health data download/import with process bar notification
- Fix for binaural beats not playing
- Default theme on Android R+ is follow system - fix main screen brought to front by system during theme switching
- Fix for MQTT freezing during sending events
- Fix for HRV -/+ chart
- Two-phase bridge search for Philips HUE should work better to find your bridge in some network setups
- Fixes in automation Smart period event
- Silent option in Backup alarm settings is the first prominent option
- Fix in automation starting of foreground service
- Fixes in Ad card to not show multiple Ads at once
- Fix for Goal screen showing up even goal is not finished
- Fix for blurry times on the goal chart
- Automatic sleep tracking tutorial card
- Adding deep sleep duration chart to Dashboard
- Adding smart light bridge and lights flow made more clear with an OK button
- Option to enable / disable Oximeter tracking on Smart watches such as Tic Watch 3 Pro (Wear OS), the Wear OS app needs to be updated to support this
- Sleep tracking button on alarm list now shows when tracking is running
- Support for more efficient messaging with FitBit watches
- Fix crash in app startup in Belorussian localization
- Update in Arabic, Norwegian and Danish (Many thanks)

## 20210118
- New beginners’ tutorial card explaining all features and linking to settings
- HRV tracking: See how well does sleep rest your body (supported on: Stresslocator oximeters, Polar OH1 and H10, Some Wear OS devices) more at https://sleep.urbandroid.org/hrv-tracking/
- Fix for a rare issue when the next alarm card does not react to touch
- New Automation dashboard in Settings > Services
* Automation event filter (choose only required events)
* NEW MQTT service (in addition to IFTTT, Tasker, Webhooks and Intents)
- Google Fit: Support for sleep phases and correct awake times with new version of Google Fit client
- Google Calendar:
* fix for repeating holiday skip alarm notification
* fix for skipping alarm one day earlier for holiday
- Backup: Newly import Sleep records also from Google Fit and Samsung Health
- Quick setting tile: double tap to start sleep tracking in battery saving mode, long press to access alarms
- Fixes for distorted lullaby playback and binaural beats not stopping
- Clean up job of junk app files produced by a bug in Android webview, shrinks the app storage size
- Storage size debugging in crash reports
- Option to delete all not tagged noise records
- Fixes in Tradri and Hue smartlight integration
- Lower max color temperature for smartlight sunrise wake up
- WiFi turn off button on Android R leads to settings page (no more WiFi control from app)
- Experimental options under Settings > Noise recording > Input / Output to debug new recording quality issues on 1+
- Fixes for overlapping segments in Google Fit sync
- Fix wrong Google Fit record duration - sync is needed to correct Google Fit records
- Fix for requiring fine location with Polar wearables for sleep tracking
- Changes in how we recognize premium version though in-app purchases (please report any issues)
- Fix for playlist mode “loop single” which always played the first song
- Fix for duplicate Google Calendar Sleep events (old duplicate events must be cleaned manually)
- Updates in Spanish, German, French, Chinese (HK).. big thanks to our contributors!

## 20201010

- Fix in using fallback OGG recording as default, so now MediaCodec M4A should be default again resulting in lower battery consumption
- Fixes in battery consumption when syncing starred noises to media library but there are errors
- Experimental support for SPO2 tracking on TicWatch Pro 3 and maybe few other Wear OS watches
- Fix for Google Fit not syncing - because of missing activity recognition permission
- Fix for a crash on newer Wear OS watches when using pause or stop from the notification on watch
- Fix for IFTTT being disabled and IFTTT key retrieval
- Option to use port number when connecting to Hue or Tradfri bridge manually
- Fixes and fine tuning in screen transitions
- Fix for proper week interval in stats
- Option to not use delayed alarm sound start when snoozing
- Fix for refresh of sleeping droid widget
- Fix crashes in dialog for selecting BT devices
- Fix for snooze limit text layout issues on alarm screen
- Fix for extracting API keys from latest IFTTT website
- Fix for automatic sleep tracking with Sleep Phaser
- Captcha cheating protection tweaks
- Fallback option of QR/Barcode Code. If you loose your code there is hope!
- Bigger Portuguese update (big thanks)

## 20200828
- Brand new CAPTCHA cheating protection:
* to make working make sure to grant the app permission to ‘Draw over other apps’
* This feature won’t let you out of the alarm screen without completing CAPTCHA
* If you are using the CAPCTHA pack with additional CAPCTHA’s please make sure to update first it
- Workaround for Automatic sleep tracking not starting recording or Sonar on Android 11, more details at
https://issuetracker.google.com/issues/162913367
- Fix for keeping alarm states when swiping from recents
- Fix for properly handling week start days (Settings > Personalization) in bi-weekly alarms
- Fix for issue to purchase CAPTCHA anti-cheating motivation wager
- Support for your own Wearable integrations through Tasker or Automate
- Fix for HR not showing for some stable HR value periods
- new in-app review API integration
- new like this app dialog

## 20200804
- Fix for automatic sleep tracking issues because of too sensitive activity recognition
- Fix for white theme to use light navbar
- Sunrise effect using screen-backlight is now default on the alarm screen (turn off in Settings > Alarms > Alarm screen)
- Tracking screen dimming is now by default with clock (turn off in Settings > Sleep tracking > Advanced > Screen dimming)
- Alarm screen background is now black to make it look better on OLED screens
- Another fix for rare longer than real awake times
- Fix for rare awake when using phone mis-detection
- Communication with BT devices rewritten
- Support for Bluetooth Sleep Mask from Happy Electronics
- Fixes for SleepCloud upload/download from cloud
- Fix for clickable location field in Google Calendar
- Optimizing bandwidth on Calendar API
- Fix Lullaby loading on Android 11
- Fix for stopped noise recording when lucid dreaming fails to playback
- Lower threshold for ambient light tracking
- Fix in a rare issue in noise recording finalization
- Fix for not disabling activity recognition when estimates are turned off
- Fix for accumulation of threads when using oximeters
- Fix for Wear OS deprecated messaging APIs which cause a crash on later Wear OS update
- Wear OS targets Android 8.0 - please report any issues
- Fix for too long snooze option on alarm screen
- Fix in best of noises card
- Star on/off icon made more clear
- Fix for tutorial colors in light theme
- More fixes in light graph
- Fixes in light graph
- Fix for showing sleep time estimates twice a day
- Fix for not properly resetting sleep record duration after deleting awake
- Fix for smart light behavior with delayed sleep tracking enabled
- Fix for unwanted vibrations in alarms when using system default ringtone on Pixels
- Fix for morning lark theme on the rating screen (recent regression)
- Fixes in the not before ideal sleep option
- Fixes in Philips HUE support to make sure it is tuning off when sleep tracking starts
- Fix for lost graph labels when deleting any selection
- Fix for very rare ANR when alarm starts
- Fix for a rare issue when Sonar was not used properly in case of disabled sleep noise recording
- Fix for duplicate nap times in Shortcuts
- Longer lullaby force stop times
- Adding support for ChakaponDen 3rd party wearable support for Go2Sleep, Maxim Integration and Garmin
- Experimental support for AmazMod Amazefit watchfaces for PACE, Startos or Verge
- Fix in refund of CAPTCHA cheating wager
- Big update in Farsi (Persian) and Latvian texts and more new translations (Big thanks)

## Version 20200717
- Fix for automatic sleep tracking issues because of too sensitive activity recognition
- Fix for white theme to use light navbar
- Sunrise effect using screen-backlight is now default on the alarm screen (turn off in Settings > Alarms > Alarm screen)
- Tracking screen dimming is now by default with clock (turn off in Settings > Sleep tracking > Advanced > Screen dimming)
- Alarm screen background is now black to make it look better on OLED screens
- Fix for rare awake when using phone mis-detection
- Communication with BT devices rewritten
- Support for Bluetooth Sleep Mask from Happy Electronics
- Fixes for SleepCloud upload/download from cloud
- Fix for clickable location field in Google Calendar
- Optimizing bandwidth on Calendar API
- Fix Lullaby loading on Android 11
- Lower threshold for ambient light tracking
- Fix in a rare issue in noise recording finalization
- Fix for not disabling activity recognition when estimates are turned off
- Fix for accumulation of threads when using oximeters
- More fixes in light graph
- Fixes in light graph
- Fix for showing sleep time estimates twice a day
- Fix for not properly resetting sleep record duration after deleting awake
- Fix for smart light behavior with delayed sleep tracking enabled
- Fixes in the not before ideal sleep option
- Fixes in Philips HUE support to make sure it is tuning off when sleep tracking starts
- Fix for lost graph labels when deleting any selection
- Fix for very rare ANR when alarm starts
- Fix for a rare issue when Sonar was not used properly in case of disabled sleep noise recording
- Fix for duplicate nap times in Shortcuts
- Longer lullaby force stop times
- Adding support for ChakaponDen 3rd party wearable support for Go2Sleep, Maxim Integration and Garmin
- Experimental support for AmazMod Amazefit watchfaces for PACE, Startos or Verge
- Fix in refund of CAPTCHA cheating wager
- Big update in Farsi (Persian) texts and more new translations (Big thanks)

## Version 20200606
- Fix for long waiting times in noise playback in case of a slow SD card
- Recording does not get paused because of lullaby if lullaby does not have a timeout
- Fixes in keeping order in default ordered playlists, indicator of next song and order in playlist screen
- Optional vibrate once wearable connects in Settings > Wearable
- Fix for SleepPhaser short light blink when starting tracking
- Fix for all night long pause with Sleep Phaser when smart light features of the Phaser are OFF
- Fix for rare all nigh long awake times
- Workaround for cases when local backup does not work as external public directory is not writable for the app
- Fixes in light monitoring
- New theme option to follow “Device settings” dark or light
- Order for ordered playlists is now shown in the Ringtone picker screen along with the next song.
- Better headphones detection - ability to detect USB headset and BT routing - useful for Sonar and recording during lullaby and binaural beats mixing into lullaby
- Potential fix for audible Sonar when using Anti-snoring or Lucid dreaming
- Bigger update in Hungarian and Croatian translation
- Fix for recent regression when adding sleep based on time estimates from notification
- Fix for DND mode not reverted properly in special case on Android Q+
- Brand new Google Calendar support with use of new APIs - you may need to reconnect in Settings > Services
- Update in Italian
- Editing graphs now adds shortcuts to easily add sleep after and before the current graph
- Fix for adjusted times when adding sleep records from sleep time estimates
- Fix for rare inability to connect HUE bridge
- Theme-based Navbar color
- Fix for deleting heart rate based awakes when using “Delete awake”
- Fix for rarely showing high ambient light values though out the night even it was dark
- Fix saving your alarm once you confirm “Skip next” on the alarm detailed settings screen - no need to press done
- Fix for duplicate nap times in shortcuts
- Longer forced lullaby timeouts
- Fix for a rare issue when Sonar was not used properly in case of disabled sleep noise recording
- Fix in light graph
- Fix for sleep time estimate notification shown twice
- Farsi translation (Big thanks!)

## Version 20200505
- CAPTCHA Cheating Protection! Allows you to set a wager on not cheating CAPTCHA in _Settings -> CAPTCHA -> Cheating protection_
- Goal wagers are now in-app purchases which can be refunded directly from the app in first 7 days or when completed
- Workaround for time format in text to speech
- Fix for not showing not supported playlists in lucid dreaming, anti-snoring and alarm backup
- Ordered default playlist keeps order so that next alarm starts where the last alarm left it
- Automatic resolution for added sleep times overlapping already existing sleeps
- Fix for sunrise wake up when smartlight is disabled
- Fix for a rare crash in noise playback
- Connection to wearable is confirmed with a single vibe when starting sleep tracking
- Tracking screen asks for BT when airplane mode is enabled and wearable connected
- Fix for anti-snoring vibration preview to work on watch
- Configuring your smart bulbs is now possible without disconnecting from bridge first
- Fix for a race in “Track without” smart watch option when starting tracking which may result in empty graph
- Fix for missing CHANGE_MULTICAST_STATE permission on Android 5-
- Fix for crash when deleting part of graphs (recent regression)
- Fix for asking for permission when doing an data import
- Fix for goal showing failed text in first 14 days even progress is over 100%
- Properly deleting snoring events when shrinking graphs
- Close button on RDI notice
- Fix for sleep time estimates when updating to a new version of the app
- Fix for droid widget sleeping all day long
- HR Wearable choice dialog now allows to choose form a list of devices
- Fix for Wifi dialog occurring on Xiaomi when using smart lights
- Fix for Lucid dreaming headphones only not working in preview
- Fix for snooze though volume buttons if snooze limit is reached
- Fix for sleep apnea link
- Fix for HR tracker connectivity restarting
- Updates in translations e.g. big update in Arabic translation and more

## Version 20200330
- Awake detection improvements - greater hit rate, works also with Sonar and Sleep Phaser! Please report any false positives.
- Copying starred noises to local MediaStore (On devices with scoped storage)
- New App data backup: increases backup size from 5 MB to 25 MB - ought to be enough for anybody 🙂
- Backup: import/export from/to zip file (sleep records, noises metadata, preferences and alarms)
- Backup: sharing of export file though email and other
- Dropping support for Lollipop and below!
- More robust recovery from SleepPhaser connection failure.
- Fix for rare issue with scheduling alarm for 2:XX on the day after day light saving day, such alarms where scheduled for +1 hour
- Little re-design of cards - making them more flat in white theme
- Fix for a loop-hole which allowed to snooze in case of a snooze limit
- Pausing lullaby at alarm, resuming at snooze and stopping at dismiss
- Fix for disconnecting/re-connecting smartlights
- Backup dialog redesigned
- Fix for tracking automatic start if no alarm is scheduled
- Fix for extensive awakes in special cases
- More restart attempts for HR tracking BTLE devices
- Automatic tracking: not starting in the first hour when phone is used
- Fixes in sleep time estimates
- Selected song is shown first in Alarm > Ringtone
- Fix for wearable bug reports on Android 10 - requires add-on update too
- Proper shuffle on alarm playlists - same song is never played twice
- REM detection: No REM is signalized in the first 50 minutes of sleep. Neither via lucid cues nor in the hypnogram. Based on statistical analysis of PSG data. - Improved actigraph normalisation, better dealing with high activity periods.
- Not doing BT discovery when a particular BT Smart device is configured (BT Discovery may cause SleepPhaser disconnects on some devices)
- Fix for Snooze buttons not visible for R-t-L languages
- support for backup of (sleep records, noises metadata, preferences and alarms) though SleepCloud Backup add-on (BETA version required)
- Fix for Undo operation doing nothing in very rare cases
- HR Wearable choice dialog now allows to choose form a list of devices
- Fix for Wifi dialog occurring on Xiaomi when using smart lights
- Fix for Lucid dreaming headphones only not working in preview
- Fix for snooze though volume buttons if snooze limit is reached
- Fix for sleep anpea link
- Fix for HR tracker connectivity restarting
- Fix for droid widget sleeping all day long
- Tracking screen asks for BT when airplane mode is enabled and wearable connected
- Fix for anti-snoring vibration preview to work on watch
- Configuring your smart bulbs is now possible without disconnecting from bridge first
- Fix for a race in “Track without” smart watch option when starting tracking which may result in empty graph
- Fix for asking for permission when doing an data import

## Version 20200228
- IMPORTANT Fix for missing sleep sessions in Google Fit and Samsung Health, please go to Settings > Services and resync to make sure all data is in the service!
- Experimental IKEA Trådfri support in Settings > Smart light
- Prevent escaping CAPTCHA now works on all screens
- Sensitivity settings for awake detection in Settings > Sleep tracking > Awake detection
- Brand new documentation and documentation links across most screens in the app, look for (?) icons
- Option to force time format 24 / 12 / 12 with AM/PM in Settings > Misc > Localization
- We are switching to Dashboard by default even for legacy users - you can get back to tabs using Settings > Personalize > Home screen > Tabs.
- Bedtime card much more useful with access to next alarm and dismiss of snoozed alarms
- Goal card now shows next target to keep on track
- Sleep tracking in progress indicator on the FAB (Big thanks to Robin)
- Red warning for alarm more than day away on tracking screen
- Rewarded Ads to extend trial period are back
- Fixed for sleep time estimated notification not shown, or shown if it should not
- Fix for Lucid dreaming preview breaking noise recording
- More preferences are now shown in Search - like Lucid dreaming or Jet-lag prevention which were missing
- Charts card in dashboard now respects last selected period in the graphs screen (limited by 14-90 days range)
- Fix for Flip to pause when using wearables
- Anti-snoring icon in graphs
- Alarm starts won’t stop lullaby - it will get stopped at tracking stop or dismiss
- Visual refresh of alarm dialog
- Fix for issue with automatic sleep tracking when alarm is not scheduled.
- Fix for resetting smartlight connection
- Fix for long awake times over whole sleep period
- Fix for crashing regression on older Android
- Fix for recent regression in sleep regularity goal
- Fixes in layout with low DPI
- Fix for checking charging with Automatic sleep tracking + Sonar
- More restart attempts for HR tracking BTLE devices
- Configurable loop repeat for anti-snoring sound and vibrations
- Smaller time-picker to fit in the split screen mode
- Fix for not showing Spotify when choosing a ringtone for lucid dreaming and anti-snoring
- Updates in many different languages (big thanks to our contributors!)

## Version 20200102
- Last sleep card now shows all your sleeps for the day
- Many improvements in Goals: advice on next target, sqrt guideline, better use of space in charts
- Better scheduling of sleep times suggestions - ideally just after expected sleep time
- Awake: Enforce 5 minutes minimum and improved activity data aggregation during awake phases
- More options for Lucid dreaming
- Fix for a specific native crash on Pixel 1 Android 10
- If no theme is selected in Setting > Misc the app does a dark theme by default if system wide dark mode is on, otherwise theme is automatic based on time of day
- Settings cleanup: Misc category divided into Privacy, Personalization, Stats and other categories
- Option to always make alarm full screen in Settings > Alarm > Snooze and Dismiss
- Starting screens from background even on Android Q if permission to draw over other apps is granted
- Option to allow headphones only mode for anti-snoring and lucid dreaming
- Ability to reset noise storage path to default
- Help button in Settings
- Graphs color palette can now be changes directly from graphs detail menu
- Red delete button on alarms
- Alarm revert button is shown only when it does something
- Fix for LOL Captcha to properly silence alarm to not affect sound detection
- Force black navbar color on Samsung
- Day cut off option is back in Settings > Sleep > Stats > Advanced
- Fix for a rare crash in alarm screen
- Fix for Tasker start tracking issue
- GET_ACCOUNTS permission is no more needed
- Snooze snackbar in addition to notification to easier snoozed alarm dismiss
- Fix for skip next alarm from alarm settings screen not cancelling snooze
- Fix for snoring text size when sharing graphs
- Fix for app icon in recent to use dynamic icon
- Fix for some non-English text in Force English
- Disabling Settings > Awake > Light will also turn off the orange line in graphs
- Fix for missing body sensors permission in production
- Updates in Romanian, Portuguese, Italian, Korean, Portuguese, Danish, Spanish, Ukrainian, Hungarian, German… (Big thanks to our contributors)
