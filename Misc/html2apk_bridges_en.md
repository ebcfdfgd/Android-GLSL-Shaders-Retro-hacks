# HTML2APK Bridges v31 (Developer Reference)

The app runs an HTML page inside Android WebView (`targetSdk 28`, `minSdk 23`). Bridges are available on `window.A` in both the exported app and preview.

## General Rules
- `window.A` does not exist in regular browsers, so check first: `if (window.A) { ... }`
- Arguments are strings, numbers, and booleans only. Pass objects with `JSON.stringify`, and parse JSON return values with `JSON.parse`.
- Pass all listed arguments (no default values); pass `""` for optional strings.
- Async operations return results to `onNative(name, data)`. On error, `data` usually contains `error`, and may be `null` if file picking is canceled.
- The `Studio` library is separate from `window.A` and requires the script tag listed in its section.
- Permissions (storage, camera, microphone, location, APK install) are enabled in project settings before exporting.
- Camera, microphone, and location use standard web APIs (`getUserMedia` and `navigator.geolocation`).

```js
function onNative(name, data) {
  if (name === 'http' && data.id === 'news') console.log(data.status, data.body);
  if (name === 'file' && data && !data.error) console.log(data.path);
  if (name === 'zip' || name === 'unzip') console.log(data.percent + '%', data.finished);
  if (name === 'fileOp') console.log(data.op, data.percent + '%', data.finished);
}
if (window.A) A.httpGet('news', 'https://example.com');
```

## Events (write these in your page)

- `function onNative(name,data){}`
  Receives results of all async operations: file, http, download, sensor, date, time, permissions, screenshot, playEnd, install, volumeKey, gamepad, pause, resume, media, focus, route, recLevel, recError, encode, midiOpen, midi, theme, zip, unzip, fileOp
- `function back(){return true}`
  Intercept the Back button. Return true to prevent exiting
- `function onShortcut(data){}`
  Triggered when opened from a shortcut or notification while running

## Files

- `A.root()`
  Internal storage path
- `A.appDir()`
  Private app folder (no permission needed)
- `A.cacheDir()`
  Temporary cache folder
- `A.downloadsDir()`
  Downloads folder
- `A.list(path)`
  JSON: [{n,d,s}] or "null"
- `A.stat(path)`
  JSON: {n,d,s,m} or "null"
- `A.exists(path)`
  Checks whether the path exists
- `A.readText(path)`
  Read UTF-8 text
- `A.writeText(path,text)`
  Write text
- `A.appendText(path,text)`
  Append to the end of a file
- `A.readBase64(path)`
  Read binary file (images, game saves)
- `A.writeBase64(path,b64)`
  Write binary file
- `A.mkdir(path)`
  Create folder
- `A.remove(path)`
  Delete file or empty folder
- `A.removeAll(path)`
  Delete folder and all contents — careful
- `A.rename(from,to)`
  Rename or move within the same storage
- `A.copy(from,to)`
  Copy file
- `A.space()`
  JSON: {free,total} in bytes
- `A.hash(path,"MD5")`
  File checksum: MD5, SHA-1, or SHA-256
- `A.readAsset("www/data.json")`
  Read a file bundled inside the APK (not available in preview)
- `A.pickFile("*/*")`
  Pick a file; result onNative("file",{name,path,size}) copied inside the app
- `A.contentUri(path)`
  content:// URI for a file (permission granted via launch, openFile, or shareFile)
- `A.openFile(path,mime)`
  Open file with another app; mime is optional, pass ""
- `A.shareFile(path,mime)`
  Share file
- `A.zip(id,sourcePath,zipPath)`
  Compress a file or folder to ZIP in the background with progress → onNative("zip",{id,done,total,percent,file,finished})
- `A.unzip(id,zipPath,destDir)`
  Extract a ZIP archive in the background with path-safety check and progress → onNative("unzip",{id,done,total,percent,file,finished})
- `A.zipList(zipPath)`
  JSON list of ZIP entries: [{n,d,s,c}] or "null"
- `A.copyAsync(id,from,to)`
  Copy a file or folder in the background with progress (no UI freeze) → onNative("fileOp",{id,op:"copy",done,total,percent,file,finished})
- `A.moveAsync(id,from,to)`
  Move a file or folder (instant rename on same storage, or streaming copy+delete with progress) → onNative("fileOp",{id,op:"move",done,total,percent,file,finished})

## Persistent Storage

- `A.setItem(key,value)`
  Save value
- `A.getItem(key)`
  Read value or null
- `A.removeItem(key)`
  Delete value
- `A.clearItems()`
  Clear all
- `A.keys()`
  JSON array of keys

## Apps & Emulators

- `A.apps()`
  JSON: [[package,name]]
- `A.has(pkg)`
  Whether an app is installed
- `A.appInfo(pkg)`
  JSON: name, version, and dates
- `A.appIcon(pkg)`
  App icon as data:image/png
- `A.open(pkg)`
  Open app
- `A.openUrl(url)`
  Open URL
- `A.launch(JSON.stringify({pkg,cls,act,data,type,x:{},raw}))`
  Launch with a file. Path in data converts to content:// with read permission. raw:true sends file://. "{uri}" inside x is replaced with the URI. DuckStation receives bootPath automatically. Returns "" on success
- `A.launch(JSON.stringify({pkg:'com.github.stenzek.duckstation',cls:'com.github.stenzek.duckstation.EmulationActivity',data:'/storage/emulated/0/ROMs/game.chd'}))`
  DuckStation example
- `A.uninstall(pkg)`
  Request app uninstall
- `A.appSettings(pkg)`
  Open app settings page
- `A.installApk(path)`
  Install APK (enable install permission); onNative("install",{ok,message})

## Shortcuts

- `A.pin(label,data,iconPath)`
  Pin shortcut to home screen; "" means request was sent
- `A.making()`
  Whether opened by launcher to create a shortcut
- `A.give(label,data,iconPath)`
  Return shortcut to launcher
- `A.shortcutData()`
  Shortcut data that launched the app

## Screen & Display

- `A.setOrientation(n)`
  -1 system auto, 10 full sensor, 1 portrait, 6 sensor landscape, 0 landscape left, 8 landscape right
- `A.setBars(mode)`
  show | status | nav | both | full
- `A.setScale(mode,percent)`
  original | fit | fill | stretch with percent 10-500
- `A.keepAwake(true)`
  Keep screen on
- `A.setBrightness(0.5)`
  0..1, or -1 for system default
- `A.secureScreen(true)`
  Block screenshots
- `A.setBarColors("#000000","#000000")`
  Status and navigation bar colors
- `A.screenshot(name)`
  Save page screenshot to Downloads (may not capture WebGL); onNative("screenshot",{path})
- `A.screenInfo()`
  JSON: dimensions and density

## Audio & Speech

- `A.getVolume()`
  Media volume 0-100
- `A.setVolume(percent)`
  Set media volume
- `A.volumeKeys(true)`
  Capture volume keys → onNative("volumeKey","up"|"down")
- `A.beep(ms)`
  Beep sound
- `A.play(path,loop)`
  Play audio file from storage
- `A.stopPlay()`
  Stop playback
- `A.speak(text,"ar")`
  Text-to-speech
- `A.stopSpeak()`
  Stop speaking

## Hardware & Sensors

- `A.vibrate(ms)`
  Vibrate
- `A.vibratePattern("0,100,50,100")`
  Vibration pattern
- `A.stopVibrate()`
  Stop vibration
- `A.torch(true)`
  Flashlight
- `A.startSensor(type)`
  accelerometer, gyroscope, light, proximity, magnetic, gravity, rotation → onNative("sensor",{type,v})
- `A.stopSensor(type)`
  Stop sensor
- `onNative("gamepad",{key,down})`
  Gamepad buttons (Android keycodes 96-110)

## Theme

- `document.documentElement.dataset.theme`
  "dark" or "light" from project settings (set after page load); CSS prefers-color-scheme follows it
- `onNative("theme",t)`
  Fired on page load or when system theme changes

## BackgroundAudio & ForegroundService

- `A.startBackground(title,text)`
  Foreground service with persistent notification: keeps audio and code running in background and when screen is locked
- `A.stopBackground()`
  Stop service
- `A.isBackground()`
  Whether running
- `A.requestBatteryExemption()`
  Request battery optimization exemption; returns true if already exempt

## MediaSession (Lock Screen & Notification)

- `A.mediaSession(title,artist,durationMs)`
  Show media controls → onNative("media",{action,pos}) with action: play, pause, stop, next, previous, seek. Stop and Exit buttons appear in the foreground notification
- `A.mediaState(playing,positionMs)`
  Update playback state and position
- `A.mediaClose()`
  Close session

## AudioFocus & AudioRoute

- `A.requestFocus()`
  Request audio focus → onNative("focus",{state}): gain, loss, transient, duck
- `A.abandonFocus()`
  Abandon focus
- `A.audioOutputs()`
  JSON: [{type,name}]
- `A.headset()`
  JSON: {wired,bluetooth}
- `A.setSpeaker(true)`
  Try switching to loudspeaker (call mode; varies by device)
- `A.bluetoothMic(true)`
  Use Bluetooth microphone (SCO)
- `onNative("route",{event})`
  plugged, unplugged, noisy

## AudioRecord, RecordingSession & Monitor (enable Microphone permission)

- `A.recStart(path,44100,1)`
  Start WAV recording; empty path "" = monitor level without saving. Returns false on failure → onNative("recLevel",{level,ms})
- `A.recPause()`
  Pause
- `A.recResume()`
  Resume
- `A.recStop()`
  Stop and save; returns duration in ms
- `A.recState()`
  JSON: {state,ms}
- `A.recMonitor(true)`
  Hear microphone while recording (use headphones to avoid feedback; slight latency)
- `onNative("recError",{error})`
  Recording error

## AudioEncoder & AudioFile

- `A.recordingsDir()`
  App recordings folder (deleted when app is uninstalled)
- `A.encodeM4a(id,wavPath,outPath,128000)`
  Convert WAV to M4A/AAC → onNative("encode",{id,path})
- `A.audioInfo(path)`
  JSON: {duration,mime,size}

## Radio

- `A.openFmRadio()`
  Open built-in FM radio app if available (wired headset acts as antenna); returns package name or ""
- `A.fmApps()`
  JSON: installed radio apps
- `new Audio("https://…stream").play()`
  Internet radio inside your page; continues in background with startBackground

## MidiBridge

- `A.midiDevices()`
  JSON: [{id,name,inputs,outputs}]
- `A.midiOpen(id)`
  Open device → onNative("midiOpen",{ok}) then onNative("midi",{data:[..]})
- `A.midiSend("144,60,100")`
  Send MIDI bytes
- `A.midiClose()`
  Close

## Studio Library (engine, mixing, effects, timeline, export)

- `<script src="file:///android_asset/h2a/studio.js"></script>`
  Include before your script
- `const b = await Studio.load(path)`
  Load sample (local path, URL, or ArrayBuffer)
- `Studio.play(b,{rate,gain,loop,delay,track})`
  Play sample; returns {stop()}
- `const t = Studio.track("vocals")`
  New mixer track
- `t.set({volume,pan,mute,solo,low,mid,high,compress,reverb,delayTime,feedback,delayMix})`
  dB EQ (low/mid/high), Compressor, Reverb, and Delay
- `t.add(b,{start,offset,duration,gain,fadeIn,fadeOut})`
  Place clip on timeline in seconds
- `t.removeClip(clip) / t.remove()`
  Remove clip or track
- `Studio.transport.play(from) / pause() / stop() / seek(t) / position()`
  Transport controls
- `Studio.length()`
  Project length in seconds
- `await Studio.exportWav(A.recordingsDir()+"/mix.wav")`
  Render project to a single WAV file (short projects: a few minutes)
- `Studio.metronome.start(bpm,beats,fn) / stop()`
  Metronome
- `Studio.instrument.noteOn(60,100,{wave}) / noteOff(60)`
  Built-in synth by MIDI note number
- `const sf = await Studio.loadSoundFont(path)`
  Load SF2 (basic support); sf.presets lists instruments
- `sf.noteOn(presetIndex,note,velocity) / sf.noteOff(presetIndex,note)`
  Play SoundFont note
- `Studio.ctx`
  Low-latency AudioContext for custom processing

## Device Info

- `A.deviceInfo()`
  JSON: brand, model, Android version, language, RAM
- `A.battery()`
  JSON: {level,charging,temp}
- `A.network()`
  JSON: {online,type}
- `A.appVersion()`
  JSON: {pkg,version,code}

## Internet (No CORS restrictions)

- `A.httpGet(id,url)`
  onNative("http",{id,status,body})
- `A.httpRequest(id,method,url,headersJson,body)`
  Full HTTP request
- `A.download(id,url,path)`
  Download file → onNative("download",{id,path,status})

## System

- `A.toast(text)`
  Long toast message
- `A.toastShort(text)`
  Short toast message
- `A.share(text)`
  Share text
- `A.copyText(text)`
  Copy
- `A.pasteText()`
  Paste
- `A.notify(id,title,text)`
  Show notification
- `A.cancelNotify(id)`
  Cancel notification
- `A.dial(number)`
  Open dialer
- `A.sms(number,text)`
  Open SMS
- `A.email(to,subject,body)`
  Open email
- `A.openSettings("android.settings.WIFI_SETTINGS")`
  Open a system settings page
- `A.pickDate()`
  onNative("date","YYYY-MM-DD")
- `A.pickTime()`
  onNative("time","HH:MM")
- `A.askPermissions()`
  Request enabled permissions
- `<a download="name.txt" href="blob:…">`
  Standard downloads (blob: or data:) save automatically to Downloads → onNative("saved",{name,path})
- `A.setFullscreen(true)`
  Fullscreen and hide bars; false to exit. Standard requestFullscreen() also works
- `A.lockBack(true)`
  Disable exiting with Back button
- `A.reload()`
  Reload page
- `A.restart()`
  Restart screen
- `A.minimize()`
  Minimize app
- `A.settings()`
  Open this app's settings
- `A.exit()`
  Exit app

## Folders (user-granted)

- `A.pickFolder()`
  Pick folder → onNative("folder",{uri,name}) or null
- `A.folderList(uri)`
  JSON: [{n,d,s,uri}]
- `A.folderRead(uri)`
  File content as Base64
- `A.folderWrite(dirUri,name,mime,b64)`
  Create or overwrite file; returns URI
- `A.folderDelete(uri)`
  Delete file or folder
- `A.getShared()`
  Files received via Share or Open with: JSON {action:"view"|"send",text,files:[{name,mime,kind,size,path,url,uri}]} or "null". kind: image|video|audio|text|other. Enable "Receive files" in project settings
- `onNative("shared",data)`
  Same object pushed when files are received. Preview: img/video/audio.src=f.url, text: A.readText(f.path)
- `A.clearShared()`
  Clear received files
- `A.sdCards()`
  SD cards: JSON [{path,name,total,free}]. Read by path; write/delete via pickFolder
- `A.savedFolders()`
  Previously granted folders [{uri,name,write}]
- `A.folderStat(uri)`
  JSON: {n,d,s,m} or "null"
- `A.folderMkdir(dirUri,name)`
  Create folder; returns URI
- `A.folderRename(uri,newName)`
  Rename; returns new URI
- `A.folderCopy(uri,dirUri)`
  Copy file or folder; returns copy URI
- `A.folderMove(uri,dirUri)`
  Move (copy then delete original)

## Scheduled Notifications

- `A.schedule(id,title,text,delayMs)`
  Delayed notification; cleared on reboot. Tapping opens app with data alarm:id
- `A.cancelSchedule(id)`
  Cancel scheduled notification

## Contacts & Calendar (enable permission)

- `A.contacts(query)`
  JSON: [{name,number}]; "" for all
- `A.calendarEvents(fromMs,toMs)`
  JSON: [{title,start,end,location}]
- `A.calendarAdd(title,notes,startMs,endMs)`
  Open calendar to add event

## Bluetooth (between two paired devices)

- `A.btEnabled()`
  Whether Bluetooth is enabled
- `A.btEnable()`
  Request enabling Bluetooth
- `A.btPaired()`
  JSON: [{name,address}]
- `A.btListen()`
  First device waits for connection
- `A.btConnect(address)`
  Second device connects

## Wi-Fi & Local Network

- `A.wifiInfo()`
  JSON: {enabled,ssid,rssi,speed,ip}; SSID requires Location permission
- `A.wifiScan()`
  JSON: [{ssid,level,secure}]; requires Location permission and GPS on
- `A.lanIp()`
  Device LAN IP address
- `A.lanListen(port)`
  First device waits for connection
- `A.lanConnect(ip,port)`
  Second device connects

## Device-to-Device Messaging (Bluetooth or Wi-Fi)

- `A.linkSend(text)`
  Send text to peer
- `A.linkClose()`
  Close connection
- `onNative("link",{event,data})`
  event: connected, data, closed, error

## Floating Window (enable permission)

- `A.canOverlay()`
  Whether user granted overlay permission
- `A.requestOverlay()`
  Open permission screen
- `A.floatShow(html,widthDp,heightDp)`
  Draggable floating window with ✕ button; returns false if denied. Use startBackground to stay alive outside the app
- `A.floatHide()`
  Hide floating window

## System Settings (enable permission)

- `A.canWriteSettings()`
  Whether user granted modify settings permission
- `A.requestWriteSettings()`
  Open permission screen
- `A.getSystemBrightness()`
  Screen brightness 0-255
- `A.setSystemBrightness(value)`
  1-255 (disables auto-brightness)
- `A.setScreenTimeout(ms)`
  Screen timeout in ms
- `A.setAutoRotate(on)`
  Enable or disable auto-rotate
