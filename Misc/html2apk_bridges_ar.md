# جسور «محوّل HTML» v31 (مرجع للمبرمج)

التطبيق يشغّل صفحة HTML داخل Android WebView (`targetSdk 28`، `minSdk 23`). الجسور متاحة في `window.A` داخل التطبيق المُصدَّر وفي المعاينة.

## قواعد عامة
- لا يوجد `window.A` في المتصفح العادي، فتحقّق أولاً: `if (window.A) { ... }`
- المعاملات نصوص وأرقام و boolean فقط. مرّر الكائنات بـ `JSON.stringify`، وما يعيده الجسر من JSON يحتاج `JSON.parse`.
- مرّر كل المعاملات المذكورة (لا توجد قيم افتراضية)؛ النص الاختياري مرّره `""`.
- العمليات غير المتزامنة تعيد نتيجتها إلى `onNative(name, data)`. عند الخطأ تحتوي data غالباً على `error`، وقد تكون `null` عند إلغاء اختيار الملف.
- مكتبة `Studio` منفصلة عن `window.A` وتحتاج وسم script المذكور في قسمها.
- الصلاحيات (التخزين، الكاميرا، الميكروفون، الموقع، تثبيت APK) تُفعَّل من إعدادات المشروع قبل التصدير.
- الكاميرا والميكروفون والموقع تُستخدم بواجهات الويب المعتادة (getUserMedia و navigator.geolocation).

```js
function onNative(name, data) {
  if (name === 'http' && data.id === 'news') console.log(data.status, data.body);
  if (name === 'file' && data && !data.error) console.log(data.path);
  if (name === 'zip' || name === 'unzip') console.log(data.percent + '%', data.finished);
  if (name === 'fileOp') console.log(data.op, data.percent + '%', data.finished);
}
if (window.A) A.httpGet('news', 'https://example.com');
```

## الأحداث (تكتبها أنت في صفحتك)

- `function onNative(name,data){}`
  تستقبل نتائج كل العمليات غير المتزامنة: file, http, download, sensor, date, time, permissions, screenshot, playEnd, install, volumeKey, gamepad, pause, resume, media, focus, route, recLevel, recError, encode, midiOpen, midi, theme, zip, unzip, fileOp
- `function back(){return true}`
  التقاط زر الرجوع. أعد true لمنع الخروج
- `function onShortcut(data){}`
  عند فتح التطبيق من اختصار أو إشعار وهو يعمل

## الملفات

- `A.root()`
  مسار الذاكرة الداخلية
- `A.appDir()`
  مجلد التطبيق الخاص (لا يحتاج صلاحية)
- `A.cacheDir()`
  مجلد الملفات المؤقتة
- `A.downloadsDir()`
  مجلد التنزيلات
- `A.list(path)`
  JSON: [{n,d,s}] أو "null"
- `A.stat(path)`
  JSON: {n,d,s,m} أو "null"
- `A.exists(path)`
  هل المسار موجود
- `A.readText(path)`
  قراءة نص UTF-8
- `A.writeText(path,text)`
  كتابة نص
- `A.appendText(path,text)`
  إضافة إلى آخر الملف
- `A.readBase64(path)`
  قراءة ملف ثنائي (صور وحفظ الألعاب)
- `A.writeBase64(path,b64)`
  كتابة ملف ثنائي
- `A.mkdir(path)`
  إنشاء مجلد
- `A.remove(path)`
  حذف ملف أو مجلد فارغ
- `A.removeAll(path)`
  حذف مجلد بكل محتواه — احذر
- `A.rename(from,to)`
  إعادة تسمية أو نقل داخل نفس الذاكرة
- `A.copy(from,to)`
  نسخ ملف
- `A.space()`
  JSON: {free,total} بالبايت
- `A.hash(path,"MD5")`
  بصمة الملف: MD5 أو SHA-1 أو SHA-256
- `A.readAsset("www/data.json")`
  قراءة ملف من داخل APK (لا يعمل في المعاينة)
- `A.pickFile("*/*")`
  اختيار ملف؛ النتيجة onNative("file",{name,path,size}) وهو نسخة داخل التطبيق
- `A.contentUri(path)`
  رابط content:// للملف (الصلاحية تُمنح عند launch أو openFile أو shareFile)
- `A.openFile(path,mime)`
  فتح ملف بتطبيق آخر؛ mime اختياري مرر ""
- `A.shareFile(path,mime)`
  مشاركة ملف
- `A.zip(id,sourcePath,zipPath)`
  ضغط ملف أو مجلد إلى ZIP بالخلفية مع تقدم → onNative("zip",{id,done,total,percent,file,finished})
- `A.unzip(id,zipPath,destDir)`
  فك ضغط ZIP بالخلفية مع حماية من المسارات غير الآمنة وتقدم → onNative("unzip",{id,done,total,percent,file,finished})
- `A.zipList(zipPath)`
  JSON بمحتويات ZIP: [{n,d,s,c}] أو "null"
- `A.copyAsync(id,from,to)`
  نسخ ملف أو مجلد بالخلفية مع تقدم بدون تجميد الواجهة → onNative("fileOp",{id,op:"copy",done,total,percent,file,finished})
- `A.moveAsync(id,from,to)`
  نقل ملف أو مجلد (سريع على نفس الذاكرة أو مع تقدم بين الذاكرات) → onNative("fileOp",{id,op:"move",done,total,percent,file,finished})

## التخزين الدائم

- `A.setItem(key,value)`
  حفظ قيمة
- `A.getItem(key)`
  قراءة قيمة أو null
- `A.removeItem(key)`
  حذف قيمة
- `A.clearItems()`
  مسح الكل
- `A.keys()`
  JSON بأسماء المفاتيح

## التطبيقات والمحاكيات

- `A.apps()`
  JSON: [[package,name]]
- `A.has(pkg)`
  هل التطبيق مثبت
- `A.appInfo(pkg)`
  JSON: الاسم والإصدار والتواريخ
- `A.appIcon(pkg)`
  أيقونة التطبيق data:image/png
- `A.open(pkg)`
  فتح تطبيق
- `A.openUrl(url)`
  فتح رابط
- `A.launch(JSON.stringify({pkg,cls,act,data,type,x:{},raw}))`
  تشغيل مع ملف. المسار في data يتحول إلى content:// مع صلاحية القراءة. raw:true يرسل file://. القيمة "{uri}" داخل x تُستبدل بالرابط. DuckStation يستلم bootPath تلقائيًا. تعيد "" عند النجاح
- `A.launch(JSON.stringify({pkg:'com.github.stenzek.duckstation',cls:'com.github.stenzek.duckstation.EmulationActivity',data:'/storage/emulated/0/ROMs/game.chd'}))`
  مثال DuckStation
- `A.uninstall(pkg)`
  طلب إزالة تطبيق
- `A.appSettings(pkg)`
  صفحة إعدادات تطبيق
- `A.installApk(path)`
  تثبيت APK (فعّل صلاحية التثبيت)؛ onNative("install",{ok,message})

## الاختصارات

- `A.pin(label,data,iconPath)`
  اختصار على الشاشة الرئيسية؛ "" تعني أُرسل الطلب
- `A.making()`
  هل فُتح لإنشاء اختصار من اللانشر
- `A.give(label,data,iconPath)`
  تسليم الاختصار للانشر
- `A.shortcutData()`
  بيانات الاختصار الذي فتح التطبيق

## الشاشة والعرض

- `A.setOrientation(n)`
  -1 تلقائي النظام، 10 تلقائي كامل، 1 رأسي، 6 أفقي (الجهتين)، 0 أفقي يسار، 8 أفقي يمين
- `A.setBars(mode)`
  show | status | nav | both | full
- `A.setScale(mode,percent)`
  original | fit | fill | stretch مع نسبة 10-500
- `A.keepAwake(true)`
  إبقاء الشاشة مضاءة
- `A.setBrightness(0.5)`
  0..1 و -1 للنظام
- `A.secureScreen(true)`
  منع لقطات الشاشة
- `A.setBarColors("#000000","#000000")`
  لون شريط الحالة والتنقل
- `A.screenshot(name)`
  صورة للصفحة في التنزيلات (قد لا تلتقط WebGL)؛ onNative("screenshot",{path})
- `A.screenInfo()`
  JSON: الأبعاد والكثافة

## الصوت والنطق

- `A.getVolume()`
  مستوى الوسائط 0-100
- `A.setVolume(percent)`
  ضبط المستوى
- `A.volumeKeys(true)`
  التقاط زري الصوت → onNative("volumeKey","up"|"down")
- `A.beep(ms)`
  صوت تنبيه
- `A.play(path,loop)`
  تشغيل ملف صوتي من الذاكرة
- `A.stopPlay()`
  إيقافه
- `A.speak(text,"ar")`
  نطق النص
- `A.stopSpeak()`
  إيقاف النطق

## العتاد والحساسات

- `A.vibrate(ms)`
  اهتزاز
- `A.vibratePattern("0,100,50,100")`
  نمط اهتزاز
- `A.stopVibrate()`
  إيقاف
- `A.torch(true)`
  الفلاش
- `A.startSensor(type)`
  accelerometer, gyroscope, light, proximity, magnetic, gravity, rotation → onNative("sensor",{type,v})
- `A.stopSensor(type)`
  إيقاف الحساس
- `onNative("gamepad",{key,down})`
  أزرار يد التحكم (أكواد أندرويد 96-110)

## الثيم

- `document.documentElement.dataset.theme`
  "dark" أو "light" حسب إعداد المشروع (يُضبط بعد تحميل الصفحة)، و prefers-color-scheme في CSS يتبعه
- `onNative("theme",t)`
  عند تحميل الصفحة أو تغيّر ثيم الهاتف

## BackgroundAudio و ForegroundService (العمل في الخلفية)

- `A.startBackground(title,text)`
  خدمة أمامية بإشعار دائم: يستمر الصوت والكود مع الخروج وقفل الشاشة
- `A.stopBackground()`
  إيقافها
- `A.isBackground()`
  هل تعمل
- `A.requestBatteryExemption()`
  طلب استثناء من توفير البطارية؛ true إن كان مستثنى

## MediaSession (شاشة القفل والإشعار)

- `A.mediaSession(title,artist,durationMs)`
  إظهار أزرار التحكم → onNative("media",{action,pos}) حيث action: play, pause, stop, next, previous, seek. وزرّا «إيقاف» و«خروج» يظهران في إشعار العمل بالخلفية
- `A.mediaState(playing,positionMs)`
  تحديث حالة التشغيل والموضع
- `A.mediaClose()`
  إغلاق الجلسة

## AudioFocus و AudioRoute

- `A.requestFocus()`
  طلب أولوية الصوت → onNative("focus",{state}) : gain, loss, transient, duck
- `A.abandonFocus()`
  تركها
- `A.audioOutputs()`
  JSON: [{type,name}]
- `A.headset()`
  JSON: {wired,bluetooth}
- `A.setSpeaker(true)`
  محاولة التحويل للسماعة الخارجية (وضع الاتصال؛ تختلف حسب الهاتف)
- `A.bluetoothMic(true)`
  استخدام ميكروفون البلوتوث (SCO)
- `onNative("route",{event})`
  plugged, unplugged, noisy

## AudioRecord و RecordingSession و Monitor (فعّل صلاحية الميكروفون)

- `A.recStart(path,44100,1)`
  بدء تسجيل WAV؛ path فارغ "" = مستوى ومراقبة بدون حفظ. يعيد false عند الفشل → onNative("recLevel",{level,ms})
- `A.recPause()`
  إيقاف مؤقت
- `A.recResume()`
  استكمال
- `A.recStop()`
  إنهاء وحفظ؛ يعيد المدة بالملي ثانية
- `A.recState()`
  JSON: {state,ms}
- `A.recMonitor(true)`
  سماع الميكروفون أثناء التسجيل (استخدم سماعة لتجنب الصفير، ويوجد تأخير)
- `onNative("recError",{error})`
  خطأ أثناء التسجيل

## AudioEncoder و AudioFile

- `A.recordingsDir()`
  مجلد التسجيلات الخاص بالتطبيق (يُمسح عند حذف التطبيق)
- `A.encodeM4a(id,wavPath,outPath,128000)`
  تحويل WAV إلى M4A/AAC → onNative("encode",{id,path})
- `A.audioInfo(path)`
  JSON: {duration,mime,size}

## الراديو

- `A.openFmRadio()`
  يفتح تطبيق FM الخاص بالهاتف إن وُجد (السلك هو الهوائي)؛ يعيد اسم الحزمة أو ""
- `A.fmApps()`
  JSON: تطبيقات الراديو المثبتة
- `new Audio("https://…stream").play()`
  راديو الإنترنت داخل صفحتك، ومع startBackground يستمر في الخلفية

## MidiBridge

- `A.midiDevices()`
  JSON: [{id,name,inputs,outputs}]
- `A.midiOpen(id)`
  فتح جهاز → onNative("midiOpen",{ok}) ثم onNative("midi",{data:[..]})
- `A.midiSend("144,60,100")`
  إرسال بايتات MIDI
- `A.midiClose()`
  إغلاق

## مكتبة الاستوديو Studio (محرك، مكساج، مؤثرات، تايملاين، تصدير)

- `<script src="file:///android_asset/h2a/studio.js"></script>`
  ضعها في صفحتك قبل كودك
- `const b = await Studio.load(path)`
  تحميل عينة (مسار على الهاتف أو رابط أو ArrayBuffer)
- `Studio.play(b,{rate,gain,loop,delay,track})`
  تشغيل عينة؛ يعيد {stop()}
- `const t = Studio.track("vocals")`
  مسار جديد في المكسر
- `t.set({volume,pan,mute,solo,low,mid,high,compress,reverb,delayTime,feedback,delayMix})`
  EQ بالديسيبل (low/mid/high) و Compressor و Reverb و Delay
- `t.add(b,{start,offset,duration,gain,fadeIn,fadeOut})`
  وضع مقطع على التايملاين بالثواني
- `t.removeClip(clip) / t.remove()`
  حذف مقطع أو مسار
- `Studio.transport.play(from) / pause() / stop() / seek(t) / position()`
  التحكم في التشغيل
- `Studio.length()`
  طول المشروع بالثواني
- `await Studio.exportWav(A.recordingsDir()+"/mix.wav")`
  دمج المشروع في ملف واحد (للمشاريع القصيرة: بضع دقائق)
- `Studio.metronome.start(bpm,beats,fn) / stop()`
  المترونوم
- `Studio.instrument.noteOn(60,100,{wave}) / noteOff(60)`
  آلة مدمجة برقم نغمة MIDI
- `const sf = await Studio.loadSoundFont(path)`
  تحميل SF2 (دعم أساسي)؛ sf.presets هي قائمة الآلات
- `sf.noteOn(presetIndex,note,velocity) / sf.noteOff(presetIndex,note)`
  عزف من SoundFont
- `Studio.ctx`
  AudioContext بوضع التأخير المنخفض، لأي معالجة إضافية

## معلومات الجهاز

- `A.deviceInfo()`
  JSON: الماركة والموديل وإصدار أندرويد واللغة والرام
- `A.battery()`
  JSON: {level,charging,temp}
- `A.network()`
  JSON: {online,type}
- `A.appVersion()`
  JSON: {pkg,version,code}

## الإنترنت (بدون قيود CORS)

- `A.httpGet(id,url)`
  onNative("http",{id,status,body})
- `A.httpRequest(id,method,url,headersJson,body)`
  طلب كامل
- `A.download(id,url,path)`
  تنزيل ملف → onNative("download",{id,path,status})

## النظام

- `A.toast(text)`
  رسالة طويلة
- `A.toastShort(text)`
  رسالة قصيرة
- `A.share(text)`
  مشاركة نص
- `A.copyText(text)`
  نسخ
- `A.pasteText()`
  لصق
- `A.notify(id,title,text)`
  إشعار
- `A.cancelNotify(id)`
  إلغاؤه
- `A.dial(number)`
  فتح الاتصال
- `A.sms(number,text)`
  فتح الرسائل
- `A.email(to,subject,body)`
  فتح البريد
- `A.openSettings("android.settings.WIFI_SETTINGS")`
  صفحة من إعدادات النظام
- `A.pickDate()`
  onNative("date","YYYY-MM-DD")
- `A.pickTime()`
  onNative("time","HH:MM")
- `A.askPermissions()`
  طلب الصلاحيات المفعّلة
- `<a download="name.txt" href="blob:…">`
  التنزيل المعتاد (blob: أو data:) يُحفظ تلقائيًا في التنزيلات → onNative("saved",{name,path}). لا يحتاج كودًا خاصًا
- `A.setFullscreen(true)`
  ملء الشاشة وإخفاء الشرائط؛ false للخروج. و requestFullscreen() القياسية تعمل أيضًا
- `A.lockBack(true)`
  تعطيل الخروج بزر الرجوع
- `A.reload()`
  إعادة تحميل الصفحة
- `A.restart()`
  إعادة تشغيل الشاشة
- `A.minimize()`
  تصغير التطبيق
- `A.settings()`
  إعدادات هذا التطبيق
- `A.exit()`
  خروج

## الفولدرات (بإذن المستخدم)

- `A.pickFolder()`
  اختيار فولدر → onNative("folder",{uri,name}) أو null
- `A.folderList(uri)`
  JSON: [{n,d,s,uri}]
- `A.folderRead(uri)`
  محتوى الملف Base64
- `A.folderWrite(dirUri,name,mime,b64)`
  إنشاء ملف أو استبداله؛ يعيد رابطه
- `A.folderDelete(uri)`
  حذف ملف أو فولدر
- `A.getShared()`
  الملفات المستلمة بـ«مشاركة» أو «فتح باستخدام»: JSON {action:"view"|"send",text,files:[{name,mime,kind,size,path,url,uri}]} أو "null". kind: image|video|audio|text|other. فعّل «استقبال الملفات» في إعدادات المشروع
- `onNative("shared",data)`
  يصل نفس الكائن عند استلام ملفات. للعرض: img/video/audio.src=f.url ، وللنص: A.readText(f.path)
- `A.clearShared()`
  نسيان الملفات المستلمة
- `A.sdCards()`
  بطاقات الذاكرة: JSON [{path,name,total,free}]. القراءة بالمسار، أما الكتابة والحذف فعبر pickFolder واختيار البطاقة
- `A.savedFolders()`
  الفولدرات المسموح بها سابقًا [{uri,name,write}] دون إعادة الاختيار
- `A.folderStat(uri)`
  JSON: {n,d,s,m} أو "null"
- `A.folderMkdir(dirUri,name)`
  إنشاء فولدر؛ يعيد رابطه
- `A.folderRename(uri,newName)`
  إعادة تسمية؛ يعيد الرابط الجديد
- `A.folderCopy(uri,dirUri)`
  نسخ ملف أو فولدر؛ يعيد رابط النسخة
- `A.folderMove(uri,dirUri)`
  نقل (نسخ ثم حذف الأصل)

## التنبيهات المجدولة

- `A.schedule(id,title,text,delayMs)`
  إشعار بعد مدة؛ يُفقد عند إعادة تشغيل الهاتف. الضغط عليه يفتح التطبيق وبياناته alarm:id
- `A.cancelSchedule(id)`
  إلغاؤه

## جهات الاتصال والتقويم (فعّل الصلاحية)

- `A.contacts(query)`
  JSON: [{name,number}]؛ "" للكل
- `A.calendarEvents(fromMs,toMs)`
  JSON: [{title,start,end,location}]
- `A.calendarAdd(title,notes,startMs,endMs)`
  يفتح التقويم لإضافة موعد

## البلوتوث (بين جهازين مقترنين)

- `A.btEnabled()`
  هل البلوتوث مفعّل
- `A.btEnable()`
  طلب تشغيله
- `A.btPaired()`
  JSON: [{name,address}]
- `A.btListen()`
  الجهاز الأول ينتظر الاتصال
- `A.btConnect(address)`
  الجهاز الثاني يتصل

## الواي فاي والشبكة المحلية

- `A.wifiInfo()`
  JSON: {enabled,ssid,rssi,speed,ip}؛ اسم الشبكة يتطلب صلاحية الموقع
- `A.wifiScan()`
  JSON: [{ssid,level,secure}]؛ يتطلب صلاحية الموقع وتشغيله
- `A.lanIp()`
  عنوان الجهاز في الشبكة
- `A.lanListen(port)`
  الجهاز الأول ينتظر الاتصال
- `A.lanConnect(ip,port)`
  الجهاز الثاني يتصل

## الرسائل بين الجهازين (بلوتوث أو واي فاي)

- `A.linkSend(text)`
  إرسال نص للطرف الآخر
- `A.linkClose()`
  إنهاء الاتصال
- `onNative("link",{event,data})`
  event: connected, data, closed, error

## النافذة العائمة (فعّل الصلاحية)

- `A.canOverlay()`
  هل وافق المستخدم
- `A.requestOverlay()`
  فتح صفحة الموافقة
- `A.floatShow(html,widthDp,heightDp)`
  نافذة عائمة قابلة للسحب فيها ✕؛ تعيد false دون موافقة. للبقاء خارج التطبيق استخدم startBackground
- `A.floatHide()`
  إغلاقها

## إعدادات النظام (فعّل الصلاحية)

- `A.canWriteSettings()`
  هل وافق المستخدم
- `A.requestWriteSettings()`
  فتح صفحة الموافقة
- `A.getSystemBrightness()`
  سطوع الهاتف 0-255
- `A.setSystemBrightness(value)`
  1-255 ويوقف السطوع التلقائي
- `A.setScreenTimeout(ms)`
  مدة إطفاء الشاشة
- `A.setAutoRotate(on)`
  تشغيل التدوير التلقائي أو إيقافه
