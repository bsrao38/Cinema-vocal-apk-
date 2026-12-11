CINEMA VOICE PRO V2.0

Upload index.html, manifest.json and sw.js to the ROOT of your existing GitHub Pages repository.
Commit changes to the main branch. Then wait for GitHub Pages to redeploy and reload the website in Chrome.

V2 features:
- Web Audio API live processing chain: low shelf, presence EQ, air EQ, compressor, convolution reverb, delay/feedback, master level.
- Records the processed audio graph (not only the raw mic).
- Optional instrumental file playback mixed into the recording.
- Session takes with playback/download.
- PCM WAV conversion/export from the processed recording.
- Responsive mobile UI and PWA starter files.

Important:
- Must be served over HTTPS (GitHub Pages is HTTPS).
- Android Chrome + Web Audio/MediaRecorder support required.
- Grant microphone permission. Connect FIFINE using OTG before enabling mic.
- Use wired earphones. Avoid monitoring through phone speaker to prevent feedback.
- Recording is browser-dependent. MP3 export, pitch correction, multitrack editing and professional mastering limiter are not included yet.
- The WAV file is a PCM conversion of the processed browser recording; it is not a loudness-normalized commercial master.
- Effects settings are starting points. Adjust for your voice, room and microphone; excessive reverb/compression may reduce clarity.
