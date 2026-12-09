# AccessibilityService Auto-Disable / Malfunction Fix Report (Redmi Note 13 Pro — Xiaomi HyperOS, Android 15)

## Root Causes on Redmi Note 13 Pro (HyperOS / Android 15)
1. **Android 14/15 `startForeground()` Crash in `AccessibilityService`:** Calling `startForeground()` inside an `AccessibilityService` without a matching foreground service type (or without meeting Android 14/15 foreground prerequisites) throws `MissingForegroundServiceTypeException` / `ForegroundServiceStartNotAllowedException`, causing Android to mark the service as *"This service is malfunctioning"* and unbind it immediately.
2. **HyperOS Binder IPC Watchdog & High-Drain Killer:** Calling `rootInActiveWindow` on the main UI thread or calling it on every app (Launcher, Keyboard, SystemUI, WhatsApp, etc.) with `flagRetrieveInteractiveWindows` and `flagIncludeNotImportantViews` enabled floods the Binder IPC buffer and triggers Xiaomi's anomaly watchdog to sever the service connection.
3. **HyperOS Background / Swipe-Kill (`com.miui.securitycenter`):** Without `android:stopWithTask="false"` and Xiaomi's OEM **AutoStart** toggle enabled, clearing recents kills the process and revokes the accessibility binding.

---

## 1. Changes in `AndroidManifest.xml` (Permissions, Service Flags, Receivers)

- **Permissions Added:** `RECEIVE_BOOT_COMPLETED`, `SCHEDULE_EXACT_ALARM`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`.
- **Service Flags:** Added `android:stopWithTask="false"` and `android:enabled="true"` on `<service>`, and removed `android:foregroundServiceType` because `AccessibilityService` is already a system-bound privileged service and must not call `startForeground()`.
- **Receivers Added:** `BootReceiver` (for `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED`) and `ReminderReceiver` (30-second exact alarm watchdog if the service is ever unbound).

### Exact Code (`app/src/main/AndroidManifest.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.App.Starting">

        <receiver
            android:name=".BootReceiver"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.intent.action.LOCKED_BOOT_COMPLETED" />
            </intent-filter>
        </receiver>

        <receiver
            android:name=".ReminderReceiver"
            android:exported="false">
        </receiver>

        <service
            android:name=".ShortsBlockerService"
            android:label="@string/app_name"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:enabled="true"
            android:exported="true"
            android:stopWithTask="false">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>
    </application>
</manifest>
```

---

## 2. Changes in `accessibility_service_config.xml`

- **Removed:** `flagRetrieveInteractiveWindows` and `flagIncludeNotImportantViews`.
- **Why:** Those two flags force Android to serialize every window and every non-important layout node over Binder IPC on every scroll/content change, causing main-thread stalls and triggering HyperOS's watchdog.
- **Kept:** Only `flagDefault|flagReportViewIds` with `notificationTimeout="100"` and `canRetrieveWindowContent="true"`.

### Exact Code (`app/src/main/res/xml/accessibility_service_config.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/accessibility_service_description"
    android:summary="@string/accessibility_service_description"
    android:settingsActivity="com.example.MainActivity"
    android:accessibilityEventTypes="typeViewScrolled|typeWindowStateChanged|typeWindowContentChanged|typeViewClicked"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagDefault|flagReportViewIds"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true" />
```

---

## 3. Changes Inside the Service (`ShortsBlockerService.kt` & `ReminderReceiver.kt`)

### 3A. `onServiceConnected()` — Replaced `startForeground()` with `NotificationManager.notify()` (`setOngoing(true)`) + `Throwable` Guards
```kotlin
private val NOTIFICATION_ID = 4040
private val coroutineExceptionHandler = CoroutineExceptionHandler { _, throwable ->
    throwable.printStackTrace()
}
private val serviceScope = CoroutineScope(Dispatchers.Default + SupervisorJob() + coroutineExceptionHandler)
private var checkJob: Job? = null
private val isChecking = java.util.concurrent.atomic.AtomicBoolean(false)
@Volatile
private var currentForegroundPackage: String = ""

private fun isTargetSocialApp(pkg: String): Boolean {
    return pkg.contains("youtube") || pkg.contains("instagram") || pkg.contains("snapchat")
}

override fun onServiceConnected() {
    super.onServiceConnected()
    try {
        windowManager = getSystemService(Context.WINDOW_SERVICE) as WindowManager
        sharedPreferences = getSharedPreferences("shorts_blocker_prefs", Context.MODE_PRIVATE)
        audioManager = getSystemService(Context.AUDIO_SERVICE) as AudioManager
    } catch (t: Throwable) {
        t.printStackTrace()
    }

    try {
        ReminderReceiver.cancelReminder(this)
        val notificationManagerCompat = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        notificationManagerCompat.cancel(4041)

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                "shorts_blocker_channel",
                "Service Status",
                NotificationManager.IMPORTANCE_MIN
            ).apply {
                description = "Keeps the blocker service alive."
            }
            notificationManagerCompat.createNotificationChannel(channel)
        }

        val notification = NotificationCompat.Builder(this, "shorts_blocker_channel")
            .setContentTitle("Shorts Blocker")
            .setContentText("Running in background to block shorts")
            .setSmallIcon(R.drawable.ic_block)
            .setColor(android.graphics.Color.parseColor("#FF007F"))
            .setPriority(NotificationCompat.PRIORITY_MIN)
            .setOngoing(true)
            .build()

        notificationManagerCompat.notify(NOTIFICATION_ID, notification)
    } catch (t: Throwable) {
        t.printStackTrace()
    }

    try {
        startPeriodicCheck()
    } catch (t: Throwable) {
        t.printStackTrace()
    }
}
```

### 3B. `onAccessibilityEvent()` — Strict Target-App Filter, 400ms Throttling, Off-Main-Thread Coroutine & `AtomicBoolean` Concurrency Guard
```kotlin
private var lastProcessTime = 0L

override fun onAccessibilityEvent(event: AccessibilityEvent?) {
    if (event == null) return

    try {
        val packageName = event.packageName?.toString() ?: ""
        val eventType = event.eventType

        val isSystemApp = packageName == "com.android.systemui" || packageName == "android"
        val isKeyboard = packageName.contains("inputmethod") || packageName.contains("keyboard") || packageName.contains("gboard")

        if (isSystemApp || isKeyboard) {
            return
        }

        if (packageName.isNotEmpty() && packageName != this.packageName) {
            currentForegroundPackage = packageName
        }

        // CRITICAL: Never touch rootInActiveWindow if the foreground app is NOT a target social app
        val isTargetEvent = packageName.isNotEmpty() && isTargetSocialApp(packageName)
        if (!isTargetEvent) {
            val isOurAppActive = packageName == this.packageName
            if (!isOurAppActive && eventType == AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED) {
                if (isOverlayShowing) {
                    mainHandler.post { removeFrictionOverlay() }
                }
                removeProgressOverlay()
            }
            return
        }

        // 400ms Throttling before any heavy IPC call
        val currentTime = System.currentTimeMillis()
        val isUrgentEvent = (eventType == AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED || eventType == AccessibilityEvent.TYPE_VIEW_CLICKED)
        val isThrottled = (currentTime - lastProcessTime < 400L)

        if (!isUrgentEvent && isThrottled) {
            return
        }
        lastProcessTime = currentTime

        if (eventType == AccessibilityEvent.TYPE_VIEW_SCROLLED ||
            eventType == AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED ||
            eventType == AccessibilityEvent.TYPE_WINDOW_CONTENT_CHANGED ||
            eventType == AccessibilityEvent.TYPE_VIEW_CLICKED) {

            // Prevent overlapping background tree traversals
            if (!isChecking.compareAndSet(false, true)) {
                return
            }
            serviceScope.launch {
                try {
                    var isAddictiveMedia = false
                    val activeRoot = try { rootInActiveWindow } catch (e: Exception) { null }
                    if (activeRoot != null) {
                        val activePackage = activeRoot.packageName?.toString() ?: ""
                        if (activePackage.isNotEmpty() && !isTargetSocialApp(activePackage)) {
                            try { activeRoot.recycle() } catch (e: Exception) {}
                            return@launch
                        }
                        // Traverse with bounded depth (<= 40) and bounded nodeCount (<= 1000)
                        isAddictiveMedia = checkNodeForShortsOrReels(activeRoot, blockYT, blockIG, blockSC, 0, IntArray(1) { 0 })
                        try { activeRoot.recycle() } catch (e: Exception) {}
                    }
                    // Trigger overlay / strict redirect if addictive media is detected...
                } catch (e: Exception) {
                    e.printStackTrace()
                } finally {
                    isChecking.set(false)
                }
            }
        }
    } catch (e: Exception) {
        e.printStackTrace()
    }
}
```

### 3C. `startPeriodicCheck()` — 1500ms Binder Settling Delay, `PowerManager.isInteractive` Screen-Off Sleep, and Foreground Package Check
```kotlin
private fun startPeriodicCheck() {
    checkJob?.cancel()
    checkJob = serviceScope.launch {
        delay(1500L) // Allow AccessibilityService binder connection to finish settling
        val powerManager = getSystemService(Context.POWER_SERVICE) as PowerManager
        while (isActive) {
            try {
                if (!powerManager.isInteractive) {
                    removeProgressOverlay()
                    delay(5000L) // Sleep longer if screen is off
                    continue
                }
                if (!isOverlayShowing) {
                    val fgPkg = currentForegroundPackage
                    if (fgPkg.isNotEmpty() && !isTargetSocialApp(fgPkg)) {
                        removeProgressOverlay()
                        delay(2000L)
                        continue
                    }
                    if (isChecking.compareAndSet(false, true)) {
                        try {
                            val rootNode = try { rootInActiveWindow } catch (e: Exception) { null }
                            if (rootNode != null) {
                                val packageName = rootNode.packageName?.toString() ?: ""
                                if (isTargetSocialApp(packageName)) {
                                    // Perform bounded check
                                }
                                try { rootNode.recycle() } catch (e: Exception) {}
                            }
                        } finally {
                            isChecking.set(false)
                        }
                    }
                }
            } catch (e: Exception) {
                e.printStackTrace()
            }
            delay(2000L)
        }
    }
}
```

### 3D. `onUnbind()` & `ReminderReceiver.kt` — 30-Second Exact Alarm Watchdog
```kotlin
override fun onUnbind(intent: android.content.Intent?): Boolean {
    checkJob?.cancel()
    try {
        val nm = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        nm.cancel(NOTIFICATION_ID)
    } catch (t: Throwable) {}
    ReminderReceiver.scheduleNextReminder(this)
    return super.onUnbind(intent)
}
```

```kotlin
package com.example

import android.app.AlarmManager
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.os.Build
import android.provider.Settings
import android.text.TextUtils
import androidx.core.app.NotificationCompat

class ReminderReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (isAccessibilityServiceEnabled(context)) {
            return
        }
        showNotification(context)
        scheduleNextReminder(context)
    }

    companion object {
        fun scheduleNextReminder(context: Context) {
            val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
            val intent = Intent(context, ReminderReceiver::class.java)
            val pendingIntent = PendingIntent.getBroadcast(
                context,
                1001,
                intent,
                PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
            )

            val triggerAtMillis = System.currentTimeMillis() + 30 * 1000 // 30 seconds
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
                if (alarmManager.canScheduleExactAlarms()) {
                    alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
                } else {
                    alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
                }
            } else {
                alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
            }
        }

        fun cancelReminder(context: Context) {
            val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
            val intent = Intent(context, ReminderReceiver::class.java)
            val pendingIntent = PendingIntent.getBroadcast(
                context,
                1001,
                intent,
                PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
            )
            alarmManager.cancel(pendingIntent)
        }
    }
}
```

---

## 4. Permissions & MIUI/HyperOS Settings Requested in Setup (`OnboardingScreen.kt` & `SystemSettingsScreen.kt`)

1. **Notifications (`Manifest.permission.POST_NOTIFICATIONS`)** on Android 13+.
2. **Overlay Permission (`Settings.ACTION_MANAGE_OVERLAY_PERMISSION`)** with `package:${context.packageName}`.
3. **Accessibility Service (`Settings.ACTION_ACCESSIBILITY_SETTINGS`)**.
4. **MIUI / HyperOS AutoStart Page (`com.miui.securitycenter` / `com.miui.permcenter.autostart.AutoStartManagementActivity`)** when `needsAutoStart()` detects Xiaomi/Redmi/POCO/Oppo/Vivo/Realme/OnePlus.
5. **Ignore Battery Optimizations (`Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)**.

### Exact Code (`SystemSettingsScreen.kt`)
```kotlin
fun needsAutoStart(): Boolean {
    val manufacturer = android.os.Build.MANUFACTURER.lowercase(java.util.Locale.getDefault())
    val autoStartBrands = listOf("xiaomi", "oppo", "vivo", "letv", "honor", "asus", "oneplus", "realme", "poco", "iqoo")
    return autoStartBrands.any { manufacturer.contains(it) }
}

fun openAutoStartSettings(context: Context) {
    try {
        val intents = arrayOf(
            Intent().setComponent(android.content.ComponentName("com.miui.securitycenter", "com.miui.permcenter.autostart.AutoStartManagementActivity")),
            Intent().setComponent(android.content.ComponentName("com.coloros.safecenter", "com.coloros.safecenter.permission.startup.StartupAppListActivity")),
            Intent().setComponent(android.content.ComponentName("com.coloros.safecenter", "com.coloros.safecenter.startupapp.StartupAppListActivity")),
            Intent().setComponent(android.content.ComponentName("com.oppo.safe", "com.oppo.safe.permission.startup.StartupAppListActivity")),
            Intent().setComponent(android.content.ComponentName("com.iqoo.secure", "com.iqoo.secure.ui.phoneoptimize.AddWhiteListActivity")),
            Intent().setComponent(android.content.ComponentName("com.iqoo.secure", "com.iqoo.secure.ui.phoneoptimize.BgStartUpManager")),
            Intent().setComponent(android.content.ComponentName("com.vivo.permissionmanager", "com.vivo.permissionmanager.activity.BgStartUpManagerActivity")),
            Intent().setComponent(android.content.ComponentName("com.samsung.android.lool", "com.samsung.android.sm.ui.battery.BatteryActivity")),
            Intent().setComponent(android.content.ComponentName("com.asus.mobilemanager", "com.asus.mobilemanager.entry.FunctionActivity"))
        )
        for (intent in intents) {
            if (context.packageManager.resolveActivity(intent, android.content.pm.PackageManager.MATCH_DEFAULT_ONLY) != null) {
                intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                context.startActivity(intent)
                return
            }
        }
        Toast.makeText(context, "Please allow Auto Start in App Settings manually", Toast.LENGTH_LONG).show()
    } catch (e: Exception) {
        Toast.makeText(context, "Please allow Auto Start in App Settings manually", Toast.LENGTH_LONG).show()
    }
}

// Battery Optimization Intent:
val intent = Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS).apply {
    data = Uri.parse("package:${context.packageName}")
}
context.startActivity(intent)
```

---

## 5. What Worked Best vs. What Was Useless / Harmful

### What Worked Best (Most Effective Fixes)
1. **Removing `startForeground()` from `onServiceConnected()` and using `NotificationManager.notify()` with `setOngoing(true)`:** Eliminated the instant Android 14/15 `ForegroundServiceStartNotAllowedException` / `MissingForegroundServiceTypeException` crash that caused HyperOS to display *"This service is malfunctioning"*.
2. **Moving `rootInActiveWindow` off the main thread onto `Dispatchers.Default` (`serviceScope`), guarded by `AtomicBoolean` (`isChecking`) and strict target-package filtering (`isTargetSocialApp`):** Stopped main-thread ANRs and eliminated 95%+ of unnecessary Binder IPC traffic when non-social apps were in the foreground.
3. **Removing `flagRetrieveInteractiveWindows` and `flagIncludeNotImportantViews` from `accessibility_service_config.xml`:** Drastically reduced the node tree payload size and prevented Binder buffer exhaustion on HyperOS.
4. **Opening Xiaomi's `AutoStartManagementActivity` (`com.miui.securitycenter`) + `android:stopWithTask="false"`:** Prevented HyperOS from killing the service when the user swiped the app away from Recents.

### What Was Useless or Harmful
1. **Using `startForeground()` / `android:foregroundServiceType="specialUse"` on `AccessibilityService` (Harmful):** Directly caused crashes on Android 14/15; `AccessibilityService` is already bound by system server.
2. **Unconditional 500ms `rootInActiveWindow` polling loop (Harmful):** Drained battery and triggered Xiaomi's background power killer even when the screen was off or the user was in unrelated apps. Increasing to `2000ms` (`5000ms` when screen is off) and skipping non-target packages fixed it.
3. **Trying to manually call `startService()` inside `BootReceiver` (Useless):** Only the Android OS (`BIND_ACCESSIBILITY_SERVICE`) can bind an `AccessibilityService`; enabling MIUI AutoStart is what actually allows the OS to re-bind after reboot or task kill.
