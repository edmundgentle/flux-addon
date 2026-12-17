# Changelog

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
