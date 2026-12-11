CINEMA VOICE PRO — V1.0 BETA

Included:
- Android-friendly responsive studio interface
- Microphone permission and audio input selection
- Live input level meter
- Original vocal recording with MediaRecorder
- Playback and download of individual takes
- Cinema / Romantic / Powerful / Clean preset controls
- PWA manifest and service worker starter

Important V1 limitations:
- The first version records a clean microphone take. The tone/reverb/delay controls are UI preset controls, not yet rendered into the exported recording.
- No AI pitch correction, multitrack mixing, instrumental import, or mastered WAV export yet.
- For microphone access and PWA installation, deploy over HTTPS (for example GitHub Pages). Open in Chrome on Android.
- Connect FIFINE through OTG before opening the app; grant microphone permission. Use wired earphones to avoid feedback.

Next build priorities:
1. Real-time effects routed to monitoring and recording
2. Multitrack instrumental import and vocal alignment
3. Offline render/export (WAV + MP3)
4. Pitch correction and mastering chain
5. Android APK wrapper after PWA testing.
