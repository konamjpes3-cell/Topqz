name: Build TOPAZER AI APK
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - name: Generate project files
        run: |
          set -e
          mkdir -p .
          cat > settings.gradle <<'TZEOF0'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories { google(); mavenCentral() }
          }
          rootProject.name = "TopazerAI"
          include ':app'
          TZEOF0
          mkdir -p .
          cat > build.gradle <<'TZEOF1'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
          }
          TZEOF1
          mkdir -p .
          cat > gradle.properties <<'TZEOF2'
          org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
          android.useAndroidX=true
          kotlin.code.style=official
          TZEOF2
          mkdir -p app
          cat > app/build.gradle <<'TZEOF3'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }
          android {
              namespace 'ai.topazer'
              compileSdk 34
              defaultConfig {
                  applicationId 'ai.topazer'
                  minSdk 29
                  targetSdk 34
                  versionCode 4
                  versionName '1.3'
                  ndk { abiFilters 'arm64-v8a' }
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = '17' }
              androidResources { noCompress 'onnx' }
          }
          dependencies {
              implementation 'androidx.appcompat:appcompat:1.7.0'
              implementation 'androidx.webkit:webkit:1.11.0'
              implementation 'androidx.activity:activity-ktx:1.9.1'
              implementation 'com.microsoft.onnxruntime:onnxruntime-android:1.19.2'
              implementation 'dev.ffmpegkit-maintained:ffmpeg:6.0.1'
          }
          TZEOF3
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'TZEOF4'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <application
                  android:label="TOPAZER AI"
                  android:icon="@mipmap/ic_launcher"
                  android:roundIcon="@mipmap/ic_launcher_round"
                  android:allowBackup="false"
                  android:largeHeap="true"
                  android:theme="@style/Theme.AppCompat.DayNight.NoActionBar">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:configChanges="orientation|screenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          TZEOF4
          mkdir -p app/src/main/res/values app/src/main/res/drawable app/src/main/res/mipmap-anydpi-v26
          cat > app/src/main/res/values/colors.xml <<'TZEOF9'
          <?xml version="1.0" encoding="utf-8"?>
          <resources>
              <color name="ic_launcher_background">#0B0B0F</color>
          </resources>
          TZEOF9
          cat > app/src/main/res/drawable/ic_launcher_foreground.xml <<'TZEOF10'
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#A855F7" android:pathData="M54,22 L82,38 L82,70 L54,86 L26,70 L26,38 Z" />
              <path android:fillColor="#7C5CF7" android:pathData="M54,22 L82,38 L54,54 L26,38 Z" />
              <path android:fillColor="#FFFFFF" android:pathData="M40,40 L68,40 L68,48 L58,48 L58,72 L50,72 L50,48 L40,48 Z" />
          </vector>
          TZEOF10
          cat > app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml <<'TZEOF11'
          <?xml version="1.0" encoding="utf-8"?>
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@color/ic_launcher_background" />
              <foreground android:drawable="@drawable/ic_launcher_foreground" />
          </adaptive-icon>
          TZEOF11
          cp app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml
          mkdir -p app/src/main/java/ai/topazer
          cat > app/src/main/java/ai/topazer/MainActivity.kt <<'TZEOF5'
          package ai.topazer

          import android.app.ActivityManager
          import android.content.ContentValues
          import android.content.Context
          import android.content.Intent
          import android.net.Uri
          import android.os.Bundle
          import android.provider.MediaStore
          import android.view.WindowManager
          import android.webkit.JavascriptInterface
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebResourceResponse
          import android.webkit.WebView
          import androidx.activity.result.contract.ActivityResultContracts
          import androidx.appcompat.app.AppCompatActivity
          import androidx.webkit.WebViewAssetLoader
          import androidx.webkit.WebViewClientCompat
          import ai.onnxruntime.OrtEnvironment
          import com.arthenica.ffmpegkit.FFmpegKit
          import com.arthenica.ffmpegkit.ReturnCode
          import org.json.JSONArray
          import org.json.JSONObject
          import java.io.File
          import java.net.URL
          import kotlin.concurrent.thread

          class MainActivity : AppCompatActivity() {
              private lateinit var web: WebView
              @Volatile private var cancel = false
              private var videoCb: String? = null
              private var modelCb: Pair<String, String>? = null
              private val models by lazy { File(filesDir, "models").apply { mkdirs() } }
              private val media by lazy { File(cacheDir, "media").apply { mkdirs() } }

              private val videoPicker = registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
                  val cb = videoCb ?: return@registerForActivityResult
                  videoCb = null
                  if (uri == null) return@registerForActivityResult fail(cb, "cancelled")
                  thread {
                      try {
                          val f = File(media, "input.mp4")
                          contentResolver.openInputStream(uri)!!.use { i -> f.outputStream().use { i.copyTo(it) } }
                          val info = try { JSONObject(Engine.probe(f.path)) } catch (e: Throwable) { JSONObject() }
                          info.put("copiedMB", f.length() / 1048576)
                          ok(cb, info)
                      } catch (e: Throwable) { fail(cb, "Video load failed: " + (e.message ?: e.toString())) }
                  }
              }

              private val modelPicker = registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
                  val (cb, name) = modelCb ?: return@registerForActivityResult
                  modelCb = null
                  if (uri == null) return@registerForActivityResult fail(cb, "cancelled")
                  thread {
                      try {
                          contentResolver.openInputStream(uri)!!.use { i -> File(models, name).outputStream().use { i.copyTo(it) } }
                          ok(cb, JSONObject())
                      } catch (e: Throwable) { fail(cb, e.message ?: "error") }
                  }
              }

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
                  // Models exported at build time are bundled in assets; copy them next to the app data.
                  try {
                      assets.list("models")?.forEach { n ->
                          val dst = File(models, n)
                          if (!dst.exists()) assets.open("models/$n").use { i -> dst.outputStream().use { i.copyTo(it) } }
                      }
                  } catch (_: Throwable) { }
                  WebView.setWebContentsDebuggingEnabled(true)
                  val loader = WebViewAssetLoader.Builder()
                      .addPathHandler("/assets/", WebViewAssetLoader.AssetsPathHandler(this))
                      .addPathHandler("/media/", WebViewAssetLoader.InternalStoragePathHandler(this, media))
                      .build()
                  web = WebView(this).apply {
                      settings.javaScriptEnabled = true
                      settings.domStorageEnabled = true
                      settings.mediaPlaybackRequiresUserGesture = false
                      webChromeClient = WebChromeClient()
                      webViewClient = object : WebViewClientCompat() {
                          override fun shouldInterceptRequest(view: WebView, request: WebResourceRequest): WebResourceResponse? =
                              loader.shouldInterceptRequest(request.url)
                      }
                      addJavascriptInterface(Bridge(), "Android")
                      loadUrl("https://appassets.androidplatform.net/assets/index.html")
                  }
                  setContentView(web)
              }

              private fun ok(cb: String, v: JSONObject) { web.post { web.evaluateJavascript("window.__cb('$cb',true,$v)", null) } }
              private fun fail(cb: String, msg: String) { web.post { web.evaluateJavascript("window.__cb('$cb',false,${JSONObject.quote(msg)})", null) } }
              private fun event(name: String, v: JSONObject) { web.post { web.evaluateJavascript("window.__ev('$name',$v)", null) } }

              private fun saveToGallery(f: File, name: String): Uri {
                  val v = ContentValues().apply {
                      put(MediaStore.Video.Media.DISPLAY_NAME, name)
                      put(MediaStore.Video.Media.MIME_TYPE, "video/webm")
                      put(MediaStore.Video.Media.RELATIVE_PATH, "Movies/TOPAZER")
                      put(MediaStore.Video.Media.IS_PENDING, 1)
                  }
                  val uri = contentResolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, v)!!
                  contentResolver.openOutputStream(uri)!!.use { o -> f.inputStream().use { it.copyTo(o) } }
                  v.clear(); v.put(MediaStore.Video.Media.IS_PENDING, 0)
                  contentResolver.update(uri, v, null, null)
                  return uri
              }

              inner class Bridge {
                  @JavascriptInterface
                  fun call(method: String, args: String, cb: String) {
                      try {
                          val a = JSONObject(args)
                          when (method) {
                              "capabilities" -> {
                                  val mi = ActivityManager.MemoryInfo()
                                  (getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager).getMemoryInfo(mi)
                                  val installed = models.list()?.filter { it.endsWith(".onnx") } ?: emptyList()
                                  ok(cb, JSONObject().put("cores", Runtime.getRuntime().availableProcessors())
                                      .put("ramMB", mi.totalMem / 1048576).put("lowMemory", mi.totalMem < 5_500_000_000L)
                                      .put("installed", JSONArray(installed)))
                              }
                              "pickVideo" -> { videoCb = cb; runOnUiThread { videoPicker.launch(arrayOf("video/*")) } }
                              "importModel" -> { modelCb = cb to a.getString("name"); runOnUiThread { modelPicker.launch(arrayOf("*/*")) } }
                              "downloadModel" -> thread {
                                  try {
                                      val name = a.getString("name"); val tmp = File(models, "$name.part")
                                      val c = URL(a.getString("url")).openConnection().apply { connectTimeout = 15000; readTimeout = 30000 }
                                      val total = c.contentLengthLong
                                      c.getInputStream().use { i -> tmp.outputStream().use { o ->
                                          val buf = ByteArray(65536); var done = 0L; var n: Int
                                          while (i.read(buf).also { n = it } > 0) {
                                              o.write(buf, 0, n); done += n
                                              event("modelProgress", JSONObject().put("p", if (total > 0) done.toDouble() / total else 0.0))
                                          }
                                      } }
                                      tmp.renameTo(File(models, name)); ok(cb, JSONObject())
                                  } catch (e: Throwable) { fail(cb, e.message ?: "download failed") }
                              }
                              "diag" -> thread {
                                  val r = JSONObject()
                                  try {
                                      val sx = FFmpegKit.execute("-hide_banner -encoders")
                                      val log = sx.allLogsAsString ?: ""
                                      r.put("ffmpegOk", ReturnCode.isSuccess(sx.returnCode))
                                      r.put("vp9", log.contains("libvpx-vp9")); r.put("opus", log.contains("libopus"))
                                  } catch (e: Throwable) { r.put("ffmpegError", e.toString()) }
                                  try { OrtEnvironment.getEnvironment(); r.put("onnxOk", true) } catch (e: Throwable) { r.put("onnxError", e.toString()) }
                                  r.put("models", JSONArray((models.list() ?: emptyArray()).map { it + " " + File(models, it).length() / 1048576 + "MB" }))
                                  val inp = File(media, "input.mp4")
                                  r.put("inputMB", if (inp.exists()) inp.length() / 1048576 else -1)
                                  r.put("freeMB", cacheDir.usableSpace / 1048576)
                                  try { r.put("probe", JSONObject(Engine.probe(inp.path))) } catch (e: Throwable) { r.put("probeError", e.toString()) }
                                  ok(cb, r)
                              }
                              "enhance" -> enhance(a, cb)
                              "cancel" -> { cancel = true; FFmpegKit.cancel(); ok(cb, JSONObject()) }
                              "openFile" -> {
                                  val i = Intent(Intent.ACTION_VIEW).setDataAndType(Uri.parse(a.getString("uri")), "video/webm")
                                      .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
                                  runOnUiThread { try { startActivity(i) } catch (_: Throwable) { } }
                                  ok(cb, JSONObject())
                              }
                              else -> fail(cb, "unknown method")
                          }
                      } catch (e: Throwable) { fail(cb, e.message ?: "error") }
                  }
              }

              private fun enhance(a: JSONObject, cb: String) {
                  val mf = File(models, a.getString("modelFile"))
                  if (!mf.exists()) return fail(cb, "Model not installed: ${mf.name}")
                  val fs = a.optInt("faceStrength", 0)
                  val ff = if (fs > 0) File(models, "iris.onnx") else null
                  if (ff != null && !ff.exists()) return fail(cb, "IRIS weights missing: iris.onnx (add them in the IRIS AI card)")
                  val o = Opts(
                      scale = a.optInt("scale", 2), tile = a.optInt("tile", 128), denoise = a.optInt("denoise", 0),
                      revertCompression = a.optInt("revertCompression", 0), sharpen = a.optInt("sharpen", 0),
                      detailStrength = a.optInt("detailStrength", 100), temporal = a.optInt("temporal", 0),
                      previewSec = a.optInt("previewSec", 0), crf = a.optInt("crf", 18), nnapi = a.optBoolean("nnapi", false),
                      faceStrength = fs, dehalo = a.optInt("dehalo", 0), deblur = a.optInt("deblur", 0),
                      addNoise = a.optInt("addNoise", 0), recoverOriginal = a.optInt("recoverOriginal", 0))
                  cancel = false
                  thread {
                      var face: FaceModel? = null
                      try {
                          val work = File(cacheDir, "work").apply { mkdirs() }
                          val out = File(media, "result.webm").apply { delete() }
                          val t0 = System.currentTimeMillis()
                          if (ff != null) face = FaceModel(ff, o.nnapi)
                          SrModel(mf, a.optInt("nativeScale", 4), o.nnapi).use { m ->
                              val done = Engine.enhance(File(media, "input.mp4").path, out.path, work, m, face, o, { cancel }) { p, s ->
                                  val el = (System.currentTimeMillis() - t0) / 1000.0
                                  event("progress", JSONObject().put("p", p).put("stage", s).put("eta", if (p > 0.01) el / p - el else -1.0))
                              }
                              if (!done) fail(cb, if (cancel) "cancelled" else "Processing failed: " + Engine.lastLog)
                              else {
                                  val name = "topazer_${System.currentTimeMillis()}.webm"
                                  ok(cb, JSONObject().put("uri", saveToGallery(out, name).toString()).put("name", name))
                              }
                          }
                      } catch (e: Throwable) { fail(cb, e.message ?: e.toString()) }
                      finally { try { face?.close() } catch (_: Throwable) { } }
                  }
              }
          }
          TZEOF5
          mkdir -p app/src/main/java/ai/topazer
          cat > app/src/main/java/ai/topazer/Engine.kt <<'TZEOF6'
          package ai.topazer

          import ai.onnxruntime.OnnxTensor
          import ai.onnxruntime.OrtEnvironment
          import ai.onnxruntime.OrtSession
          import android.graphics.Bitmap
          import android.graphics.BitmapFactory
          import android.graphics.PointF
          import android.media.FaceDetector
          import com.arthenica.ffmpegkit.FFmpegKit
          import com.arthenica.ffmpegkit.FFprobeKit
          import com.arthenica.ffmpegkit.ReturnCode
          import java.io.File
          import java.io.FileOutputStream
          import java.nio.FloatBuffer
          import java.util.Locale
          import kotlin.math.abs
          import kotlin.math.sqrt

          /** Every field drives a real stage. Sliders are 0..100 except deblur (-100..100). */
          data class Opts(
              val scale: Int = 2,          // 1, 2, 3, 4 (final output multiplier)
              val tile: Int = 128,         // lower = less RAM (Low Memory Mode = 64)
              val denoise: Int = 20,       // pre: hqdn3d
              val revertCompression: Int = 30, // pre: deblock
              val sharpen: Int = 20,       // encode: unsharp 5x5
              val detailStrength: Int = 100,   // blend: 0 = bilinear base, 100 = pure neural output
              val temporal: Int = 40,      // static-region temporal blending
              val previewSec: Int = 0,     // 0 = whole video
              val crf: Int = 18,
              val nnapi: Boolean = false,
              val faceStrength: Int = 0,   // IRIS AI face restoration blend, 0 = off
              val dehalo: Int = 0,         // limits overshoot around edges vs. the bilinear base
              val deblur: Int = 0,         // -100 soften .. +100 sharpen (wide radius)
              val addNoise: Int = 0,       // temporal film grain at encode
              val recoverOriginal: Int = 0 // mixes original-source texture back into the neural result
          )

          /** Tiled super-resolution with an ONNX model that has dynamic H/W axes (NCHW, RGB, 0..1). */
          class SrModel(file: File, val nativeScale: Int, nnapi: Boolean) : AutoCloseable {
              private val env = OrtEnvironment.getEnvironment()
              private val session: OrtSession
              private val input: String

              init {
                  val o = OrtSession.SessionOptions()
                  o.setIntraOpNumThreads(Runtime.getRuntime().availableProcessors().coerceIn(2, 6))
                  if (nnapi) try { o.addNnapi() } catch (_: Throwable) { /* fall back to CPU */ }
                  session = env.createSession(file.absolutePath, o)
                  input = session.inputNames.first()
              }

              fun run(src: Bitmap, tile: Int, pad: Int = 12, onTile: () -> Unit = {}): IntArray {
                  val w = src.width; val h = src.height; val s = nativeScale
                  val out = IntArray(w * s * h * s)
                  var ty = 0
                  while (ty < h) {
                      val th = minOf(tile, h - ty); var tx = 0
                      while (tx < w) {
                          val tw = minOf(tile, w - tx)
                          val x0 = maxOf(0, tx - pad); val y0 = maxOf(0, ty - pad)
                          val x1 = minOf(w, tx + tw + pad); val y1 = minOf(h, ty + th + pad)
                          val cw = x1 - x0; val ch = y1 - y0
                          val px = IntArray(cw * ch); src.getPixels(px, 0, cw, x0, y0, cw, ch)
                          val f = FloatArray(3 * cw * ch); val pl = cw * ch
                          for (i in px.indices) {
                              val p = px[i]
                              f[i] = (p shr 16 and 255) / 255f; f[pl + i] = (p shr 8 and 255) / 255f; f[2 * pl + i] = (p and 255) / 255f
                          }
                          OnnxTensor.createTensor(env, FloatBuffer.wrap(f), longArrayOf(1, 3, ch.toLong(), cw.toLong())).use { t ->
                              session.run(mapOf(input to t)).use { r ->
                                  val o = (r[0] as OnnxTensor).floatBuffer
                                  val ow = cw * s; val oplane = ow * ch * s
                                  val ox = (tx - x0) * s; val oy = (ty - y0) * s
                                  for (yy in 0 until th * s) for (xx in 0 until tw * s) {
                                      val i = (oy + yy) * ow + ox + xx
                                      val rr = (o.get(i).coerceIn(0f, 1f) * 255 + .5f).toInt()
                                      val gg = (o.get(oplane + i).coerceIn(0f, 1f) * 255 + .5f).toInt()
                                      val bb = (o.get(2 * oplane + i).coerceIn(0f, 1f) * 255 + .5f).toInt()
                                      out[(ty * s + yy) * (w * s) + tx * s + xx] = (255 shl 24) or (rr shl 16) or (gg shl 8) or bb
                                  }
                              }
                          }
                          onTile(); tx += tw
                      }
                      ty += th
                  }
                  return out
              }

              override fun close() = session.close()
          }

          /** IRIS AI: GFPGAN-style face restoration. Fixed 512x512 RGB input/output, values in -1..1. */
          class FaceModel(file: File, nnapi: Boolean) : AutoCloseable {
              private val env = OrtEnvironment.getEnvironment()
              private val session: OrtSession
              private val input: String

              init {
                  val o = OrtSession.SessionOptions()
                  o.setIntraOpNumThreads(Runtime.getRuntime().availableProcessors().coerceIn(2, 6))
                  if (nnapi) try { o.addNnapi() } catch (_: Throwable) { }
                  session = env.createSession(file.absolutePath, o)
                  input = session.inputNames.first()
              }

              /** [face] must be 512x512. Returns the restored 512x512 face. */
              fun restore(face: Bitmap): Bitmap {
                  val n = 512; val pl = n * n
                  val px = IntArray(pl); face.getPixels(px, 0, n, 0, 0, n, n)
                  val f = FloatArray(3 * pl)
                  for (i in px.indices) {
                      val p = px[i]
                      f[i] = ((p shr 16 and 255) / 255f - .5f) / .5f
                      f[pl + i] = ((p shr 8 and 255) / 255f - .5f) / .5f
                      f[2 * pl + i] = ((p and 255) / 255f - .5f) / .5f
                  }
                  val out = IntArray(pl)
                  OnnxTensor.createTensor(env, FloatBuffer.wrap(f), longArrayOf(1, 3, n.toLong(), n.toLong())).use { t ->
                      session.run(mapOf(input to t)).use { r ->
                          val o = (r[0] as OnnxTensor).floatBuffer
                          for (i in 0 until pl) {
                              val rr = ((o.get(i) * .5f + .5f).coerceIn(0f, 1f) * 255 + .5f).toInt()
                              val gg = ((o.get(pl + i) * .5f + .5f).coerceIn(0f, 1f) * 255 + .5f).toInt()
                              val bb = ((o.get(2 * pl + i) * .5f + .5f).coerceIn(0f, 1f) * 255 + .5f).toInt()
                              out[i] = (255 shl 24) or (rr shl 16) or (gg shl 8) or bb
                          }
                      }
                  }
                  return Bitmap.createBitmap(out, n, n, Bitmap.Config.ARGB_8888)
              }

              override fun close() = session.close()
          }

          object Engine {
              @Volatile var lastLog: String = ""
              private fun fmt(f: String, vararg a: Any) = String.format(Locale.US, f, *a)  // never localized digits
              private fun sh(cmd: String): Boolean {
                  val s = FFmpegKit.execute(cmd)
                  val ok = ReturnCode.isSuccess(s.returnCode)
                  if (!ok) lastLog = (s.allLogsAsString ?: "").takeLast(500)
                  return ok
              }

              fun probe(path: String): Map<String, Any> {
                  val info = FFprobeKit.getMediaInformation(path).mediaInformation ?: return emptyMap()
                  val v = info.streams.firstOrNull { it.type == "video" }
                  return mapOf(
                      "width" to (v?.width ?: 0L), "height" to (v?.height ?: 0L),
                      "fps" to (v?.averageFrameRate ?: "30/1"), "bitrate" to (info.bitrate ?: "0"),
                      "duration" to (info.duration ?: "0"), "size" to (info.size ?: "0")
                  )
              }

              private fun fps(s: String): Double {
                  val p = s.split("/"); return if (p.size == 2 && p[1].toDouble() != 0.0) p[0].toDouble() / p[1].toDouble() else s.toDoubleOrNull() ?: 30.0
              }

              /** Dehalo: clamp each channel to the local min/max of the bilinear base, plus an allowed overshoot margin. */
              private fun dehalo(sr: IntArray, w: Int, h: Int, base: IntArray, amt: Float) {
                  val m = ((1f - amt) * 48f + 6f).toInt()
                  for (y in 0 until h) for (x in 0 until w) {
                      var loR = 255; var hiR = 0; var loG = 255; var hiG = 0; var loB = 255; var hiB = 0
                      for (dy in -1..1) {
                          val yy = (y + dy).coerceIn(0, h - 1)
                          for (dx in -1..1) {
                              val xx = (x + dx).coerceIn(0, w - 1)
                              val p = base[yy * w + xx]
                              val r = p shr 16 and 255; val g = p shr 8 and 255; val b = p and 255
                              if (r < loR) loR = r
                              if (r > hiR) hiR = r
                              if (g < loG) loG = g
                              if (g > hiG) hiG = g
                              if (b < loB) loB = b
                              if (b > hiB) hiB = b
                          }
                      }
                      val i = y * w + x; val p = sr[i]
                      val r = (p shr 16 and 255).coerceIn(loR - m, hiR + m).coerceIn(0, 255)
                      val g = (p shr 8 and 255).coerceIn(loG - m, hiG + m).coerceIn(0, 255)
                      val b = (p and 255).coerceIn(loB - m, hiB + m).coerceIn(0, 255)
                      sr[i] = (255 shl 24) or (r shl 16) or (g shl 8) or b
                  }
              }

              /** Blend neural output with a bilinear base (detail strength), limit halos, and blend static regions with the previous frame. */
              private fun post(sr: IntArray, srW: Int, srH: Int, src: Bitmap, k: Float, dh: Float, prev: IntArray?, prevLuma: IntArray?, tAmt: Float, curLuma: IntArray): IntArray {
                  val b: IntArray? = if (k < 0.999f || dh > 0f) {
                      val base = Bitmap.createScaledBitmap(src, srW, srH, true)
                      val arr = IntArray(srW * srH); base.getPixels(arr, 0, srW, 0, 0, srW, srH); base.recycle(); arr
                  } else null
                  if (b != null && k < 0.999f) { for (i in sr.indices) sr[i] = mix(b[i], sr[i], k) }
                  if (b != null && dh > 0f) dehalo(sr, srW, srH, b, dh)
                  if (prev != null && prevLuma != null && tAmt > 0f) {
                      val sw = src.width; val s = srW / sw
                      for (y in 0 until srH) for (x in 0 until srW) {
                          val li = (y / s) * sw + (x / s)
                          if (abs(curLuma[li] - prevLuma[li]) < 6) { val i = y * srW + x; sr[i] = mix(sr[i], prev[i], tAmt) }
                      }
                  }
                  return sr
              }

              private fun mix(a: Int, b: Int, k: Float): Int {
                  fun c(sh: Int) = (((a shr sh) and 255) * (1 - k) + ((b shr sh) and 255) * k).toInt().coerceIn(0, 255)
                  return (255 shl 24) or (c(16) shl 16) or (c(8) shl 8) or c(0)
              }

              /** IRIS AI stage: detect faces (upright, frontal), restore each crop at 512x512, feather-blend back. */
              private fun faceEnhance(img: Bitmap, model: FaceModel, strength: Float): Bitmap {
                  val maxFaces = 4
                  val sc = minOf(1f, 640f / img.width)
                  var dw = (img.width * sc).toInt(); if (dw % 2 == 1) dw -= 1
                  val dh = (img.height * sc).toInt()
                  if (dw < 32 || dh < 32) return img
                  val small = Bitmap.createScaledBitmap(img, dw, dh, true)
                  val b565 = small.copy(Bitmap.Config.RGB_565, false)
                  if (small !== img) small.recycle()
                  val faces = arrayOfNulls<FaceDetector.Face>(maxFaces)
                  val n = FaceDetector(dw, dh, maxFaces).findFaces(b565, faces)
                  b565.recycle()
                  if (n == 0) return img
                  val dst = if (img.isMutable) img else img.copy(Bitmap.Config.ARGB_8888, true)
                  for (i in 0 until n) {
                      val fc = faces[i] ?: continue
                      if (fc.confidence() < 0.4f) continue
                      val mid = PointF(); fc.getMidPoint(mid)
                      val ed = fc.eyesDistance() / sc
                      val cx = mid.x / sc; val cy = mid.y / sc + ed * 0.5f
                      val half = ed * 1.9f
                      val x0 = (cx - half).toInt().coerceIn(0, dst.width - 1)
                      val y0 = (cy - half).toInt().coerceIn(0, dst.height - 1)
                      val cw = minOf((half * 2).toInt(), dst.width - x0)
                      val ch = minOf((half * 2).toInt(), dst.height - y0)
                      if (cw < 48 || ch < 48) continue
                      val crop = Bitmap.createBitmap(dst, x0, y0, cw, ch)
                      val in512 = Bitmap.createScaledBitmap(crop, 512, 512, true)
                      val r512 = model.restore(in512)
                      val back = Bitmap.createScaledBitmap(r512, cw, ch, true)
                      val a = IntArray(cw * ch); val b = IntArray(cw * ch)
                      crop.getPixels(a, 0, cw, 0, 0, cw, ch); back.getPixels(b, 0, cw, 0, 0, cw, ch)
                      for (y in 0 until ch) for (x in 0 until cw) {
                          val dx = (x + .5f) / cw - .5f; val dy = (y + .5f) / ch - .5f
                          val edge = .5f - maxOf(abs(dx), abs(dy))
                          val w = (edge / 0.18f).coerceIn(0f, 1f) * strength
                          val idx = y * cw + x
                          a[idx] = mix(a[idx], b[idx], w)
                      }
                      dst.setPixels(a, 0, cw, x0, y0, cw, ch)
                      crop.recycle(); in512.recycle(); r512.recycle(); back.recycle()
                  }
                  return dst
              }

              fun enhance(src: String, dst: String, work: File, model: SrModel, face: FaceModel?, o: Opts, cancelled: () -> Boolean, progress: (Double, String) -> Unit): Boolean {
                  val fr = File(work, "fr").apply { deleteRecursively(); mkdirs() }
                  val outDir = File(work, "out").apply { deleteRecursively(); mkdirs() }
                  val pr = probe(src)
                  val rate = fps(pr["fps"] as? String ?: "30/1")
                  val iw = (pr["width"] as? Long) ?: 0L; val ih = (pr["height"] as? Long) ?: 0L
                  val cap = 20_000_000.0 / (model.nativeScale * model.nativeScale)   // keep RAM bounded: auto-downscale huge inputs
                  val pre = buildList {
                      if (o.revertCompression > 0) { val a = minOf(1.0, .098 * (1 + o.revertCompression / 25.0)); add(fmt("deblock=filter=weak:block=8:alpha=%.3f:beta=%.3f", a, a / 2)) }
                      if (o.denoise > 0) { val d = o.denoise / 100.0 * 8; add(fmt("hqdn3d=%.1f:%.1f:%.1f:%.1f", d, d * .75, d * 1.5, d * 1.1)) }
                      if (iw * ih > cap) { val k = sqrt(cap / (iw * ih)); add(fmt("scale=trunc(iw*%.4f/2)*2:trunc(ih*%.4f/2)*2", k, k)) }
                  }.ifEmpty { listOf("null") }.joinToString(",")
                  progress(0.0, "Decoding frames")
                  val t = if (o.previewSec > 0) "-t ${o.previewSec}" else ""
                  if (!sh("-y -i \"$src\" $t -vf \"$pre\" -q:v 2 \"${fr.path}/%08d.jpg\"")) return false
                  val frames = fr.listFiles()!!.sortedBy { it.name }
                  if (frames.isEmpty()) { lastLog = "No frames decoded"; return false }
                  var prev: IntArray? = null; var prevLuma: IntArray? = null
                  val outW = { w: Int -> w * o.scale }
                  // Recover Original Details: keep part of the bilinear (original-source) texture in the blend.
                  val kEff = (o.detailStrength / 100f) * (1f - o.recoverOriginal / 100f * 0.5f)
                  frames.forEachIndexed { n, f ->
                      if (cancelled()) { FFmpegKit.cancel(); return false }
                      val bmp = BitmapFactory.decodeFile(f.path)
                      val sr = model.run(bmp, o.tile)
                      val mw = bmp.width * model.nativeScale; val mh = bmp.height * model.nativeScale
                      val luma = IntArray(bmp.width * bmp.height).also { l ->
                          val p = IntArray(l.size); bmp.getPixels(p, 0, bmp.width, 0, 0, bmp.width, bmp.height)
                          for (i in p.indices) l[i] = ((p[i] shr 16 and 255) * 77 + (p[i] shr 8 and 255) * 150 + (p[i] and 255) * 29) shr 8
                      }
                      val fin = post(sr, mw, mh, bmp, kEff, o.dehalo / 100f, prev, prevLuma, o.temporal / 100f * .6f, luma)
                      prev = fin; prevLuma = luma
                      var res = Bitmap.createBitmap(fin, mw, mh, Bitmap.Config.ARGB_8888)
                      if (outW(bmp.width) != mw) res = Bitmap.createScaledBitmap(res, outW(bmp.width), outW(bmp.height), true)
                      if (face != null && o.faceStrength > 0) {
                          progress((n + 0.5) / frames.size, "Frame ${n + 1}/${frames.size} · faces")
                          res = faceEnhance(res, face, o.faceStrength / 100f)
                      }
                      FileOutputStream(File(outDir, f.name)).use { res.compress(Bitmap.CompressFormat.JPEG, 96, it) }
                      res.recycle(); bmp.recycle(); f.delete()
                      progress((n + 1.0) / frames.size, "Frame ${n + 1}/${frames.size}")
                  }
                  progress(1.0, "Encoding")
                  val tail = buildList {
                      if (o.sharpen > 0) add(fmt("unsharp=5:5:%.2f:5:5:0", o.sharpen / 100.0 * 1.5))
                      if (o.deblur != 0) add(fmt("unsharp=9:9:%.2f:9:9:0", o.deblur / 100.0 * 0.35))
                      if (o.addNoise > 0) add(fmt("noise=alls=%d:allf=t", (o.addNoise * 0.6).toInt()))
                  }
                  val vf = if (tail.isEmpty()) "" else "-vf \"" + tail.joinToString(",") + "\""
                  // Free FFmpeg build has no H.264 encoder -> VP9 + Opus in WebM
                  val done = sh("-y -framerate $rate -i \"${outDir.path}/%08d.jpg\" -i \"$src\" $t -map 0:v -map 1:a? $vf -c:v libvpx-vp9 -crf ${o.crf + 12} -b:v 0 -deadline realtime -cpu-used 8 -row-mt 1 -pix_fmt yuv420p -c:a libopus -b:a 128k -shortest \"$dst\"")
                  outDir.deleteRecursively(); fr.deleteRecursively()
                  return done
              }
          }
          TZEOF6
          mkdir -p app/src/main/assets
          cat > app/src/main/assets/index.html <<'TZEOF7'
          <!DOCTYPE html>
          <html lang="en"><head><meta charset="utf-8">
          <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
          <title>TOPAZER AI</title>
          <style>
          :root{--bg:#0b0b0f;--pn:#15151c;--pn2:#1c1c26;--bd:#2a2a36;--tx:#f0f0f5;--mu:#8b8b9a;--ac:#a855f7;--ac2:#6d5ef7;--ok:#34d399}
          *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
          body{margin:0;background:var(--bg);color:var(--tx);font:14px system-ui,sans-serif;padding:0 14px 150px}
          header{display:flex;align-items:center;justify-content:space-between;padding:16px 0 4px}
          .logo{font-size:19px;font-weight:800;letter-spacing:.14em}.logo b{color:var(--ac);margin-left:6px}
          .ver{font-size:11px;color:var(--mu);border:1px solid var(--bd);border-radius:20px;padding:3px 9px}
          .mu{color:var(--mu);font-size:12px;line-height:1.5}
          .card{background:var(--pn);border:1px solid var(--bd);border-radius:16px;padding:14px;margin:12px 0}
          h3{margin:0 0 10px;font-size:11px;color:var(--mu);letter-spacing:.12em;text-transform:uppercase;font-weight:700}
          h4{margin:14px 0 4px;font-size:12px;color:var(--ac);letter-spacing:.06em}
          button,select,input[type=text]{background:var(--pn2);color:var(--tx);border:1px solid var(--bd);border-radius:12px;padding:12px;font-size:14px;width:100%}
          button.p{background:linear-gradient(135deg,var(--ac),var(--ac2));border:0;font-weight:700;letter-spacing:.04em}
          button:disabled{opacity:.45}
          .chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
          .chip{background:var(--pn2);border:1px solid var(--bd);border-radius:20px;padding:4px 10px;font-size:11px;color:var(--tx)}
          .chip.pre{cursor:pointer;font-size:12px;padding:7px 13px}.chip.pre.on{background:#a855f722;border-color:var(--ac);color:#e9d5ff}
          .models{display:grid;grid-template-columns:1fr 1fr;gap:8px}
          .m{border:1px solid var(--bd);border-radius:12px;padding:10px;cursor:pointer;background:var(--pn2)}
          .m.on{border-color:var(--ac);background:#a855f71f}.m.off{opacity:.38}
          .m b{display:block;font-size:13px}.m span{font-size:11px;color:var(--mu)}
          .s{margin:12px 0 4px}.s .t{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px}
          .s .t span{font-size:13px}.s .t output{font-size:12px;color:#e9d5ff;background:#a855f722;border-radius:8px;padding:2px 8px;min-width:38px;text-align:center}
          input[type=range]{width:100%;accent-color:var(--ac);height:28px;margin:0}
          .seg{display:flex;background:var(--pn2);border:1px solid var(--bd);border-radius:12px;padding:3px;gap:3px}
          .seg div{flex:1;text-align:center;padding:9px 4px;border-radius:9px;font-size:13px;color:var(--mu);cursor:pointer}
          .seg div.on{background:var(--ac);color:#fff;font-weight:600}
          .lab{font-size:12px;color:var(--mu);margin:12px 0 6px}
          .row{display:flex;gap:8px;align-items:center}.row>*{flex:1}
          .sw{display:flex;justify-content:space-between;align-items:center;padding:8px 0;font-size:13px}
          .sw input{width:22px;height:22px;accent-color:var(--ac)}
          video{width:100%;max-height:260px;background:#000;border-radius:12px;margin-top:10px;display:block}
          details summary{cursor:pointer;color:var(--mu);font-size:12px;padding:6px 0}
          details button,details input{margin-top:8px}
          #err{display:none;background:#3b1219;border:1px solid #7f1d1d;color:#fecaca;border-radius:12px;padding:10px;margin:10px 0;font-size:12px;white-space:pre-wrap;word-break:break-word}
          #dock{position:fixed;left:0;right:0;bottom:0;background:#0b0b0fee;backdrop-filter:blur(10px);border-top:1px solid var(--bd);padding:10px 14px calc(10px + env(safe-area-inset-bottom,0px))}
          #bar{height:6px;background:var(--bd);border-radius:4px;overflow:hidden;margin-bottom:6px}#bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--ac),var(--ac2))}
          .ok{color:var(--ok)}
          </style></head><body>
          <header><div class="logo">TOPAZER<b>AI</b></div><div class="ver">v1.3 · Neural Enhancement Engine</div></header>
          <div class="mu" id="cap">Detecting device…</div>
          <div id="err"></div>

          <section class="card"><h3>Input</h3>
           <button id="pick">Select video</button>
           <div class="chips" id="chips"></div>
           <div id="pvbox" hidden>
            <video id="vid" controls playsinline></video>
            <div class="seg" id="ba" style="margin-top:10px" hidden><div data-v="before" class="on">Before</div><div data-v="after">After</div></div>
            <div class="mu" id="pverr" style="margin-top:6px"></div>
           </div>
          </section>

          <section class="card"><h3>Model</h3><div class="models" id="models"></div>
           <div class="mu" id="mst" style="margin-top:10px"></div>
           <details><summary>Model weights</summary>
            <button id="imp">Import .onnx from phone storage</button>
            <input id="murl" type="text" placeholder="…or paste a direct .onnx URL">
            <button id="dl">Download from URL</button></details>
          </section>

          <section class="card"><h3>Preset</h3>
           <div class="chips" id="presets" style="margin-top:0"></div>
           <div class="mu" style="margin-top:8px">Main Iris holds the settings from your Topaz preset (iris-2). Values are mapped to this engine's own stages, so results will differ from Topaz.</div>
          </section>

          <section class="card"><h3>Enhancement</h3><div id="sl"></div></section>

          <section class="card"><h3>IRIS AI · Faces</h3>
           <div class="mu">Restores faces with a GFPGAN ONNX model. Finds upright, front-facing faces only. Heavy: test on a few seconds first.</div>
           <div id="slf"></div>
           <div class="mu" id="ist"></div>
           <details><summary>IRIS weights (iris.onnx)</summary>
            <button id="iimp">Import iris.onnx from phone storage</button>
            <input id="iurl" type="text" value="https://github.com/facefusion/facefusion-assets/releases/download/models/gfpgan_1.4.onnx">
            <button id="idl">Download (about 340 MB, use Wi-Fi)</button></details>
          </section>

          <section class="card"><h3>Output</h3>
           <div class="lab">Upscale</div><div class="seg" id="sc"></div>
           <div class="lab">Range</div><div class="seg" id="rg"></div>
           <div class="s"><div class="t"><span>Quality (CRF)</span><output id="crf_v">18</output></div><input id="crf" type="range" min="14" max="28" value="18"></div>
           <div class="mu">Lower = better quality, bigger file. Output is WebM (VP9). Very large inputs are auto-reduced to fit memory.</div>
          </section>

          <section class="card"><h3>Performance</h3>
           <div class="sw"><span>Low Memory Mode</span><input id="lowmem" type="checkbox"></div>
           <div class="sw"><span>NNAPI (GPU/NPU)</span><input id="nnapi" type="checkbox"></div>
          </section>

          <section class="card"><h3>Diagnostics</h3><button id="dg">Run diagnostics</button><pre id="dgo" class="mu" style="white-space:pre-wrap;word-break:break-word;margin:8px 0 0"></pre></section>

          <section class="card" id="res" hidden><h3>Result</h3><div id="rname" class="ok"></div><div class="mu">Saved in Movies/TOPAZER. Use Before / After above to compare.</div><button class="p" id="open" style="margin-top:10px">Open video</button></section>

          <div id="dock">
           <div id="pgw" hidden><div id="bar"><i></i></div><div class="mu" id="pt" style="margin-bottom:8px"></div></div>
           <div class="row"><button class="p" id="go" disabled>Enhance</button><button id="cx" hidden style="max-width:110px">Cancel</button></div>
           <div class="mu" id="why" style="margin-top:6px;text-align:center"></div>
          </div>

          <script>
          const $=i=>document.getElementById(i);
          const BASE='https://appassets.androidplatform.net/media/';
          function show(m){const e=$('err');e.style.display='block';e.textContent=String(m);e.scrollIntoView({block:'center'})}
          window.onerror=(m,s,l)=>{show('JS error: '+m+' (line '+l+')')};
          window.onunhandledrejection=e=>show('Error: '+(e.reason&&e.reason.message||e.reason));
          const cbs={};let seq=0,L={};
          window.__cb=(id,ok,v)=>{const c=cbs[id];delete cbs[id];if(c)ok?c.res(v):c.rej(new Error(v))};
          window.__ev=(n,v)=>L[n]&&L[n](v);
          const T={call:(m,a={})=>new Promise((res,rej)=>{try{if(typeof Android==='undefined')throw new Error('Android bridge missing');const id='c'+(++seq);cbs[id]={res,rej};Android.call(m,JSON.stringify(a),id)}catch(e){rej(e)}}),on:(n,f)=>L[n]=f};

          const MODELS=[
           {n:'PROTEUS AI',d:'General video: noise, detail (Real-ESRGAN general-x4v3)',file:'proteus.onnx',native:4,ready:true},
           {n:'GAIA AI',d:'Anime and clean video (realesr-animevideov3)',file:'gaia.onnx',native:4,ready:true},
           {n:'RHEA AI',d:'Heavy upscaler: import x4plus ONNX yourself',file:'rhea.onnx',native:4,ready:true},
           {n:'ARTEMIS AI',d:'Compression: phase 2',ready:false},
           {n:'PROTEUS XL',d:'Multi-pass: phase 2',ready:false}];
          let sel=MODELS[0],installed=[],hasVideo=false,resultReady=false,last=null,scaleV=2,rangeV=5;

          // id, label, min, max, default (defaults = Main Iris preset)
          const SL=[['revertCompression','Revert Compression',0,100,100],['detailStrength','Detail Recovery Strength',0,100,100],
           ['recoverOriginal','Recover Original Details',0,100,20],['sharpen','Sharpen',0,100,15],['denoise','Reduce Noise',0,100,8],
           ['dehalo','Dehalo',0,100,4],['deblur','Deblur',-100,100,-100],['addNoise','Add Noise',0,100,0],['temporal','Temporal Consistency',0,100,40]];
          const SLF=[['faceStrength','Face Enhancement',0,100,70]];
          const PRESETS={
           'Main Iris':{revertCompression:100,detailStrength:100,recoverOriginal:20,sharpen:15,denoise:8,dehalo:4,deblur:-100,addNoise:0,temporal:40,faceStrength:70},
           'Clean Up':{revertCompression:60,detailStrength:100,recoverOriginal:10,sharpen:20,denoise:25,dehalo:10,deblur:0,addNoise:0,temporal:50,faceStrength:0},
           'Anime':{revertCompression:40,detailStrength:100,recoverOriginal:0,sharpen:25,denoise:15,dehalo:20,deblur:10,addNoise:0,temporal:30,faceStrength:0},
           'Neutral':{revertCompression:0,detailStrength:100,recoverOriginal:0,sharpen:0,denoise:0,dehalo:0,deblur:0,addNoise:0,temporal:0,faceStrength:0}};
          function slider(box,[k,l,mn,mx,v]){box.insertAdjacentHTML('beforeend',`<div class="s"><div class="t"><span>${l}</span><output id="${k}_v">${v}</output></div><input id="${k}" type="range" min="${mn}" max="${mx}" value="${v}"></div>`)}
          SL.forEach(s=>slider($('sl'),s));SLF.forEach(s=>slider($('slf'),s));
          document.querySelectorAll('input[type=range]').forEach(e=>e.oninput=()=>{const o=$(e.id+'_v');if(o)o.textContent=e.value;markPreset()});
          function setVals(p){Object.keys(p).forEach(k=>{const e=$(k);if(e){e.value=p[k];$(k+'_v').textContent=p[k]}})}
          let curPreset='Main Iris';
          function drawPresets(){$('presets').innerHTML='';Object.keys(PRESETS).forEach(n=>{const d=document.createElement('div');d.className='chip pre'+(n===curPreset?' on':'');d.textContent=n;d.onclick=()=>{curPreset=n;setVals(PRESETS[n]);drawPresets()};$('presets').appendChild(d)})}
          function markPreset(){const p=PRESETS[curPreset];if(!p)return;for(const k in p){if(+$(k).value!==p[k]){curPreset='';drawPresets();return}}}
          drawPresets();

          function seg(id,opts,def,fn){const b=$(id);const draw=v=>{b.innerHTML='';opts.forEach(([val,lab])=>{const d=document.createElement('div');d.textContent=lab;d.className=val===v?'on':'';d.onclick=()=>{fn(val);draw(val)};b.appendChild(d)})};draw(def)}
          seg('sc',[[1,'Original'],[2,'2x'],[3,'3x'],[4,'4x']],2,v=>scaleV=v);
          seg('rg',[[5,'First 5 s (test)'],[0,'Full video']],5,v=>rangeV=v);
          $('crf').oninput=()=>$('crf_v').textContent=$('crf').value;

          function setView(v){const vid=$('vid'),t=vid.currentTime||0;vid.src=BASE+(v==='after'?'result.webm':'input.mp4')+'?'+Date.now();
           vid.onloadedmetadata=()=>{try{vid.currentTime=Math.min(t,vid.duration||t)}catch(e){}};
           $('pverr').textContent='';vid.onerror=()=>{$('pverr').textContent='Preview not available for this format.'};
           document.querySelectorAll('#ba div').forEach(d=>d.className=d.dataset.v===v?'on':'')}
          document.querySelectorAll('#ba div').forEach(d=>d.onclick=()=>setView(d.dataset.v));

          function draw(){$('models').innerHTML='';MODELS.forEach(m=>{const d=document.createElement('div');d.className='m'+(m===sel?' on':'')+(m.ready?'':' off');d.innerHTML=`<b>${m.n}</b><span>${m.d}</span>`;d.onclick=()=>{if(m.ready){sel=m;draw()}};$('models').appendChild(d)});
           const has=installed.includes(sel.file);
           $('mst').textContent=has?'Weights installed ✓':'Weights missing: '+sel.file+' (open Model weights)';
           $('ist').textContent=installed.includes('iris.onnx')?'IRIS weights installed ✓':'IRIS weights missing: add iris.onnx (needed when Face Enhancement is above 0).';
           $('go').disabled=!(hasVideo&&has);
           $('why').textContent=!hasVideo?'Select a video first.':!has?'Install weights for the selected model first.':'Keep the app open while processing.'}
          async function refresh(){try{const c=await T.call('capabilities');installed=c.installed;$('cap').textContent=`${c.cores} cores · ${c.ramMB} MB RAM`;$('lowmem').checked=c.lowMemory;draw()}catch(e){show('Startup error: '+e.message)}}
          refresh();

          function fpsTxt(f){const p=String(f).split('/');return p.length==2&&+p[1]?(+p[0]/+p[1]).toFixed(2).replace(/\.00$/,''):f}
          $('pick').onclick=async()=>{try{const v=await T.call('pickVideo');hasVideo=true;resultReady=false;$('res').hidden=true;$('ba').hidden=true;
           const ch=[];if(v.width){ch.push(v.width+'×'+v.height,fpsTxt(v.fps)+' fps',Math.round(v.bitrate/1000)+' kb/s',(+v.duration).toFixed(1)+' s',(v.size/1048576).toFixed(1)+' MB')}else ch.push('Loaded '+v.copiedMB+' MB (details unreadable)');
           $('chips').innerHTML=ch.map(c=>`<span class="chip">${c}</span>`).join('');
           $('pvbox').hidden=false;setView('before');draw()}catch(e){if(e.message!='cancelled')show(e.message)}};
          async function addW(file){try{await T.call('importModel',{name:file});await refresh()}catch(e){if(e.message!='cancelled')show(e.message)}}
          async function getW(file,url,box){try{box.textContent='Downloading…';await T.call('downloadModel',{url:url,name:file});await refresh()}catch(e){show('Download failed: '+e.message);draw()}}
          $('imp').onclick=()=>addW(sel.file);
          const _pk=$('pick').onclick;$('pick').onclick=async()=>{$('pick').textContent='Loading video…';try{await _pk()}finally{$('pick').textContent='Select video'}};
          $('dg').onclick=async()=>{$('dgo').textContent='Running…';try{const r=await T.call('diag');$('dgo').textContent=JSON.stringify(r,null,1)}catch(e){$('dgo').textContent='Failed: '+e.message}};
          $('dl').onclick=()=>getW(sel.file,$('murl').value,$('mst'));
          $('iimp').onclick=()=>addW('iris.onnx');
          $('idl').onclick=()=>getW('iris.onnx',$('iurl').value,$('ist'));
          T.on('modelProgress',e=>{const t='Downloading '+Math.round(e.p*100)+'%';$('mst').textContent=t;$('ist').textContent=t});
          T.on('progress',e=>{$('bar').firstChild.style.width=e.p*100+'%';$('pt').textContent=`${e.stage} · ${Math.round(e.p*100)}%`+(e.eta>0?` · ~${Math.round(e.eta)} s left`:'')});
          $('go').onclick=async()=>{
           const fs=+$('faceStrength').value;
           if(fs>0&&!installed.includes('iris.onnx')){show('IRIS weights are missing. Add iris.onnx in the IRIS AI card, or set Face Enhancement to 0.');return}
           const o={modelFile:sel.file,nativeScale:sel.native,scale:scaleV,previewSec:rangeV,crf:+$('crf').value,tile:$('lowmem').checked?64:128,nnapi:$('nnapi').checked};
           SL.concat(SLF).forEach(([k])=>o[k]=+$(k).value);
           $('err').style.display='none';$('pgw').hidden=false;$('cx').hidden=false;$('go').disabled=true;
           try{last=await T.call('enhance',o);$('rname').textContent=last.name;$('res').hidden=false;resultReady=true;$('ba').hidden=false;setView('after')}catch(e){if(e.message!='cancelled')show(e.message)}
           $('pgw').hidden=true;$('cx').hidden=true;draw()};
          $('cx').onclick=()=>T.call('cancel');
          $('open').onclick=()=>last&&T.call('openFile',{uri:last.uri});
          </script></body></html>
          TZEOF7
          mkdir -p tools
          cat > tools/export_models.py <<'TZEOF8'
          """Download real Real-ESRGAN weights and export them to ONNX (dynamic H/W), then verify with onnxruntime."""
          import os, urllib.request
          import numpy as np, torch, torch.nn as nn, torch.nn.functional as F
          import onnxruntime as ort

          BASE = "https://github.com/xinntao/Real-ESRGAN/releases/download/v0.2.5.0/"
          OUT = "app/src/main/assets/models"
          os.makedirs(OUT, exist_ok=True)


          class SRVGGNetCompact(nn.Module):  # same layout/keys as basicsr's SRVGGNetCompact
              def __init__(self, num_in_ch=3, num_out_ch=3, num_feat=64, num_conv=16, upscale=4):
                  super().__init__()
                  self.upscale = upscale
                  self.body = nn.ModuleList()
                  self.body.append(nn.Conv2d(num_in_ch, num_feat, 3, 1, 1))
                  self.body.append(nn.PReLU(num_parameters=num_feat))
                  for _ in range(num_conv):
                      self.body.append(nn.Conv2d(num_feat, num_feat, 3, 1, 1))
                      self.body.append(nn.PReLU(num_parameters=num_feat))
                  self.body.append(nn.Conv2d(num_feat, num_out_ch * upscale * upscale, 3, 1, 1))
                  self.upsampler = nn.PixelShuffle(upscale)

              def forward(self, x):
                  out = x
                  for layer in self.body:
                      out = layer(out)
                  out = self.upsampler(out)
                  return out + F.interpolate(x, scale_factor=self.upscale, mode="nearest")


          JOBS = [("proteus.onnx", "realesr-general-x4v3.pth", 32), ("gaia.onnx", "realesr-animevideov3.pth", 16)]
          for out_name, pth, convs in JOBS:
              print("downloading", pth)
              urllib.request.urlretrieve(BASE + pth, pth)
              m = SRVGGNetCompact(num_conv=convs)
              sd = torch.load(pth, map_location="cpu")
              m.load_state_dict(sd["params"], strict=True)
              m.eval()
              dst = os.path.join(OUT, out_name)
              torch.onnx.export(
                  m, torch.randn(1, 3, 64, 64), dst, opset_version=17,
                  input_names=["input"], output_names=["output"],
                  dynamic_axes={"input": {2: "h", 3: "w"}, "output": {2: "H", 3: "W"}},
              )
              s = ort.InferenceSession(dst, providers=["CPUExecutionProvider"])
              y = s.run(None, {"input": np.random.rand(1, 3, 40, 56).astype(np.float32)})[0]
              assert y.shape == (1, 3, 160, 224), y.shape
              print("OK", out_name, os.path.getsize(dst) // 1024, "KB")
          TZEOF8
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Convert Real-ESRGAN weights to ONNX
        run: |
          pip install "numpy<2" onnx onnxruntime
          pip install torch==2.4.1 --index-url https://download.pytorch.org/whl/cpu
          python tools/export_models.py
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Accept Android licenses
        run: yes | $(ls -d $ANDROID_HOME/cmdline-tools/*/bin/sdkmanager | head -n1) --licenses > /dev/null || true
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Build APK
        run: gradle assembleDebug --no-daemon --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: TOPAZER-AI-APK
          path: app/build/outputs/apk/debug/app-debug.apk
