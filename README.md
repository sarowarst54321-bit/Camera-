# Camera-
এটি আমার প্রথম প্রজেক্ট
name: Build News Camera
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Write project files
        run: |
          cat > settings.gradle <<'EOF_FILE'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF_FILE
          cat > build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' version '8.5.2' apply false }
          EOF_FILE
          mkdir -p app
          cat > app/build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' }
          android {
              namespace 'com.newscam.app'
              compileSdk 34
              defaultConfig { applicationId 'com.newscam.app'; minSdk 29; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          EOF_FILE
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.CAMERA" />
              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
              <uses-feature android:name="android.hardware.camera.any" />
              <application android:label="News Camera"
                  android:theme="@android:style/Theme.Material.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:screenOrientation="portrait"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p app/src/main/java/com/newscam/app
          cat > app/src/main/java/com/newscam/app/MainActivity.java <<'EOF_FILE'
          package com.newscam.app;

          import android.Manifest;
          import android.app.Activity;
          import android.content.ContentValues;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.provider.MediaStore;
          import android.util.Base64;
          import android.view.WindowManager;
          import android.webkit.*;
          import java.io.IOException;
          import java.io.OutputStream;

          public class MainActivity extends Activity {
              private static final String HOME = "https://appassets.androidplatform.net/index.html";
              private WebView web;
              private ValueCallback<Uri[]> chooser;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
                  web = new WebView(this);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setDomStorageEnabled(true);
                  s.setMediaPlaybackRequiresUserGesture(false);
                  web.addJavascriptInterface(new Saver(), "Android");

                  // Serve the page from an https address so that the camera is allowed
                  web.setWebViewClient(new WebViewClient() {
                      @Override public WebResourceResponse shouldInterceptRequest(WebView v, WebResourceRequest r) {
                          if (!HOME.equals(r.getUrl().toString())) return null;
                          try {
                              return new WebResourceResponse("text/html", "UTF-8", getAssets().open("index.html"));
                          } catch (IOException e) {
                              return null;
                          }
                      }
                  });
                  web.setWebChromeClient(new WebChromeClient() {
                      @Override public void onPermissionRequest(PermissionRequest r) {
                          runOnUiThread(() -> r.grant(r.getResources()));
                      }
                      @Override public boolean onShowFileChooser(WebView v, ValueCallback<Uri[]> cb,
                              FileChooserParams p) {
                          if (chooser != null) chooser.onReceiveValue(null);
                          chooser = cb;
                          startActivityForResult(p.createIntent(), 1);
                          return true;
                      }
                  });
                  setContentView(web);
                  requestPermissions(new String[]{Manifest.permission.CAMERA, Manifest.permission.RECORD_AUDIO}, 2);
              }

              @Override public void onRequestPermissionsResult(int code, String[] p, int[] r) {
                  web.loadUrl(HOME);
              }

              @Override protected void onActivityResult(int req, int res, Intent data) {
                  if (req == 1 && chooser != null) {
                      chooser.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(res, data));
                      chooser = null;
                  }
              }

              // Saves photos and videos into the phone gallery, one piece at a time
              private class Saver {
                  private Uri uri;
                  private OutputStream out;

                  @JavascriptInterface public boolean begin(String name, String mime) {
                      try {
                          boolean video = mime.startsWith("video");
                          ContentValues v = new ContentValues();
                          v.put(MediaStore.MediaColumns.DISPLAY_NAME, name);
                          v.put(MediaStore.MediaColumns.MIME_TYPE, mime);
                          v.put(MediaStore.MediaColumns.RELATIVE_PATH,
                                  (video ? "Movies" : "Pictures") + "/NewsCamera");
                          v.put(MediaStore.MediaColumns.IS_PENDING, 1);
                          uri = getContentResolver().insert(video
                                  ? MediaStore.Video.Media.EXTERNAL_CONTENT_URI
                                  : MediaStore.Images.Media.EXTERNAL_CONTENT_URI, v);
                          out = getContentResolver().openOutputStream(uri);
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }

                  @JavascriptInterface public boolean chunk(String data) {
                      try {
                          out.write(Base64.decode(data, Base64.DEFAULT));
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }

                  @JavascriptInterface public boolean end() {
                      try {
                          out.close();
                          ContentValues v = new ContentValues();
                          v.put(MediaStore.MediaColumns.IS_PENDING, 0);
                          getContentResolver().update(uri, v, null, null);
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }
              }
          }
          EOF_FILE
          mkdir -p app/src/main/assets
          cat > app/src/main/assets/index.html <<'EOF_FILE'
          <!doctype html>
          <html lang="bn">
          <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width,initial-scale=1">
          <title>নিউজ ক্যামেরা</title>
          <style>
          *{box-sizing:border-box}
          html,body{margin:0;height:100%;background:#000;color:#fff;font-family:sans-serif}
          body{display:flex;flex-direction:column;height:100vh;height:100dvh}
          #stage{flex:1;min-height:0;display:flex;align-items:center;justify-content:center}
          canvas{max-width:100%;max-height:100%}
          #panel{padding:8px 10px;background:#161616;display:grid;gap:8px}
          input[type=text]{width:100%;font-size:16px;padding:10px;border-radius:6px;border:0}
          .row{display:flex;gap:8px;align-items:center;flex-wrap:wrap;font-size:14px}
          .row input[type=range]{flex:1;min-width:90px}
          button,label.btn,select{font-size:14px;padding:10px;border:0;border-radius:6px;background:#333;color:#fff}
          .row button{flex:1}
          #rec{background:#c8102e}
          #msg{font-size:13px;color:#ffd34d;min-height:16px}
          </style>
          </head>
          <body>
          <div id="stage"><canvas id="c" width="720" height="1280"></canvas></div>
          <div id="panel">
            <input type="text" id="text" placeholder="এখানে সংবাদ লিখুন...">
            <div class="row">গতি <input type="range" id="speed" min="30" max="300" value="80"></div>
            <div class="row">
              <label class="btn">লোগো বাছাই<input type="file" id="logo" accept="image/*" hidden></label>
              <select id="pos"><option value="l">বামে</option><option value="c">মাঝে</option><option value="r" selected>ডানে</option></select>
              আকার <input type="range" id="size" min="80" max="360" value="180">
              <button id="nologo" style="flex:0">✕</button>
            </div>
            <div class="row">
              <button id="flip">ক্যামেরা ঘোরান</button>
              <button id="photo">ছবি</button>
              <button id="rec">● ভিডিও</button>
            </div>
            <div id="msg"></div>
          </div>
          <script>
          const $ = id => document.getElementById(id);
          const c = $('c'), g = c.getContext('2d'), v = document.createElement('video');
          v.muted = true; v.playsInline = true;
          let stream, facing = 'environment', logo = null, x = c.width, last = 0, recorder = null, queue = Promise.resolve();

          const load = k => { try { return localStorage.getItem(k); } catch (e) { return null; } };
          const save = (k, val) => { try { localStorage.setItem(k, val); } catch (e) {} };
          const say = t => $('msg').textContent = t;

          for (const id of ['text', 'speed', 'pos', 'size']) {
            const s = load(id);
            if (s !== null) $(id).value = s;
            $(id).addEventListener('input', () => { save(id, $(id).value); if (id === 'text') x = c.width; });
          }

          function setLogo(src) {
            if (!src) { logo = null; return; }
            const i = new Image();
            i.onload = () => logo = i;
            i.src = src;
          }
          setLogo(load('logo'));
          $('logo').onchange = e => {
            const f = e.target.files[0];
            if (!f) return;
            const url = URL.createObjectURL(f), i = new Image();
            i.onload = () => {
              const k = Math.min(1, 512 / Math.max(i.width, i.height));
              const t = document.createElement('canvas');
              t.width = i.width * k; t.height = i.height * k;
              t.getContext('2d').drawImage(i, 0, 0, t.width, t.height);
              const data = t.toDataURL('image/png');
              save('logo', data); setLogo(data); URL.revokeObjectURL(url);
            };
            i.src = url;
            e.target.value = '';
          };
          $('nologo').onclick = () => { logo = null; save('logo', ''); };

          async function start() {
            if (stream) stream.getTracks().forEach(t => t.stop());
            try {
              stream = await navigator.mediaDevices.getUserMedia({
                video: { facingMode: facing, width: { ideal: 1280 }, height: { ideal: 720 } }, audio: true });
              v.srcObject = stream;
              await v.play();
              say('');
            } catch (e) { say('ক্যামেরা চালু হয়নি। অনুমতি দিন। ' + e.name); }
          }
          $('flip').onclick = () => {
            if (recorder) return say('আগে ভিডিও বন্ধ করুন');
            facing = facing === 'user' ? 'environment' : 'user';
            start();
          };

          function draw(now) {
            const W = c.width, H = c.height, dt = Math.min(0.1, (now - last) / 1000); last = now;
            g.fillStyle = '#000'; g.fillRect(0, 0, W, H);
            if (v.videoWidth) {
              const k = Math.max(W / v.videoWidth, H / v.videoHeight), w = v.videoWidth * k, h = v.videoHeight * k;
              g.drawImage(v, (W - w) / 2, (H - h) / 2, w, h);
            }
            if (logo) {
              const w = +$('size').value, h = w * logo.height / logo.width, p = $('pos').value;
              g.drawImage(logo, p === 'l' ? 30 : p === 'r' ? W - w - 30 : (W - w) / 2, 30, w, h);
            }
            const text = $('text').value.trim();
            if (text) {
              const y = H - 130, bar = 90, tag = 150;
              g.fillStyle = '#fff'; g.fillRect(0, y, W, bar);
              g.save(); g.beginPath(); g.rect(tag, y, W - tag, bar); g.clip();
              g.font = 'bold 44px sans-serif'; g.textBaseline = 'middle'; g.fillStyle = '#111';
              const unit = text + '     ●     ', w = g.measureText(unit).width;
              x -= +$('speed').value * dt;
              if (x + w < tag) x += w;
              for (let p = x; p < W; p += w) g.fillText(unit, p, y + bar / 2);
              g.restore();
              g.fillStyle = '#c8102e'; g.fillRect(0, y, tag, bar);
              g.fillStyle = '#fff'; g.font = 'bold 38px sans-serif'; g.textBaseline = 'middle'; g.textAlign = 'center';
              g.fillText('সংবাদ', tag / 2, y + bar / 2);
              g.textAlign = 'left';
            }
            requestAnimationFrame(draw);
          }

          const b64 = blob => new Promise(res => {
            const r = new FileReader();
            r.onload = () => res(r.result.slice(r.result.indexOf(';base64,') + 8));
            r.readAsDataURL(blob);
          });
          function download(blob, name) {
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob); a.download = name; a.click();
          }

          $('photo').onclick = () => {
            if (recorder) return say('ভিডিও চলাকালে ছবি তোলা যাবে না');
            c.toBlob(async blob => {
              const name = 'news_' + Date.now() + '.jpg';
              if (!window.Android) return download(blob, name);
              const ok = Android.begin(name, 'image/jpeg') && Android.chunk(await b64(blob)) && Android.end();
              say(ok ? 'ছবি সেভ হয়েছে (Pictures/NewsCamera)' : 'ছবি সেভ হয়নি');
            }, 'image/jpeg', 0.92);
          };

          function stopRec() { if (recorder && recorder.state !== 'inactive') recorder.stop(); }
          $('rec').onclick = () => {
            if (recorder) return stopRec();
            if (!stream) return say('ক্যামেরা চালু নেই');
            const type = ['video/mp4', 'video/webm;codecs=vp8,opus', 'video/webm'].find(t => MediaRecorder.isTypeSupported(t));
            const mime = type.split(';')[0], name = 'news_' + Date.now() + (mime === 'video/mp4' ? '.mp4' : '.webm');
            const out = new MediaStream([...c.captureStream(30).getVideoTracks(), ...stream.getAudioTracks()]);
            const parts = [];
            let ok = window.Android ? Android.begin(name, mime) : true;
            if (!ok) return say('ফাইল তৈরি করা যায়নি');
            recorder = new MediaRecorder(out, { mimeType: type, videoBitsPerSecond: 5000000 });
            recorder.ondataavailable = e => {
              if (!window.Android) return parts.push(e.data);
              queue = queue.then(async () => { ok = Android.chunk(await b64(e.data)) && ok; });
            };
            recorder.onstop = () => {
              recorder = null; $('rec').textContent = '● ভিডিও';
              if (!window.Android) return download(new Blob(parts, { type: mime }), name);
              queue = queue.then(() => { ok = Android.end() && ok; say(ok ? 'ভিডিও সেভ হয়েছে (Movies/NewsCamera)' : 'ভিডিও সেভ হয়নি'); });
            };
            recorder.start(1000);
            $('rec').textContent = '■ বন্ধ করুন';
            say('রেকর্ড হচ্ছে...');
          };
          document.addEventListener('visibilitychange', () => { if (document.hidden) stopRec(); });

          requestAnimationFrame(draw);
          start();
          </script>
          </body>
          </html>
          EOF_FILE
      - name: Build
        run: gradle --no-daemon :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: news-camera
          path: app/build/outputs/apk/debug/app-debug.apk
