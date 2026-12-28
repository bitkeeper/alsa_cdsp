# Changelog

This plugin was created by [@scripple](https://github.com/scripple), based on
bluez-alsa. The changes below were made by contributors since scripple's last
version (v1.1.0).

## v1.3.1 - 2026-12-28
- Report an underrun (XRUN) from the delay callback. Players that wait for the
  delay to drop before writing again, such as shairport-sync, could hang
  at the start of a session without playing anything. (#3, Gjuju)

## v1.3.0 - 2026-10-11
- Keep the audio stream to CamillaDSP frame-aligned when playback is stopped.
  Stopping in the middle of a write could cause permanent loud noise,
  especially with formats such as S24_3LE. (#2, Mike Ovsiannikov)

## v1.2.0 - 2022-07-25
- Sync with a newer bluez-alsa version (2022-07-08). Fixes XRUNs during long
  playback after a kernel upgrade, and `snd_pcm_avail` reporting.
  (#1, bitkeeper)
- Use the original delay calculation at the start of playback, then switch to
  the bluez-alsa one, to avoid artifacts on pause/play. (#1, bitkeeper)
