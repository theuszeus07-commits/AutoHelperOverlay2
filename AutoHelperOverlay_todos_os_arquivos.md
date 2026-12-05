# AutoHelper Overlay — todos os arquivos
Crie cada arquivo no GitHub (Add file > Create new file), digitando o caminho exato no campo do nome (as `/` criam as pastas) e colando o código.
Arquivo binário (não é texto): `app/src/main/assets/template_x2.png` — envie o seu `1944.png` com esse nome via Add file > Upload files (opcional; sem ele o app usa só cor/formato ou o template escolhido na galeria).

## 1. `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "AutoHelperOverlay"
include(":app")
```

## 2. `build.gradle.kts`

```kotlin
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
```

## 3. `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
```

## 4. `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.autohelper.overlay"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.autohelper.overlay"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a")
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = false
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
    }
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.14"
    }

    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.1")

    implementation(platform("androidx.compose:compose-bom:2024.06.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")

    // OpenCV via Maven Central (sem baixar SDK manualmente)
    implementation("org.opencv:opencv:4.9.0")
}
```

## 5. `.github/workflows/build_apk.yml`

```yaml
name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Gradle 8.9
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Compilar APK debug
        run: gradle assembleDebug --no-daemon --stacktrace

      - name: Enviar APK (Artifacts)
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
```

## 6. `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:allowBackup="false"
        android:label="@string/app_name"
        android:theme="@style/Theme.AutoHelper">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".FloatingControlService"
            android:exported="false"
            android:foregroundServiceType="mediaProjection" />

        <service
            android:name=".AutoClickAccessibilityService"
            android:exported="true"
            android:label="@string/app_name"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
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

## 7. `app/src/main/java/com/autohelper/overlay/AutoClickAccessibilityService.kt`

```kotlin
package com.autohelper.overlay

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.graphics.Path
import android.os.Handler
import android.os.Looper
import android.util.Log
import android.view.accessibility.AccessibilityEvent
import kotlin.random.Random

class AutoClickAccessibilityService : AccessibilityService() {

    companion object {
        private const val TAG = "AutoClickService"

        @Volatile
        var instance: AutoClickAccessibilityService? = null

        const val TAP_DURATION_MS = 50L
        const val AFK_MIN_MS = 8 * 60 * 1000L
        const val AFK_MAX_MS = 14 * 60 * 1000L

        // Coordenada neutra do Anti-AFK (canto inferior esquerdo, em fração da tela)
        const val AFK_X_FRACTION = 0.04f
        const val AFK_Y_FRACTION = 0.88f
    }

    private val handler = Handler(Looper.getMainLooper())
    private var afkRunning = false

    private val afkRunnable = object : Runnable {
        override fun run() {
            if (!afkRunning) return
            val dm = resources.displayMetrics
            tap(dm.widthPixels * AFK_X_FRACTION, dm.heightPixels * AFK_Y_FRACTION, TAP_DURATION_MS)
            scheduleNextAfk()
        }
    }

    override fun onServiceConnected() {
        super.onServiceConnected()
        instance = this
        Log.i(TAG, "Serviço de acessibilidade conectado")
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        // Não precisamos ler eventos; o serviço só executa toques.
    }

    override fun onInterrupt() {}

    override fun onUnbind(intent: android.content.Intent?): Boolean {
        stopAntiAfk()
        instance = null
        return super.onUnbind(intent)
    }

    override fun onDestroy() {
        stopAntiAfk()
        instance = null
        super.onDestroy()
    }

    /** Toque rápido em (x, y) em pixels reais da tela. */
    fun tap(x: Float, y: Float, durationMs: Long = TAP_DURATION_MS) {
        handler.post {
            try {
                val path = Path().apply { moveTo(x, y) }
                val stroke = GestureDescription.StrokeDescription(path, 0L, durationMs)
                val gesture = GestureDescription.Builder().addStroke(stroke).build()
                dispatchGesture(gesture, null, null)
            } catch (e: Exception) {
                Log.e(TAG, "Falha ao enviar toque", e)
            }
        }
    }

    fun startAntiAfk() {
        handler.post {
            afkRunning = true
            handler.removeCallbacks(afkRunnable)
            scheduleNextAfk()
        }
    }

    fun stopAntiAfk() {
        handler.post {
            afkRunning = false
            handler.removeCallbacks(afkRunnable)
        }
    }

    private fun scheduleNextAfk() {
        val delay = Random.nextLong(AFK_MIN_MS, AFK_MAX_MS + 1)
        Log.i(TAG, "Próximo toque Anti-AFK em ${delay / 1000}s")
        handler.postDelayed(afkRunnable, delay)
    }
}
```

## 8. `app/src/main/java/com/autohelper/overlay/FloatingControlService.kt`

```kotlin
package com.autohelper.overlay

import android.app.Activity
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.graphics.PixelFormat
import android.media.projection.MediaProjection
import android.media.projection.MediaProjectionManager
import android.os.Build
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import android.os.SystemClock
import android.provider.Settings
import android.view.Gravity
import android.view.LayoutInflater
import android.view.MotionEvent
import android.view.View
import android.view.WindowManager
import android.widget.ImageButton
import android.widget.TextView
import android.widget.Toast
import kotlin.math.roundToInt

class FloatingControlService : Service() {

    companion object {
        const val EXTRA_RESULT_CODE = "result_code"
        const val EXTRA_DATA = "result_data"
        const val ACTION_STOP = "com.autohelper.overlay.STOP"

        private const val CHANNEL_ID = "autohelper_channel"
        private const val NOTIF_ID = 1001

        @Volatile
        var running = false
    }

    private lateinit var wm: WindowManager
    private var overlayView: View? = null
    private lateinit var layoutParams: WindowManager.LayoutParams
    private lateinit var btnPlay: ImageButton
    private lateinit var txtStatus: TextView

    private var projection: MediaProjection? = null
    private var capture: ScreenCaptureManager? = null

    private val mainHandler = Handler(Looper.getMainLooper())
    private var active = false
    private var shuttingDown = false
    @Volatile private var lastConfidence = 0f
    @Volatile private var lastClickAt = 0L
    private var lastStatusUpdate = 0L

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        if (intent?.action == ACTION_STOP) {
            shutdown()
            return START_NOT_STICKY
        }
        if (running) return START_NOT_STICKY

        startAsForeground()

        val code = intent?.getIntExtra(EXTRA_RESULT_CODE, Activity.RESULT_CANCELED) ?: Activity.RESULT_CANCELED
        val data: Intent? = if (Build.VERSION.SDK_INT >= 33) {
            intent?.getParcelableExtra(EXTRA_DATA, Intent::class.java)
        } else {
            @Suppress("DEPRECATION")
            intent?.getParcelableExtra(EXTRA_DATA)
        }

        if (code != Activity.RESULT_OK || data == null || !Settings.canDrawOverlays(this)) {
            stopSelf()
            return START_NOT_STICKY
        }

        val mpm = getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
        val proj = try {
            mpm.getMediaProjection(code, data)
        } catch (e: Exception) {
            null
        }
        if (proj == null) {
            Toast.makeText(this, "Não foi possível iniciar a captura de tela", Toast.LENGTH_LONG).show()
            stopSelf()
            return START_NOT_STICKY
        }
        // Android 14+: o callback precisa ser registrado antes de criar o VirtualDisplay
        proj.registerCallback(object : MediaProjection.Callback() {
            override fun onStop() {
                mainHandler.post { shutdown() }
            }
        }, mainHandler)
        projection = proj

        capture = ScreenCaptureManager(
            applicationContext,
            proj,
            onTarget = { x, y, conf -> handleTarget(x, y, conf) },
            onConfidence = { conf -> handleConfidence(conf) }
        )

        wm = getSystemService(Context.WINDOW_SERVICE) as WindowManager
        showOverlay()
        running = true
        return START_NOT_STICKY
    }

    // ------------------------------------------------------------ foreground

    private fun startAsForeground() {
        val nm = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        nm.createNotificationChannel(
            NotificationChannel(CHANNEL_ID, "AutoHelper Overlay", NotificationManager.IMPORTANCE_LOW)
        )
        val notification = Notification.Builder(this, CHANNEL_ID)
            .setContentTitle("AutoHelper Overlay")
            .setContentText("Menu flutuante ativo")
            .setSmallIcon(android.R.drawable.ic_menu_view)
            .setOngoing(true)
            .build()
        if (Build.VERSION.SDK_INT >= 29) {
            startForeground(NOTIF_ID, notification, ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION)
        } else {
            startForeground(NOTIF_ID, notification)
        }
    }

    // --------------------------------------------------------------- overlay

    private fun showOverlay() {
        val view = LayoutInflater.from(this).inflate(R.layout.overlay_control, null)
        btnPlay = view.findViewById(R.id.btnPlayPause)
        txtStatus = view.findViewById(R.id.txtStatus)
        val btnClose = view.findViewById<ImageButton>(R.id.btnClose)

        layoutParams = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = 40
            y = 200
        }

        btnPlay.setOnClickListener { togglePlay() }
        btnClose.setOnClickListener { shutdown() }
        makeDraggable(view)

        wm.addView(view, layoutParams)
        overlayView = view
        updateStatusUi()
    }

    private fun makeDraggable(view: View) {
        var startX = 0
        var startY = 0
        var touchX = 0f
        var touchY = 0f
        view.setOnTouchListener { _, e ->
            when (e.action) {
                MotionEvent.ACTION_DOWN -> {
                    startX = layoutParams.x
                    startY = layoutParams.y
                    touchX = e.rawX
                    touchY = e.rawY
                    true
                }
                MotionEvent.ACTION_MOVE -> {
                    layoutParams.x = startX + (e.rawX - touchX).toInt()
                    layoutParams.y = startY + (e.rawY - touchY).toInt()
                    try {
                        wm.updateViewLayout(view, layoutParams)
                    } catch (ex: Exception) {
                    }
                    true
                }
                else -> false
            }
        }
    }

    // --------------------------------------------------------------- controle

    private fun togglePlay() {
        if (!active) {
            val acc = AutoClickAccessibilityService.instance
            if (acc == null) {
                Toast.makeText(this, "Ative o serviço de acessibilidade do AutoHelper primeiro", Toast.LENGTH_LONG).show()
                return
            }
            active = true
            lastConfidence = 0f
            capture?.start()
            acc.startAntiAfk()
        } else {
            active = false
            capture?.stop()
            AutoClickAccessibilityService.instance?.stopAntiAfk()
        }
        btnPlay.setImageResource(
            if (active) android.R.drawable.ic_media_pause else android.R.drawable.ic_media_play
        )
        updateStatusUi()
    }

    private fun updateStatusUi() {
        val t = if (!active) {
            "Pausado"
        } else {
            val recentClick = SystemClock.elapsedRealtime() - lastClickAt < 1500
            when {
                recentClick -> "Clicou!"
                lastConfidence > 0f -> "Ativo · ${(lastConfidence * 100).roundToInt()}%"
                else -> "Ativo"
            }
        }
        txtStatus.text = t
        txtStatus.setTextColor(if (active) 0xFF69F0AE.toInt() else 0xFFFFFFFF.toInt())
    }

    // Chamados pela thread de captura
    private fun handleTarget(x: Float, y: Float, conf: Float) {
        AutoClickAccessibilityService.instance?.tap(x, y, AutoClickAccessibilityService.TAP_DURATION_MS)
        lastClickAt = SystemClock.elapsedRealtime()
        lastConfidence = conf
        mainHandler.post { if (!shuttingDown) updateStatusUi() }
    }

    private fun handleConfidence(conf: Float) {
        lastConfidence = conf
        val now = SystemClock.elapsedRealtime()
        if (now - lastStatusUpdate > 400) {
            lastStatusUpdate = now
            mainHandler.post { if (!shuttingDown && overlayView != null) updateStatusUi() }
        }
    }

    // ---------------------------------------------------------------- limpeza

    private fun shutdown() {
        if (shuttingDown) return
        shuttingDown = true
        active = false
        AutoClickAccessibilityService.instance?.stopAntiAfk()
        capture?.release()
        capture = null
        try {
            projection?.stop()
        } catch (e: Exception) {
        }
        projection = null
        overlayView?.let {
            try {
                wm.removeView(it)
            } catch (e: Exception) {
            }
        }
        overlayView = null
        running = false
        stopForeground(STOP_FOREGROUND_REMOVE)
        stopSelf()
    }

    override fun onDestroy() {
        shutdown()
        running = false
        super.onDestroy()
    }
}
```

## 9. `app/src/main/java/com/autohelper/overlay/MainActivity.kt`

```kotlin
package com.autohelper.overlay

import android.Manifest
import android.app.Activity
import android.content.ComponentName
import android.content.Intent
import android.content.pm.PackageManager
import android.graphics.BitmapFactory
import android.media.projection.MediaProjectionManager
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.provider.Settings
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.Card
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Slider
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.core.content.ContextCompat
import java.io.FileOutputStream
import kotlin.math.roundToInt

class MainActivity : ComponentActivity() {

    private var refresh by mutableStateOf(0)

    private val captureLauncher =
        registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { res ->
            val data = res.data
            if (res.resultCode == Activity.RESULT_OK && data != null) {
                val i = Intent(this, FloatingControlService::class.java)
                    .putExtra(FloatingControlService.EXTRA_RESULT_CODE, res.resultCode)
                    .putExtra(FloatingControlService.EXTRA_DATA, data)
                ContextCompat.startForegroundService(this, i)
                Handler(Looper.getMainLooper()).postDelayed({ refresh++ }, 900)
            } else {
                Toast.makeText(this, "Captura de tela não autorizada", Toast.LENGTH_SHORT).show()
            }
            refresh++
        }

    private val templatePicker =
        registerForActivityResult(ActivityResultContracts.GetContent()) { uri ->
            if (uri != null) saveTemplate(uri)
        }

    private val notifPermission =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (Build.VERSION.SDK_INT >= 33 &&
            ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS)
            != PackageManager.PERMISSION_GRANTED
        ) {
            notifPermission.launch(Manifest.permission.POST_NOTIFICATIONS)
        }
        setContent {
            MaterialTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    SetupScreen()
                }
            }
        }
    }

    override fun onResume() {
        super.onResume()
        refresh++
    }

    // ------------------------------------------------------------ helpers

    private fun isOverlayGranted(): Boolean = Settings.canDrawOverlays(this)

    private fun isAccessibilityEnabled(): Boolean {
        val enabled = Settings.Secure.getString(
            contentResolver, Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
        ) ?: return false
        val me = ComponentName(this, AutoClickAccessibilityService::class.java)
        return enabled.split(':').any { ComponentName.unflattenFromString(it) == me }
    }

    private fun requestCapture() {
        if (!isOverlayGranted()) {
            Toast.makeText(this, "Conceda primeiro a permissão de sobreposição", Toast.LENGTH_LONG).show()
            return
        }
        val mpm = getSystemService(MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
        captureLauncher.launch(mpm.createScreenCaptureIntent())
    }

    private fun saveTemplate(uri: Uri) {
        try {
            val bmp = contentResolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it) }
            if (bmp == null) {
                Toast.makeText(this, "Imagem inválida", Toast.LENGTH_SHORT).show()
                return
            }
            FileOutputStream(Prefs.templateFile(this)).use {
                bmp.compress(android.graphics.Bitmap.CompressFormat.PNG, 100, it)
            }
            Toast.makeText(this, "Template salvo", Toast.LENGTH_SHORT).show()
            refresh++
        } catch (e: Exception) {
            Toast.makeText(this, "Erro ao salvar template", Toast.LENGTH_SHORT).show()
        }
    }

    // ----------------------------------------------------------------- UI

    @Composable
    private fun SetupScreen() {
        val tick = refresh // força recomposição ao voltar das configurações
        val overlayOk = isOverlayGranted()
        val accOk = isAccessibilityEnabled()
        val capOk = FloatingControlService.running

        Column(
            modifier = Modifier
                .fillMaxSize()
                .verticalScroll(rememberScrollState())
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            Text("AutoHelper Overlay", fontSize = 24.sp, fontWeight = FontWeight.Bold)
            Text(
                "Conceda as 3 permissões abaixo. Depois abra o jogo: o menu flutuante fica por cima.",
                fontSize = 14.sp
            )

            PermissionRow(
                title = "1. Sobreposição de tela",
                description = "Necessária para mostrar o menu flutuante sobre o jogo.",
                granted = overlayOk,
                buttonLabel = "Abrir configuração"
            ) {
                startActivity(
                    Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName"))
                )
            }

            PermissionRow(
                title = "2. Serviço de acessibilidade",
                description = "Necessário para fazer os toques automáticos sem root. " +
                    "Se aparecer \"Configuração restrita\": Info do app > menu ⋮ > Permitir configurações restritas.",
                granted = accOk,
                buttonLabel = "Abrir acessibilidade"
            ) {
                startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
            }

            PermissionRow(
                title = "3. Captura de tela",
                description = "Necessária para enxergar o botão x2. Ao conceder, o menu flutuante aparece.",
                granted = capOk,
                buttonLabel = "Conceder captura de tela"
            ) {
                requestCapture()
            }

            if (capOk) {
                OutlinedButton(onClick = {
                    startService(
                        Intent(this@MainActivity, FloatingControlService::class.java)
                            .setAction(FloatingControlService.ACTION_STOP)
                    )
                    Handler(Looper.getMainLooper()).postDelayed({ refresh++ }, 600)
                }) { Text("Parar e fechar o menu flutuante") }
            }

            // ----- Template
            Card(modifier = Modifier.fillMaxWidth()) {
                Column(Modifier.padding(16.dp)) {
                    Text("Imagem de referência (template)", fontWeight = FontWeight.Bold, fontSize = 17.sp)
                    Spacer(Modifier.height(6.dp))
                    Text(
                        "Escolha na galeria o print recortado do botão roxo \"x2\". " +
                            "Sem template, o app usa só a detecção por cor e formato.",
                        fontSize = 13.sp
                    )
                    Spacer(Modifier.height(10.dp))
                    val bmp = remember(tick) {
                        val f = Prefs.templateFile(this@MainActivity)
                        if (f.exists()) BitmapFactory.decodeFile(f.path) else null
                    }
                    Row(verticalAlignment = Alignment.CenterVertically) {
                        if (bmp != null) {
                            Image(
                                bitmap = bmp.asImageBitmap(),
                                contentDescription = "Template",
                                modifier = Modifier.size(80.dp)
                            )
                            Spacer(Modifier.width(12.dp))
                        }
                        Button(onClick = { templatePicker.launch("image/*") }) {
                            Text(if (bmp != null) "Trocar template" else "Escolher template")
                        }
                    }
                }
            }

            // ----- Sensibilidade
            Card(modifier = Modifier.fillMaxWidth()) {
                Column(Modifier.padding(16.dp)) {
                    var thr by remember { mutableStateOf(Prefs.threshold(this@MainActivity)) }
                    Text(
                        "Confiança mínima para clicar: ${(thr * 100).roundToInt()}%",
                        fontWeight = FontWeight.Bold,
                        fontSize = 15.sp
                    )
                    Slider(
                        value = thr,
                        onValueChange = { thr = it },
                        onValueChangeFinished = { Prefs.setThreshold(this@MainActivity, thr) },
                        valueRange = 0.5f..0.95f
                    )
                    Text(
                        "Padrão 80%. Se não clicar, baixe um pouco; se clicar em coisa errada, suba. " +
                            "O menu flutuante mostra a confiança atual enquanto está Ativo.",
                        fontSize = 12.sp
                    )
                }
            }
        }
    }
}

@Composable
private fun PermissionRow(
    title: String,
    description: String,
    granted: Boolean,
    buttonLabel: String,
    onClick: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Column(Modifier.padding(16.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Text(if (granted) "✅" else "❌", fontSize = 22.sp)
                Spacer(Modifier.width(10.dp))
                Text(title, fontWeight = FontWeight.Bold, fontSize = 17.sp)
            }
            Spacer(Modifier.height(6.dp))
            Text(description, fontSize = 13.sp)
            if (!granted) {
                Spacer(Modifier.height(10.dp))
                Button(onClick = onClick) { Text(buttonLabel) }
            }
        }
    }
}
```

## 10. `app/src/main/java/com/autohelper/overlay/Prefs.kt`

```kotlin
package com.autohelper.overlay

import android.content.Context
import java.io.File

object Prefs {
    private const val FILE = "autohelper_prefs"
    private const val KEY_THRESHOLD = "threshold"

    const val DEFAULT_THRESHOLD = 0.80f

    fun threshold(ctx: Context): Float =
        ctx.getSharedPreferences(FILE, Context.MODE_PRIVATE).getFloat(KEY_THRESHOLD, DEFAULT_THRESHOLD)

    fun setThreshold(ctx: Context, value: Float) {
        ctx.getSharedPreferences(FILE, Context.MODE_PRIVATE).edit().putFloat(KEY_THRESHOLD, value).apply()
    }

    /** Template escolhido pelo usuário na galeria (copiado para o armazenamento interno). */
    fun templateFile(ctx: Context): File = File(ctx.filesDir, "template.png")
}
```

## 11. `app/src/main/java/com/autohelper/overlay/ScreenCaptureManager.kt`

```kotlin
package com.autohelper.overlay

import android.content.Context
import android.graphics.BitmapFactory
import android.graphics.PixelFormat
import android.hardware.display.DisplayManager
import android.hardware.display.VirtualDisplay
import android.media.ImageReader
import android.media.projection.MediaProjection
import android.os.Handler
import android.os.HandlerThread
import android.os.SystemClock
import android.util.DisplayMetrics
import android.util.Log
import android.view.Display
import org.opencv.android.OpenCVLoader
import org.opencv.android.Utils
import org.opencv.core.Core
import org.opencv.core.CvType
import org.opencv.core.Mat
import org.opencv.core.MatOfPoint
import org.opencv.core.Point
import org.opencv.core.Rect
import org.opencv.core.Scalar
import org.opencv.core.Size
import org.opencv.imgproc.Imgproc
import kotlin.math.abs
import kotlin.math.max
import kotlin.math.min
import kotlin.math.roundToInt

data class Detection(val cx: Double, val cy: Double, val confidence: Float)

/**
 * Captura a tela (MediaProjection + ImageReader) a cada 150 ms em ~720p e procura
 * o botão roxo "x2" (círculo roxo + mão amarela) ignorando o cenário de fundo.
 *
 * Detecção:
 *  1) máscara HSV roxa -> contornos -> candidatos circulares
 *  2) máscara HSV amarela dentro do candidato (a mão)
 *  3) Template Matching multi-escala com a imagem de referência (se existir)
 */
class ScreenCaptureManager(
    private val context: Context,
    private val projection: MediaProjection,
    private val onTarget: (x: Float, y: Float, confidence: Float) -> Unit,
    private val onConfidence: (confidence: Float) -> Unit
) {

    companion object {
        private const val TAG = "ScreenCapture"

        const val FRAME_INTERVAL_MS = 150L
        const val CAPTURE_SHORT_SIDE = 720
        const val COOLDOWN_MS = 1000L

        // HSV do OpenCV (H: 0..179). Medido no vídeo: roxo H~136, S~133, V~227
        private const val PURPLE_H_MIN = 122.0
        private const val PURPLE_H_MAX = 152.0
        private const val PURPLE_S_MIN = 50.0
        private const val PURPLE_V_MIN = 110.0

        // Mão amarela
        private const val YELLOW_H_MIN = 14.0
        private const val YELLOW_H_MAX = 38.0
        private const val YELLOW_S_MIN = 80.0
        private const val YELLOW_V_MIN = 160.0

        private val TEMPLATE_SIZES = intArrayOf(40, 44, 48, 52, 56)
        private const val CANDIDATE_SIZE = 64
    }

    private val thread = HandlerThread("AutoHelperCapture").apply { start() }
    private val handler = Handler(thread.looper)
    private val displayManager = context.getSystemService(Context.DISPLAY_SERVICE) as DisplayManager

    private var virtualDisplay: VirtualDisplay? = null
    private var reader: ImageReader? = null
    private var screenW = 0
    private var screenH = 0
    private var running = false
    private var released = false
    private var cooldownUntil = 0L

    private var rawMat: Mat? = null
    private var bytes = ByteArray(0)
    private var templates: List<Mat> = emptyList()
    private val openCvOk: Boolean = try {
        OpenCVLoader.initLocal()
    } catch (e: Throwable) {
        Log.e(TAG, "Falha ao iniciar OpenCV", e)
        false
    }

    // ---------------------------------------------------------------- controle

    fun start() {
        handler.post {
            if (released) return@post
            if (!openCvOk) {
                Log.e(TAG, "OpenCV indisponível")
                return@post
            }
            reloadTemplates()
            ensureDisplay(attach = true)
            cooldownUntil = 0L
            running = true
            handler.removeCallbacks(tick)
            handler.post(tick)
        }
    }

    fun stop() {
        handler.post {
            running = false
            handler.removeCallbacks(tick)
            try {
                virtualDisplay?.surface = null
            } catch (e: Exception) {
                Log.w(TAG, "stop surface", e)
            }
        }
    }

    fun release() {
        if (released) return
        released = true
        handler.post {
            running = false
            handler.removeCallbacks(tick)
            try { virtualDisplay?.release() } catch (e: Exception) { }
            virtualDisplay = null
            try { reader?.close() } catch (e: Exception) { }
            reader = null
            rawMat?.release()
            rawMat = null
            templates.forEach { it.release() }
            templates = emptyList()
        }
        thread.quitSafely()
    }

    // ----------------------------------------------------------------- display

    private fun ensureDisplay(attach: Boolean) {
        val dm = DisplayMetrics()
        @Suppress("DEPRECATION")
        displayManager.getDisplay(Display.DEFAULT_DISPLAY).getRealMetrics(dm)
        val w = dm.widthPixels
        val h = dm.heightPixels

        val sameSize = reader != null && virtualDisplay != null && w == screenW && h == screenH
        if (sameSize) {
            if (attach) virtualDisplay?.surface = reader?.surface
            return
        }

        screenW = w
        screenH = h
        val scale = min(1f, CAPTURE_SHORT_SIDE.toFloat() / min(w, h).toFloat())
        val capW = max(2, (w * scale).roundToInt())
        val capH = max(2, (h * scale).roundToInt())

        val newReader = ImageReader.newInstance(capW, capH, PixelFormat.RGBA_8888, 2)
        val vd = virtualDisplay
        if (vd == null) {
            virtualDisplay = projection.createVirtualDisplay(
                "AutoHelperCapture",
                capW, capH, dm.densityDpi,
                DisplayManager.VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR,
                newReader.surface, null, null
            )
        } else {
            vd.resize(capW, capH, dm.densityDpi)
            vd.surface = newReader.surface
        }
        val old = reader
        reader = newReader
        try { old?.close() } catch (e: Exception) { }
        Log.i(TAG, "Captura: tela ${w}x$h -> frame ${capW}x$capH")
    }

    // -------------------------------------------------------------------- loop

    private val tick = object : Runnable {
        override fun run() {
            if (!running) return
            val t0 = SystemClock.elapsedRealtime()
            try {
                processFrame()
            } catch (e: Throwable) {
                Log.e(TAG, "Erro no frame", e)
            }
            val dt = SystemClock.elapsedRealtime() - t0
            if (running) handler.postDelayed(this, max(10L, FRAME_INTERVAL_MS - dt))
        }
    }

    private fun processFrame() {
        ensureDisplay(attach = false)
        val image = reader?.acquireLatestImage() ?: return
        try {
            if (SystemClock.elapsedRealtime() < cooldownUntil) return

            val plane = image.planes[0]
            val buf = plane.buffer
            val matW = plane.rowStride / plane.pixelStride
            val imgW = image.width
            val imgH = image.height

            var m = rawMat
            if (m == null || m.cols() != matW || m.rows() != imgH) {
                m?.release()
                m = Mat(imgH, matW, CvType.CV_8UC4)
                rawMat = m
            }
            val total = matW * imgH * 4
            if (bytes.size != total) bytes = ByteArray(total)
            val n = min(buf.remaining(), total)
            buf.get(bytes, 0, n)
            m.put(0, 0, bytes)

            val frame = Mat(m, Rect(0, 0, imgW, imgH))
            val best: Detection? = try {
                detect(frame)
            } finally {
                frame.release()
            }

            if (best == null) {
                onConfidence(0f)
                return
            }
            onConfidence(best.confidence)
            if (best.confidence >= Prefs.threshold(context)) {
                cooldownUntil = SystemClock.elapsedRealtime() + COOLDOWN_MS
                val realX = (best.cx * screenW / imgW).toFloat()
                val realY = (best.cy * screenH / imgH).toFloat()
                Log.i(TAG, "Alvo ${(best.confidence * 100).roundToInt()}% em ($realX, $realY)")
                onTarget(realX, realY, best.confidence)
            }
        } finally {
            image.close()
        }
    }

    // ---------------------------------------------------------------- template

    private fun reloadTemplates() {
        templates.forEach { it.release() }
        templates = emptyList()

        val bmp = try {
            val f = Prefs.templateFile(context)
            if (f.exists()) {
                BitmapFactory.decodeFile(f.path)
            } else {
                context.assets.open("template_x2.png").use { BitmapFactory.decodeStream(it) }
            }
        } catch (e: Exception) {
            null
        } ?: return

        val rgba = Mat()
        Utils.bitmapToMat(bmp, rgba)
        val gray = Mat()
        Imgproc.cvtColor(rgba, gray, Imgproc.COLOR_RGBA2GRAY)

        // recorte central (80%) para ignorar cantos / fundo / texto "x2"
        val ix = (gray.cols() * 0.10).toInt()
        val iy = (gray.rows() * 0.10).toInt()
        val roi = Mat(gray, Rect(ix, iy, gray.cols() - 2 * ix, gray.rows() - 2 * iy))

        val list = ArrayList<Mat>()
        for (s in TEMPLATE_SIZES) {
            val out = Mat()
            Imgproc.resize(roi, out, Size(s.toDouble(), s.toDouble()), 0.0, 0.0, Imgproc.INTER_AREA)
            list.add(out)
        }
        roi.release()
        gray.release()
        rgba.release()
        bmp.recycle()
        templates = list
        Log.i(TAG, "Template carregado (${list.size} escalas)")
    }

    // --------------------------------------------------------------- detecção

    private fun clamp01(v: Double): Double = min(1.0, max(0.0, v))

    private fun detect(frame: Mat): Detection? {
        val tmp = ArrayList<Mat>()
        val contours = ArrayList<MatOfPoint>()
        fun newMat(): Mat {
            val m = Mat()
            tmp.add(m)
            return m
        }
        fun sub(m: Mat, r: Rect): Mat {
            val s = Mat(m, r)
            tmp.add(s)
            return s
        }

        try {
            val fw = frame.cols()
            val fh = frame.rows()

            val rgb = newMat()
            Imgproc.cvtColor(frame, rgb, Imgproc.COLOR_RGBA2RGB)
            val hsv = newMat()
            Imgproc.cvtColor(rgb, hsv, Imgproc.COLOR_RGB2HSV)

            val purple = newMat()
            Core.inRange(
                hsv,
                Scalar(PURPLE_H_MIN, PURPLE_S_MIN, PURPLE_V_MIN),
                Scalar(PURPLE_H_MAX, 255.0, 255.0),
                purple
            )
            val yellow = newMat()
            Core.inRange(
                hsv,
                Scalar(YELLOW_H_MIN, YELLOW_S_MIN, YELLOW_V_MIN),
                Scalar(YELLOW_H_MAX, 255.0, 255.0),
                yellow
            )

            val kernel = Imgproc.getStructuringElement(Imgproc.MORPH_ELLIPSE, Size(7.0, 7.0))
            tmp.add(kernel)
            val closed = newMat()
            Imgproc.morphologyEx(purple, closed, Imgproc.MORPH_CLOSE, kernel)

            Imgproc.findContours(closed, contours, newMat(), Imgproc.RETR_EXTERNAL, Imgproc.CHAIN_APPROX_SIMPLE)
            if (contours.isEmpty()) return null

            val shortSide = min(fw, fh).toDouble()
            val minD = shortSide * 0.06
            val maxD = shortSide * 0.32

            val gray: Mat? = if (templates.isNotEmpty()) {
                val g = newMat()
                Imgproc.cvtColor(rgb, g, Imgproc.COLOR_RGB2GRAY)
                g
            } else null

            contours.sortByDescending { Imgproc.contourArea(it) }

            var best: Detection? = null
            var checked = 0
            for (c in contours) {
                if (checked >= 12) break
                val r = Imgproc.boundingRect(c)
                val w = r.width
                val h = r.height
                if (w < minD || w > maxD || h < minD || h > maxD) continue
                val aspect = w.toDouble() / h.toDouble()
                if (aspect < 0.70 || aspect > 1.40) continue
                val area = Imgproc.contourArea(c)
                val extent = area / (w.toDouble() * h.toDouble())
                if (extent < 0.50 || extent > 0.95) continue
                checked++

                // 1) forma
                val roundScore = clamp01(1.0 - abs(extent - 0.785) / 0.30)
                val aspectScore = clamp01(1.0 - abs(aspect - 1.0) / 0.35)

                // 2) preenchimento roxo dentro do círculo inscrito
                val purpleRoi = sub(purple, r)
                val circle = Mat.zeros(h, w, CvType.CV_8UC1)
                tmp.add(circle)
                Imgproc.circle(circle, Point(w / 2.0, h / 2.0), min(w, h) / 2, Scalar(255.0), -1)
                val inter = newMat()
                Core.bitwise_and(purpleRoi, circle, inter)
                val circleArea = Core.countNonZero(circle).toDouble()
                val fill = if (circleArea > 0) Core.countNonZero(inter) / circleArea else 0.0
                val purpleScore = clamp01((fill - 0.35) / 0.35)

                // 3) mão amarela na região central
                val cw = (w * 0.6).toInt()
                val ch = (h * 0.6).toInt()
                if (cw < 2 || ch < 2) continue
                val central = Rect(r.x + (w * 0.2).toInt(), r.y + (h * 0.2).toInt(), cw, ch)
                val yellowRoi = sub(yellow, central)
                val yRatio = Core.countNonZero(yellowRoi).toDouble() / (cw.toDouble() * ch.toDouble())
                val yellowScore = when {
                    yRatio < 0.03 -> 0.0
                    yRatio < 0.10 -> (yRatio - 0.03) / 0.07
                    yRatio <= 0.50 -> 1.0
                    else -> clamp01(1.0 - (yRatio - 0.50) / 0.30)
                }
                if (yellowScore < 0.3) continue

                val structure = 0.20 * roundScore + 0.15 * aspectScore + 0.35 * purpleScore + 0.30 * yellowScore

                // 4) Template Matching multi-escala (se houver template)
                var confidence = structure
                if (gray != null) {
                    val pad = (w * 0.10).toInt()
                    val x0 = max(0, r.x - pad)
                    val y0 = max(0, r.y - pad)
                    val x1 = min(fw, r.x + w + pad)
                    val y1 = min(fh, r.y + h + pad)
                    val candRoi = sub(gray, Rect(x0, y0, x1 - x0, y1 - y0))
                    val cand = newMat()
                    Imgproc.resize(
                        candRoi, cand,
                        Size(CANDIDATE_SIZE.toDouble(), CANDIDATE_SIZE.toDouble()),
                        0.0, 0.0, Imgproc.INTER_AREA
                    )
                    var corr = 0.0
                    for (t in templates) {
                        val res = newMat()
                        Imgproc.matchTemplate(cand, t, res, Imgproc.TM_CCOEFF_NORMED)
                        val mm = Core.minMaxLoc(res)
                        if (!mm.maxVal.isNaN()) corr = max(corr, mm.maxVal)
                    }
                    confidence = 0.65 * structure + 0.35 * max(0.0, corr)
                }

                if (best == null || confidence > best.confidence) {
                    best = Detection(r.x + w / 2.0, r.y + h / 2.0, confidence.toFloat())
                }
            }
            return best
        } finally {
            contours.forEach { it.release() }
            tmp.forEach { it.release() }
        }
    }
}
```

## 12. `app/src/main/res/drawable/overlay_bg.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">
    <solid android:color="#CC1E1E2E" />
    <corners android:radius="24dp" />
    <stroke
        android:width="1dp"
        android:color="#7C4DFF" />
</shape>
```

## 13. `app/src/main/res/layout/overlay_control.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/overlayRoot"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@drawable/overlay_bg"
    android:gravity="center_vertical"
    android:orientation="horizontal"
    android:padding="6dp">

    <ImageButton
        android:id="@+id/btnPlayPause"
        android:layout_width="40dp"
        android:layout_height="40dp"
        android:background="@android:color/transparent"
        android:contentDescription="Play/Pause"
        android:scaleType="fitCenter"
        android:src="@android:drawable/ic_media_play" />

    <TextView
        android:id="@+id/txtStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:minWidth="84dp"
        android:paddingStart="8dp"
        android:paddingEnd="8dp"
        android:text="Pausado"
        android:textColor="#FFFFFF"
        android:textSize="12sp" />

    <ImageButton
        android:id="@+id/btnClose"
        android:layout_width="40dp"
        android:layout_height="40dp"
        android:background="@android:color/transparent"
        android:contentDescription="Fechar"
        android:scaleType="fitCenter"
        android:src="@android:drawable/ic_menu_close_clear_cancel" />
</LinearLayout>
```

## 14. `app/src/main/res/values/strings.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">AutoHelper Overlay</string>
    <string name="accessibility_description">Executa toques automáticos na tela (Anti-AFK e clique no botão x2).</string>
</resources>
```

## 15. `app/src/main/res/values/themes.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.AutoHelper" parent="@android:style/Theme.Material.Light.NoActionBar" />
</resources>
```

## 16. `app/src/main/res/xml/accessibility_service_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:canPerformGestures="true"
    android:description="@string/accessibility_description"
    android:notificationTimeout="100" />
```
