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
