name: Build ChessScan APK
on:
  push:
    branches: ['**']
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 40
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Android SDK
        run: |
          S="$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager"
          yes | "$S" --licenses > /dev/null 2>&1 || true
          "$S" "platforms;android-34" "build-tools;34.0.0" > /dev/null 2>&1 || true
      - name: Write project
        run: |
          cat > settings.gradle <<'KTEOF'
          pluginManagement {
              repositories { google(); mavenCentral(); gradlePluginPortal() }
          }
          dependencyResolutionManagement {
              repositories { google(); mavenCentral() }
          }
          rootProject.name = "ChessScan"
          include ':app'
          KTEOF
          cat > build.gradle <<'KTEOF'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
          }
          KTEOF
          cat > gradle.properties <<'KTEOF'
          org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
          android.useAndroidX=true
          KTEOF
          mkdir -p app
          cat > app/build.gradle <<'KTEOF'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }
          android {
              namespace 'com.example.chessscan'
              compileSdk 34
              defaultConfig {
                  applicationId 'com.example.chessscan'
                  minSdk 30
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
                  ndk { abiFilters 'arm64-v8a' }
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = '17' }
              packaging { jniLibs { useLegacyPackaging = true } }
          }
          KTEOF
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'KTEOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION"/>
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
              <application android:label="ChessScan" android:theme="@android:style/Theme.Material.Light.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
                  <service android:name=".CapService" android:exported="false" android:foregroundServiceType="mediaProjection"/>
              </application>
          </manifest>
          KTEOF
          mkdir -p app/src/main/java/com/example/chessscan
          cat > app/src/main/java/com/example/chessscan/MainActivity.kt <<'KTEOF'
          package com.example.chessscan

          import android.app.Activity
          import android.content.Intent
          import android.media.projection.MediaProjectionManager
          import android.net.Uri
          import android.os.Bundle
          import android.provider.Settings
          import android.widget.*

          class MainActivity : Activity() {
              override fun onCreate(b: Bundle?) {
                  super.onCreate(b)
                  val sp = getSharedPreferences("p", MODE_PRIVATE)
                  val col = LinearLayout(this)
                  col.orientation = LinearLayout.VERTICAL
                  col.setPadding(48, 96, 48, 48)
                  val sv = ScrollView(this)
                  sv.addView(col)
                  setContentView(sv)
                  fun text(t: String, sz: Float) {
                      val v = TextView(this); v.text = t; v.textSize = sz; v.setPadding(0, 24, 0, 8); col.addView(v)
                  }
                  fun seek(name: String, key: String, max: Int, def: Int, fmt: (Int) -> String) {
                      val l = TextView(this); l.textSize = 16f; l.setPadding(0, 28, 0, 6); col.addView(l)
                      val s = SeekBar(this); s.max = max; s.progress = sp.getInt(key, def)
                      l.text = name + ": " + fmt(s.progress)
                      s.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                          override fun onProgressChanged(sb: SeekBar, p: Int, u: Boolean) {
                              l.text = name + ": " + fmt(p); sp.edit().putInt(key, p).apply()
                          }
                          override fun onStartTrackingTouch(sb: SeekBar) {}
                          override fun onStopTrackingTouch(sb: SeekBar) {}
                      })
                      col.addView(s)
                  }
                  fun sw(name: String, key: String, def: Boolean) {
                      val s = Switch(this); s.text = name; s.textSize = 16f; s.isChecked = sp.getBoolean(key, def)
                      s.setPadding(0, 24, 0, 24)
                      s.setOnCheckedChangeListener { _, c -> sp.edit().putBoolean(key, c).apply() }
                      col.addView(s)
                  }
                  text("ChessScan", 28f)
                  text("Quét bàn cờ trên màn hình theo thời gian thực, Stockfish chỉ nước đi tốt nhất.", 15f)
                  seek("Độ mạnh Stockfish (Skill)", "skill", 20, 20) { "$it" }
                  seek("Thời gian nghĩ mỗi nước", "msp", 40, 8) { "${200 + it * 100} ms" }
                  sw("Bàn cờ đang lật (Đen ở dưới)", "flip", false)
                  sw("Vẽ mũi tên lên bàn cờ", "arrow", true)
                  val go = Button(this)
                  go.text = "Bắt đầu quét"
                  go.setOnClickListener {
                      if (!Settings.canDrawOverlays(this)) {
                          Toast.makeText(this, "Bật “Hiển thị trên ứng dụng khác” rồi bấm lại", Toast.LENGTH_LONG).show()
                          startActivity(Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName")))
                      } else startActivityForResult(getSystemService(MediaProjectionManager::class.java).createScreenCaptureIntent(), 1)
                  }
                  col.addView(go)
                  text("Cách dùng: mở stream (giữ nguyên hướng màn hình), bấm Vùng rồi chạm 2 góc bàn cờ, bấm Học khi bàn cờ đang ở thế ban đầu. Skill chỉ có hiệu lực ở lần Bắt đầu sau.", 14f)
              }

              override fun onActivityResult(rq: Int, rc: Int, d: Intent?) {
                  if (rq == 1 && rc == RESULT_OK && d != null) {
                      startForegroundService(Intent(this, CapService::class.java).putExtra("rc", rc).putExtra("d", d))
                      moveTaskToBack(true)
                  }
              }
          }
          KTEOF
          mkdir -p app/src/main/java/com/example/chessscan
          cat > app/src/main/java/com/example/chessscan/Rec.kt <<'KTEOF'
          package com.example.chessscan

          import kotlin.math.abs
          import kotlin.math.max
          import kotlin.math.min

          class Prep(val d: FloatArray, val bg: FloatArray, val m: BooleanArray, val f: Float, val p: Int)

          object Rec {
              const val N = 24
              const val SYM = "PNBRQKpnbrqk"

              fun start(flip: Boolean): CharArray {
                  val a = ("rnbqkbnrpppppppp" + " ".repeat(32) + "PPPPPPPPRNBQKBNR").toCharArray()
                  if (flip) a.reverse()
                  return a
              }

              fun prep(px: IntArray, s: Int, r: Int, c: Int): Prep {
                  val q = s / 8f
                  val d = FloatArray(N * N * 3)
                  for (ty in 0 until N) for (tx in 0 until N) {
                      val xa = (c * q + tx * q / N).toInt()
                      val xb = max(xa + 1, (c * q + (tx + 1) * q / N).toInt())
                      val ya = (r * q + ty * q / N).toInt()
                      val yb = max(ya + 1, (r * q + (ty + 1) * q / N).toInt())
                      var sr = 0f; var sg = 0f; var sb = 0f; var cnt = 0
                      for (y in ya until min(yb, s)) for (x in xa until min(xb, s)) {
                          val v = px[y * s + x]
                          sr += (v shr 16) and 255; sg += (v shr 8) and 255; sb += v and 255; cnt++
                      }
                      if (cnt == 0) cnt = 1
                      val k = (ty * N + tx) * 3
                      d[k] = sr / cnt; d[k + 1] = sg / cnt; d[k + 2] = sb / cnt
                  }
                  val bg = FloatArray(3)
                  for (ch in 0..2) {
                      val v = ArrayList<Float>()
                      for ((ox, oy) in listOf(0 to 0, N - 3 to 0, 0 to N - 3, N - 3 to N - 3))
                          for (y in 0..2) for (x in 0..2) v.add(d[((oy + y) * N + ox + x) * 3 + ch])
                      v.sort()
                      bg[ch] = v[18]
                  }
                  val m = BooleanArray(N * N)
                  var n = 0
                  for (y in 0 until N) {
                      var lo = -1; var hi = -1
                      for (x in 0 until N) {
                          val k = (y * N + x) * 3
                          if (abs(d[k] - bg[0]) + abs(d[k + 1] - bg[1]) + abs(d[k + 2] - bg[2]) > 80) { if (lo < 0) lo = x; hi = x }
                      }
                      if (lo >= 0) for (x in lo..hi) { m[y * N + x] = true; n++ }
                  }
                  return Prep(d, bg, m, n.toFloat() / (N * N), (r + c) and 1)
              }

              fun rend(P: Prep, cn: FloatArray): FloatArray {
                  val o = FloatArray(N * N * 3)
                  for (i in 0 until N * N) for (ch in 0..2) o[i * 3 + ch] = if (P.m[i]) P.d[i * 3 + ch] else cn[ch]
                  return o
              }

              fun learn(px: IntArray, s: Int, flip: Boolean): HashMap<String, FloatArray> {
                  val st = start(flip)
                  val ps = Array(64) { prep(px, s, it / 8, it % 8) }
                  val cn = Array(2) { FloatArray(3) }
                  val k = IntArray(2)
                  for (i in 0 until 64) if (st[i] == ' ') { for (ch in 0..2) cn[ps[i].p][ch] += ps[i].bg[ch]; k[ps[i].p]++ }
                  for (p in 0..1) for (ch in 0..2) { val row = cn[p]; row[ch] = row[ch] / k[p].toFloat() }
                  val acc = HashMap<String, FloatArray>()
                  val cnt = HashMap<String, Int>()
                  for (i in 0 until 64) if (st[i] != ' ') {
                      val key = "" + st[i] + ps[i].p
                      val o = rend(ps[i], cn[ps[i].p])
                      val a = acc.getOrPut(key) { FloatArray(o.size) }
                      for (j in o.indices) a[j] += o[j]
                      cnt[key] = (cnt[key] ?: 0) + 1
                  }
                  val t = HashMap<String, FloatArray>()
                  for ((key, a) in acc) { val n = cnt[key]!!; t[key] = FloatArray(a.size) { a[it] / n } }
                  for (sy in SYM) for (p in 0..1) {
                      val key = "" + sy + p
                      if (t[key] == null) {
                          val o = t["" + sy + (1 - p)]!!
                          val z = cn[1 - p]
                          t[key] = FloatArray(o.size) { j ->
                              val i = j / 3
                              val fg = abs(o[i * 3] - z[0]) + abs(o[i * 3 + 1] - z[1]) + abs(o[i * 3 + 2] - z[2]) > 20
                              if (fg) o[j] else cn[p][j % 3]
                          }
                      }
                  }
                  t["cn0"] = cn[0]; t["cn1"] = cn[1]
                  return t
              }

              fun recog(px: IntArray, s: Int, t: HashMap<String, FloatArray>): CharArray {
                  val out = CharArray(64) { ' ' }
                  for (i in 0 until 64) {
                      val P = prep(px, s, i / 8, i % 8)
                      if (P.f < .08f) continue
                      val o = rend(P, t["cn" + P.p]!!)
                      var b = ' '; var mn = Float.MAX_VALUE
                      for (sy in SYM) {
                          val tt = t["" + sy + P.p]!!
                          var e = 0f
                          for (j in o.indices) { val z = o[j] - tt[j]; e += z * z }
                          if (e < mn) { mn = e; b = sy }
                      }
                      out[i] = b
                  }
                  return out
              }

              fun valid(a: CharArray) = a.count { it == 'K' } == 1 && a.count { it == 'k' } == 1 &&
                  (0..7).all { a[it] != 'P' && a[it] != 'p' && a[56 + it] != 'P' && a[56 + it] != 'p' }

              fun turnOf(p: CharArray?, c: CharArray): Boolean? {
                  if (p == null) return null
                  var w = false; var b = false
                  for (i in 0 until 64) if (c[i] != ' ' && c[i] != p[i]) { if (c[i].isUpperCase()) w = true else b = true }
                  return if (w && !b) false else if (b && !w) true else null
              }

              fun fen(cur: CharArray, flip: Boolean, white: Boolean): String {
                  val a = if (flip) cur.reversedArray() else cur
                  val sb = StringBuilder()
                  for (r in 0..7) {
                      var n = 0
                      for (c in 0..7) { val ch = a[r * 8 + c]; if (ch == ' ') n++ else { if (n > 0) sb.append(n); n = 0; sb.append(ch) } }
                      if (n > 0) sb.append(n)
                      if (r < 7) sb.append('/')
                  }
                  var cs = ""
                  if (a[60] == 'K') { if (a[63] == 'R') cs += "K"; if (a[56] == 'R') cs += "Q" }
                  if (a[4] == 'k') { if (a[7] == 'r') cs += "k"; if (a[0] == 'r') cs += "q" }
                  return "$sb ${if (white) "w" else "b"} ${if (cs.isEmpty()) "-" else cs} - 0 1"
              }

              fun idx(sq: String, flip: Boolean): Int {
                  val f = sq[0] - 'a'; val r = sq[1] - '1'
                  return if (flip) r * 8 + (7 - f) else (7 - r) * 8 + f
              }
          }
          KTEOF
          mkdir -p app/src/main/java/com/example/chessscan
          cat > app/src/main/java/com/example/chessscan/CapService.kt <<'KTEOF'
          package com.example.chessscan

          import android.app.*
          import android.content.*
          import android.content.pm.ServiceInfo
          import android.graphics.*
          import android.hardware.display.DisplayManager
          import android.hardware.display.VirtualDisplay
          import android.media.Image
          import android.media.ImageReader
          import android.media.projection.MediaProjection
          import android.media.projection.MediaProjectionManager
          import android.os.*
          import android.view.*
          import android.widget.*
          import java.io.*
          import java.util.concurrent.atomic.AtomicInteger
          import kotlin.concurrent.thread
          import kotlin.math.*

          const val NF = 8
          const val NT = 16
          const val LS = 256
          const val NL = 512

          fun gray(v: Int) = (((v shr 16) and 255) * 3 + ((v shr 8) and 255) * 6 + (v and 255)) / 10

          fun pix(im: Image, x0: Int, y0: Int, w: Int, h: Int): IntArray {
              val pl = im.planes[0]
              val b = pl.buffer
              val rs = pl.rowStride
              val o = IntArray(w * h)
              val row = ByteArray(w * 4)
              for (y in 0 until h) {
                  b.position((y0 + y) * rs + x0 * 4)
                  b.get(row)
                  for (x in 0 until w) o[y * w + x] = ((row[x * 4].toInt() and 255) shl 16) or ((row[x * 4 + 1].toInt() and 255) shl 8) or (row[x * 4 + 2].toInt() and 255)
              }
              return o
          }

          class ArrowView(c: Context) : View(c) {
              var box: IntArray? = null
              var mv: IntArray? = null
              private val p = Paint(Paint.ANTI_ALIAS_FLAG)
              override fun onDraw(cv: Canvas) {
                  val b = box ?: return
                  val m = mv ?: return
                  val q = b[2] / 8f
                  val x1 = b[0] + (m[0] % 8 + .5f) * q
                  val y1 = b[1] + (m[0] / 8 + .5f) * q
                  val x2 = b[0] + (m[1] % 8 + .5f) * q
                  val y2 = b[1] + (m[1] / 8 + .5f) * q
                  val a = atan2(y2 - y1, x2 - x1)
                  val ca = cos(a); val sa = sin(a); val h = q * .45f; val w = q * .26f
                  p.color = 0xCCF5A623.toInt(); p.strokeWidth = q * .15f; p.strokeCap = Paint.Cap.ROUND; p.style = Paint.Style.STROKE
                  cv.drawLine(x1, y1, x2 - ca * h * .7f, y2 - sa * h * .7f, p)
                  p.style = Paint.Style.FILL
                  val t = Path()
                  t.moveTo(x2, y2)
                  t.lineTo(x2 - ca * h + sa * w, y2 - sa * h - ca * w)
                  t.lineTo(x2 - ca * h - sa * w, y2 - sa * h + ca * w)
                  t.close()
                  cv.drawPath(t, p)
              }
          }

          class Engine(path: String, val cb: (String) -> Unit) {
              private val pr = ProcessBuilder(path).redirectErrorStream(true).start()
              private val w = pr.outputStream.bufferedWriter()
              init {
                  thread(isDaemon = true) { try { pr.inputStream.bufferedReader().forEachLine(cb) } catch (e: Exception) {} }
              }
              @Synchronized fun send(s: String) { try { w.write(s + "\n"); w.flush() } catch (e: Exception) {} }
              fun close() { send("quit"); pr.destroy() }
          }

          class CapService : Service() {
              private val ui = Handler(Looper.getMainLooper())
              private lateinit var wm: WindowManager
              private lateinit var sp: SharedPreferences
              private lateinit var reader: ImageReader
              private lateinit var arrow: ArrowView
              private lateinit var status: TextView
              private var proj: MediaProjection? = null
              private var vd: VirtualDisplay? = null
              private var eng: Engine? = null
              private var W = 0
              private var H = 0
              @Volatile private var alive = true
              @Volatile private var paused = false
              @Volatile private var rebase = false
              @Volatile private var box: IntArray? = null
              @Volatile private var tpl: HashMap<String, FloatArray>? = null
              @Volatile private var cache: IntArray? = null
              @Volatile private var best = ""
              @Volatile private var sc = ""
              @Volatile private var sw = true
              @Volatile private var white = true
              private var cmp = ""
              private var cur: CharArray? = null
              private val pending = AtomicInteger()
              private val views = ArrayList<View>()
              private val OFF = arrayOf(floatArrayOf(.15f, .15f), floatArrayOf(.85f, .15f), floatArrayOf(.15f, .85f), floatArrayOf(.85f, .85f), floatArrayOf(.5f, .1f), floatArrayOf(.5f, .9f), floatArrayOf(.1f, .5f), floatArrayOf(.9f, .5f))

              override fun onBind(i: Intent?): IBinder? = null

              private fun say(t: String) { ui.post { status.text = t } }
              private fun flip() = sp.getBoolean("flip", false)
              private fun lp(w: Int, h: Int, f: Int): WindowManager.LayoutParams {
                  val l = WindowManager.LayoutParams(w, h, WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY, f, PixelFormat.TRANSLUCENT)
                  l.layoutInDisplayCutoutMode = 1
                  return l
              }
              private fun add(v: View, l: WindowManager.LayoutParams) { wm.addView(v, l); views.add(v) }

              override fun onStartCommand(i: Intent?, fl: Int, id: Int): Int {
                  if (i == null || proj != null) return START_NOT_STICKY
                  getSystemService(NotificationManager::class.java).createNotificationChannel(NotificationChannel("c", "ChessScan", NotificationManager.IMPORTANCE_LOW))
                  startForeground(1, Notification.Builder(this, "c").setContentTitle("ChessScan đang chạy").setSmallIcon(android.R.drawable.ic_menu_view).build(), ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION)
                  sp = getSharedPreferences("p", MODE_PRIVATE)
                  wm = getSystemService(WINDOW_SERVICE) as WindowManager
                  val bd = wm.maximumWindowMetrics.bounds
                  W = bd.width(); H = bd.height()
                  val pr = getSystemService(MediaProjectionManager::class.java).getMediaProjection(i.getIntExtra("rc", 0), i.getParcelableExtra<Intent>("d")!!)
                  proj = pr
                  pr.registerCallback(object : MediaProjection.Callback() { override fun onStop() { ui.post { stopSelf() } } }, ui)
                  reader = ImageReader.newInstance(W, H, PixelFormat.RGBA_8888, 2)
                  vd = pr.createVirtualDisplay("cs", W, H, resources.displayMetrics.densityDpi, DisplayManager.VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR, reader.surface, null, null)
                  runCatching { sp.getString("box", null)?.split(",")?.map { it.toInt() }?.let { if (it.size == 3 && it[0] + it[2] <= W && it[1] + it[2] <= H) box = it.toIntArray() } }
                  runCatching { ObjectInputStream(FileInputStream(File(filesDir, "tpl.bin"))).use { tpl = it.readObject() as HashMap<String, FloatArray> } }
                  arrow = ArrowView(this)
                  arrow.box = box
                  add(arrow, lp(-1, -1, NF or NT or LS or NL))
                  panel()
                  try {
                      val e = Engine(applicationInfo.nativeLibraryDir + "/libstockfish.so") { onLine(it) }
                      e.send("uci")
                      e.send("setoption name Skill Level value ${sp.getInt("skill", 20)}")
                      e.send("setoption name Threads value 2")
                      e.send("setoption name Hash value 64")
                      e.send("isready")
                      eng = e
                  } catch (ex: Exception) { say("Không chạy được Stockfish: ${ex.message}") }
                  thread(isDaemon = true) { loop() }
                  return START_NOT_STICKY
              }

              private fun panel() {
                  val v = LinearLayout(this)
                  v.orientation = LinearLayout.VERTICAL
                  v.setBackgroundColor(0xDD000000.toInt())
                  v.setPadding(20, 12, 20, 12)
                  status = TextView(this)
                  status.setTextColor(Color.WHITE)
                  status.textSize = 14f
                  status.text = if (box == null) "Bấm “Vùng” rồi chạm 2 góc bàn cờ" else "Bấm “Học” khi bàn cờ ở thế ban đầu (nếu chưa học)"
                  val row = LinearLayout(this)
                  fun btn(t: String, f: () -> Unit) { val b = Button(this); b.text = t; b.textSize = 12f; b.setOnClickListener { f() }; row.addView(b) }
                  btn("Vùng") { pickBox() }
                  btn("Học") { learn() }
                  btn("Lượt") { white = !white; cur?.let { go(Rec.fen(it, flip(), white)) } }
                  btn("Dừng") { stopSelf() }
                  v.addView(status)
                  v.addView(row)
                  val l = lp(-2, -2, NF)
                  l.gravity = Gravity.BOTTOM or Gravity.CENTER_HORIZONTAL
                  l.y = 120
                  var dy = 0f
                  var y0 = 0
                  status.setOnTouchListener { _, e ->
                      if (e.action == MotionEvent.ACTION_DOWN) { dy = e.rawY; y0 = l.y }
                      else if (e.action == MotionEvent.ACTION_MOVE) { l.y = y0 - (e.rawY - dy).toInt(); wm.updateViewLayout(v, l) }
                      true
                  }
                  add(v, l)
              }

              private fun latest(): Image? {
                  repeat(20) { reader.acquireLatestImage()?.let { return it }; Thread.sleep(50) }
                  return null
              }

              private fun region(b: IntArray): IntArray? {
                  val im = reader.acquireLatestImage()
                  if (im != null) { try { cache = pix(im, b[0], b[1], b[2], b[2]) } finally { im.close() } }
                  return cache
              }

              private fun sig(px: IntArray, s: Int) = IntArray(1024) { gray(px[((it / 32) * s / 32 + s / 64) * s + (it % 32) * s / 32 + s / 64]) }

              private fun cells(a: IntArray, b: IntArray): Int { var n = 0; for (i in a.indices) if (abs(a[i] - b[i]) > 40) n++; return n }

              private fun smp(g: IntArray, x: Float, y: Float): Int {
                  val xi = x.roundToInt(); val yi = y.roundToInt()
                  return if (xi < 0 || yi < 0 || xi >= W || yi >= H) 0 else g[yi * W + xi]
              }

              private fun score(g: IntArray, x: Float, y: Float, s: Float): Long {
                  val q = s / 8
                  var t = 0L
                  for (r in 0..7) for (c in 0..7) {
                      var m = 0
                      for (o in OFF) m += smp(g, x + (c + o[0]) * q, y + (r + o[1]) * q)
                      t += if (((r + c) and 1) == 1) -m else m
                  }
                  return t
              }

              private fun refine(g: IntArray, a: FloatArray, b: FloatArray): IntArray {
                  val x0 = min(a[0], b[0]); val y0 = min(a[1], b[1])
                  val s0 = (abs(a[0] - b[0]) + abs(a[1] - b[1])) / 2
                  val st = s0 / 80
                  var bx = x0; var by = y0; var bs = s0; var bv = Long.MIN_VALUE
                  for (i in -7..7) for (j in -7..7) for (k in -12..12) {
                      val x = x0 + i * st; val y = y0 + j * st; val s = s0 + k * st
                      val v = score(g, x, y, s)
                      if (v > bv) { bv = v; bx = x; by = y; bs = s }
                  }
                  val x = max(0, bx.roundToInt()); val y = max(0, by.roundToInt())
                  return intArrayOf(x, y, min(bs.roundToInt(), min(W - x, H - y)))
              }

              private fun pickBox() {
                  paused = true
                  thread {
                      val im = latest()
                      if (im == null) { say("Chưa có khung hình. Hãy bật video rồi thử lại."); paused = false; return@thread }
                      val px = pix(im, 0, 0, W, H)
                      im.close()
                      val g = IntArray(W * H) { gray(px[it]) }
                      ui.post {
                          val pts = ArrayList<FloatArray>()
                          val t = TextView(this)
                          t.text = "Chạm góc TRÊN-TRÁI rồi góc DƯỚI-PHẢI của bàn cờ"
                          t.setTextColor(Color.WHITE); t.setBackgroundColor(0x55000000); t.textSize = 18f
                          t.gravity = Gravity.TOP or Gravity.CENTER_HORIZONTAL; t.setPadding(30, 220, 30, 0)
                          t.setOnTouchListener { _, e ->
                              if (e.action == MotionEvent.ACTION_DOWN) {
                                  pts.add(floatArrayOf(e.rawX, e.rawY))
                                  if (pts.size == 2) {
                                      wm.removeView(t); views.remove(t)
                                      thread {
                                          val b = refine(g, pts[0], pts[1])
                                          box = b; cache = null
                                          sp.edit().putString("box", b.joinToString(",")).apply()
                                          ui.post { arrow.box = b }
                                          say("Đã chọn vùng. Bấm Học khi bàn cờ đang ở thế ban đầu.")
                                          paused = false
                                      }
                                  }
                              }
                              true
                          }
                          add(t, lp(-1, -1, NF or LS or NL))
                      }
                  }
              }

              private fun learn() {
                  val b = box ?: return say("Chọn vùng bàn cờ trước.")
                  paused = true
                  thread {
                      val im = latest()
                      if (im == null) { say("Chưa có khung hình."); paused = false; return@thread }
                      val px = pix(im, b[0], b[1], b[2], b[2])
                      im.close()
                      val t = Rec.learn(px, b[2], flip())
                      tpl = t
                      try { ObjectOutputStream(FileOutputStream(File(filesDir, "tpl.bin"))).use { it.writeObject(t) } } catch (e: Exception) {}
                      cache = null; cur = null; best = ""
                      say("Đã học bộ quân. Đang quét...")
                      paused = false
                  }
              }

              private fun go(fen: String) {
                  sc = ""; sw = white; best = ""
                  pending.incrementAndGet()
                  eng?.send("stop")
                  eng?.send("position fen $fen")
                  eng?.send("go movetime ${sp.getInt("msp", 8) * 100 + 200}")
              }

              private fun onLine(l: String) {
                  if (l.startsWith("info") && l.contains(" score ")) {
                      Regex("score (cp|mate) (-?\\d+)").find(l)?.let { sc = it.groupValues[1] + " " + it.groupValues[2] }
                  } else if (l.startsWith("bestmove")) {
                      if (pending.decrementAndGet() > 0) return
                      val m = l.split(" ").getOrNull(1) ?: return
                      if (!Regex("^[a-h][1-8][a-h][1-8]").containsMatchIn(m)) return
                      best = m
                      showMove(m)
                  }
              }

              private fun showMove(m: String) {
                  val f = Rec.idx(m.substring(0, 2), flip())
                  val d = Rec.idx(m.substring(2, 4), flip())
                  val p = sc.split(" ")
                  val v = p.getOrNull(1)?.toIntOrNull() ?: 0
                  val x = if (sw) v else -v
                  val e = if (sc.isEmpty()) "" else if (p[0] == "mate") (if (x > 0) "M$x" else "-M${-x}") else String.format("%+.2f", x / 100f)
                  val msg = "Nước tốt nhất: " + m.substring(0, 2) + "→" + m.substring(2, 4) + "  " + e + "\n" + cmp
                  ui.post {
                      arrow.mv = if (sp.getBoolean("arrow", true)) intArrayOf(f, d) else null
                      arrow.invalidate()
                      status.text = msg
                      rebase = true
                  }
              }

              private fun loop() {
                  var last: IntArray? = null
                  while (alive) {
                      Thread.sleep(350)
                      val b = box
                      val t = tpl
                      if (b == null || t == null || paused) { last = null; continue }
                      val p0 = region(b) ?: continue
                      if (rebase) { Thread.sleep(250); rebase = false; last = region(b)?.let { sig(it, b[2]) }; continue }
                      val s0 = sig(p0, b[2])
                      val l = last
                      if (l != null && cells(l, s0) < 8) continue
                      ui.post { arrow.mv = null; arrow.invalidate() }
                      var ps = s0
                      for (k in 0 until 10) {
                          Thread.sleep(300)
                          val pp = region(b) ?: continue
                          val s1 = sig(pp, b[2])
                          if (cells(ps, s1) < 3) break
                          ps = s1
                      }
                      val px = cache ?: continue
                      last = sig(px, b[2])
                      val a = Rec.recog(px, b[2], t)
                      if (!Rec.valid(a)) { say("Không đọc được bàn cờ. Thử chọn lại Vùng hoặc Học lại."); continue }
                      val pv = cur
                      if (pv != null && pv.contentEquals(a)) { if (best.isNotEmpty()) showMove(best); continue }
                      val tn = Rec.turnOf(pv, a)
                      if (tn != null) white = tn
                      cmp = ""
                      if (pv != null && best.length >= 4) {
                          val f = Rec.idx(best.substring(0, 2), flip())
                          val d = Rec.idx(best.substring(2, 4), flip())
                          val ok = pv[f] != ' ' && a[f] == ' ' && a[d] != ' ' && a[d].isUpperCase() == pv[f].isUpperCase()
                          cmp = if (ok) "✓ Streamer đi trùng engine" else "✗ Streamer đi khác engine (engine: $best)"
                      }
                      cur = a
                      go(Rec.fen(a, flip(), white))
                  }
              }

              override fun onDestroy() {
                  alive = false
                  try { views.forEach { wm.removeView(it) } } catch (e: Exception) {}
                  eng?.close()
                  vd?.release()
                  proj?.stop()
                  super.onDestroy()
              }
          }
          KTEOF
      - name: Get Stockfish
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          mkdir -p /tmp/sf app/src/main/jniLibs/arm64-v8a
          gh release download --repo official-stockfish/Stockfish --pattern 'stockfish-android-arm64*' --dir /tmp/sf
          cd /tmp/sf
          for f in *.tar.gz; do tar -xzf "$f"; done
          B=$(find /tmp/sf -type f -name 'stockfish*' -size +5M ! -name '*.tar*' | head -1)
          echo "Stockfish binary: $B"
          test -n "$B"
          cd "$GITHUB_WORKSPACE"
          cp "$B" app/src/main/jniLibs/arm64-v8a/libstockfish.so
          chmod +x app/src/main/jniLibs/arm64-v8a/libstockfish.so
      - name: Build APK
        run: gradle assembleDebug --no-daemon --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: ChessScan-APK
          path: app/build/outputs/apk/debug/app-debug.apk
      - name: Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release create "v${{ github.run_number }}" app/build/outputs/apk/debug/app-debug.apk --repo "$GITHUB_REPOSITORY" --title "ChessScan v${{ github.run_number }}" --notes "Tải app-debug.apk rồi cài"
