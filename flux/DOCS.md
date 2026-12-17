# Flux

## Getting started

Start the add-on and choose **Open Web UI**. Only administrators of Home Assistant can open it.
Invite yourself and anyone else by email address. Each invitation shows a code once: type it in when
signing up, or signing in, to one of the Flux apps with that email address.

## Options

- `data_dir`: where Flux keeps everything. Use **Storage location** on the dashboard to move files
  that are already there.
- `scan_dirs`: more folders to index. Files in them are found if a folder in their path is the email
  address of someone who has signed in, as in `/share/me@example.com/Photos/`.

Photos, files and the search index are part of your own storage. Back up the folder in `data_dir`.

## Home and away

At home, the apps talk straight to this add-on on port 3589, encrypted. Away from home they go through
the Flux relay. Traffic is encrypted to and from the relay, but whoever runs the relay could read what
passes through it.

## Moving from a Flux add-on installed from another address

Home Assistant treats it as a different add-on, so nothing is carried over by itself.

1. Make a backup, and note the old add-on's options and the storage location on its dashboard.
2. Stop the old add-on, and turn off **Start on boot** for it. Both can't run at once.
3. Install this one, and set `data_dir` and `scan_dirs` to the same folders **before starting it**.
4. Start it, and invite each person again with the same email address as before. Their files are still
   there. They sign in with the new code and their existing password.
5. Once everything is there, uninstall the old add-on.

## Third-party parts

Objects and faces in photos are recognised on your own machine with YOLOv8 models by Ultralytics
(AGPL-3.0) and a FaceNet model. Recordings are transcribed with OpenAI's Whisper (Apache-2.0), which
is downloaded the first time it is needed.

PDFs are read with Poppler (GPL-2.0 or later), and scanned pages with Tesseract (Apache-2.0), both as
packaged by Debian.
