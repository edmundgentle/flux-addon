# Changelog

## 2027.1.1

- Ready for the new News app: it fetches the websites that you follow, puts the same story from several of them
  together, and chooses up to 15 for now. It has a list of local and national websites to start with. Nothing is
  fetched until somebody follows one, and there is no account or service in between.
- The Flux app shows the first of today's stories, and its search looks through the headlines.
- Search for people together with something else, such as "Barney and Ann at the beach".
- Words in photos can be searched for, such as those on a receipt, a sign or a router's label. Photos that look as if
  they have writing in them are read on your Home Assistant in the background, which can take a while.
- Find photos that look like one you have, from the Flux app.
- A search for the name of somebody who isn't in your photos no longer finds photos of other people.
- A search says which page of a PDF the words are on. PDFs you already have are read once more for this.
- The Home app understands more washing machines, dryers and dishwashers, such as those of Bosch, Siemens and Neff, and
  no longer takes their doors for ways into your home.
- Flux has a new icon in the sidebar of Home Assistant.

## 2026.12.16

- The Weather app and the Flux app show the weather where you are, if you let them know. Your Home Assistant is
  told roughly where that is, to look up the forecast, and doesn't keep it.
- Flux can make backups automatically, each night or week, and keep as many as you say. Home Assistant
  tells you if one fails. A backup can have a password, which encrypts the files in it.
- Every new backup is read back before it is kept, and before older ones are deleted. You can check any
  backup again from the dashboard.
- The dashboard has a Health page: how full the disks are, what is still to be looked at, which files
  couldn't be read, and whether the last backup worked.
- HEIC photos, as iPhones take, are recognised like any others: what they show, and who is in them. Those
  you already have are looked at in the background, which can take a while.
- The Photos app finds photos you have twice, and you choose which to keep. Nothing is deleted by itself.
- Scans in French, German and Spanish are read properly, and are given names in their own language. Those
  you already have are read again once.
- Changes that others make in network folders are found each night.
- Home Assistant has entities for the space left, the last backup, the relay and the files still waiting.
  With the MQTT integration they are a device, which you can rename and put in an area.
- Home Assistant also tells you when a disk is nearly full, or the disk with the files is missing.
- The Files app suggests reminders from documents in French, German and Spanish too.
- The Files app shows what your bills come to, by who sends them, and which have gone up. Your Home Assistant
  reads them itself, from documents in English, French, German and Spanish.
- The options have names and explanations, in English, French, German and Spanish.
- New homes keep files in /share/flux, so that they don't make every backup of Home Assistant's settings
  larger. Homes that are there already stay as they are.
- Flux runs in an AppArmor profile of its own, which keeps it away from Home Assistant's own files.
- Your calendar and contacts can be added to an iPhone's, a Mac's, an Android phone's or Thunderbird's own
  apps, and changed there too. Flux's apps have "Use in other apps" on your account page for it. Each
  device gets a password of its own, which opens nothing else, and which you can stop at any time.
- Automations in the Home app can have conditions, such as only after dark or only if somebody is at home. They and
  reminders can go by you getting home or leaving, once you are linked to a person on the dashboard.
- The Home app shows cameras, to the people you allow under **Home app** on the dashboard. That is nobody until
  you do. It can say when somebody rings the doorbell.
- The Home app chooses music, shows energy by day, week and month with its cost, says what the last wash used, and
  knows humidifiers, water heaters, mowers, sirens and alarms. It can set an alarm that needs no code, and
  never turns one off.
- Turn on Watchdog on the add-on's page to have Flux restarted if it stops answering.
- Home Assistant's backups no longer include what Flux can download or make again, so they are smaller.
- Your phone can tell you when somebody else changes a shared note or list, or adds, moves or cancels a shared
  event. Turn it on in the app, under your account. It never says which one, as it goes through Apple or Google.
- The Weather app shows official warnings of severe weather, in most of Europe, Israel and the United States, and
  can send you a notification of one at home. The Flux app shows the dangerous ones. Your Home Assistant fetches those
  of the whole country, so nobody is told where you live.
- The Weather app says how much warmer or colder it is than yesterday, and how warm your rooms may get tomorrow, once it
  has seen two weeks of them. In some countries it has the quality of the air, pollen, and rain in the next hour.

## 2026.12.15

- The Photos app has a map of where your photos were taken. Tap a pile of them to see them.
- The Passwords app can show the icons of websites instead of letters. Your Home Assistant gets them from
  the websites, only for apps at home and only once you switch it on.
- The Passwords app can look for leaked passwords every week, and at each new one, and remembers what it
  found after locking. It is off until you switch it on.

## 2026.12.14

- Send a link to a photo album, from the Photos app, to somebody without an account. They see your own
  photos in it, but not where they were taken, which camera took them or the names of who is in them. You
  choose how long the link lasts, can give it a password, and can switch it off at any time.
- An automation in the Home app can tell whoever is home, rather than only you. An administrator first
  says who is who on the dashboard, under Users. Nobody is shown who is at home, and everyone can turn
  these messages off.
- Make scenes in the Home app, from how things are now or as you choose, and change or delete them there.
  They are Home Assistant's own scenes, and never have a lock, a door or an alarm in them.
- The alert that it is about to rain says which windows and doors are open.
- Have the house do something before an event in your calendar, such as warming the study before a class.
- Reminders, automations and what a device has been doing work in the Home app when you are away from
  home as well.
- PDFs have a small picture of their first page in the Files app.
- The Files app suggests a name, and a folder, for scans and other PDFs whose names say nothing. It is
  worked out on your Home Assistant from the words in them, and nothing is renamed until you say so.
- The Files app has a binder for the manuals, warranties, receipts and policies of your home. What is in
  it about a device is on that device's page in the Home app too.
- A person, event, note, photo or file in the Flux app says what else has to do with it, and why: people
  named in it, notes about them, or photos from the same day and place. So do the
  apps that they are kept in.
- In the Flux app, tick things off a list from its card, put the cards in your own order under What to
  show here, and call, message or email somebody from their page.
- Select several notes, people, logins or events to do something with all of them at once.

## 2026.12.13

- Share a photo album with everyone at home, from the Photos app. Others can add photos of their own,
  and nobody can show a photo that isn't theirs. Taking a photo out, or no longer sharing the album,
  ends it at once.
- Ask for files, from the Files app: a link with which somebody without an account can put files in
  one folder of yours. They can't see what is in it, or change or replace anything. You choose how long
  the link lasts and how much it takes, and can give it a password.
- Earlier versions of notes and files are kept for 30 days, and can be looked at and put back.
- Automations in the Home app: something to do at a time, at sunrise or sunset, or when a device does
  something. They never unlock or open anything.
- More of the house in the Home app: what sensors say, televisions and speakers, and what a device has
  been doing. It can warn you of rain and frost.
- Alerts come in the language of the Home app on each phone: English, French, German or Spanish.
- Faces in photos are recognised by the photos of the household's contacts too.

## 2026.12.12

- The weather, for the new Weather app and for searches in Flux: now, the hours ahead and the next
  days, at home and at places each person keeps. Forecasts come from MET Norway.
- Choose who can invite people to the home from the Flux apps, on the Permissions tab. They then
  find "Invite someone to this home" under Account in any app. An invite to an email address is
  emailed with a link; for a username, the app shows a code to pass on.
- Choose where Flux keeps its files, and where backups go, by picking a folder rather than typing
  one. USB drives and network storage that Home Assistant has added under Media or Share are listed
  by name, with how much space each has free. The Users tab says which disk Flux's files are on.
- Sizes on Flux's page are counted in thousands, as disks are sold, so a 2 TB drive shows as 2 TB.
- Bringing notes in from Google Keep no longer sometimes attaches the note's own file in place of its
  picture.

## 2026.12.11

- Bring your things in from Google. Someone new to Flux is offered it when they first sign in to
  any of the apps, and anyone can find it later under Account, "Bring things from Google". The app
  explains how to ask Google Takeout for a copy, then sends the zips to Home Assistant, which files
  Google Photos (with albums, favourites, dates and places), Contacts, Calendar, Keep and Drive
  where each Flux app keeps them. What is already in Flux is left alone, and the zips are deleted
  once they have been brought in. Big exports are quickest from the Flux app on a computer at home.
- Cloud backup, for people on the Flux plan that includes it. Each person turns it on, with a
  password of their own, on fluxapps.io or in the apps; their files are locked with it before they
  leave Home Assistant. The Backup tab shows who is backed up and when it last ran.
- Faces are found and grouped more carefully: small, blurry faces and people in the background are
  no longer suggested, and faces are found all through a video rather than only at its start.
  Faces grouped before are tidied up by the same rules, keeping every name.

## 2026.12.10

- A washing machine, dryer or dishwasher that has finished still says so for up to six hours, even
  once it turns itself off or goes offline. It used to go back to Off a few minutes after finishing.
- Searching photos for somebody's name finds the photos they are in, rather than photos of people
  who look like them, such as their family. They need to be named in Photos, under People.

## 2026.12.9

- Flux's page in Home Assistant is now in tabs: Users, Permissions, Backup and Settings.
- How much space each person uses goes from most to least, with each app's folder in that app's
  colour.
- Browsing people's files from the page is gone. It was only there for finding faults.

## 2026.12.8

- Choose who can add devices from the Home app. Open Flux from its page in Home Assistant, and
  under Home app, tick "Can add devices" for them. Nobody can until you do.
- What each person can use in the Home app is chosen there too, rather than in the list of users.

## 2026.12.7

- Add Matter devices from the Home app, without going into Home Assistant: open the menu and tap
  Add a device, then scan the code on it. Only administrators of Flux can.
- On Android, your phone sets the device up on your Wi-Fi itself. On an iPhone, Home Assistant
  does, which for a new device needs Bluetooth on the computer it runs on. Devices already set up
  in another app can be shared to Flux from that app with a new code.
- Home Assistant's Matter integration needs to be added first. If it isn't, the app says how.

## 2026.12.6

- Videos show a picture from near their start, rather than just "MP4". Your Home Assistant makes it,
  and the video stays where it is.
- In the Home app, a room's scenes are named without the room, so "Dining Bright" in the dining
  room is just "Bright".

## 2026.12.5

- Photos are given tags for what they show, such as a beach, a sunset, a birthday, skiing or a roast
  dinner, rather than only the everyday things in them. The model that does this runs on your own
  Home Assistant: it is downloaded (210 MB) when the first photo is added, and no photo leaves it.
- Search for photos by describing them, such as "dogs playing on the beach" or "kids on a bike",
  even if nothing in their names or tags says so.
- The photos you already have are looked at again in the background, newest first. On a small
  computer such as a Raspberry Pi this can take a day or more for a large library.
- The everyday things in photos are recognised more often, and mistaken less.
- A dark photo is no longer tagged as taken at night just for being dark.

## 2026.12.4

- Ready for the new version of the Home app. Each person can rename, hide and put devices in order for
  themselves, without changing them for anybody else.
- The Home app can show what something has been doing lately, such as each phase of the washing.
- A washing machine or dryer is one thing in the Home app, with its phase, the time it has left, its
  programs, and its buttons such as Start and Pause, rather than a tile for each part. Buttons on
  anything else, such as a gate, are still left out.
- Groups of lights say which lights are in them, so that the Home app can switch a room's lights
  together without showing the group as well.

## 2026.12.3

- Searching for "dogs" finds photos of a dog, and the other way round. Other singulars and plurals, such
  as "beach" and "beaches" or "person" and "people", find each other too.

## 2026.12.2

- Ready for the new version of Photos, which can keep folders on a phone or computer in sync. Photos and
  videos keep the date and place that the phone knows, even if the file doesn't say.
- New MP4 and MOV videos are found by when and where they were filmed, like photos.
- The Notes app can name the place where a note was written. Your own Home Assistant looks it up, so no
  other service is told where you are.

## 2026.12.1

- Versions now go by year, month and release in that month. This one follows 1.0.34.
- Ready for the new Home app: the lights, heating, locks, blinds and scenes of Home Assistant, at home
  and away. Everybody you have invited can see and use them. Unlocking, and opening garages and gates,
  is left out unless you set the new `house` option to `everything`; `lights` allows only lights, and
  `off` turns all of it off.
- Choose on the dashboard what each person can do with the house, such as only the lights for a child.
- The Home app can pin favourites, change the colour and warmth of lights, and send notifications when
  the garage is left open, a door is left unlocked or the washing is done.
- Back up people's files from the dashboard, restore them, or take them to another Home Assistant.
- Invite people by a username instead of an email address. Nothing changes for anyone who has one.
- The Files app can make a Household folder, which everybody at home can see and change.
- The Files app can make links that let somebody without an account download a file. They last up to 90
  days, can have a password, and can be switched off at any time.
- Flux notices renewal, expiry and payment dates in documents, for the Files app to offer to put in the
  calendar. Nothing is added without asking.
- The Flux app can show photos taken on this day in earlier years.
- New people no longer get an empty Documents folder, as files go in Files.
- Photos taken at a landmark, such as a castle, museum, bridge or famous statue, are named after it and
  can be found by it. Photos you already have are looked up again once after this update.

## 1.0.34

- Search looks inside PDF, Word, Excel, PowerPoint and other documents, and shows the part that
  matches. Scanned PDFs are read too, in the background. Documents you already have are read once
  after this update, which can keep a small machine busy for a while.
- Ready for the new Files app: moving and renaming, a trash that keeps things for 30 days, and files
  too large to send in one go.
- Photos can be found by the town they were taken in, as well as the neighbourhood.

## 1.0.33

- iPhone photos (HEIC) get small versions too, so grids with them load faster.
- If the connection to the Flux relay stalls while it is being made, Flux now gives up and tries
  again instead of staying offline.

## 1.0.32

- Inviting someone now gives you a code to pass on to them. Invitations from before have to be sent
  again.
- People can be removed from the dashboard. Their files are kept.
- Only administrators of Home Assistant can open the dashboard.
- If the disk with Flux's files is missing, Flux waits for it instead of starting empty.
- Damaged photos and recordings can no longer stop the add-on.
- Faster photo grids, with small versions of photos.
- Flux no longer mounts disks itself. Add them under **Settings > System > Storage**.
