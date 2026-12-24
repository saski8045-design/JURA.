name: Build Jura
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

      - name: Generate debug keystore if missing
        run: |
          if [ ! -f app/jura-debug.jks ]; then
            keytool -genkeypair -v \
              -keystore app/jura-debug.jks \
              -alias jura \
              -keyalg RSA -keysize 2048 -validity 10000 \
              -storepass jura123456 -keypass jura123456 \
              -dname "CN=Jura, OU=Dev, O=Jura, L=Dushanbe, S=TJ, C=TJ"
          fi

      - name: Complete JuraService.kt tail
        run: |
          python3 - <<'PY'
          from pathlib import Path

          p = Path("app/src/main/java/com/jura/assistant/JuraService.kt")
          src = p.read_text(encoding="utf-8")
          marker = "private fun parseHm(c: String): Pair<Int, Int>? {"
          idx = src.find(marker)
          if idx != -1:
              src = src[:idx]

          tail = """private fun parseHm(c: String): Pair<Int, Int>? {
                  val ns = nums(c)
                  if (ns.isEmpty()) return null
                  val hh = ns[0].coerceIn(0, 23)
                  val mm = if (ns.size >= 2) ns[1].coerceIn(0, 59) else 0
                  return Pair(hh, mm)
              }

              private fun musicOn(): Boolean = player?.isPlaying == true

              private fun duck(on: Boolean) {
                  val pl = player ?: return
                  try {
                      val v = if (on) musicVol * 0.25f else musicVol
                      pl.setVolume(v, v)
                  } catch (_: Exception) {}
              }

              private fun musicCmd(c: String): Boolean {
                  return when {
                      c.contains("пауза") || c.contains("стоп музыка") -> {
                          try { player?.pause() } catch (_: Exception) {}
                          speak("Пауза, сэр.", false)
                          true
                      }
                      c.contains("продолжи") && player != null -> {
                          try { player?.start(); duck(false) } catch (_: Exception) {}
                          true
                      }
                      c.contains("включи музыку") || c.contains("музыка") -> {
                          loadTracks()
                          playTrack()
                          true
                      }
                      else -> false
                  }
              }

              private fun loadTracks() {
                  val out = ArrayList<Pair<Uri, String>>()
                  try {
                      val perm = if (Build.VERSION.SDK_INT >= 33) Manifest.permission.READ_MEDIA_AUDIO else Manifest.permission.READ_EXTERNAL_STORAGE
                      if (checkSelfPermission(perm) == PackageManager.PERMISSION_GRANTED) {
                          val col = MediaStore.Audio.Media.EXTERNAL_CONTENT_URI
                          contentResolver.query(
                              col,
                              arrayOf(MediaStore.Audio.Media._ID, MediaStore.Audio.Media.TITLE),
                              MediaStore.Audio.Media.IS_MUSIC + " != 0",
                              null,
                              null
                          )?.use { cur ->
                              while (cur.moveToNext()) {
                                  val uri = ContentUris.withAppendedId(col, cur.getLong(0))
                                  val title = cur.getString(1) ?: "Трек"
                                  out.add(uri to title)
                              }
                          }
                      }
                  } catch (_: Exception) {}
                  out.shuffle()
                  tracks = out
                  trackIdx = 0
              }

              private fun playTrack() {
                  if (tracks.isEmpty()) {
                      speak("Не нашёл музыкальных файлов на устройстве, сэр.", false)
                      return
                  }
                  try { player?.release() } catch (_: Exception) {}
                  val (uri, title) = tracks[trackIdx % tracks.size]
                  trackIdx++
                  try {
                      val mp = MediaPlayer().apply {
                          setAudioAttributes(
                              AudioAttributes.Builder()
                                  .setUsage(AudioAttributes.USAGE_MEDIA)
                                  .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC)
                                  .build()
                          )
                          setDataSource(this@JuraService, uri)
                          setOnCompletionListener { playTrack() }
                          setOnErrorListener { _, _, _ ->
                              musicFail++
                              if (musicFail < 5) h.post { playTrack() }
                              true
                          }
                          prepare()
                          setVolume(musicVol, musicVol)
                          start()
                      }
                      player = mp
                      musicFail = 0
                      speak("Включаю $title, сэр.", false)
                  } catch (e: Exception) {
                      log("Плеер: " + e)
                      speak("Не удалось включить музыку, сэр.", false)
                  }
              }

              private fun sysCmd(c: String): Boolean {
                  if (c.contains("фонарик")) {
                      val enable = !c.contains("выключи") && !c.contains("оф")
                      return try {
                          val cm = getSystemService(Context.CAMERA_SERVICE) as CameraManager
                          val id = cm.cameraIdList.firstOrNull { camId ->
                              cm.getCameraCharacteristics(camId)
                                  .get(CameraCharacteristics.FLASH_INFO_AVAILABLE) == true
                          }
                          if (id != null) {
                              cm.setTorchMode(id, enable)
                              speak(if (enable) "Включил фонарик, сэр." else "Выключил фонарик, сэр.")
                              true
                          } else false
                      } catch (_: Exception) { false }
                  }
                  val hm = if (c.contains("будильник") || c.contains("разбуди")) parseHm(c) else null
                  if (hm != null) {
                      val cal = Calendar.getInstance().apply {
                          set(Calendar.HOUR_OF_DAY, hm.first)
                          set(Calendar.MINUTE, hm.second)
                          set(Calendar.SECOND, 0)
                          if (timeInMillis <= System.currentTimeMillis()) add(Calendar.DAY_OF_YEAR, 1)
                      }
                      Wake.schedule(this, cal.timeInMillis)
                      speak("Поставил умный будильник на ${hm.first} ${"%02d".format(hm.second)}, сэр.")
                      return true
                  }
                  return false
              }

              private fun smsCmd(who: String, text: String) {
                  val num = findPhone(who)
                  if (num == null) {
                      speak("Не нашёл номер для $who, сэр.", false)
                      return
                  }
                  ask("Отправить сообщение «$text» контакту $who?") {
                      try {
                          val smsManager = if (Build.VERSION.SDK_INT >= 31) {
                              getSystemService(SmsManager::class.java)
                          } else {
                              @Suppress("DEPRECATION") SmsManager.getDefault()
                          }
                          smsManager.sendTextMessage(num, null, text, null, null)
                          speak("Отправил, сэр.", false)
                      } catch (e: Exception) {
                          log("SMS: " + e)
                          speak("Не удалось отправить SMS, сэр.", false)
                      }
                  }
              }

              private fun callContact(who: String) {
                  val num = findPhone(who)
                  if (num == null) {
                      speak("Не нашёл контакт $who, сэр.", false)
                      return
                  }
                  ask("Позвонить $who?") {
                      try {
                          if (checkSelfPermission(Manifest.permission.CALL_PHONE) == PackageManager.PERMISSION_GRANTED) {
                              startActivity(Intent(Intent.ACTION_CALL, Uri.parse("tel:$num")).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK))
                          } else {
                              startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:$num")).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK))
                          }
                      } catch (e: Exception) {
                          log("Call: " + e)
                      }
                  }
              }

              private fun findPhone(name: String): String? {
                  if (checkSelfPermission(Manifest.permission.READ_CONTACTS) != PackageManager.PERMISSION_GRANTED) return null
                  val q = name.trim().lowercase(ru)
                  contentResolver.query(
                      ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                      arrayOf(ContactsContract.CommonDataKinds.Phone.DISPLAY_NAME, ContactsContract.CommonDataKinds.Phone.NUMBER),
                      null, null, null
                  )?.use { cur ->
                      while (cur.moveToNext()) {
                          val n = (cur.getString(0) ?: "").lowercase(ru)
                          if (n.contains(q) || q.contains(n)) return cur.getString(1)
                      }
                  }
                  return null
              }

              private fun openApp(raw: String) {
                  val query = raw.trim().lowercase(ru)
                  val map = mapOf(
                      "ватсап" to "com.whatsapp",
                      "whatsapp" to "com.whatsapp",
                      "телеграм" to "org.telegram.messenger",
                      "telegram" to "org.telegram.messenger",
                      "ютуб" to "com.google.android.youtube",
                      "youtube" to "com.google.android.youtube",
                      "инстаграм" to "com.instagram.android",
                      "instagram" to "com.instagram.android",
                      "настройки" to "com.jura.assistant"
                  )
                  val pkg = map.entries.firstOrNull { query.contains(it.key) }?.value
                  val intent = if (pkg == "com.jura.assistant") {
                      Intent(this, SettingsActivity::class.java).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                  } else if (pkg != null) {
                      packageManager.getLaunchIntentForPackage(pkg)?.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                  } else null
                  if (intent != null) {
                      startActivity(intent)
                      speak("Открываю $raw, сэр.", false)
                  } else {
                      speak("Не нашёл приложение $raw, сэр.", false)
                  }
              }

              private fun webSearch(q: String, yt: Boolean) {
                  val url = if (yt) {
                      "https://www.youtube.com/results?search_query=" + Uri.encode(q)
                  } else {
                      "https://www.google.com/search?q=" + Uri.encode(q)
                  }
                  try {
                      startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK))
                      speak("Ищу $q, сэр.", false)
                  } catch (e: Exception) {
                      log("Search: " + e)
                  }
              }

              private fun weather(morning: Boolean) {
                  busy("Погода", "Проверяю погоду")
                  Thread {
                      val txt = Wx.text(this)
                      val msg = if (morning) "Доброе утро, ${Wx.who(this)}. $txt" else txt
                      h.post { speak(msg) }
                  }.start()
              }

              private fun readNotifs(c: String) {
                  val list = when {
                      c.contains("ватсап") || c.contains("whatsapp") -> NotifStore.recent(NotifStore.whatsapp, 3)
                      c.contains("телеграм") || c.contains("telegram") -> NotifStore.recent(NotifStore.telegram, 3)
                      c.contains("инстаграм") || c.contains("instagram") -> NotifStore.recent(NotifStore.instagram, 3)
                      else -> NotifStore.recent(NotifStore.watched, 3)
                  }
                  if (list.isEmpty()) {
                      speak("Новых сообщений нет, сэр.", false)
                  } else {
                      val joined = list.joinToString(". ") { "${it.who}: ${it.text}" }
                      speak("Последние сообщения: $joined", false)
                  }
              }

              override fun onDestroy() {
                  running = false
                  h.removeCallbacksAndMessages(null)
                  prefs().unregisterOnSharedPreferenceChangeListener(prefListener)
                  try { svc?.stop(); svc?.shutdown() } catch (_: Exception) {}
                  try { model?.close() } catch (_: Exception) {}
                  try { player?.stop() } catch (_: Exception) {}
                  try { player?.release() } catch (_: Exception) {}
                  try { tts?.stop(); tts?.shutdown() } catch (_: Exception) {}
                  try { if (wl?.isHeld == true) wl?.release() } catch (_: Exception) {}
                  setState("Выключен", "Нажмите на микрофон")
                  super.onDestroy()
              }
          }
          """
          p.write_text(src + tail, encoding="utf-8")
          PY

      - name: Build debug APK
        run: gradle assembleDebug --stacktrace

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: jura-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
