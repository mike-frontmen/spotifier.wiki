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
- Extension waits for spotify to be fully loaded
- Extension shows page action icon (spotifier icon appears)
- Extension watches the play/pause button
- User plays a track
- Extension pauses the player
- Extension resets the current track (prev button)
- Recorder gets the track info by the trackID
- Recorder starts recording the audio input in "recordings"
- Recorder sends a signal to the Extension to start playing
- Extension starts watching the track duration time left field
- When the time left field is at 0:
  - Extension pauses the track
  - Extension sends a signal to the Recorder to stop recording
  - Recorder stops recording
  - Recorder gets the cover artwork
  - Recorder attaches the id3 metadata (name, artist name, cover image, etc.) 
  - Recorder moves the recorded audio file in "complete"
  - Recorder sends signal to the Extension to start playing the next track (and the process repeats)