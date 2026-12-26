name: Build JURA Gemini
on:
  workflow_dispatch:
  push:
    branches: [main]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.5
      - name: Write project
        run: |
          mkdir -p app/src/main/java/com/jura/assistant app/src/main/res/drawable app/src/main/res/drawable-nodpi app/src/main/res/mipmap-anydpi-v26
          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories { google(); mavenCentral(); gradlePluginPortal() }
          }
          dependencyResolutionManagement {
              repositories { google(); mavenCentral() }
          }
          rootProject.name = 'Jura'
          include ':app'
          EOF
          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.2.2' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.22' apply false
          }
          EOF
          cat > gradle.properties <<'EOF'
          org.gradle.jvmargs=-Xmx2g
          EOF
          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }
          def runNo = (System.getenv('GITHUB_RUN_NUMBER') ?: '1') as Integer
          android {
              namespace 'com.jura.assistant'
              compileSdk 34
              signingConfigs {
                  jura {
                      storeFile file('jura-debug.jks')
                      storePassword 'jura123456'
                      keyAlias 'jura'
                      keyPassword 'jura123456'
                  }
              }
              defaultConfig {
                  applicationId 'com.jura.gemini'
                  minSdk 26
                  targetSdk 34
                  versionCode runNo
                  versionName '1.' + runNo
              }
              buildTypes {
                  debug {
                      signingConfig signingConfigs.jura
                  }
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = '17' }
          }
          dependencies {
              implementation 'com.alphacephei:vosk-android:0.3.47'
              implementation 'net.java.dev.jna:jna:5.13.0@aar'
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <uses-permission android:name="android.permission.RECORD_AUDIO"/>
              <uses-permission android:name="android.permission.READ_CONTACTS"/>
              <uses-permission android:name="android.permission.CALL_PHONE"/>
              <uses-permission android:name="android.permission.SEND_SMS"/>
              <uses-permission android:name="com.android.alarm.permission.SET_ALARM"/>
              <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK"/>
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
              <uses-permission android:name="android.permission.WAKE_LOCK"/>
              <uses-permission android:name="android.permission.READ_MEDIA_AUDIO"/>
              <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32"/>
              <queries>
                  <intent>
                      <action android:name="android.intent.action.MAIN"/>
                      <category android:name="android.intent.category.LAUNCHER"/>
                  </intent>
                  <intent><action android:name="android.intent.action.TTS_SERVICE"/></intent>
              </queries>
              <application android:label="JURA Gemini" android:allowBackup="false" android:icon="@mipmap/ic_launcher" android:roundIcon="@mipmap/ic_launcher" android:theme="@android:style/Theme.DeviceDefault.Light">
                  <activity android:name=".MainActivity" android:exported="true" android:theme="@android:style/Theme.DeviceDefault.NoActionBar" android:windowSoftInputMode="adjustPan">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
                  <activity android:name=".SettingsActivity" android:exported="false" android:theme="@android:style/Theme.DeviceDefault.NoActionBar"/>
                  <service android:name=".JuraService" android:exported="false" android:foregroundServiceType="microphone"/>
                  <service android:name=".WakeService" android:exported="false" android:foregroundServiceType="mediaPlayback"/>
                  <receiver android:name=".WakeReceiver" android:exported="false">
                      <intent-filter>
                          <action android:name="android.intent.action.BOOT_COMPLETED"/>
                      </intent-filter>
                  </receiver>
                  <service android:name=".JuraNotifService" android:exported="true" android:label="JURA Gemini" android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
                      <intent-filter>
                          <action android:name="android.service.notification.NotificationListenerService"/>
                      </intent-filter>
                  </service>
              </application>
          </manifest>
          EOF
          cat > app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@drawable/ic_bg"/>
              <foreground android:drawable="@drawable/ic_fg"/>
          </adaptive-icon>
          EOF
          cat > app/src/main/res/drawable/ic_bg.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#040904" android:pathData="M0,0h108v108h-108z"/>
              <path android:fillColor="#0A1F0A" android:pathData="M54,54m-34,0a34,34 0 1,0 68,0a34,34 0 1,0 -68,0"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/ic_fg.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:strokeColor="#39FF14" android:strokeWidth="2.5" android:fillColor="#00000000"
                  android:pathData="M54,54m-26,0a26,26 0 1,0 52,0a26,26 0 1,0 -52,0"/>
              <path android:strokeColor="#39FF14" android:strokeWidth="3.5" android:strokeLineCap="round"
                  android:pathData="M42,50L42,58M48,45L48,63M54,40L54,68M60,45L60,63M66,50L66,58"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/ic_logo.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#040904" android:pathData="M54,54m-50,0a50,50 0 1,0 100,0a50,50 0 1,0 -100,0"/>
              <path android:fillColor="#0A1F0A" android:pathData="M54,54m-38,0a38,38 0 1,0 76,0a38,38 0 1,0 -76,0"/>
              <path android:strokeColor="#39FF14" android:strokeWidth="2.5" android:fillColor="#00000000"
                  android:pathData="M54,54m-28,0a28,28 0 1,0 56,0a28,28 0 1,0 -56,0"/>
              <path android:strokeColor="#39FF14" android:strokeWidth="3.5" android:strokeLineCap="round"
                  android:pathData="M42,50L42,58M48,45L48,63M54,40L54,68M60,45L60,63M66,50L66,58"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/ic_notif.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="24dp" android:height="24dp"
              android:viewportWidth="24" android:viewportHeight="24">
              <path android:strokeColor="#FFFFFF" android:strokeWidth="2" android:strokeLineCap="round"
                  android:pathData="M4,10L4,14M8,7L8,17M12,4L12,20M16,7L16,17M20,10L20,14"/>
          </vector>
          EOF
          cat > app/src/main/java/com/jura/assistant/Prof.kt <<'EOF'
          package com.jura.assistant

          object Prof {
              val names = listOf("Джарвис", "Бас", "Пятница")
              val pitch = listOf(0.6f, 0.4f, 1.15f)
              val rate = listOf(0.92f, 0.85f, 1.05f)
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/Wx.kt <<'EOF'
          package com.jura.assistant

          import android.content.Context
          import android.net.Uri
          import org.json.JSONArray
          import org.json.JSONObject
          import java.io.IOException
          import java.net.HttpURLConnection
          import java.net.URL

          class AiErr(m: String, val detail: String = "") : Exception(m)

          object Ai {
              fun clean(k: String): String {
                  return k.trim().trim('"', '\'', '`').replace(" ", "").replace("\n", "").replace("\r", "")
              }

              private fun errText(body: String): String {
                  val m = try {
                      JSONObject(body).getJSONObject("error").optString("message", body)
                  } catch (e: Exception) {
                      body
                  }
                  return m.take(200)
              }

              private fun isKeyErr(b: String): Boolean {
                  return b.contains("API key not valid") || b.contains("API_KEY_INVALID") || b.contains("API key expired")
              }

              private fun buildBody(sys: String, contents: JSONArray, think: Boolean): JSONObject {
                  val gen = JSONObject().put("maxOutputTokens", 1024)
                  if (think) gen.put("thinkingConfig", JSONObject().put("thinkingLevel", "low"))
                  return JSONObject()
                      .put("systemInstruction", JSONObject().put("parts", JSONArray().put(JSONObject().put("text", sys))))
                      .put("contents", contents)
                      .put("generationConfig", gen)
              }

              private fun post(key: String, model: String, body: JSONObject): Pair<Int, String> {
                  val con = URL("https://generativelanguage.googleapis.com/v1beta/models/" + model + ":generateContent").openConnection() as HttpURLConnection
                  con.requestMethod = "POST"
                  con.connectTimeout = 10000
                  con.readTimeout = 30000
                  con.doOutput = true
                  con.setRequestProperty("Content-Type", "application/json")
                  con.setRequestProperty("x-goog-api-key", key)
                  con.outputStream.use { it.write(body.toString().toByteArray(Charsets.UTF_8)) }
                  val code = con.responseCode
                  val txt = try {
                      if (code == 200) {
                          con.inputStream.bufferedReader().use { it.readText() }
                      } else {
                          con.errorStream?.bufferedReader()?.use { it.readText() } ?: ""
                      }
                  } catch (e: Exception) {
                      ""
                  }
                  return Pair(code, txt)
              }

              private fun discover(key: String): List<String> {
                  val out = ArrayList<String>()
                  try {
                      val con = URL("https://generativelanguage.googleapis.com/v1beta/models?pageSize=100").openConnection() as HttpURLConnection
                      con.connectTimeout = 8000
                      con.readTimeout = 8000
                      con.setRequestProperty("x-goog-api-key", key)
                      if (con.responseCode == 200) {
                          val arr = JSONObject(con.inputStream.bufferedReader().use { it.readText() }).optJSONArray("models")
                          if (arr != null) {
                              val bad = listOf("image", "tts", "audio", "live", "embedding", "robotics", "computer", "lite", "native")
                              for (i in 0 until arr.length()) {
                                  val m = arr.getJSONObject(i)
                                  val name = m.optString("name", "").removePrefix("models/")
                                  val methods = m.optJSONArray("supportedGenerationMethods")
                                  var ok = false
                                  if (methods != null) {
                                      for (j in 0 until methods.length()) {
                                          if (methods.getString(j) == "generateContent") ok = true
                                      }
                                  }
                                  if (ok && name.contains("flash") && bad.none { name.contains(it) }) out.add(name)
                              }
                          }
                      }
                  } catch (e: Exception) {}
                  return out.sortedWith(compareBy<String> { it.contains("preview") || it.contains("exp") }.thenByDescending { it }).take(3)
              }

              fun gemini(c: Context, key0: String, sys: String, hist: JSONArray, q: String): String {
                  try {
                      return geminiInner(c, key0, sys, hist, q)
                  } catch (e: IOException) {
                      throw AiErr("Нет интернета, сэр. Не могу связаться с Google.", e.toString())
                  }
              }

              private fun geminiInner(c: Context, key0: String, sys: String, hist: JSONArray, q: String): String {
                  val key = clean(key0)
                  if (key.length < 20) {
                      throw AiErr("Ключ Gemini не введён или слишком короткий, сэр. Вставьте его в настройках.", "длина ключа: " + key.length)
                  }
                  val contents = JSONArray()
                  for (i in 0 until hist.length()) {
                      val m = hist.getJSONObject(i)
                      val role = if (m.getString("role") == "user") "user" else "model"
                      contents.put(JSONObject().put("role", role).put("parts", JSONArray().put(JSONObject().put("text", m.getString("content")))))
                  }
                  contents.put(JSONObject().put("role", "user").put("parts", JSONArray().put(JSONObject().put("text", q))))

                  val queue = ArrayList<String>()
                  queue.add("gemini-flash-latest")
                  queue.add("gemini-3.5-flash")
                  queue.add("gemini-2.5-flash")
                  val tried = HashSet<String>()
                  var discovered = false
                  var i = 0
                  var lastCode = 0
                  var lastBody = ""
                  var lastModel = ""
                  while (true) {
                      if (i >= queue.size) {
                          if (!discovered && (lastCode == 404 || lastCode == 400)) {
                              discovered = true
                              queue.addAll(discover(key))
                              if (i >= queue.size) break
                          } else {
                              break
                          }
                      }
                      val model = queue[i]
                      i++
                      if (!tried.add(model)) continue
                      var res = post(key, model, buildBody(sys, contents, true))
                      if (res.first == 400 && !isKeyErr(res.second) && !res.second.contains("FAILED_PRECONDITION")) {
                          res = post(key, model, buildBody(sys, contents, false))
                      }
                      lastCode = res.first
                      lastBody = res.second
                      lastModel = model
                      if (res.first == 200) {
                          val root = JSONObject(res.second)
                          val cands = root.optJSONArray("candidates")
                          if (cands == null || cands.length() == 0) {
                              throw AiErr("ИИ не стал отвечать на этот вопрос, сэр.", "нет ответа, модель " + model)
                          }
                          val parts = cands.getJSONObject(0).optJSONObject("content")?.optJSONArray("parts")
                          val sb = StringBuilder()
                          if (parts != null) {
                              for (k in 0 until parts.length()) sb.append(parts.getJSONObject(k).optString("text", ""))
                          }
                          val a = sb.toString().trim()
                          if (a.isEmpty()) {
                              throw AiErr("ИИ промолчал, сэр. Спросите иначе.", "пустой ответ, модель " + model)
                          }
                          JuraService.writeLog(c, "Gemini OK: модель " + model)
                          return a
                      }
                      JuraService.writeLog(c, "Gemini " + model + " код " + res.first + ": " + errText(res.second))
                      if (res.first == 401 || res.first == 403 || isKeyErr(res.second) || res.second.contains("FAILED_PRECONDITION")) break
                  }
                  val detail = "модель " + lastModel + ", код " + lastCode + ": " + errText(lastBody)
                  val msg = when {
                      lastCode == 401 || isKeyErr(lastBody) -> "Ключ Gemini не подошёл, сэр. Проверьте его в настройках."
                      lastBody.contains("FAILED_PRECONDITION") -> "В вашей стране бесплатный доступ к Gemini недоступен, сэр."
                      lastCode == 403 -> "Gemini не разрешает этот ключ, сэр. Создайте новый ключ в AI Studio."
                      lastCode == 429 || lastBody.contains("RESOURCE_EXHAUSTED") -> "Бесплатная квота Gemini закончилась, сэр. Попробуйте позже."
                      lastCode == 404 -> "Не нашёл подходящую модель Gemini для вашего ключа, сэр."
                      lastCode >= 500 -> "Сервер Google сейчас не отвечает, сэр. Попробуйте позже."
                      else -> "ИИ не ответил, сэр. Код " + lastCode + "."
                  }
                  throw AiErr(msg, detail)
              }

              fun ask(c: Context, key: String, q: String): String {
                  return gemini(c, key, "Ты голосовой помощник. Всегда отвечай по-русски, коротко, одним или двумя предложениями, без форматирования.", JSONArray(), q)
              }

              fun test(c: Context, key0: String): String {
                  val key = clean(key0)
                  if (key.isBlank()) return "Ключ не введён."
                  return try {
                      val a = ask(c, key, "Скажи слово: привет")
                      "Работает! Ответ ИИ: " + a.take(80)
                  } catch (e: AiErr) {
                      "Ошибка: " + e.message + "\n" + e.detail
                  } catch (e: Exception) {
                      "Ошибка: " + e
                  }
              }
          }

          object Wx {
              fun ver(c: Context): String {
                  return try {
                      c.packageManager.getPackageInfo(c.packageName, 0).versionName ?: "?"
                  } catch (e: Exception) {
                      "?"
                  }
              }

              private fun tempWord(t: Int): String {
                  val a = Math.abs(t)
                  val w = if (a % 10 == 1 && a % 100 != 11) "градус"
                  else if (a % 10 in 2..4 && a % 100 !in 12..14) "градуса"
                  else "градусов"
                  return (if (t < 0) "минус " else "") + a + " " + w
              }

              private fun codeWord(c: Int): String {
                  return when {
                      c == 0 -> "ясно"
                      c in 1..2 -> "переменная облачность"
                      c == 3 -> "пасмурно"
                      c == 45 || c == 48 -> "туман"
                      c in 51..57 -> "морось"
                      c in 61..67 -> "дождь"
                      c in 71..77 -> "снег"
                      c in 80..82 -> "ливень"
                      c in 85..86 -> "снегопад"
                      c >= 95 -> "гроза"
                      else -> "без осадков"
                  }
              }

              fun who(c: Context): String {
                  val n = c.getSharedPreferences("jura", Context.MODE_PRIVATE).getString("user_name", "") ?: ""
                  return n.ifBlank { "сэр" }
              }

              fun text(c: Context): String {
                  val p = c.getSharedPreferences("jura", Context.MODE_PRIVATE)
                  val city = p.getString("city", "Душанбе") ?: "Душанбе"
                  return try {
                      var lat = 38.5598
                      var lon = 68.7870
                      if (city != "Душанбе") {
                          if (p.getString("geo_city", "") == city) {
                              lat = (p.getString("lat", "0") ?: "0").toDouble()
                              lon = (p.getString("lon", "0") ?: "0").toDouble()
                          } else {
                              val g = URL("https://geocoding-api.open-meteo.com/v1/search?count=1&language=ru&format=json&name=" + Uri.encode(city))
                              val gc = g.openConnection() as HttpURLConnection
                              gc.connectTimeout = 6000
                              gc.readTimeout = 6000
                              val gb = gc.inputStream.bufferedReader().use { it.readText() }
                              val res = JSONObject(gb).optJSONArray("results")
                              if (res == null || res.length() == 0) throw Exception("город не найден")
                              val r0 = res.getJSONObject(0)
                              lat = r0.getDouble("latitude")
                              lon = r0.getDouble("longitude")
                              p.edit().putString("geo_city", city).putString("lat", lat.toString()).putString("lon", lon.toString()).apply()
                          }
                      }
                      val u = URL("https://api.open-meteo.com/v1/forecast?latitude=" + lat + "&longitude=" + lon + "&current=temperature_2m,weather_code&timezone=auto")
                      val con = u.openConnection() as HttpURLConnection
                      con.connectTimeout = 6000
                      con.readTimeout = 6000
                      val body = con.inputStream.bufferedReader().use { it.readText() }
                      val cur = JSONObject(body).getJSONObject("current")
                      val t = Math.round(cur.getDouble("temperature_2m")).toInt()
                      val code = cur.getInt("weather_code")
                      "Город " + city + ": " + tempWord(t) + ", " + codeWord(code) + "."
                  } catch (e: Exception) {
                      JuraService.writeLog(c, "Погода: " + e)
                      "Не удалось узнать погоду."
                  }
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/Wake.kt <<'EOF'
          package com.jura.assistant

          import android.Manifest
          import android.app.AlarmManager
          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.app.PendingIntent
          import android.app.Service
          import android.content.BroadcastReceiver
          import android.content.ContentUris
          import android.content.Context
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.content.pm.ServiceInfo
          import android.media.AudioAttributes
          import android.media.MediaPlayer
          import android.media.RingtoneManager
          import android.net.Uri
          import android.os.Build
          import android.os.Handler
          import android.os.IBinder
          import android.os.Looper
          import android.os.PowerManager
          import android.provider.MediaStore
          import android.speech.tts.TextToSpeech
          import android.speech.tts.UtteranceProgressListener
          import android.speech.tts.Voice
          import java.util.Calendar
          import java.util.Locale

          object Wake {
              private fun op(c: Context): PendingIntent {
                  return PendingIntent.getBroadcast(c, 77, Intent(c, WakeReceiver::class.java),
                      PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
              }

              fun schedule(c: Context, at: Long) {
                  val am = c.getSystemService(Context.ALARM_SERVICE) as AlarmManager
                  val show = PendingIntent.getActivity(c, 78, Intent(c, MainActivity::class.java),
                      PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
                  am.setAlarmClock(AlarmManager.AlarmClockInfo(at, show), op(c))
                  c.getSharedPreferences("jura", Context.MODE_PRIVATE).edit().putLong("wake_at", at).apply()
              }

              fun cancel(c: Context) {
                  val am = c.getSystemService(Context.ALARM_SERVICE) as AlarmManager
                  am.cancel(op(c))
                  c.getSharedPreferences("jura", Context.MODE_PRIVATE).edit().remove("wake_at").apply()
              }
          }

          class WakeReceiver : BroadcastReceiver() {
              override fun onReceive(c: Context, i: Intent) {
                  val p = c.getSharedPreferences("jura", Context.MODE_PRIVATE)
                  if (i.action == Intent.ACTION_BOOT_COMPLETED) {
                      val at = p.getLong("wake_at", 0L)
                      if (at > System.currentTimeMillis()) Wake.schedule(c, at)
                      return
                  }
                  p.edit().remove("wake_at").apply()
                  try {
                      c.startForegroundService(Intent(c, WakeService::class.java))
                  } catch (e: Exception) {
                      JuraService.writeLog(c, "Будильник не запустился: " + e)
                  }
              }
          }

          class WakeService : Service(), TextToSpeech.OnInitListener {
              companion object {
                  @Volatile
                  var alive = false
              }

              private val h = Handler(Looper.getMainLooper())
              private var tts: TextToSpeech? = null
              private var mp: MediaPlayer? = null
              private var wl: PowerManager.WakeLock? = null
              private var greeting = ""
              private var talking = false
              private var stopped = false
              private var tracks: List<Uri> = emptyList()
              private var idx = 0
              private var fails = 0

              override fun onBind(i: Intent?): IBinder? = null

              override fun onStartCommand(i: Intent?, f: Int, id: Int): Int {
                  val a = i?.action
                  if (a == "stop") {
                      finish()
                  } else if (a == "snooze") {
                      Wake.schedule(this, System.currentTimeMillis() + 5 * 60 * 1000L)
                      finish()
                  }
                  return START_NOT_STICKY
              }

              @Suppress("DEPRECATION")
              override fun onCreate() {
                  super.onCreate()
                  alive = true
                  val nm = getSystemService(NotificationManager::class.java)
                  nm.createNotificationChannel(NotificationChannel("wake", "Будильник JURA", NotificationManager.IMPORTANCE_HIGH))
                  val fl = PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
                  val stopPi = PendingIntent.getService(this, 1, Intent(this, WakeService::class.java).setAction("stop"), fl)
                  val snoozePi = PendingIntent.getService(this, 2, Intent(this, WakeService::class.java).setAction("snooze"), fl)
                  val openPi = PendingIntent.getActivity(this, 3, Intent(this, MainActivity::class.java), fl)
                  val n = Notification.Builder(this, "wake")
                      .setContentTitle("JURA: пора вставать")
                      .setContentText("Нажмите «Стоп», чтобы выключить")
                      .setSmallIcon(R.drawable.ic_notif)
                      .setOngoing(true)
                      .setCategory(Notification.CATEGORY_ALARM)
                      .setContentIntent(openPi)
                      .addAction(R.drawable.ic_notif, "Стоп", stopPi)
                      .addAction(R.drawable.ic_notif, "Ещё 5 минут", snoozePi)
                      .build()
                  try {
                      if (Build.VERSION.SDK_INT >= 29) {
                          startForeground(2, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK)
                      } else {
                          startForeground(2, n)
                      }
                  } catch (e: Exception) {
                      JuraService.writeLog(this, "Будильник: foreground не удался: " + e)
                      alive = false
                      stopSelf()
                      return
                  }
                  try {
                      val pm = getSystemService(Context.POWER_SERVICE) as PowerManager
                      wl = pm.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "jura:wake")
                      wl?.acquire(12 * 60 * 1000L)
                  } catch (e: Exception) {}
                  loadTracks()
                  playNext()
                  h.postDelayed({ finish() }, 10 * 60 * 1000L)
                  Thread {
                      val cal = Calendar.getInstance()
                      val hh = cal.get(Calendar.HOUR_OF_DAY)
                      val mm = cal.get(Calendar.MINUTE)
                      val g = "Доброе утро, " + Wx.who(this) + ". Сейчас " + hh + " " + "%02d".format(mm) + ". " + Wx.text(this)
                      h.post {
                          greeting = g
                          if (!stopped) tts = TextToSpeech(this, this)
                      }
                  }.start()
              }

              override fun onInit(s: Int) {
                  val t = tts ?: return
                  if (stopped || s != TextToSpeech.SUCCESS) return
                  t.setLanguage(Locale("ru", "RU"))
                  t.setAudioAttributes(AudioAttributes.Builder()
                      .setUsage(AudioAttributes.USAGE_ALARM)
                      .setContentType(AudioAttributes.CONTENT_TYPE_SPEECH)
                      .build())
                  val p = getSharedPreferences("jura", MODE_PRIVATE)
                  val pi = p.getInt("profile", 0).coerceIn(0, Prof.names.size - 1)
                  try {
                      val all = t.getVoices() ?: emptySet<Voice>()
                      val vs = all.filter {
                          it.locale.language == "ru" &&
                              !it.features.contains(TextToSpeech.Engine.KEY_FEATURE_NOT_INSTALLED)
                      }.sortedBy { it.name }
                      if (vs.isNotEmpty()) t.setVoice(vs[pi % vs.size])
                  } catch (e: Exception) {}
                  t.setPitch(p.getFloat("pitch", Prof.pitch[pi]))
                  t.setSpeechRate(p.getFloat("rate", Prof.rate[pi]))
                  t.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
                      override fun onStart(u: String?) { h.post { talking = true; vol(0.2f) } }
                      override fun onError(u: String?) { h.post { talking = false; vol(1.0f) } }
                      override fun onDone(u: String?) { h.post { talking = false; vol(1.0f) } }
                  })
                  t.speak(greeting, TextToSpeech.QUEUE_FLUSH, null, "w")
              }

              private fun vol(v: Float) {
                  try { mp?.setVolume(v, v) } catch (e: Exception) {}
              }

              private fun loadTracks() {
                  val list = ArrayList<Uri>()
                  try {
                      val perm = if (Build.VERSION.SDK_INT >= 33) Manifest.permission.READ_MEDIA_AUDIO else Manifest.permission.READ_EXTERNAL_STORAGE
                      if (checkSelfPermission(perm) == PackageManager.PERMISSION_GRANTED) {
                          val col = MediaStore.Audio.Media.EXTERNAL_CONTENT_URI
                          val cur = contentResolver.query(col, arrayOf(MediaStore.Audio.Media._ID),
                              MediaStore.Audio.Media.IS_MUSIC + " != 0", null, null)
                          if (cur != null) {
                              while (cur.moveToNext()) {
                                  list.add(ContentUris.withAppendedId(col, cur.getLong(0)))
                              }
                              cur.close()
                          }
                      }
                  } catch (e: Exception) {}
                  list.shuffle()
                  tracks = list
              }

              private fun playNext() {
                  if (stopped) return
                  try { mp?.release() } catch (e: Exception) {}
                  mp = null
                  if (fails >= 8) return
                  val uri: Uri = if (tracks.isEmpty()) RingtoneManager.getDefaultUri(RingtoneManager.TYPE_ALARM) else tracks[idx % tracks.size]
                  idx++
                  try {
                      val m = MediaPlayer()
                      m.setAudioAttributes(AudioAttributes.Builder()
                          .setUsage(AudioAttributes.USAGE_ALARM)
                          .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC)
                          .build())
                      m.setDataSource(this, uri)
                      m.setOnCompletionListener { playNext() }
                      m.setOnErrorListener { _, _, _ ->
                          fails++
                          h.post { playNext() }
                          true
                      }
                      m.prepare()
                      val v = if (talking) 0.2f else 1.0f
                      m.setVolume(v, v)
                      m.start()
                      mp = m
                      fails = 0
                  } catch (e: Exception) {
                      fails++
                      JuraService.writeLog(this, "Будильник плеер: " + e)
                      h.postDelayed({ playNext() }, 500)
                  }
              }

              private fun cleanup() {
                  stopped = true
                  alive = false
                  h.removeCallbacksAndMessages(null)
                  try { mp?.stop() } catch (e: Exception) {}
                  try { mp?.release() } catch (e: Exception) {}
                  mp = null
                  try { tts?.stop() } catch (e: Exception) {}
                  try { tts?.shutdown() } catch (e: Exception) {}
                  tts = null
                  try { if (wl?.isHeld == true) wl?.release() } catch (e: Exception) {}
              }

              private fun finish() {
                  if (stopped) return
                  cleanup()
                  stopForeground(true)
                  stopSelf()
              }

              override fun onDestroy() {
                  cleanup()
                  super.onDestroy()
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/Hud.kt <<'EOF'
          package com.jura.assistant

          import android.content.Context
          import android.graphics.Canvas
          import android.graphics.Color
          import android.graphics.Paint
          import android.graphics.RectF
          import android.view.View

          class Hud(ctx: Context) : View(ctx) {
              var mode = 0
              private val p = Paint(Paint.ANTI_ALIAS_FLAG)
              private val green = Color.parseColor("#39FF14")
              private var t = 0f
              private val rc = RectF()

              private fun glow(w: Float, d: () -> Unit) {
                  p.color = green
                  p.strokeWidth = w * 4f
                  p.alpha = 40
                  d()
                  p.strokeWidth = w
                  p.alpha = 255
                  d()
              }

              override fun onDraw(c: Canvas) {
                  val w = width.toFloat()
                  val h = height.toFloat()
                  t += 0.04f
                  c.drawColor(Color.parseColor("#000A00"))
                  p.style = Paint.Style.STROKE
                  p.strokeCap = Paint.Cap.ROUND

                  glow(2f) { c.drawLine(w * 0.05f, h * 0.10f, w * 0.95f, h * 0.10f, p) }

                  val cx = w * 0.5f
                  val cy = h * 0.27f
                  val bigR = w * 0.40f
                  glow(3f) { c.drawCircle(cx, cy, bigR * 0.55f, p) }
                  glow(2f) { c.drawCircle(cx, cy, bigR * 0.75f, p) }
                  glow(1.5f) { c.drawCircle(cx, cy, bigR * 0.92f, p) }
                  rc.set(cx - bigR, cy - bigR, cx + bigR, cy + bigR)
                  val rot = t * 40f * (if (mode == 0) 0.2f else 1f)
                  glow(8f) {
                      c.drawArc(rc, rot, 60f, false, p)
                      c.drawArc(rc, rot + 120f, 40f, false, p)
                      c.drawArc(rc, rot + 220f, 70f, false, p)
                  }

                  val mw = w * 0.05f
                  p.color = green
                  p.alpha = 255
                  p.style = Paint.Style.FILL
                  rc.set(cx - mw, cy - mw * 2.2f, cx + mw, cy + mw * 0.6f)
                  c.drawRoundRect(rc, mw, mw, p)
                  p.style = Paint.Style.STROKE
                  p.strokeWidth = w * 0.012f
                  rc.set(cx - mw * 1.7f, cy - mw * 1.4f, cx + mw * 1.7f, cy + mw * 1.6f)
                  c.drawArc(rc, 0f, 180f, false, p)
                  c.drawLine(cx, cy + mw * 1.6f, cx, cy + mw * 2.4f, p)
                  c.drawLine(cx - mw, cy + mw * 2.4f, cx + mw, cy + mw * 2.4f, p)

                  val wy = h * 0.473f
                  val amp = (if (mode == 0) 0.004f else if (mode == 1) 0.02f else 0.055f) * h
                  p.strokeWidth = w * 0.009f
                  for (i in 0..40) {
                      val x = w * 0.12f + (w * 0.76f) * i / 40f
                      val env = 0.25f + 0.75f * (1f - Math.abs(i - 20) / 20f)
                      val s = Math.abs(Math.sin((t * 3f + i * 0.6f).toDouble())).toFloat()
                      val hb = amp * env * (0.35f + 0.65f * s)
                      c.drawLine(x, wy - hb - 2f, x, wy + hb + 2f, p)
                  }

                  rc.set(w * 0.10f, h * 0.50f, w * 0.90f, h * 0.60f)
                  glow(2.5f) { c.drawRoundRect(rc, h * 0.03f, h * 0.03f, p) }

                  for (k in 0..3) {
                      val s = 1f - k * 0.2f
                      rc.set(cx - w * 0.45f * s, h * 0.78f - h * 0.035f * s, cx + w * 0.45f * s, h * 0.78f + h * 0.035f * s)
                      glow(2f) { c.drawOval(rc, p) }
                  }
                  p.color = green
                  p.alpha = 70
                  p.strokeWidth = 1.5f
                  for (i in -6..6) {
                      c.drawLine(cx + i * w * 0.02f, h * 0.80f, cx + i * w * 0.17f, h, p)
                  }
                  for (j in 1..5) {
                      val yy = h * 0.80f + h * 0.2f * j * j / 25f
                      c.drawLine(0f, yy, w, yy, p)
                  }

                  rc.set(w * 0.04f, h * 0.861f, w * 0.96f, h * 0.928f)
                  glow(3f) { c.drawRoundRect(rc, h * 0.034f, h * 0.034f, p) }
                  p.style = Paint.Style.FILL
                  p.color = green
                  p.alpha = 255
                  for (k in 0..2) {
                      c.drawCircle(w * 0.89f, h * (0.8795f + k * 0.0145f), w * 0.008f, p)
                  }

                  p.style = Paint.Style.STROKE
                  p.strokeWidth = w * 0.012f
                  for (k in 0..2) {
                      val yy = h * (0.053f + k * 0.011f)
                      c.drawLine(w * 0.04f, yy, w * 0.13f, yy, p)
                  }
                  val gx = w * 0.92f
                  val gy = h * 0.062f
                  c.drawCircle(gx, gy, w * 0.025f, p)
                  for (k in 0..7) {
                      val a = k * Math.PI / 4
                      val ca = Math.cos(a).toFloat()
                      val sa = Math.sin(a).toFloat()
                      c.drawLine(gx + ca * w * 0.035f, gy + sa * w * 0.035f, gx + ca * w * 0.048f, gy + sa * w * 0.048f, p)
                  }

                  postInvalidateDelayed(40)
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/MainActivity.kt <<'EOF'
          package com.jura.assistant

          import android.Manifest
          import android.app.Activity
          import android.app.ActivityManager
          import android.content.Context
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.graphics.Color
          import android.graphics.Typeface
          import android.net.Uri
          import android.os.Build
          import android.os.Bundle
          import android.os.Handler
          import android.os.Looper
          import android.text.TextUtils
          import android.view.Gravity
          import android.view.View
          import android.view.ViewGroup
          import android.view.inputmethod.EditorInfo
          import android.widget.EditText
          import android.widget.ImageView
          import android.widget.TextView
          import android.widget.Toast

          class Fr(ctx: Context) : ViewGroup(ctx) {
              private val rects = ArrayList<FloatArray>()

              fun put(v: View, x0: Float, y0: Float, x1: Float, y1: Float) {
                  addView(v)
                  rects.add(floatArrayOf(x0, y0, x1, y1))
              }

              override fun onMeasure(w: Int, h: Int) {
                  val ww = View.MeasureSpec.getSize(w)
                  val hh = View.MeasureSpec.getSize(h)
                  setMeasuredDimension(ww, hh)
                  for (i in 0 until childCount) {
                      val r = rects[i]
                      getChildAt(i).measure(
                          View.MeasureSpec.makeMeasureSpec(((r[2] - r[0]) * ww).toInt(), View.MeasureSpec.EXACTLY),
                          View.MeasureSpec.makeMeasureSpec(((r[3] - r[1]) * hh).toInt(), View.MeasureSpec.EXACTLY))
                  }
              }

              override fun onLayout(changed: Boolean, l: Int, t: Int, r: Int, b: Int) {
                  val ww = r - l
                  val hh = b - t
                  for (i in 0 until childCount) {
                      val q = rects[i]
                      getChildAt(i).layout((q[0] * ww).toInt(), (q[1] * hh).toInt(), (q[2] * ww).toInt(), (q[3] * hh).toInt())
                  }
              }
          }

          class MainActivity : Activity() {
              private val h = Handler(Looper.getMainLooper())
              private lateinit var st1: TextView
              private lateinit var st2: TextView
              private var hud: Hud? = null
              private val tick = object : Runnable {
                  override fun run() {
                      refresh()
                      h.postDelayed(this, 700)
                  }
              }

              override fun onCreate(b: Bundle?) {
                  super.onCreate(b)
                  window.statusBarColor = Color.BLACK
                  window.navigationBarColor = Color.BLACK
                  val green = Color.parseColor("#39FF14")
                  val white = Color.WHITE
                  val root = Fr(this)
                  root.setBackgroundColor(Color.parseColor("#000A00"))
                  val bgId = resources.getIdentifier("jura_bg", "drawable", packageName)
                  val hasBg = bgId != 0

                  fun label(t: String, sp: Float, color: Int, bold: Boolean): TextView {
                      val v = TextView(this)
                      v.text = t
                      v.textSize = sp
                      v.setTextColor(color)
                      v.gravity = Gravity.CENTER
                      v.setSingleLine(true)
                      v.ellipsize = TextUtils.TruncateAt.END
                      v.includeFontPadding = false
                      if (bold) v.setTypeface(null, Typeface.BOLD)
                      return v
                  }

                  fun patch(x0: Float, y0: Float, x1: Float, y1: Float, color: String) {
                      val v = View(this)
                      v.setBackgroundColor(Color.parseColor(color))
                      root.put(v, x0, y0, x1, y1)
                  }

                  if (hasBg) {
                      val bg = ImageView(this)
                      bg.scaleType = ImageView.ScaleType.FIT_XY
                      bg.setImageResource(bgId)
                      root.put(bg, 0f, 0f, 1f, 1f)
                      patch(0.352f, 0.0406f, 0.652f, 0.0759f, "#000200")
                      patch(0.2854f, 0.0781f, 0.7134f, 0.0973f, "#010401")
                      patch(0.2378f, 0.5294f, 0.761f, 0.5882f, "#000A00")
                      patch(0.0856f, 0.8824f, 0.2735f, 0.9091f, "#000700")
                  } else {
                      val hd = Hud(this)
                      hud = hd
                      root.put(hd, 0f, 0f, 1f, 1f)
                  }

                  root.put(label("JURA", 28f, green, true), 0.30f, 0.040f, 0.70f, 0.076f)
                  root.put(label("Ваш голосовой помощник", 12f, white, false), 0.15f, 0.0781f, 0.85f, 0.0973f)
                  st1 = label("", 20f, green, true)
                  st2 = label("", 15f, white, false)
                  root.put(st1, 0.2f, 0.531f, 0.8f, 0.561f)
                  root.put(st2, 0.2f, 0.562f, 0.8f, 0.592f)

                  val toSettings = View.OnClickListener { startActivity(Intent(this, SettingsActivity::class.java)) }
                  val menu = View(this)
                  menu.setOnClickListener(toSettings)
                  root.put(menu, 0.02f, 0.035f, 0.14f, 0.085f)
                  val gear = View(this)
                  gear.setOnClickListener(toSettings)
                  root.put(gear, 0.86f, 0.035f, 0.98f, 0.085f)
                  val dots = View(this)
                  dots.setOnClickListener(toSettings)
                  root.put(dots, 0.84f, 0.872f, 0.96f, 0.918f)
                  val mic = View(this)
                  mic.setOnClickListener { toggle() }
                  root.put(mic, 0.30f, 0.20f, 0.70f, 0.34f)

                  val ed = EditText(this)
                  ed.hint = "Поиск"
                  ed.setHintTextColor(Color.parseColor("#CCFFFFFF"))
                  ed.setTextColor(white)
                  ed.textSize = 16f
                  ed.setBackgroundColor(Color.TRANSPARENT)
                  ed.setSingleLine(true)
                  ed.imeOptions = EditorInfo.IME_ACTION_SEARCH
                  ed.setPadding(0, 0, 0, 0)
                  ed.setOnEditorActionListener { v, actionId, _ ->
                      if (actionId == EditorInfo.IME_ACTION_SEARCH) {
                          val q = v.text.toString().trim()
                          if (q.isNotEmpty()) {
                              try {
                                  startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com/search?q=" + Uri.encode(q))))
                              } catch (e: Exception) {}
                          }
                          true
                      } else {
                          false
                      }
                  }
                  root.put(ed, 0.09f, 0.8765f, 0.82f, 0.9135f)

                  setContentView(root)
                  askPerms()
              }

              override fun onResume() {
                  super.onResume()
                  h.removeCallbacks(tick)
                  h.post(tick)
              }

              override fun onPause() {
                  super.onPause()
                  h.removeCallbacks(tick)
              }

              @Suppress("DEPRECATION")
              private fun running(): Boolean {
                  return try {
                      val am = getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
                      am.getRunningServices(100).any { it.service.className == JuraService::class.java.name }
                  } catch (e: Exception) {
                      false
                  }
              }

              private fun refresh() {
                  if (!running()) {
                      st1.text = "JURA выключен"
                      st2.text = "Нажмите на микрофон"
                      hud?.mode = 0
                      return
                  }
                  val p = getSharedPreferences("jura", MODE_PRIVATE)
                  val s = p.getString("state", "Загрузка") ?: "Загрузка"
                  st1.text = s
                  st2.text = p.getString("phrase", "")
                  hud?.mode = if (s == "Говорю" || s == "Думаю" || s == "Ищу") 2 else 1
              }

              private fun toggle() {
                  if (running()) {
                      stopService(Intent(this, JuraService::class.java))
                  } else {
                      startJura()
                  }
                  h.postDelayed({ refresh() }, 400)
              }

              private fun startJura() {
                  if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
                      Toast.makeText(this, "Откройте настройки (шестерёнка) и нажмите 1", Toast.LENGTH_LONG).show()
                      askPerms()
                      return
                  }
                  startForegroundService(Intent(this, JuraService::class.java))
              }

              private fun askPerms() {
                  val perms = ArrayList<String>()
                  perms.add(Manifest.permission.RECORD_AUDIO)
                  perms.add(Manifest.permission.READ_CONTACTS)
                  perms.add(Manifest.permission.CALL_PHONE)
                  perms.add(Manifest.permission.SEND_SMS)
                  perms.add(Manifest.permission.POST_NOTIFICATIONS)
                  if (Build.VERSION.SDK_INT >= 33) {
                      perms.add(Manifest.permission.READ_MEDIA_AUDIO)
                  } else {
                      perms.add(Manifest.permission.READ_EXTERNAL_STORAGE)
                  }
                  requestPermissions(perms.toTypedArray(), 1)
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/SettingsActivity.kt <<'EOF'
          package com.jura.assistant

          import android.Manifest
          import android.app.Activity
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.graphics.Color
          import android.graphics.Typeface
          import android.graphics.drawable.GradientDrawable
          import android.net.Uri
          import android.os.Build
          import android.os.Bundle
          import android.provider.Settings
          import android.speech.tts.TextToSpeech
          import android.speech.tts.Voice
          import android.view.Gravity
          import android.view.ViewGroup
          import android.widget.Button
          import android.widget.EditText
          import android.widget.ImageView
          import android.widget.LinearLayout
          import android.widget.ScrollView
          import android.widget.TextView
          import android.widget.Toast
          import java.text.SimpleDateFormat
          import java.util.Date
          import java.util.Locale

          class SettingsActivity : Activity() {
              private lateinit var logView: TextView
              private lateinit var voiceView: TextView
              private lateinit var memView: TextView
              private lateinit var wakeView: TextView
              private var tts: TextToSpeech? = null
              private var ttsReady = false
              private val green = Color.parseColor("#39FF14")

              override fun onCreate(b: Bundle?) {
                  super.onCreate(b)
                  window.statusBarColor = Color.BLACK
                  window.navigationBarColor = Color.BLACK
                  val sv = ScrollView(this)
                  sv.setBackgroundColor(Color.parseColor("#040904"))
                  val l = LinearLayout(this)
                  l.orientation = LinearLayout.VERTICAL
                  l.setPadding(48, 96, 48, 64)
                  val sp = getSharedPreferences("jura", MODE_PRIVATE)

                  fun lp(top: Int): LinearLayout.LayoutParams {
                      val p = LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT)
                      p.topMargin = top
                      return p
                  }

                  fun head(t: String) {
                      val v = TextView(this)
                      v.text = t
                      v.textSize = 18f
                      v.setTextColor(green)
                      v.setTypeface(null, Typeface.BOLD)
                      l.addView(v, lp(48))
                  }

                  fun note(t: String): TextView {
                      val v = TextView(this)
                      v.text = t
                      v.textSize = 14f
                      v.setTextColor(Color.parseColor("#CFE8CF"))
                      l.addView(v, lp(8))
                      return v
                  }

                  fun btn(t: String, a: () -> Unit) {
                      val x = Button(this)
                      x.text = t
                      x.isAllCaps = false
                      x.setTextColor(green)
                      val gd = GradientDrawable()
                      gd.setColor(Color.parseColor("#0A1F0A"))
                      gd.setStroke(3, green)
                      gd.cornerRadius = 48f
                      x.background = gd
                      x.setOnClickListener { a() }
                      l.addView(x, lp(16))
                  }

                  fun field(hint: String, key: String): EditText {
                      val e = EditText(this)
                      e.hint = hint
                      e.setHintTextColor(Color.parseColor("#7FA37F"))
                      e.setTextColor(Color.WHITE)
                      e.setSingleLine(true)
                      e.setText(sp.getString(key, ""))
                      l.addView(e, lp(8))
                      return e
                  }

                  btn("← Назад") { finish() }

                  val logo = ImageView(this)
                  logo.setImageResource(R.drawable.ic_logo)
                  val llp = LinearLayout.LayoutParams(260, 260)
                  llp.gravity = Gravity.CENTER_HORIZONTAL
                  llp.topMargin = 24
                  l.addView(logo, llp)
                  val title = TextView(this)
                  title.text = "JURA Gemini: настройки"
                  title.textSize = 24f
                  title.setTextColor(green)
                  title.setTypeface(null, Typeface.BOLD)
                  title.gravity = Gravity.CENTER_HORIZONTAL
                  l.addView(title, lp(8))
                  val verView = note("Версия приложения: " + Wx.ver(this) + ". ИИ: Google Gemini.")
                  verView.gravity = Gravity.CENTER_HORIZONTAL

                  head("Первая настройка")
                  note("Нажмите по порядку 1, 2, 3, 5, потом вернитесь назад и нажмите на микрофон.")
                  btn("1. Дать разрешения") { askPerms() }
                  btn("2. Разрешить поверх других окон") {
                      startActivity(Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:" + packageName)))
                  }
                  btn("3. Снять ограничения батареи") {
                      startActivity(Intent(Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS))
                  }
                  btn("5. Доступ к уведомлениям") {
                      startActivity(Intent("android.settings.ACTION_NOTIFICATION_LISTENER_SETTINGS"))
                  }

                  head("Запуск")
                  btn("4. Запустить Джуру") { startJura() }
                  btn("Остановить") { stopService(Intent(this, JuraService::class.java)) }

                  head("Личное")
                  val fName = field("Ваше имя", "user_name")
                  val fCity = field("Город для погоды (по умолчанию Душанбе)", "city")
                  val fKey = field("Ключ Gemini (Google AI Studio)", "ai_key")
                  note("Бесплатный ключ: aistudio.google.com/apikey → Create API key → значок копирования. Ключ начинается с AQ. или AIza. Он хранится только на этом телефоне. Google может использовать запросы бесплатного плана для улучшения своих продуктов, поэтому не говорите ИИ пароли и личные тайны. Без ключа Джура отвечает на «что такое...» из Википедии.")
                  val aiView = note("")
                  btn("Сохранить и проверить") {
                      val k = Ai.clean(fKey.text.toString())
                      sp.edit()
                          .putString("user_name", fName.text.toString().trim())
                          .putString("city", fCity.text.toString().trim().ifEmpty { "Душанбе" })
                          .putString("ai_key", k)
                          .apply()
                      val head1 = "Длина ключа: " + k.length + " символов.\n"
                      if (k.isEmpty()) {
                          aiView.text = "Сохранено. Ключ не введён, ИИ выключен."
                      } else {
                          aiView.text = head1 + "Проверяю..."
                          Thread {
                              val res = Ai.test(this, k)
                              runOnUiThread { aiView.text = head1 + res }
                          }.start()
                      }
                  }
                  btn("Тест: «Где находится Москва?»") {
                      val k = Ai.clean(fKey.text.toString())
                      sp.edit().putString("ai_key", k).apply()
                      val head2 = "Длина ключа: " + k.length + " символов.\n"
                      aiView.text = head2 + "Спрашиваю Gemini..."
                      Thread {
                          val txt = try {
                              Ai.ask(this, k, "Где находится Москва?")
                          } catch (e: AiErr) {
                              "Ошибка: " + e.message + "\n" + e.detail
                          } catch (e: Exception) {
                              "Ошибка: " + e
                          }
                          runOnUiThread {
                              aiView.text = head2 + txt
                              speakTest(txt)
                          }
                      }.start()
                  }

                  head("Умный будильник")
                  wakeView = note("")
                  note("Утром Джура включит музыку, скажет время и погоду. Проверьте, что громкость будильника на телефоне не нулевая.")
                  btn("Отменить умный будильник") {
                      Wake.cancel(this)
                      showWake()
                  }

                  head("Память")
                  memView = note("")
                  btn("Забыть заметки и историю") {
                      sp.edit().remove("notes").remove("history").apply()
                      showMem()
                  }

                  head("Голос")
                  voiceView = note("")
                  for (i in Prof.names.indices) {
                      btn("Голос: " + Prof.names[i]) { pick(i) }
                  }
                  note("Голосом: «Джура, поменяй голос».")

                  head("Журнал")
                  btn("Обновить журнал") { showLog() }
                  btn("Очистить журнал") {
                      sp.edit().remove("log").apply()
                      showLog()
                  }
                  logView = TextView(this)
                  logView.textSize = 12f
                  logView.setTextColor(Color.parseColor("#CFE8CF"))
                  logView.setTextIsSelectable(true)
                  l.addView(logView, lp(16))

                  sv.addView(l)
                  setContentView(sv)
                  tts = TextToSpeech(this) { s ->
                      if (s == TextToSpeech.SUCCESS) {
                          tts?.setLanguage(Locale("ru", "RU"))
                          ttsReady = true
                      }
                  }
                  showLog()
                  showVoice()
                  showMem()
                  showWake()
              }

              override fun onResume() {
                  super.onResume()
                  showLog()
                  showVoice()
                  showMem()
                  showWake()
              }

              override fun onDestroy() {
                  try { tts?.shutdown() } catch (e: Exception) {}
                  super.onDestroy()
              }

              private fun showLog() {
                  logView.text = getSharedPreferences("jura", MODE_PRIVATE).getString("log", "Журнал пуст")
              }

              private fun showMem() {
                  val n = (getSharedPreferences("jura", MODE_PRIVATE).getString("notes", "") ?: "").split("\n").filter { it.isNotBlank() }.size
                  memView.text = "Заметок в памяти: " + n + ". Голосом: «запомни, что ...», «что ты помнишь», «забудь всё»."
              }

              private fun showWake() {
                  val at = getSharedPreferences("jura", MODE_PRIVATE).getLong("wake_at", 0L)
                  wakeView.text = if (at > System.currentTimeMillis()) {
                      "Следующий: " + SimpleDateFormat("d MMMM, HH:mm", Locale("ru", "RU")).format(Date(at))
                  } else {
                      "Не установлен. Голосом: «Джура, разбуди меня в семь тридцать»."
                  }
              }

              private fun showVoice() {
                  val i = getSharedPreferences("jura", MODE_PRIVATE).getInt("profile", 0).coerceIn(0, Prof.names.size - 1)
                  voiceView.text = "Сейчас: " + Prof.names[i]
              }

              private fun ruVoices(t: TextToSpeech): List<Voice> {
                  return try {
                      val all = t.getVoices() ?: emptySet<Voice>()
                      all.filter {
                          it.locale.language == "ru" &&
                              !it.features.contains(TextToSpeech.Engine.KEY_FEATURE_NOT_INSTALLED)
                      }.sortedBy { it.name }
                  } catch (e: Exception) {
                      emptyList()
                  }
              }

              private fun speakTest(s: String) {
                  val t = tts
                  if (t == null || !ttsReady) return
                  val i = getSharedPreferences("jura", MODE_PRIVATE).getInt("profile", 0).coerceIn(0, Prof.names.size - 1)
                  try {
                      val vs = ruVoices(t)
                      if (vs.isNotEmpty()) t.setVoice(vs[i % vs.size])
                  } catch (e: Exception) {}
                  t.setPitch(Prof.pitch[i])
                  t.setSpeechRate(Prof.rate[i])
                  t.speak(s.take(300), TextToSpeech.QUEUE_FLUSH, null, "ai")
              }

              private fun pick(i: Int) {
                  getSharedPreferences("jura", MODE_PRIVATE).edit().putInt("profile", i).remove("pitch").remove("rate").apply()
                  showVoice()
                  val t = tts
                  if (t == null || !ttsReady) return
                  try {
                      val vs = ruVoices(t)
                      if (vs.isNotEmpty()) t.setVoice(vs[i % vs.size])
                  } catch (e: Exception) {}
                  t.setPitch(Prof.pitch[i])
                  t.setSpeechRate(Prof.rate[i])
                  t.speak("Я Джура, к вашим услугам, сэр.", TextToSpeech.QUEUE_FLUSH, null, "p")
              }

              private fun startJura() {
                  if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
                      Toast.makeText(this, "Сначала нажмите 1 и разрешите микрофон", Toast.LENGTH_LONG).show()
                      askPerms()
                      return
                  }
                  startForegroundService(Intent(this, JuraService::class.java))
              }

              private fun askPerms() {
                  val perms = ArrayList<String>()
                  perms.add(Manifest.permission.RECORD_AUDIO)
                  perms.add(Manifest.permission.READ_CONTACTS)
                  perms.add(Manifest.permission.CALL_PHONE)
                  perms.add(Manifest.permission.SEND_SMS)
                  perms.add(Manifest.permission.POST_NOTIFICATIONS)
                  if (Build.VERSION.SDK_INT >= 33) {
                      perms.add(Manifest.permission.READ_MEDIA_AUDIO)
                  } else {
                      perms.add(Manifest.permission.READ_EXTERNAL_STORAGE)
                  }
                  requestPermissions(perms.toTypedArray(), 1)
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/JuraNotif.kt <<'EOF'
          package com.jura.assistant

          import android.app.Notification
          import android.service.notification.NotificationListenerService
          import android.service.notification.StatusBarNotification

          object NotifStore {
              class Item(val pkg: String, val who: String, val text: String)

              val whatsapp = listOf("com.whatsapp", "com.whatsapp.w4b")
              val instagram = listOf("com.instagram.android")
              val telegram = listOf("org.telegram.messenger", "org.telegram.messenger.web")
              val watched = whatsapp + instagram + telegram

              private val items = ArrayList<Item>()

              @Synchronized
              fun add(i: Item) {
                  items.removeAll { it.pkg == i.pkg && it.who == i.who && it.text == i.text }
                  items.add(i)
                  while (items.size > 30) items.removeAt(0)
              }

              @Synchronized
              fun recent(pk: List<String>, n: Int): List<Item> {
                  return items.filter { pk.contains(it.pkg) }.takeLast(n).reversed()
              }
          }

          class JuraNotifService : NotificationListenerService() {
              override fun onListenerConnected() {
                  try {
                      val arr = activeNotifications
                      if (arr != null) {
                          for (s in arr) take(s)
                      }
                  } catch (e: Exception) {}
                  JuraService.writeLog(this, "Доступ к уведомлениям работает")
              }

              override fun onNotificationPosted(sbn: StatusBarNotification?) {
                  if (sbn != null) take(sbn)
              }

              private fun take(sbn: StatusBarNotification) {
                  try {
                      if (!NotifStore.watched.contains(sbn.packageName)) return
                      val n = sbn.notification ?: return
                      if ((n.flags and Notification.FLAG_GROUP_SUMMARY) != 0) return
                      val ex = n.extras ?: return
                      val who = ex.getCharSequence(Notification.EXTRA_TITLE)?.toString() ?: ""
                      val text = ex.getCharSequence(Notification.EXTRA_TEXT)?.toString() ?: ""
                      if (text.isBlank()) return
                      NotifStore.add(NotifStore.Item(sbn.packageName, who, text))
                  } catch (e: Exception) {}
              }
          }
          EOF
          cat > app/src/main/java/com/jura/assistant/JuraService.kt <<'EOF'
          package com.jura.assistant

          import android.Manifest
          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.app.Service
          import android.content.ContentUris
          import android.content.Context
          import android.content.Intent
          import android.content.SharedPreferences
          import android.content.pm.PackageManager
          import android.content.pm.ServiceInfo
          import android.hardware.camera2.CameraCharacteristics
          import android.hardware.camera2.CameraManager
          import android.media.AudioAttributes
          import android.media.AudioManager
          import android.media.MediaPlayer
          import android.net.Uri
          import android.os.BatteryManager
          import android.os.Build
          import android.os.Bundle
          import android.os.Handler
          import android.os.IBinder
          import android.os.Looper
          import android.os.PowerManager
          import android.provider.AlarmClock
          import android.provider.ContactsContract
          import android.provider.MediaStore
          import android.provider.Settings
          import android.speech.tts.TextToSpeech
          import android.speech.tts.UtteranceProgressListener
          import android.speech.tts.Voice
          import android.telecom.TelecomManager
          import android.telephony.SmsManager
          import android.util.Log
          import org.json.JSONArray
          import org.json.JSONObject
          import org.vosk.Model
          import org.vosk.Recognizer
          import org.vosk.android.RecognitionListener
          import org.vosk.android.SpeechService
          import org.vosk.android.StorageService
          import java.io.IOException
          import java.net.HttpURLConnection
          import java.net.URL
          import java.text.SimpleDateFormat
          import java.util.Calendar
          import java.util.Date
          import java.util.Locale

          class JuraService : Service(), TextToSpeech.OnInitListener {
              companion object {
                  fun writeLog(c: Context, m: String) {
                      Log.d("Jura", m)
                      try {
                          val p = c.getSharedPreferences("jura", Context.MODE_PRIVATE)
                          val t = SimpleDateFormat("HH:mm:ss", Locale.US).format(Date())
                          val old = p.getString("log", "") ?: ""
                          val lines = (old + "\n" + t + " " + m).trim().split("\n").takeLast(40)
                          p.edit().putString("log", lines.joinToString("\n")).apply()
                      } catch (e: Exception) {}
                  }
              }

              private var tts: TextToSpeech? = null
              private var ttsOk = false
              private var model: Model? = null
              private var svc: SpeechService? = null
              private val h = Handler(Looper.getMainLooper())
              private var awaiting = false
              private var followUntil = 0L
              private var aiSpoke = false
              private var running = true
              private var speaking = false
              private var speakId = 0
              private var errCount = 0
              private var last = ""
              private var wl: PowerManager.WakeLock? = null
              private val ru = Locale("ru", "RU")

              private var player: MediaPlayer? = null
              private var tracks: List<Pair<Uri, String>> = emptyList()
              private var trackIdx = 0
              private var musicFail = 0
              private val musicVol = 0.6f

              private var pending: (() -> Unit)? = null
              private var pendingAt = 0L

              private val numMap = mapOf(
                  "ноль" to 0, "один" to 1, "одна" to 1, "одну" to 1, "два" to 2, "две" to 2, "три" to 3,
                  "четыре" to 4, "пять" to 5, "шесть" to 6, "семь" to 7, "восемь" to 8, "девять" to 9,
                  "десять" to 10, "одиннадцать" to 11, "двенадцать" to 12, "тринадцать" to 13,
                  "четырнадцать" to 14, "пятнадцать" to 15, "шестнадцать" to 16, "семнадцать" to 17,
                  "восемнадцать" to 18, "девятнадцать" to 19, "двадцать" to 20, "тридцать" to 30,
                  "сорок" to 40, "пятьдесят" to 50)

              private val prefListener = SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
                  if (key == "profile") h.post { applyVoice() }
              }

              private fun log(m: String) { writeLog(this, m) }

              private fun prefs(): SharedPreferences = getSharedPreferences("jura", MODE_PRIVATE)

              private fun setState(s: String, p: String) {
                  try {
                      prefs().edit().putString("state", s).putString("phrase", p).apply()
                  } catch (e: Exception) {}
              }

              override fun onBind(i: Intent?): IBinder? = null

              override fun onStartCommand(i: Intent?, f: Int, id: Int): Int = START_NOT_STICKY

              override fun onCreate() {
                  super.onCreate()
                  log("Служба создана, Android " + Build.VERSION.SDK_INT + ", версия " + Wx.ver(this) + ", ИИ: Gemini")
                  setState("Загрузка", "Загружаю модель распознавания")
                  prefs().registerOnSharedPreferenceChangeListener(prefListener)
                  val nm = getSystemService(NotificationManager::class.java)
                  nm.createNotificationChannel(NotificationChannel("jura", "JURA", NotificationManager.IMPORTANCE_LOW))
                  val n = Notification.Builder(this, "jura")
                      .setContentTitle("JURA слушает")
                      .setSmallIcon(R.drawable.ic_notif)
                      .setOngoing(true)
                      .build()
                  val hasMic = checkSelfPermission(Manifest.permission.RECORD_AUDIO) == PackageManager.PERMISSION_GRANTED
                  log("Разрешение микрофона: " + hasMic)
                  try {
                      if (Build.VERSION.SDK_INT >= 29) {
                          startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_MICROPHONE)
                      } else {
                          startForeground(1, n)
                      }
                  } catch (e: Exception) {
                      log("startForeground не удался: " + e)
                      running = false
                      stopSelf()
                      return
                  }
                  try {
                      val pm = getSystemService(Context.POWER_SERVICE) as PowerManager
                      wl = pm.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "jura:wl")
                      wl?.acquire()
                  } catch (e: Exception) { log("WakeLock: " + e) }
                  tts = TextToSpeech(this, this)
              }

              override fun onInit(s: Int) {
                  val t = tts
                  if (t != null && s == TextToSpeech.SUCCESS) {
                      ttsOk = true
                      val r = t.setLanguage(ru)
                      log("TTS русский язык, код " + r + ", модуль " + t.defaultEngine)
                      applyVoice()
                      log("Русских голосов: " + ruVoices().size)
                      t.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
                          override fun onStart(u: String?) {}
                          override fun onError(u: String?) { done() }
                          override fun onDone(u: String?) { done() }
                      })
                  } else {
                      log("TTS не запустился, код " + s)
                  }
                  loadModel()
              }

              private fun ruVoices(): List<Voice> {
                  val t = tts ?: return emptyList()
                  return try {
                      val all = t.getVoices() ?: emptySet<Voice>()
                      all.filter {
                          it.locale.language == "ru" &&
                              !it.features.contains(TextToSpeech.Engine.KEY_FEATURE_NOT_INSTALLED)
                      }.sortedBy { it.name }
                  } catch (e: Exception) {
                      emptyList()
                  }
              }

              private fun applyVoice() {
                  val t = tts ?: return
                  val p = prefs()
                  val idx = p.getInt("profile", 0).coerceIn(0, Prof.names.size - 1)
                  try {
                      val vs = ruVoices()
                      if (vs.isNotEmpty()) t.setVoice(vs[idx % vs.size])
                  } catch (e: Exception) { log("Голос: " + e) }
                  t.setPitch(p.getFloat("pitch", Prof.pitch[idx]))
                  t.setSpeechRate(p.getFloat("rate", Prof.rate[idx]))
              }

              private fun changeVoice() {
                  val p = prefs()
                  val idx = (p.getInt("profile", 0) + 1) % Prof.names.size
                  p.edit().putInt("profile", idx).remove("pitch").remove("rate").apply()
                  applyVoice()
                  log("Голос: " + Prof.names[idx])
                  speak("Теперь я говорю так, сэр. Это голос " + Prof.names[idx] + ".")
              }

              private fun tune(dp: Float, dr: Float, phrase: String) {
                  val p = prefs()
                  val idx = p.getInt("profile", 0).coerceIn(0, Prof.names.size - 1)
                  val pitch = (p.getFloat("pitch", Prof.pitch[idx]) + dp).coerceIn(0.3f, 1.5f)
                  val rate = (p.getFloat("rate", Prof.rate[idx]) + dr).coerceIn(0.5f, 1.6f)
                  p.edit().putFloat("pitch", pitch).putFloat("rate", rate).apply()
                  tts?.setPitch(pitch)
                  tts?.setSpeechRate(rate)
                  log("Высота " + pitch + ", скорость " + rate)
                  speak(phrase)
              }

              private fun loadModel() {
                  log("Загружаю модель распознавания, подождите...")
                  StorageService.unpack(this, "model-ru", "model",
                      { m: Model ->
                          model = m
                          log("Модель загружена")
                          h.post {
                              if (running) {
                                  if (ttsOk) speak("Джура к вашим услугам, сэр.") else startRec()
                              }
                          }
                      },
                      { e: IOException ->
                          log("Не удалось загрузить модель: " + e)
                          running = false
                          h.post {
                              if (ttsOk) speak("Не удалось загрузить модель распознавания, сэр.") else stopSelf()
                          }
                      })
              }

              private fun done() {
                  h.post {
                      speaking = false
                      duck(false)
                      if (aiSpoke) {
                          aiSpoke = false
                          followUntil = System.currentTimeMillis() + 12000
                      }
                      if (!running) stopSelf() else startRec()
                  }
              }

              private fun speak(s: String, remember: Boolean = true) {
                  log("Говорю: " + s)
                  if (remember) last = s
                  setState("Говорю", s.take(90))
                  speakId++
                  val my = speakId
                  speaking = true
                  duck(true)
                  try { svc?.setPause(true) } catch (e: Exception) {}
                  if (tts == null || !ttsOk) {
                      speaking = false
                      duck(false)
                      if (!running) stopSelf() else startRec()
                      return
                  }
                  tts?.speak(s, TextToSpeech.QUEUE_FLUSH, null, "u")
                  h.postDelayed({
                      if (speaking && speakId == my) {
                          log("Синтезатор не ответил, продолжаю")
                          done()
                      }
                  }, 30000)
              }

              private fun ask(q: String, act: () -> Unit) {
                  pending = act
                  pendingAt = System.currentTimeMillis()
                  speak(q + " Скажите да или нет.", false)
              }

              private val listener = object : RecognitionListener {
                  override fun onPartialResult(hypothesis: String?) {}
                  override fun onResult(hypothesis: String?) { onText(hypothesis) }
                  override fun onFinalResult(hypothesis: String?) {}
                  override fun onError(exception: Exception?) {
                      log("Ошибка распознавания: " + exception)
                      errCount++
                      try { svc?.shutdown() } catch (e: Exception) {}
                      svc = null
                      if (errCount > 3) {
                          running = false
                          speak("Не удаётся запустить распознавание речи, сэр. Подробности в журнале.")
                      } else {
                          h.postDelayed({ if (running && !speaking) startRec() }, 1000)
                      }
                  }
                  override fun onTimeout() {}
              }

              private fun startRec() {
                  val m = model ?: return
                  if (!running) return
                  setState("Слушаю", "Скажите: Джура ...")
                  val cur = svc
                  if (cur != null) {
                      try { cur.setPause(false) } catch (e: Exception) { log("Пауза: " + e) }
                      return
                  }
                  try {
                      val r = Recognizer(m, 16000.0f)
                      val s = SpeechService(r, 16000.0f)
                      svc = s
                      s.startListening(listener)
                      log("Слушаю")
                  } catch (e: Exception) {
                      log("Запуск распознавания: " + e)
                      svc = null
                      running = false
                      speak("Не удаётся запустить распознавание речи, сэр.")
                  }
              }

              private fun onText(hyp: String?) {
                  if (speaking || hyp == null) return
                  val text = try { JSONObject(hyp).optString("text", "") } catch (e: Exception) { "" }
                  if (text.isBlank()) return
                  errCount = 0
                  log("Услышал: " + text)
                  setState("Услышал", text.take(90))
                  handle(text)
              }

              private fun handle(raw: String) {
                  val t = raw.lowercase(ru).trim()
                  val pd = pending
                  if (pd != null) {
                      if (System.currentTimeMillis() - pendingAt > 25000) {
                          pending = null
                      } else {
                          val ws = t.split(" ")
                          val yes = listOf("да", "давай", "звони", "отправляй", "подтверждаю", "конечно", "ага", "верно", "отправь")
                          val no = listOf("нет", "отмена", "отмени", "стоп", "не")
                          if (ws.any { yes.contains(it) }) {
                              pending = null
                              pd()
                              return
                          }
                          if (ws.any { no.contains(it) }) {
                              pending = null
                              speak("Хорошо, отменил, сэр.", false)
                              return
                          }
                          return
                      }
                  }
                  var cmd = t
                  val follow = System.currentTimeMillis() < followUntil
                  var named = awaiting || follow
                  if (!awaiting) {
                      val keys = listOf("джарвис", "жарвис", "джур", "жур", "дюр", "юра", "дур", "жор")
                      var idx = -1
                      var len = 0
                      for (k in keys) {
                          val p = t.indexOf(k)
                          if (p >= 0 && (idx < 0 || p < idx)) { idx = p; len = k.length }
                      }
                      if (idx >= 0) {
                          named = true
                          cmd = t.substring(idx + len)
                          if (cmd.isNotEmpty() && "аеуыи".indexOf(cmd[0]) >= 0 && (cmd.length == 1 || !cmd[1].isLetter())) {
                              cmd = cmd.substring(1)
                          }
                      }
                  }
                  cmd = cmd.trim(' ', ',', '.', '!')
                  if (!named && musicOn()) return
                  if (named && cmd.isEmpty()) {
                      awaiting = true
                      speak("Слушаю, сэр.", false)
                      return
                  }
                  awaiting = false
                  if (cmd.isEmpty()) return
                  if (!exec(cmd) && named) {
                      if (hasKey()) {
                          askAi(cmd)
                      } else if (isWiki(cmd)) {
                          wiki(cmd)
                      } else {
                          speak("Простите, сэр, я не понял команду. Чтобы я отвечал на любые вопросы, вставьте ключ Gemini в настройках.", false)
                      }
                  }
              }

              private fun isWiki(c: String): Boolean {
                  return Regex("^(что такое|кто такой|кто такая|кто такие|расскажи про|расскажи о)\\s+.+$").matches(c)
              }

              private fun exec(c: String): Boolean {
                  if (WakeService.alive && (c.contains("стоп") || c.contains("хватит") || c.contains("выключ") || c.contains("встал") || c.contains("тише"))) {
                      startService(Intent(this, WakeService::class.java).setAction("stop"))
                      return true
                  }
                  if (musicCmd(c)) return true
                  if (sysCmd(c)) return true
                  val short = c.length < 35
                  val sms = Regex("^(?:отправь|напиши|пошли|отправить)\\s+(?:смс|эсэмэс|смску|сообщение)\\s+(.+?)\\s+(?:текст|что)\\s+(.+)$").find(c)
                  val call = Regex("^(позвони|набери|звони|позвонить)\\s+(.+)$").find(c)
                  val open = Regex("^(открой|открыть|запусти|зайди в|зайди|включи)\\s+(в\\s+)?(.+)$").find(c)
                  val yt = Regex("^(найди|найти|поищи|ищи)\\s+в\\s+(?:ютубе|ютуб|youtube)\\s+(.+)$").find(c)
                  val gs = Regex("^(найди|найти|поищи|ищи|загугли)\\s+(?:в\\s+(?:гугле|гугл|интернете|google)\\s+)?(.+)$").find(c)
                  val nm = Regex("^меня зовут\\s+(.+)$").find(c)
                  val cityM = Regex("^(?:мой город|поставь город|смени город|установи город)\\s+(.+)$").find(c)
                  val mem = Regex("^запомни(?:\\s+что)?\\s+(.+)$").find(c)
                  when {
                      sms != null -> smsCmd(sms.groupValues[1], sms.groupValues[2])
                      call != null -> callContact(call.groupValues[2])
                      open != null -> openApp(open.groupValues[3])
                      nm != null -> setName(nm.groupValues[1])
                      cityM != null -> setCity(cityM.groupValues[1])
                      mem != null -> remember(mem.groupValues[1])
                      c.contains("помнишь") || c.contains("мои заметки") || c.contains("знаешь обо мне") -> recall()
                      c.contains("забудь") && (c.contains("все") || c.contains("всё") || c.contains("памят")) -> forget()
                      yt != null -> webSearch(yt.groupValues[2], true)
                      gs != null -> webSearch(gs.groupValues[2], false)
                      short && c.contains("повтор") -> {
                          if (last.isEmpty()) speak("Мне нечего повторять, сэр.", false) else speak(last)
                      }
                      c.contains("домой") || c.startsWith("закрой") || c.contains("сверни") -> goHome()
                      short && c.contains("добр") && c.contains("утр") -> weather(true)
                      short && c.contains("погод") -> weather(false)
                      c.contains("голос") && (c.contains("смени") || c.contains("поменя") || c.contains("измени") || c.contains("друго")) -> changeVoice()
                      c.contains("ниже") && (c.contains("говори") || c.contains("голос")) -> tune(-0.15f, 0f, "Говорю ниже, сэр.")
                      c.contains("выше") && (c.contains("говори") || c.contains("голос")) -> tune(0.15f, 0f, "Говорю выше, сэр.")
                      c.contains("быстрее") && c.contains("говори") -> tune(0f, 0.15f, "Говорю быстрее, сэр.")
                      c.contains("медленнее") && c.contains("говори") -> tune(0f, -0.15f, "Говорю медленнее, сэр.")
                      c.contains("написал") || c.contains("сообщени") || c.contains("уведомлен") || c.startsWith("прочитай") -> readNotifs(c)
                      c.contains("умеешь") -> speak("Я умею говорить время и дату, звонить и писать смс с подтверждением, открывать приложения, включать музыку, ставить будильник и таймер, будить вас голосом с погодой и музыкой, включать фонарик, искать в гугле и в ютубе, говорить погоду, читать сообщения, запоминать заметки, отвечать на вопросы и менять голос, сэр.")
                      short && c.contains("врем") -> {
                          val cal = Calendar.getInstance()
                          speak("Сейчас " + cal.get(Calendar.HOUR_OF_DAY) + " " + "%02d".format(cal.get(Calendar.MINUTE)) + ", сэр.")
                      }
                      short && (c.contains("дата") || c.contains("число") || c.contains("день")) -> {
                          speak("Сегодня " + SimpleDateFormat("EEEE, d MMMM yyyy", ru).format(Date()) + ", сэр.")
                      }
                      else -> return false
                  }
                  return true
              }

              private fun capital(s: String): String {
                  val t = s.trim()
                  return if (t.isEmpty()) t else t.substring(0, 1).uppercase(ru) + t.substring(1)
              }

              private fun setName(n: String) {
                  val name = capital(n)
                  prefs().edit().putString("user_name", name).apply()
                  speak("Приятно познакомиться, " + name + ".")
              }

              private fun setCity(c: String) {
                  val city = capital(c)
                  prefs().edit().putString("city", city).remove("geo_city").apply()
                  speak("Город " + city + " запомнил, сэр. Погоду теперь скажу для него.")
              }

              private fun remember(t: String) {
                  val p = prefs()
                  val lines = (p.getString("notes", "") ?: "").split("\n").filter { it.isNotBlank() }.toMutableList()
                  lines.add(t.take(200))
                  while (lines.size > 20) lines.removeAt(0)
                  p.edit().putString("notes", lines.joinToString("\n")).apply()
                  speak("Запомнил, сэр.")
              }

              private fun recall() {
                  val notes = (prefs().getString("notes", "") ?: "").split("\n").filter { it.isNotBlank() }
                  if (notes.isEmpty()) {
                      speak("Пока я ничего не запоминал, сэр.")
                  } else {
                      speak("Я помню: " + notes.joinToString(". ") + ".")
                  }
              }

              private fun forget() {
                  prefs().edit().remove("notes").remove("history").apply()
                  speak("Всё забыл, сэр.")
              }

              private fun hasKey(): Boolean {
                  return Ai.clean(prefs().getString("ai_key", "") ?: "").isNotBlank()
              }

              private fun loadHistory(): JSONArray {
                  return try {
                      JSONArray(prefs().getString("history", "[]"))
                  } catch (e: Exception) {
                      JSONArray()
                  }
              }

              private fun saveHistory(old: JSONArray, q: String, a: String) {
                  val arr = JSONArray()
                  val start = if (old.length() > 10) old.length() - 10 else 0
                  for (i in start until old.length()) arr.put(old.getJSONObject(i))
                  arr.put(JSONObject().put("role", "user").put("content", q))
                  arr.put(JSONObject().put("role", "assistant").put("content", a))
                  prefs().edit().putString("history", arr.toString()).apply()
              }

              private fun busy(state: String, text: String) {
                  speaking = true
                  try { svc?.setPause(true) } catch (e: Exception) {}
                  setState(state, text.take(90))
              }

              private fun askAi(q: String) {
                  val key = Ai.clean(prefs().getString("ai_key", "") ?: "")
                  busy("Думаю", q)
                  Thread {
                      var out = ""
                      var ok = false
                      try {
                          val p = prefs()
                          val name = p.getString("user_name", "") ?: ""
                          val city = p.getString("city", "Душанбе") ?: "Душанбе"
                          val notes = p.getString("notes", "") ?: ""
                          val sys = StringBuilder("Ты Джура, голосовой помощник в телефоне пользователя. Всегда отвечай по-русски, коротко (одно-три предложения), простыми словами, без списков, без форматирования и без эмодзи, потому что ответ будет озвучен голосом. ")
                          if (name.isNotBlank()) sys.append("Пользователя зовут ").append(name).append(". ")
                          sys.append("Его город: ").append(city).append(". Сейчас ").append(SimpleDateFormat("d MMMM yyyy, EEEE, HH:mm", ru).format(Date())).append(". ")
                          if (notes.isNotBlank()) sys.append("Что пользователь просил запомнить: ").append(notes.replace("\n", "; ")).append(". ")
                          val hist = loadHistory()
                          val a = Ai.gemini(this, key, sys.toString(), hist, q)
                          saveHistory(hist, q, a)
                          out = a
                          ok = true
                      } catch (e: AiErr) {
                          log("ИИ: " + e.message + " | " + e.detail)
                          out = e.message ?: "ИИ не ответил, сэр."
                      } catch (e: Exception) {
                          log("ИИ: " + e)
                          out = "Не удалось связаться с ИИ, сэр. Проверьте интернет."
                      }
                      val res = out
                      val good = ok
                      h.post {
                          aiSpoke = good
                          speak(res)
                      }
                  }.start()
              }

              private fun wiki(q: String) {
                  busy("Ищу", q)
                  Thread {
                      var out = ""
                      try {
                          val topic = q.replace(Regex("^(что такое|кто такой|кто такая|кто такие|расскажи про|расскажи о)\\s+"), "").trim()
                          val u = URL("https://ru.wikipedia.org/w/api.php?action=query&format=json&prop=extracts&exintro=1&explaintext=1&exsentences=2&redirects=1&generator=search&gsrlimit=1&gsrsearch=" + Uri.encode(topic))
                          val con = u.openConnection() as HttpURLConnection
                          con.connectTimeout = 8000
                          con.readTimeout = 8000
                          con.setRequestProperty("User-Agent", "Jura/1.0")
                          val body = con.inputStream.bufferedReader().use { it.readText() }
                          val pages = JSONObject(body).getJSONObject("query").getJSONObject("pages")
                          val k = pages.keys().next()
                          out = pages.getJSONObject(k).optString("extract", "").trim()
                          if (out.isEmpty()) out = "Ничего не нашёл, сэр."
                      } catch (e: Exception) {
                          log("Вики: " + e)
                          out = "Ничего не нашёл, сэр."
                      }
                      val res = out.take(500)
                      h.post { speak(res) }
                  }.start()
              }

              private fun nums(c: String): List<Int> {
                  val out = ArrayList<Int>()
                  val ws = c.split(" ")
                  var i = 0
                  while (i < ws.size) {
                      val w = ws[i]
                      val d = w.toIntOrNull()
                      val v = d ?: numMap[w]
                      if (v != null) {
                          if (d == null && v >= 20 && i + 1 < ws.size) {
                              val nx = numMap[ws[i + 1]]
                              if (nx != null && nx in 1..9) {
                                  out.add(v + nx)
                                  i += 2
                                  continue
                              }
                          }
                          out.add(v)
                      }
                      i++
                  }
                  return out
              }

              private fun parseHm(c: String): Pair<Int, Int>? {
                  val ns = nums(c)
                  if (ns.isEmpty()) return null
                  var hh = ns[0]
                  var mm = 0
                  if (ns.size >= 3 && ns[1] == 0) {
                      mm = ns[2]
                  } else if (ns.size >= 2) {
                      mm = ns[1]
          
