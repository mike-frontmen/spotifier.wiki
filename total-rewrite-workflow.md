# Total rewrite workflow

1. The extension listens to the play pause button
2. User plays a track
3. Extension pause the track
4. Extension sends the trackID + 'start-recording' message to the Recorder
5. Recorder starts recording
6. Recorder sends 'started-recording' message to the Extension
7. Extension plays the track

- During this process, the Extension listens if a new track is beeing played, which triggers the whole process over again.