# Meld Together

A modified build of [Meld](https://github.com/FrancescoGrazioso/Meld) (GPL-3.0) where
**Listen Together guests have the same music controls as the host**. Only Listen Together
was changed; the rest of the app is the same as Meld 0.9.2.2.

## Download

Get `Meld-Together.apk` from the [Releases](../../releases) page and install it
(allow "install unknown apps"). It installs next to the normal Meld app as "Meld Together".

## What changed (2026-12-03)

- Guests can pick and play any song, play/pause, skip, seek and add, remove or reorder
  songs in the queue. It plays for everyone, the host included, with no permission.
- Removed the "Suggest to host" option, the "Auto-approve song suggestions" setting and
  the host's "Pending suggestions" list. A suggestion sent by another app is accepted at once.
- The default Listen Together server is `wss://meld-together-server.onrender.com/ws`,
  running [meld-together-server](https://github.com/Indujja/meld-together-server), a
  modified metroserver that accepts guest playback. The public servers still refuse it.
- Still host-only: approving joins, kicking, transferring the host role.

Everyone in a room should use Meld Together, and the host must: a guest on the normal
Meld app can follow along but cannot control the music.

## Build

Release build: `./gradlew assembleFossRelease` with JDK 21, plus
`METROLIST_APPLICATION_ID=com.meld.app.together` and `METROLIST_APP_NAME="Meld Together"`.
The release APK is unsigned; sign it with your own key (zipalign + apksigner).
