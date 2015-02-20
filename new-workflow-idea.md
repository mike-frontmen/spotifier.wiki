This might be a better recorder flow:

- Webplayer - user plays a track
- Webplayer -> server ('start-playing' + track info)
- Server -> webplayer ('pause-player')
- Webplayer pauses the track (this should happen almost instantly!!!)
- Server -> get track info from spotify + calculates the duration
- Starts timer + recording
- Timer stops, stop recording
- Next track (repeat process)