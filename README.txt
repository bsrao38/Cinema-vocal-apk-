CINEMA VOICE PRO V2.1 — PLAYBACK REPAIR

Upload/replace these three files in the ROOT of your GitHub Pages repository:
- index.html
- manifest.json
- sw.js

Commit to main and wait for Pages deployment. Reload the site in Chrome. If the old version remains cached, close the installed PWA/tab, reopen the HTTPS site, and reload.

Playback repair:
- Every take now has a dedicated "Play take (Web Audio)" button.
- The app decodes the recorded audio into an AudioBuffer and plays it through the Web Audio output, independent of the native HTML audio player.
- The standard browser audio player and Download take remain available.
- If the audio cannot decode in the browser, download the take and open it in the phone's music player.

Other V2 features remain: live EQ, compressor, convolution reverb, delay, instrumental playback mixed into recording, processed recording and WAV export.

Use wired earphones. Check phone media volume and Bluetooth output route. Browser microphone/audio playback requires HTTPS and user interaction.
