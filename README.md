xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE"/>
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
    <uses-permission android:name="android.permission.CALL_PHONE"/>
    <uses-permission android:name="android.permission.READ_CONTACTS"/>
    <uses-permission android:name="android.permission.CAMERA"/>
    <uses-permission android:name="com.android.alarm.permission.SET_ALARM"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES"/>
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS"/>
    <queries>
        <intent><action android:name="android.speech.RecognitionService"/></intent>
        <intent><action android:name="android.intent.action.TTS_SERVICE"/></intent>
    </queries>
    <application android:label="Jura">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        <service android:name=".JuraService" android:exported="false" android:foregroundServiceType="microphone"/>
    </application>
</manifest>
''')

W('app/src/main/java/com/jura/assistant/MainActivity.kt', r'''package com.jura.assistant

import android.Manifest
import android.app.Activity
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Bundle
import android.provider.Settings
import android.widget.*

class MainActivity : Activity() {
    override fun onCreate(b: Bundle?) {
        super.onCreate(b)
        val sp = getSharedPreferences("jura", MODE_PRIVATE)
        val l = LinearLayout(this)
        l.orientation = LinearLayout.VERTICAL
        l.setPadding(48, 120, 48, 48)
        val t = TextView(this); t.text = "Jura"; t.textSize = 40f
        val key = EditText(this); key.hint = "Вставь личный API-ключ Gemini"; key.setText(sp.getString("key", ""))
        val perms = Button(this); perms.text = "1. Разрешения"
        val over = Button(this); over.text = "2. Показ поверх других окон"
        val bat = Button(this); bat.text = "3. Не отключать в фоне"
        val go = Button(this); go.text = "4. Запустить Джуру"
        val stop = Button(this); stop.text = "Остановить"
        listOf(t, key, perms, over, bat, go, stop).forEach { l.addView(it) }
        setContentView(l)

        perms.setOnClickListener {
            requestPermissions(arrayOf(
                Manifest.permission.RECORD_AUDIO,
                "android.permission.POST_NOTIFICATIONS",
                Manifest.permission.CALL_PHONE,
                Manifest.permission.READ_CONTACTS,
                Manifest.permission.CAMERA), 1)
        }
        over.setOnClickListener {
            startActivity(Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName")))
        }
        bat.setOnClickListener {
            startActivity(Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, Uri.parse("package:$packageName")))
        }
        go.setOnClickListener {
            sp.edit().putString("key", key.text.toString().trim()).apply()
            if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
                Toast.makeText(this, "Сначала нажми «1. Разрешения»", Toast.LENGTH_LONG).show()
            } else {
                startForegroundService(Intent(this, JuraService::class.java))
            }
        }
        stop.setOnClickListener { stopService(Intent(this, JuraService::class.java)) }
    }
}
''')

W('app/src/main/java/com/jura/assistant/JuraService.kt', r'''package com.jura.assistant

import android.app.*
import android.content.*
import android.hardware.camera2.CameraManager
import android.content.pm.ServiceInfo
import android.net.Uri
import android.os.*
import android.provider.AlarmClock
import android.provider.ContactsContract
import android.speech.*
import android.speech.tts.*
import org.json.*
import java.net.*
import java.util.*

class JuraService : Service(), TextToSpeech.OnInitListener {
    lateinit var tts: TextToSpeech
    lateinit var sp: SharedPreferences
    lateinit var history: JSONArray
    var rec: SpeechRecognizer? = null
    val h = Handler(Looper.getMainLooper())
    var speaking = false
    var busy = false
    var running = true
    var awakeUntil = 0L
    // Черновик сообщения хранится только до подтверждения в текущем запуске.
    var pendingMessenger = ""
    var pendingContact = ""
    var pendingText = 
