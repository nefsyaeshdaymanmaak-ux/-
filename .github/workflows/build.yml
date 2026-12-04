name: build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/cache@v4
        with:
          path: ~/.android/debug.keystore
          key: debug-keystore-v1
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: write project files
        run: |
          mkdir -p app/src/main/java/app/pages app/src/main/res/drawable app/src/main/res/mipmap-anydpi-v26
          cat > settings.gradle.kts <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "pages"
          include(":app")
          EOF
          cat > build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          EOF
          cat > gradle.properties <<'EOF'
          android.useAndroidX=true
          org.gradle.jvmargs=-Xmx2g
          EOF
          cat > app/build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }
          android {
              namespace = "app.pages"
              compileSdk = 34
              defaultConfig {
                  applicationId = "app.pages"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 12
                  versionName = "4.8"
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }
          dependencies {
              implementation("androidx.webkit:webkit:1.12.1")
              implementation("androidx.swiperefreshlayout:swiperefreshlayout:1.1.0")
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <application
                  android:label="مدير الحسابات"
                  android:icon="@mipmap/ic_launcher"
                  android:roundIcon="@mipmap/ic_launcher"
                  android:usesCleartextTraffic="true"
                  android:theme="@android:style/Theme.Material.Light.NoActionBar">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:windowSoftInputMode="adjustResize"
                      android:configChanges="orientation|screenSize|keyboardHidden|screenLayout|smallestScreenSize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF
          cat > app/src/main/res/drawable/ic_bg.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#0F2A3D" android:pathData="M0,0h108v108h-108z"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/ic_fg.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#2DD4BF" android:pathData="M30,28h14v8h-14z"/>
              <path android:fillColor="#66FFFFFF" android:pathData="M47,28h14v8h-14z"/>
              <path android:fillColor="#66FFFFFF" android:pathData="M64,28h14v8h-14z"/>
              <path android:fillColor="#FFFFFF" android:pathData="M30,42h48v12h-48z"/>
              <path android:fillColor="#FFFFFF" android:pathData="M48,54h12v28h-12z"/>
          </vector>
          EOF
          cat > app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@drawable/ic_bg"/>
              <foreground android:drawable="@drawable/ic_fg"/>
          </adaptive-icon>
          EOF
          cat > app/src/main/java/app/pages/MainActivity.kt <<'EOF'
          package app.pages

          import android.app.Activity
          import android.app.AlertDialog
          import android.content.Intent
          import android.app.KeyguardManager
          import android.hardware.biometrics.BiometricManager
          import android.hardware.biometrics.BiometricPrompt
          import android.os.Build
          import android.os.CancellationSignal
          import java.io.File
          import java.util.zip.ZipEntry
          import java.util.zip.ZipInputStream
          import java.util.zip.ZipOutputStream
          import android.content.res.ColorStateList
          import android.graphics.Bitmap
          import android.graphics.Color
          import android.net.Uri
          import android.os.Bundle
          import android.text.InputType
          import android.view.Gravity
          import android.view.View
          import android.view.ViewGroup.LayoutParams.MATCH_PARENT
          import android.view.ViewGroup.LayoutParams.WRAP_CONTENT
          import android.view.inputmethod.EditorInfo
          import android.view.inputmethod.InputMethodManager
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebView
          import android.webkit.WebViewClient
          import android.widget.*
          import androidx.swiperefreshlayout.widget.SwipeRefreshLayout
          import androidx.webkit.ProfileStore
          import androidx.webkit.WebViewCompat
          import androidx.webkit.WebViewFeature

          class MainActivity : Activity() {
              class Tab(val id: Int, var name: String, var url: String, var desk: Boolean) {
                  var web: WebView? = null
                  var last = 0L
              }

              private val desktopUa = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
              private val tabs = mutableListOf<Tab>()
              private var cur = -1
              private var nextId = 1
              private var maxAlive = 3
              private var iso = false
              private var loadPct = 100
              private var locked = false
              private var authing = false
              private var lastPause = 0L
              private lateinit var overlay: LinearLayout
              private lateinit var frame: FrameLayout
              private lateinit var cnt: TextView
              private lateinit var addr: EditText
              private lateinit var prog: ProgressBar
              private lateinit var srl: SwipeRefreshLayout

              private fun dp(x: Int) = (x * resources.displayMetrics.density).toInt()

              override fun onCreate(b: Bundle?) {
                  super.onCreate(b)
                  applyStage()
                  try {
                      val lim = getSharedPreferences("p", MODE_PRIVATE).getInt("cacheMb", 300) * 1024L * 1024L
                      val used = cacheDir.walkTopDown().filter { it.isFile }.sumOf { it.length() }
                      if (used > lim) cacheDir.listFiles()?.forEach { it.deleteRecursively() }
                  } catch (e: Exception) { }
                  iso = WebViewFeature.isFeatureSupported(WebViewFeature.MULTI_PROFILE)
                  if (!iso) Toast.makeText(this, "عزل الحسابات غير مدعوم: حدّث Android System WebView", Toast.LENGTH_LONG).show()

                  val root = LinearLayout(this)
                  root.orientation = LinearLayout.VERTICAL
                  root.fitsSystemWindows = true

                  val r1 = LinearLayout(this)
                  addr = EditText(this)
                  addr.hint = "رابط أو كلمة بحث"
                  addr.setSingleLine()
                  addr.inputType = InputType.TYPE_CLASS_TEXT or InputType.TYPE_TEXT_VARIATION_URI
                  addr.imeOptions = EditorInfo.IME_ACTION_GO
                  addr.setOnEditorActionListener { _, _, _ -> go(addr.text.toString()); true }
                  r1.addView(addr, LinearLayout.LayoutParams(0, WRAP_CONTENT, 1f))
                  r1.addView(btn("+") { newTab(addr.text.toString()) }, LinearLayout.LayoutParams(dp(56), WRAP_CONTENT))
                  root.addView(r1)

                  val r2 = LinearLayout(this)
                  val w1 = { LinearLayout.LayoutParams(0, WRAP_CONTENT, 1f) }
                  r2.addView(btn("◀") { tabs.getOrNull(cur)?.web?.let { if (it.canGoBack()) it.goBack() } }, w1())
                  r2.addView(btn("▶") { tabs.getOrNull(cur)?.web?.let { if (it.canGoForward()) it.goForward() } }, w1())
                  r2.addView(btn("⟳") { tabs.getOrNull(cur)?.web?.reload() }, w1())
                  val jump = EditText(this)
                  jump.hint = "رقم"
                  jump.setSingleLine()
                  jump.gravity = Gravity.CENTER
                  jump.inputType = InputType.TYPE_CLASS_NUMBER
                  jump.imeOptions = EditorInfo.IME_ACTION_GO
                  jump.setOnEditorActionListener { v, _, _ ->
                      val n = v.text.toString().toIntOrNull()
                      if (n != null && n >= 1 && n <= tabs.size) select(n - 1)
                      v.text = ""
                      (getSystemService(INPUT_METHOD_SERVICE) as InputMethodManager).hideSoftInputFromWindow(v.windowToken, 0)
                      true
                  }
                  r2.addView(jump, LinearLayout.LayoutParams(0, WRAP_CONTENT, 1.6f))
                  r2.addView(btn("☰") { showList() }, w1())
                  r2.addView(btn("⋮") { showMenu() }, w1())
                  r2.addView(btn("×") { confirmClose() }, w1())
                  root.addView(r2)

                  val r3 = LinearLayout(this)
                  cnt = TextView(this)
                  cnt.gravity = Gravity.CENTER
                  cnt.textSize = 15f
                  cnt.maxLines = 1
                  cnt.ellipsize = android.text.TextUtils.TruncateAt.END
                  r3.addView(blueBtn("السابق") { if (cur > 0) select(cur - 1) }, navLp())
                  r3.addView(cnt, LinearLayout.LayoutParams(0, MATCH_PARENT, 1f))
                  r3.addView(blueBtn("التالي") { if (cur >= 0 && cur < tabs.size - 1) select(cur + 1) }, navLp())
                  root.addView(r3)

                  prog = ProgressBar(this, null, android.R.attr.progressBarStyleHorizontal)
                  prog.max = 100
                  prog.visibility = View.GONE
                  prog.progressTintList = ColorStateList.valueOf(Color.rgb(0, 150, 136))
                  prog.progressBackgroundTintList = ColorStateList.valueOf(Color.rgb(224, 224, 224))
                  root.addView(prog, LinearLayout.LayoutParams(MATCH_PARENT, dp(6)))

                  frame = FrameLayout(this)
                  srl = SwipeRefreshLayout(this)
                  srl.addView(frame)
                  srl.setOnChildScrollUpCallback { _, _ -> tabs.getOrNull(cur)?.web?.canScrollVertically(-1) ?: false }
                  srl.setOnRefreshListener {
                      tabs.getOrNull(cur)?.web?.reload()
                      srl.postDelayed({ srl.isRefreshing = false }, 700)
                  }
                  root.addView(srl, LinearLayout.LayoutParams(MATCH_PARENT, 0, 1f))
                  overlay = LinearLayout(this)
                  overlay.orientation = LinearLayout.VERTICAL
                  overlay.gravity = Gravity.CENTER
                  overlay.setBackgroundColor(Color.rgb(15, 42, 61))
                  overlay.isClickable = true
                  val lt = TextView(this)
                  lt.text = "التطبيق مقفول"
                  lt.textSize = 20f
                  lt.setTextColor(Color.WHITE)
                  lt.gravity = Gravity.CENTER
                  overlay.addView(lt, LinearLayout.LayoutParams(WRAP_CONTENT, WRAP_CONTENT))
                  overlay.addView(btn("فتح") { askAuth() }, LinearLayout.LayoutParams(dp(160), WRAP_CONTENT))
                  val top = FrameLayout(this)
                  top.addView(root, FrameLayout.LayoutParams(MATCH_PARENT, MATCH_PARENT))
                  top.addView(overlay, FrameLayout.LayoutParams(MATCH_PARENT, MATCH_PARENT))
                  setContentView(top)
                  locked = lockEnabled()
                  overlay.visibility = if (locked) View.VISIBLE else View.GONE

                  val p = getSharedPreferences("p", MODE_PRIVATE)
                  nextId = p.getInt("next", 1)
                  maxAlive = p.getInt("alive", 3)
                  p.getString("tabs", "")!!.split("\n").filter { it.isNotBlank() }.forEach {
                      val x = it.split("\t", limit = 4)
                      if (x.size == 4) tabs.add(Tab(x[0].toInt(), x[1], x[3], x[2] == "1"))
                  }
                  if (tabs.isNotEmpty()) select(p.getInt("cur", 0).coerceIn(0, tabs.size - 1))
              }

              private fun blueBtn(t: String, f: () -> Unit): Button {
                  val b = btn(t, f)
                  val bg = android.graphics.drawable.GradientDrawable()
                  bg.setColor(Color.rgb(25, 118, 210))
                  bg.cornerRadius = dp(8).toFloat()
                  b.background = bg
                  b.setTextColor(Color.WHITE)
                  b.setPadding(dp(12), 0, dp(12), 0)
                  return b
              }

              private fun navLp(): LinearLayout.LayoutParams {
                  val lp = LinearLayout.LayoutParams(dp(96), WRAP_CONTENT)
                  lp.setMargins(dp(6), dp(4), dp(6), dp(4))
                  return lp
              }

              private fun btn(t: String, f: () -> Unit): Button {
                  val b = Button(this)
                  b.text = t
                  b.textSize = 16f
                  b.isAllCaps = false
                  b.minWidth = 0
                  b.minimumWidth = 0
                  b.setPadding(0, 0, 0, 0)
                  b.setOnClickListener { f() }
                  return b
              }

              private fun norm(s: String): String {
                  val t = s.trim()
                  if (t.isEmpty()) return "https://www.google.com"
                  if (t.startsWith("http://") || t.startsWith("https://")) return t
                  if (t.contains(" ") || !t.contains(".")) return "https://www.google.com/search?q=" + Uri.encode(t)
                  return "https://$t"
              }

              private fun label(t: Tab) = if (t.name.isNotEmpty()) t.name else (Uri.parse(t.url).host?.removePrefix("www.") ?: "")

              private fun go(s: String) {
                  if (cur < 0) { newTab(s); return }
                  val t = tabs[cur]
                  t.url = norm(s)
                  if (t.web == null) select(cur) else t.web?.loadUrl(t.url)
                  save()
              }

              private fun newTab(s: String) {
                  tabs.add(Tab(nextId++, "", norm(s), false))
                  select(tabs.size - 1)
              }

              private fun copies(n: Int) {
                  if (cur < 0) return
                  val src = tabs[cur]
                  val first = tabs.size
                  repeat(n.coerceIn(1, 400)) { tabs.add(Tab(nextId++, src.name, src.url, src.desk)) }
                  select(first)
              }

              private fun applyMode(w: WebView, t: Tab) {
                  w.settings.userAgentString = if (t.desk) desktopUa else null
                  w.settings.useWideViewPort = t.desk
                  w.settings.loadWithOverviewMode = t.desk
              }

              private fun makeWeb(t: Tab): WebView {
                  val w = WebView(this)
                  if (iso) {
                      try {
                          ProfileStore.getInstance().getOrCreateProfile("t" + t.id)
                          WebViewCompat.setProfile(w, "t" + t.id)
                      } catch (e: Exception) { }
                  }
                  w.settings.javaScriptEnabled = true
                  w.settings.domStorageEnabled = true
                  if (t.desk) applyMode(w, t)
                  w.webViewClient = object : WebViewClient() {
                      override fun onPageStarted(v: WebView?, u: String?, f: Bitmap?) {
                          if (u != null) {
                              t.url = u
                              if (tabs.getOrNull(cur) === t) { addr.setText(u); prog.progress = 5; prog.visibility = View.VISIBLE }
                          }
                      }
                      override fun shouldOverrideUrlLoading(v: WebView?, r: WebResourceRequest?): Boolean {
                          val u = r?.url ?: return false
                          val s = u.scheme ?: return false
                          if (s == "http" || s == "https") return false
                          try { startActivity(Intent(Intent.ACTION_VIEW, u)) } catch (e: Exception) { }
                          return true
                      }
                  }
                  w.webChromeClient = object : WebChromeClient() {
                      override fun onProgressChanged(v: WebView?, p: Int) {
                          if (tabs.getOrNull(cur) === t) {
                              prog.progress = p
                              prog.visibility = if (p < 100) View.VISIBLE else View.GONE
                              loadPct = p
                              drawStrip()
                          }
                      }
                  }
                  w.loadUrl(t.url)
                  return w
              }

              private fun select(i: Int) {
                  cur = i
                  val t = tabs[i]
                  t.last = System.currentTimeMillis()
                  if (t.web == null) {
                      val w = makeWeb(t)
                      t.web = w
                      frame.addView(w, FrameLayout.LayoutParams(MATCH_PARENT, MATCH_PARENT))
                  }
                  tabs.forEach { it.web?.visibility = if (it === t) View.VISIBLE else View.GONE }
                  val nx = preload(i)
                  trim(t, nx)
                  addr.setText(t.url)
                  prog.visibility = View.GONE
                  loadPct = 100
                  drawStrip()
                  save()
              }

              private fun trim(keep: Tab, keep2: Tab? = null) {
                  while (tabs.count { it.web != null } > maxAlive) {
                      val old = tabs.filter { it.web != null && it !== keep && it !== keep2 }.minByOrNull { it.last } ?: return
                      unload(old)
                  }
              }

              private fun flush(t: Tab) {
                  if (iso) try { ProfileStore.getInstance().getOrCreateProfile("t" + t.id).cookieManager.flush() } catch (e: Exception) { }
              }

              private fun unload(t: Tab) {
                  val w = t.web ?: return
                  flush(t)
                  frame.removeView(w)
                  w.destroy()
                  t.web = null
              }

              private fun drawStrip() {
                  val t = tabs.getOrNull(cur)
                  cnt.text = if (t == null) "" else "${cur + 1} / ${tabs.size}   " + label(t) + (if (loadPct < 100) "   ⏳ $loadPct%" else "")
              }

              private fun showList() {
                  if (tabs.isEmpty()) return
                  val items = tabs.mapIndexed { i, t -> "${i + 1}   " + label(t) + (if (t.web != null) "  ●" else "") }
                  AlertDialog.Builder(this).setTitle("كل الصفحات (● = شغالة)")
                      .setItems(items.toTypedArray()) { _, i -> select(i) }.show()
              }

              private fun ask(title: String, def: String, number: Boolean, ok: (String) -> Unit) {
                  val e = EditText(this)
                  e.setText(def)
                  if (number) e.inputType = InputType.TYPE_CLASS_NUMBER
                  AlertDialog.Builder(this).setTitle(title).setView(e)
                      .setPositiveButton("تم") { _, _ -> ok(e.text.toString().trim()) }
                      .setNegativeButton("إلغاء", null).show()
              }

              private fun move(d: Int) {
                  val j = cur + d
                  if (cur < 0 || j < 0 || j >= tabs.size) return
                  val t = tabs.removeAt(cur)
                  tabs.add(j, t)
                  cur = j
                  drawStrip()
                  save()
              }

              private fun showMenu() {
                  val t = tabs.getOrNull(cur) ?: return
                  val cm = getSharedPreferences("p", MODE_PRIVATE).getInt("cacheMb", 300)
                  val pre = getSharedPreferences("p", MODE_PRIVATE).getBoolean("pre", true)
                  val lk = getSharedPreferences("p", MODE_PRIVATE).getBoolean("lock", false)
                  val items = arrayOf(
                      "تغيير الاسم",
                      "نقل لرقم أصغر",
                      "نقل لرقم أكبر",
                      if (t.desk) "إيقاف وضع الكمبيوتر" else "تشغيل وضع الكمبيوتر",
                      "فتح نسخة جديدة من الصفحة",
                      "فتح عدة نسخ...",
                      "عدد الصفحات الشغالة ($maxAlive)...",
                      "إجراءات على كل صفحات هذا الموقع...",
                      "تفريغ الكاش الآن",
                      "حد الكاش التلقائي ($cm ميجا)...",
                      "تحميل الصفحة التالية مسبقاً: " + (if (pre) "شغال" else "متوقف"),
                      "نسخة احتياطية للصفحات والجلسات...",
                      "استعادة نسخة احتياطية...",
                      "قفل التطبيق (بصمة أو رمز الجوال): " + (if (lk) "شغال" else "متوقف")
                  )
                  AlertDialog.Builder(this).setItems(items) { _, i ->
                      when (i) {
                          0 -> ask("اسم الصفحة", t.name, false) {
                              t.name = it.replace("\t", " ").replace("\n", " ")
                              drawStrip(); save()
                          }
                          1 -> move(-1)
                          2 -> move(1)
                          3 -> {
                              t.desk = !t.desk
                              t.web?.let { applyMode(it, t); it.reload() }
                              save()
                          }
                          4 -> copies(1)
                          5 -> ask("كام نسخة؟ (1 إلى 400)", "5", true) { copies(it.toIntOrNull() ?: 1) }
                          6 -> ask("عدد الصفحات الشغالة (1 إلى 10)", maxAlive.toString(), true) {
                              maxAlive = (it.toIntOrNull() ?: 3).coerceIn(1, 10)
                              trim(t); save()
                          }
                          7 -> showBulk()
                          8 -> {
                              tabs.forEach { x -> try { x.web?.clearCache(true) } catch (e: Exception) { } }
                              Toast.makeText(this, "تم تفريغ الكاش", Toast.LENGTH_SHORT).show()
                          }
                          9 -> ask("حد الكاش بالميجا (50 إلى 2000)", cm.toString(), true) {
                              getSharedPreferences("p", MODE_PRIVATE).edit().putInt("cacheMb", (it.toIntOrNull() ?: 300).coerceIn(50, 2000)).apply()
                          }
                          10 -> {
                              getSharedPreferences("p", MODE_PRIVATE).edit().putBoolean("pre", !pre).apply()
                              Toast.makeText(this, if (pre) "تم إيقاف التحميل المسبق" else "تم تشغيل التحميل المسبق", Toast.LENGTH_SHORT).show()
                          }
                          11 -> backup()
                          12 -> restore()
                          13 -> {
                              getSharedPreferences("p", MODE_PRIVATE).edit().putBoolean("lock", !lk).apply()
                              Toast.makeText(this, if (lk) "تم إيقاف القفل" else "تم تشغيل القفل، هيطلب منك عند فتح التطبيق", Toast.LENGTH_LONG).show()
                          }
                          else -> { }
                      }
                  }.show()
              }

              private fun site(u: String): String = (Uri.parse(u).host ?: "").removePrefix("www.").removePrefix("m.")

              private fun showBulk() {
                  val c = tabs.getOrNull(cur) ?: return
                  val k = site(c.url)
                  val group = tabs.filter { site(it.url) == k }
                  val items = arrayOf("تحديث كل الصفحات", "فتح رابط في كل الصفحات...", "رجوع في كل الصفحات", "قفل كل الصفحات (يمسح تسجيل الدخول)")
                  AlertDialog.Builder(this).setTitle("${group.size} صفحة من $k").setItems(items) { _, i ->
                      when (i) {
                          0 -> group.forEach { it.web?.reload() }
                          1 -> ask("الرابط", c.url, false) {
                              val n = norm(it)
                              group.forEach { t -> t.url = n; t.web?.loadUrl(n) }
                              save()
                          }
                          2 -> group.forEach { t -> t.web?.let { w -> if (w.canGoBack()) w.goBack() } }
                          3 -> AlertDialog.Builder(this)
                              .setMessage("قفل ${group.size} صفحة ومسح تسجيل الدخول بتاعها؟")
                              .setPositiveButton("قفل") { _, _ -> closeMany(group) }
                              .setNegativeButton("إلغاء", null).show()
                          else -> { }
                      }
                  }.show()
              }

              private fun closeMany(list: List<Tab>) {
                  list.forEach { t ->
                      t.web?.let { frame.removeView(it); it.destroy(); t.web = null }
                      try { ProfileStore.getInstance().deleteProfile("t" + t.id) } catch (e: Exception) { }
                      tabs.remove(t)
                  }
                  if (tabs.isEmpty()) { cur = -1; cnt.text = ""; addr.setText(""); save() }
                  else select(minOf(cur, tabs.size - 1).coerceAtLeast(0))
              }

              private fun preload(i: Int): Tab? {
                  if (!getSharedPreferences("p", MODE_PRIVATE).getBoolean("pre", true)) return null
                  val n = tabs.getOrNull(i + 1) ?: return null
                  if (n.web == null) {
                      val w = makeWeb(n)
                      w.visibility = View.GONE
                      n.web = w
                      frame.addView(w, FrameLayout.LayoutParams(MATCH_PARENT, MATCH_PARENT))
                  }
                  n.last = System.currentTimeMillis() - 1
                  return n
              }

              private fun roots(): List<File> {
                  val base = filesDir.parentFile ?: return emptyList()
                  return listOf("app_webview", "shared_prefs", "databases").map { File(base, it) }.filter { it.exists() }
              }

              private fun backup() {
                  AlertDialog.Builder(this)
                      .setMessage("ملف النسخة الاحتياطية فيه تسجيلات دخول كل حساباتك. احتفظ بيه في مكان خاص ومتبعتوش لحد.")
                      .setPositiveButton("اختيار مكان الحفظ") { _, _ ->
                          val it = Intent(Intent.ACTION_CREATE_DOCUMENT)
                          it.addCategory(Intent.CATEGORY_OPENABLE)
                          it.type = "application/zip"
                          it.putExtra(Intent.EXTRA_TITLE, "accounts-backup.zip")
                          startActivityForResult(it, 101)
                      }.setNegativeButton("إلغاء", null).show()
              }

              private fun restore() {
                  AlertDialog.Builder(this)
                      .setMessage("الاستعادة هتستبدل كل صفحاتك وجلساتك الحالية بالنسخة الاحتياطية، وبعدها التطبيق هيتقفل وتفتحه تاني. تكمل؟")
                      .setPositiveButton("اختيار الملف") { _, _ ->
                          val it = Intent(Intent.ACTION_OPEN_DOCUMENT)
                          it.addCategory(Intent.CATEGORY_OPENABLE)
                          it.type = "*/*"
                          startActivityForResult(it, 102)
                      }.setNegativeButton("إلغاء", null).show()
              }

              @Suppress("DEPRECATION")
              override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
                  super.onActivityResult(requestCode, resultCode, data)
                  if (requestCode == 103) {
                      authing = false
                      if (resultCode == RESULT_OK) unlock()
                      return
                  }
                  val u = data?.data ?: return
                  if (resultCode != RESULT_OK) return
                  if (requestCode == 101) doBackup(u) else if (requestCode == 102) doStage(u)
              }

              private fun doBackup(u: Uri) {
                  tabs.forEach { if (it.web != null) flush(it) }
                  save()
                  Toast.makeText(this, "جاري عمل النسخة الاحتياطية...", Toast.LENGTH_LONG).show()
                  Thread {
                      var ok = false
                      try {
                          Thread.sleep(800)
                          val base = filesDir.parentFile!!
                          ZipOutputStream(contentResolver.openOutputStream(u)!!.buffered()).use { z ->
                              roots().forEach { r ->
                                  r.walkTopDown().filter { f -> f.isFile }.forEach { f ->
                                      try {
                                          z.putNextEntry(ZipEntry(f.relativeTo(base).path))
                                          f.inputStream().use { ins -> ins.copyTo(z) }
                                          z.closeEntry()
                                      } catch (e: Exception) { }
                                  }
                              }
                          }
                          ok = true
                      } catch (e: Exception) { }
                      runOnUiThread { Toast.makeText(this, if (ok) "تم حفظ النسخة الاحتياطية" else "فشل النسخ الاحتياطي", Toast.LENGTH_LONG).show() }
                  }.start()
              }

              private fun doStage(u: Uri) {
                  Toast.makeText(this, "جاري قراءة النسخة الاحتياطية...", Toast.LENGTH_LONG).show()
                  Thread {
                      var ok = false
                      try {
                          val stage = File(filesDir, "stage")
                          stage.deleteRecursively()
                          ZipInputStream(contentResolver.openInputStream(u)!!.buffered()).use { z ->
                              var ent = z.nextEntry
                              while (ent != null) {
                                  val out = File(stage, ent.name)
                                  if (!out.canonicalPath.startsWith(stage.canonicalPath + File.separator)) throw Exception("bad path")
                                  if (!ent.isDirectory) {
                                      out.parentFile?.mkdirs()
                                      out.outputStream().use { o -> z.copyTo(o) }
                                  }
                                  ent = z.nextEntry
                              }
                          }
                          ok = File(stage, "shared_prefs").exists() || File(stage, "app_webview").exists()
                      } catch (e: Exception) { }
                      runOnUiThread {
                          if (ok) {
                              Toast.makeText(this, "تمام. التطبيق هيتقفل، افتحه تاني", Toast.LENGTH_LONG).show()
                              Thread {
                                  Thread.sleep(1800)
                                  android.os.Process.killProcess(android.os.Process.myPid())
                              }.start()
                          } else {
                              Toast.makeText(this, "الملف مش نسخة احتياطية صالحة", Toast.LENGTH_LONG).show()
                          }
                      }
                  }.start()
              }

              private fun applyStage() {
                  try {
                      val stage = File(filesDir, "stage")
                      if (!stage.exists()) return
                      val base = filesDir.parentFile ?: return
                      for (n in listOf("app_webview", "shared_prefs", "databases")) {
                          val src = File(stage, n)
                          if (src.exists()) {
                              File(base, n).deleteRecursively()
                              src.copyRecursively(File(base, n), true)
                          }
                      }
                      stage.deleteRecursively()
                  } catch (e: Exception) { }
              }

              private fun lockEnabled() = getSharedPreferences("p", MODE_PRIVATE).getBoolean("lock", false)

              private fun unlock() {
                  authing = false
                  locked = false
                  overlay.visibility = View.GONE
                  lastPause = System.currentTimeMillis()
              }

              private fun askKeyguard() {
                  val km = getSystemService(KEYGUARD_SERVICE) as KeyguardManager
                  val i = if (km.isDeviceSecure) km.createConfirmDeviceCredentialIntent("مدير الحسابات", "أكد هويتك") else null
                  if (i == null) {
                      Toast.makeText(this, "فعّل قفل الشاشة في الجوال عشان القفل يشتغل", Toast.LENGTH_LONG).show()
                      unlock()
                  } else {
                      startActivityForResult(i, 103)
                  }
              }

              private fun askAuth() {
                  if (authing) return
                  authing = true
                  if (Build.VERSION.SDK_INT >= 30) {
                      try {
                          val bp = BiometricPrompt.Builder(this)
                              .setTitle("مدير الحسابات")
                              .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_WEAK or BiometricManager.Authenticators.DEVICE_CREDENTIAL)
                              .build()
                          bp.authenticate(CancellationSignal(), mainExecutor, object : BiometricPrompt.AuthenticationCallback() {
                              override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult?) { unlock() }
                              override fun onAuthenticationError(errorCode: Int, errString: CharSequence?) {
                                  authing = false
                                  if (errorCode == 11 || errorCode == 12 || errorCode == 14) {
                                      Toast.makeText(this@MainActivity, "فعّل قفل الشاشة في الجوال عشان القفل يشتغل", Toast.LENGTH_LONG).show()
                                      unlock()
                                  }
                              }
                          })
                      } catch (e: Exception) {
                          askKeyguard()
                      }
                  } else {
                      askKeyguard()
                  }
              }

              override fun onResume() {
                  super.onResume()
                  if (lockEnabled() && !locked && !authing && lastPause > 0 && System.currentTimeMillis() - lastPause > 30000) {
                      locked = true
                      overlay.visibility = View.VISIBLE
                  }
                  if (locked && !authing) askAuth()
              }

              private fun confirmClose() {
                  if (cur < 0) return
                  AlertDialog.Builder(this)
                      .setMessage("قفل الصفحة ${cur + 1} هيمسح تسجيل الدخول بتاعها. متأكد؟")
                      .setPositiveButton("قفل") { _, _ -> closeCur() }
                      .setNegativeButton("إلغاء", null).show()
              }

              private fun closeCur() {
                  if (cur < 0) return
                  val t = tabs.removeAt(cur)
                  t.web?.let { frame.removeView(it); it.destroy(); t.web = null }
                  try { ProfileStore.getInstance().deleteProfile("t" + t.id) } catch (e: Exception) { }
                  if (tabs.isEmpty()) { cur = -1; cnt.text = ""; addr.setText(""); save() }
                  else select(minOf(cur, tabs.size - 1))
              }

              private fun save() {
                  getSharedPreferences("p", MODE_PRIVATE).edit()
                      .putString("tabs", tabs.joinToString("\n") { "${it.id}\t${it.name}\t${if (it.desk) 1 else 0}\t${it.url}" })
                      .putInt("next", nextId).putInt("cur", cur).putInt("alive", maxAlive).apply()
              }

              override fun onPause() {
                  super.onPause()
                  if (!authing && !locked) lastPause = System.currentTimeMillis()
                  save()
                  tabs.forEach { if (it.web != null) flush(it) }
              }

              @Suppress("DEPRECATION")
              override fun onBackPressed() {
                  val w = tabs.getOrNull(cur)?.web
                  if (w != null && w.canGoBack()) w.goBack() else super.onBackPressed()
              }
          }
          EOF
      - name: build app 1
        run: |
          gradle assembleDebug --no-daemon
          cp app/build/outputs/apk/debug/app-debug.apk app1.apk
      - name: build app 2 (separate install)
        run: |
          sed -i 's/applicationId = "app.pages"/applicationId = "app.pages2"/' app/build.gradle.kts
          sed -i 's/مدير الحسابات/مدير الحسابات 2/' app/src/main/AndroidManifest.xml
          sed -i 's/#0F2A3D/#5B2A86/' app/src/main/res/drawable/ic_bg.xml
          gradle assembleDebug --no-daemon
          cp app/build/outputs/apk/debug/app-debug.apk app2.apk
      - uses: actions/upload-artifact@v4
        with:
          name: app-1
          path: app1.apk
      - uses: actions/upload-artifact@v4
        with:
          name: app-2
          path: app2.apk
