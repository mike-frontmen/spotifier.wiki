# A new recording workflow

## Timeout workflow
- User plays a track (presses play / pause button)
- Extension -> Server ('play-track', trackData)
- Server -> Extension "pause track" && "press prev track button"
- Server -> Get track info (for duration)
- Server -> Start recording && setTimeout with duration of the track
- Server -> When setTimeout track timer is triggered, stop recording

## Spotify player watch duration workflow
- User plays a track (presses play / pause button)
- Extension -> Server "play-track signal and send trackData"
- Server -> Extension "pause track" && "press prev track button"
- Extension -> setInterval with check the time-left field
- Extension -> if time-left field === 00:00 -> press pause button
- Extension -> Server "stop recording" (repeat process for the next track)

## Final workflow
- Extension waits for the player to be fully loaded
- Extension shows page action icon (spotifier icon appears)
- Extension watches the play/pause button