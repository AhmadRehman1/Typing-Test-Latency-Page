# Typing & Latency Tester

A typing speed test and keyboard reaction-time test that runs entirely in the browser. No sign-up, no server - results are saved locally on your device.

## Features

**Typing speed**
- Short, medium and long passages, plus a 120-second timed mode
- Live WPM and accuracy while you type, with a WPM-over-time chart at the end
- Personal best WPM saved between visits
- Tab or Esc to restart

**Key latency**
- After a random delay a key appears on screen, and you press it as fast as you can
- 20 attempts per round, measured with `performance.now()`
- Pressing too early is caught and doesn't count
- Average, min and max reaction time, plus a distribution of your attempts

**History**
- Trend charts for WPM and average latency over your last 30 sessions
- Best scores and a log of past sessions, stored in `localStorage`

It also works as an installable web app (PWA) with offline support via a service worker.

## Running it

No build step or dependencies. Open `index.html` in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

then go to http://localhost:8000. (A local server is needed for the service worker to register.)

## Files

```
index.html          page structure
style.css           styling
app.js              typing test, latency test and history logic
service-worker.js   offline caching
manifest.json       PWA manifest
```
