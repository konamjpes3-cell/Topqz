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
                  versionCode 2
                  versionName '1.1'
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
          import com.arthenica.ffmpegkit.FFmpegKit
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

              private val videoPicker = registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
                  val cb = videoCb ?: return@registerForActivityResult
                  videoCb = null
                  if (uri == null) return@registerForActivityResult fail(cb, "cancelled")
                  thread {
                      try {
                          val f = File(cacheDir, "input.mp4")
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
                      .addPathHandler("/assets/", WebViewAssetLoader.AssetsPathHandler(this)).build()
                  web = WebView(this).apply {
                      settings.javaScriptEnabled = true
                      settings.domStorageEnabled = true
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
                      faceStrength = fs)
                  cancel = false
                  thread {
                      var face: FaceModel? = null
                      try {
                          val work = File(cacheDir, "work").apply { mkdirs() }
                          val out = File(work, "result.webm").apply { delete() }
                          val t0 = System.currentTimeMillis()
                          if (ff != null) face = FaceModel(ff, o.nnapi)
                          SrModel(mf, a.optInt("nativeScale", 4), o.nnapi).use { m ->
                              val done = Engine.enhance(File(cacheDir, "input.mp4").path, out.path, work, m, face, o, { cancel }) { p, s ->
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

          /** All sliders map to a real stage (see README "Slider map"). 0..100 unless noted. */
          data class Opts(
              val scale: Int = 2,          // 1, 2, 3, 4 (final output multiplier)
              val tile: Int = 128,         // lower = less RAM (Low Memory Mode = 64)
              val denoise: Int = 20,       // pre: hqdn3d
              val revertCompression: Int = 30, // pre: deblock
              val sharpen: Int = 20,       // post: unsharp (small radius)
              val detailStrength: Int = 100,   // blend: 0 = bicubic base, 100 = pure neural output
              val temporal: Int = 40,      // static-region temporal blending
              val previewSec: Int = 0,     // 0 = whole video
              val crf: Int = 18,
              val nnapi: Boolean = false,
              val faceStrength: Int = 0    // IRIS AI face restoration blend, 0 = off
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

              /** Blend neural output with a bilinear base (Detail Recovery Strength) and apply static-region temporal blending. */
              private fun post(sr: IntArray, srW: Int, srH: Int, src: Bitmap, k: Float, prev: IntArray?, prevLuma: IntArray?, tAmt: Float, curLuma: IntArray): IntArray {
                  if (k < 0.999f) {
                      val base = Bitmap.createScaledBitmap(src, srW, srH, true); val b = IntArray(srW * srH); base.getPixels(b, 0, srW, 0, 0, srW, srH); base.recycle()
                      for (i in sr.indices) sr[i] = mix(b[i], sr[i], k)
                  }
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
                  frames.forEachIndexed { n, f ->
                      if (cancelled()) { FFmpegKit.cancel(); return false }
                      val bmp = BitmapFactory.decodeFile(f.path)
                      val sr = model.run(bmp, o.tile)
                      val mw = bmp.width * model.nativeScale; val mh = bmp.height * model.nativeScale
                      val luma = IntArray(bmp.width * bmp.height).also { l ->
                          val p = IntArray(l.size); bmp.getPixels(p, 0, bmp.width, 0, 0, bmp.width, bmp.height)
                          for (i in p.indices) l[i] = ((p[i] shr 16 and 255) * 77 + (p[i] shr 8 and 255) * 150 + (p[i] and 255) * 29) shr 8
                      }
                      val fin = post(sr, mw, mh, bmp, o.detailStrength / 100f, prev, prevLuma, o.temporal / 100f * .6f, luma)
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
                  val sharp = if (o.sharpen > 0) "-vf \"" + fmt("unsharp=5:5:%.2f:5:5:0", o.sharpen / 100.0 * 1.5) + "\"" else ""
                  // Free FFmpeg build has no H.264 encoder -> VP9 + Opus in WebM
                  val done = sh("-y -framerate $rate -i \"${outDir.path}/%08d.jpg\" -i \"$src\" $t -map 0:v -map 1:a? $sharp -c:v libvpx-vp9 -crf ${o.crf + 12} -b:v 0 -deadline realtime -cpu-used 8 -row-mt 1 -pix_fmt yuv420p -c:a libopus -b:a 128k -shortest \"$dst\"")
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
          :root{--bg:#101014;--pn:#1a1a21;--bd:#2a2a33;--tx:#ececf1;--mu:#8b8b97;--ac:#a855f7}
          *{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--tx);font:14px system-ui,sans-serif;padding:16px 14px 48px}
          h1{font-size:18px;margin:6px 0 2px;letter-spacing:.06em}.mu{color:var(--mu);font-size:12px}
          .card{background:var(--pn);border:1px solid var(--bd);border-radius:14px;padding:12px;margin:10px 0}
          h3{margin:0 0 8px;font-size:12px;color:var(--mu);letter-spacing:.08em;text-transform:uppercase}
          .models{display:grid;grid-template-columns:1fr 1fr;gap:8px}
          .m{border:1px solid var(--bd);border-radius:10px;padding:9px;cursor:pointer}.m.on{border-color:var(--ac);background:#a855f71a}.m.off{opacity:.4}
          .m b{display:block}.m span{font-size:11px;color:var(--mu)}
          .r{display:flex;align-items:center;gap:8px;margin:7px 0}.r label{width:128px}.r input[type=range]{flex:1;accent-color:var(--ac)}.r output{width:30px;text-align:right;color:var(--mu)}
          .r.dis{opacity:.4}
          button,select,input[type=text]{background:var(--bg);color:var(--tx);border:1px solid var(--bd);border-radius:10px;padding:10px;font-size:14px;width:100%}
          button.p{background:var(--ac);border:0;font-weight:600}button:disabled{opacity:.5}
          #bar{height:8px;background:var(--bd);border-radius:4px;overflow:hidden}#bar i{display:block;height:100%;width:0;background:var(--ac)}
          details summary{cursor:pointer;color:var(--mu)}
          #err{display:none;background:#3b1219;border:1px solid #7f1d1d;color:#fecaca;border-radius:10px;padding:10px;margin:10px 0;font-size:12px;white-space:pre-wrap;word-break:break-word}
          </style></head><body>
          <h1>TOPAZER AI</h1><div class="mu" id="cap">Detecting device…</div>
          <div id="err"></div>

          <div class="card"><h3>Input</h3><button id="pick">Select video</button><div class="mu" id="info" style="margin-top:8px"></div></div>

          <div class="card"><h3>Model</h3><div class="models" id="models"></div>
          <div class="mu" id="mst" style="margin-top:8px"></div>
          <details style="margin-top:8px"><summary>Add model weights (.onnx)</summary>
          <button id="imp" style="margin-top:8px">Import .onnx from phone storage</button>
          <input id="murl" type="text" placeholder="…or paste a direct .onnx URL" style="margin-top:8px">
          <button id="dl" style="margin-top:8px">Download from URL</button></details></div>

          <div class="card"><h3>IRIS AI · Faces</h3>
          <div class="mu">Restores faces with a GFPGAN ONNX model (512x512). Finds upright, front-facing faces only. Heavy: test on a few seconds first.</div>
          <div class="r"><label>Face Enhancement</label><input id="faceStrength" type="range" min="0" max="100" value="0"><output>0</output></div>
          <div class="mu" id="ist"></div>
          <details style="margin-top:8px"><summary>Add IRIS weights (iris.onnx)</summary>
          <button id="iimp" style="margin-top:8px">Import iris.onnx from phone storage</button>
          <input id="iurl" type="text" value="https://github.com/facefusion/facefusion-assets/releases/download/models/gfpgan_1.4.onnx" style="margin-top:8px">
          <button id="idl" style="margin-top:8px">Download (about 340 MB, use Wi-Fi)</button></details></div>

          <div class="card"><h3>Output</h3>
          <div class="r"><label>Upscale</label><select id="scale"><option value="1">Original size (enhance only)</option><option value="2" selected>2x</option><option value="3">3x</option><option value="4">4x</option></select></div>
          <div class="r"><label>Range</label><select id="prev"><option value="5">First 5 seconds (test)</option><option value="0">Full video</option></select></div>
          <div class="r"><label>Quality</label><input id="crf" type="range" min="14" max="28" value="18"><output>18</output></div>
          <div class="mu">Lower number = better quality, bigger file. Output is WebM (VP9). Very large inputs are auto-reduced to fit memory.</div></div>

          <div class="card"><h3>Enhancement</h3><div id="sl"></div>
          <details><summary>Coming in phase 2</summary><div id="sl2"></div></details>
          <div class="r"><label>Low Memory Mode</label><input id="lowmem" type="checkbox"></div>
          <div class="r"><label>NNAPI (GPU/NPU)</label><input id="nnapi" type="checkbox"></div></div>

          <button class="p" id="go" disabled>Enhance</button>
          <div class="mu" id="why" style="margin-top:6px">Keep the app open while processing.</div>
          <div class="card" id="pg" hidden><div id="bar"><i></i></div><div class="mu" id="pt" style="margin:6px 0"></div><button id="cx">Cancel</button></div>
          <div class="card" id="res" hidden><h3>Result</h3><div id="rname"></div><div class="mu">Saved in Movies/TOPAZER</div><button class="p" id="open" style="margin-top:8px">Open video</button></div>

          <script>
          const $=i=>document.getElementById(i);
          function show(m){const e=$('err');e.style.display='block';e.textContent=String(m)}
          window.onerror=(m,s,l)=>{show('JS error: '+m+' (line '+l+')')};
          window.onunhandledrejection=e=>show('Error: '+(e.reason&&e.reason.message||e.reason));
          const cbs={};let seq=0,L={};
          window.__cb=(id,ok,v)=>{const c=cbs[id];delete cbs[id];if(c)ok?c.res(v):c.rej(new Error(v))};
          window.__ev=(n,v)=>L[n]&&L[n](v);
          const T={call:(m,a={})=>new Promise((res,rej)=>{try{if(typeof Android==='undefined')throw new Error('Android bridge missing');const id='c'+(++seq);cbs[id]={res,rej};Android.call(m,JSON.stringify(a),id)}catch(e){rej(e)}}),on:(n,f)=>L[n]=f};
          const MODELS=[
           {n:'PROTEUS AI',d:'General video: noise, detail (Real-ESRGAN general-x4v3)',file:'proteus.onnx',native:4,ready:true},
           {n:'GAIA AI',d:'Anime and clean video (realesr-animevideov3)',file:'gaia.onnx',native:4,ready:true},
           {n:'RHEA AI',d:'Heavy high-quality upscaler: import x4plus ONNX yourself',file:'rhea.onnx',native:4,ready:true},
           {n:'ARTEMIS AI',d:'Compression: phase 2',ready:false},
           {n:'PROTEUS XL',d:'Multi-pass: phase 2',ready:false}];
          let sel=MODELS[0],installed=[],hasVideo=false,last=null;
          const S=[['denoise','Reduce Noise',20],['revertCompression','Revert Compression',30],['sharpen','Sharpen',20],['detailStrength','Detail Recovery Strength',100],['temporal','Temporal Consistency',40]];
          ['Recover Original Details','Anti-Alias & Deblur','Dehalo'].forEach(l=>$('sl2').insertAdjacentHTML('beforeend',`<div class="r dis"><label>${l}</label><input type="range" disabled></div>`));
          S.forEach(([k,l,v])=>$('sl').insertAdjacentHTML('beforeend',`<div class="r"><label>${l}</label><input id="${k}" type="range" min="0" max="100" value="${v}"><output>${v}</output></div>`));
          document.querySelectorAll('input[type=range]').forEach(e=>e.oninput=()=>e.nextElementSibling&&(e.nextElementSibling.value=e.value));
          function draw(){$('models').innerHTML='';MODELS.forEach(m=>{const d=document.createElement('div');d.className='m'+(m===sel?' on':'')+(m.ready?'':' off');d.innerHTML=`<b>${m.n}</b><span>${m.d}</span>`;d.onclick=()=>{if(m.ready){sel=m;draw()}};$('models').appendChild(d)});
           const has=installed.includes(sel.file);
           $('mst').textContent=has?'Weights installed ✓':'Weights missing: '+sel.file+' (use Add model weights)';
           $('ist').textContent=installed.includes('iris.onnx')?'IRIS weights installed ✓':'IRIS weights missing: add iris.onnx below';
           $('go').disabled=!(hasVideo&&has);
           $('why').textContent=!hasVideo?'Select a video first.':!has?'Install weights for the selected model first.':'Keep the app open while processing.'}
          async function refresh(){try{const c=await T.call('capabilities');installed=c.installed;$('cap').textContent=`${c.cores} cores · ${c.ramMB} MB RAM`;$('lowmem').checked=c.lowMemory;draw()}catch(e){show('Startup error: '+e.message)}}
          refresh();
          $('pick').onclick=async()=>{try{const v=await T.call('pickVideo');hasVideo=true;
           const w=v.width?`${v.width}×${v.height} · ${v.fps} fps · ${Math.round(v.bitrate/1000)} kb/s · ${(+v.duration).toFixed(1)} s · ${(v.size/1048576).toFixed(1)} MB`:`Video loaded (${v.copiedMB} MB). Details could not be read, processing may still work.`;
           $('info').textContent=w;draw()}catch(e){if(e.message!='cancelled')show(e.message)}};
          async function addW(file){try{await T.call('importModel',{name:file});await refresh()}catch(e){if(e.message!='cancelled')show(e.message)}}
          async function getW(file,url,box){try{box.textContent='Downloading…';await T.call('downloadModel',{url:url,name:file});await refresh()}catch(e){show('Download failed: '+e.message);draw()}}
          $('imp').onclick=()=>addW(sel.file);
          $('dl').onclick=()=>getW(sel.file,$('murl').value,$('mst'));
          $('iimp').onclick=()=>addW('iris.onnx');
          $('idl').onclick=()=>getW('iris.onnx',$('iurl').value,$('ist'));
          T.on('modelProgress',e=>{const t='Downloading '+Math.round(e.p*100)+'%';$('mst').textContent=t;$('ist').textContent=t});
          T.on('progress',e=>{$('bar').firstChild.style.width=e.p*100+'%';$('pt').textContent=`${e.stage} · ${Math.round(e.p*100)}%`+(e.eta>0?` · ~${Math.round(e.eta)} s left`:'')});
          $('go').onclick=async()=>{
           const fs=+$('faceStrength').value;
           if(fs>0&&!installed.includes('iris.onnx')){show('IRIS weights are missing. Add iris.onnx in the IRIS AI card, or set Face Enhancement to 0.');return}
           const o={modelFile:sel.file,nativeScale:sel.native,scale:+$('scale').value,previewSec:+$('prev').value,crf:+$('crf').value,tile:$('lowmem').checked?64:128,nnapi:$('nnapi').checked,faceStrength:fs};
           S.forEach(([k])=>o[k]=+$(k).value);
           $('err').style.display='none';$('pg').hidden=false;$('res').hidden=true;$('go').disabled=true;
           try{last=await T.call('enhance',o);$('rname').textContent=last.name;$('res').hidden=false}catch(e){if(e.message!='cancelled')show(e.message)}
           $('pg').hidden=true;draw()};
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
