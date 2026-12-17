# Flux

## Getting started

Start the add-on and choose **Open Web UI**. Only administrators of Home Assistant can open it.
Invite yourself and anyone else by a username of their choice, or by email address if they already
have an account with one. Each invitation shows a code once: type it in when signing up, or signing
in, to one of the Flux apps with exactly that name. A username belongs to one person across all of
Flux, so if it turns out to be taken, invite them again by another. It can't be changed later.

## Options

- `data_dir`: where Flux keeps everything. Use **Storage location** on the dashboard to move files
  that are already there.
- `scan_dirs`: more folders to index. Files in them are found if a folder in their path is the email
  address of someone who has signed in, as in `/share/me@example.com/Photos/`, or their username
  directly inside a folder called `users`, as in `/share/users/alex/Photos/`.
- `house`: what the people you have invited can do with the Home app, at home and away. To choose
  something else for one person, use the **Home** menu by their name on the dashboard.
  - `devices` (the default): see and use lights, plugs, heating, blinds and scenes, and lock doors.
    Nothing unlocks a door, or opens a garage or gate. Scenes that would are left out.
  - `everything`: unlocking and opening too.
  - `lights`: only lights, and scenes with nothing else in them.
  - `off`: the Home app doesn't work.

Home Assistant's own backups include Flux if `data_dir` is in a folder they include. To replace the
computer that Home Assistant runs on, restore one of those: everybody stays signed in.

**Backup and moving home** on the dashboard makes a backup of only people's files, of everyone or one
person, as an ordinary zip that can be opened without Flux. It has their files, whom they are shared
with, and who is in their photos. One of everyone also has the folder that the household shares. It
leaves out the trash, download links and sign-ins, isn't encrypted, and isn't made by itself on a
schedule.

Restoring never changes or deletes what is there. Files deleted since then come back, and a file that
has changed since gets the older version next to it, with "from backup" in its name. If a restore is
interrupted, do it again and it carries on.

### Taking somebody to another Home Assistant

1. On the dashboard here, choose the person and **Back up now**.
2. Copy the zip to `/share/flux-backups` on the other one, such as with the Samba add-on or a USB disk.
3. Restore it on the dashboard there.
4. Invite them there **with the same username or email address**. They sign in with the code and their
   existing password, and their files are waiting.
5. Once they have checked that everything is there, remove them here. Their files here are kept.

What they shared with somebody by name is shared again if that person is there too. What was shared
with everyone at home isn't, as that would be other people. For the same reason, the folder that the
household shares is only restored at another home if you choose **Household folder** yourself.

## Home and away

At home, the apps talk straight to this add-on on port 3589, encrypted. Away from home they go through
the Flux relay. Traffic is encrypted to and from the relay, but whoever runs the relay could read what
passes through it.

### Notifications from the Home app

Anybody can ask the Home app to tell them when a door, garage or gate has been open or unlocked for a
while, or when a machine has finished. Only things they can see themselves are mentioned. The text, such
as "Back door unlocked for 20 minutes", goes through the Flux relay and then Apple or Google, who could
read it. Nothing is sent for people who haven't turned it on.

### Links for people without an account

A link made in the Files app works for anybody who has it, until it runs out or is switched off, so give
it a password if it matters who that is. The file comes from your Home Assistant by way of the relay, so
both have to be running, and big files take as long as your connection at home takes to send them. The
link stops working if the file is deleted, or if the person who made it is removed.

## Moving from a Flux add-on installed from another address

Home Assistant treats it as a different add-on, so nothing is carried over by itself.

1. Make a backup, and note the old add-on's options and the storage location on its dashboard.
2. Stop the old add-on, and turn off **Start on boot** for it. Both can't run at once.
3. Install this one, and set `data_dir` and `scan_dirs` to the same folders **before starting it**.
4. Start it, and invite each person again with the same username or email address as before. Their files are still
   there. They sign in with the new code and their existing password.
5. Once everything is there, uninstall the old add-on.

## Third-party parts

Objects and faces in photos are recognised on your own machine with YOLOv8 models by Ultralytics
(AGPL-3.0) and a FaceNet model. Recordings are transcribed with OpenAI's Whisper (Apache-2.0), which
is downloaded the first time it is needed.

PDFs are read with Poppler (GPL-2.0 or later), and scanned pages with Tesseract (Apache-2.0), both as
packaged by Debian.
