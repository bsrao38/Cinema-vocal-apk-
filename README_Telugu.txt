CINEMA VOICE STUDIO V3 — INSTALL / UPDATE

ZIP లోని ఫైల్స్:
1) index.html
2) manifest.json
3) sw.js

GitHub Pages repository root లో ఈ మూడు files upload చేసి పాత files replace చేయండి. Commit changes చేయండి. GitHub Pages URL:
https://bsrao38.github.io/Cinema-vocal-apk/

ఫోన్‌లో:
1. Chromeలో URL తెరవండి; HTTPSలోనే mic permission ఇవ్వండి.
2. FIFINE K669Bను OTGతో కనెక్ట్ చేయండి.
3. Refresh microphones నొక్కండి.
4. Audio inputsలో USB Audio / External microphone కనిపిస్తే దాన్ని ఎంచుకోండి.
5. Connect microphone నొక్కండి. మీటర్ కదలాలి.
6. Start recording → Stop → Playback → Download recording.
7. కొత్త version load కాకపోతే Chromeలో site data/cache clear చేసి మళ్లీ తెరవండి; Home Screen PWAని కూడా close చేసి reopen చేయండి.

ముఖ్యమైన పరిమితి:
Android Chrome/PWAలో USB micను browser enumerate చేసి అందిస్తేనే ఈ యాప్ ఉపయోగించగలదు. Camera appలో USB mic పని చేయడం మాత్రమే Chromeలో కూడా అది తప్పనిసరిగా కనిపిస్తుందని నిర్ధారించదు. OS/browser దాన్ని expose చేయకపోతే webpage దాన్ని force-select చేయలేదు. నిజమైన Vivo V29 Pro + K669B పరికర పరీక్ష లేకుండా zero-complaint/100% guarantee ఇవ్వడం సాధ్యం కాదు.

Recording:
ఈ version processed audio chain (high-pass, EQ, compressor, reverb, echo) ను MediaRecorderతో record చేస్తుంది. ఫైల్ browser support ఆధారంగా WebM/Opusగా download అవుతుంది; WAV export ఇంకా ఇందులో లేదు. Monitoring default OFF; earphones వాడినప్పుడు మాత్రమే ON చేయండి.
