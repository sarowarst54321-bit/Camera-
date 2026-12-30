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
              defaultConfig { applicationId 'com.newscam.app'; minSdk 29; targetSdk 34; versionCode 3; versionName '3.0' }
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
                      android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden"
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
          import android.content.pm.ActivityInfo;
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

                  @JavascriptInterface public void orient(final boolean wide) {
                      runOnUiThread(() -> setRequestedOrientation(wide
                              ? ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                              : ActivityInfo.SCREEN_ORIENTATION_PORTRAIT));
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
          #panel{background:linear-gradient(#14213d,#0b1020);border-top:3px solid #f5c518}
          input[type=text]{background:#fff;color:#111;border-left:6px solid #c8102e}
          button,label.btn,select{font-weight:bold;background:linear-gradient(#2b4a80,#172a4d);border:1px solid #4a6aa5;box-shadow:0 2px 0 #000;text-align:center}
          button:active,label.btn:active{transform:translateY(2px);box-shadow:none}
          #rec{background:linear-gradient(#ee2a45,#9b0c22);border-color:#ff6b7d}
          #photo{background:linear-gradient(#f9d648,#d9a400);border-color:#ffe680;color:#111}
          @media (orientation:landscape){body{flex-direction:row}#panel{width:300px;overflow:auto;align-content:start;border-top:0;border-left:3px solid #f5c518}#actions{order:-1}#msg{order:-1}}
          </style>
          </head>
          <body>
          <div id="stage"><canvas id="c" width="720" height="1280"></canvas></div>
          <div id="panel">
            <input type="text" id="text" placeholder="চলমান সংবাদ লিখুন...">
            <input type="text" id="head" placeholder="বড় শিরোনাম (ইচ্ছা হলে)">
            <input type="text" id="tag" value="ব্রেকিং নিউজ" placeholder="লেবেল">
            <div class="row">রেশিও <select id="ratio"><option value="tall" selected>9:16 লম্বা</option><option value="wide">16:9 চওড়া</option></select>
              রং <select id="theme"><option value="#c8102e" selected>লাল</option><option value="#0a58ca">নীল</option><option value="#0f7a3b">সবুজ</option></select></div>
            <div class="row">গতি <input type="range" id="speed" min="30" max="300" value="80"></div>
            <div class="row">
              <label class="btn">লোগো বাছাই<input type="file" id="logo" accept="image/*" hidden></label>
              <select id="pos"><option value="l">বামে</option><option value="c">মাঝে</option><option value="r" selected>ডানে</option></select>
              আকার <input type="range" id="size" min="80" max="360" value="180">
              <button id="nologo" style="flex:0">✕</button>
            </div>
            <div class="row">মান <select id="quality"><option value="1080" selected>ভালো (1080p)</option><option value="720">হালকা (720p, আটকালে)</option></select></div>
            <div class="row" id="actions">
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
          let stream, facing = 'environment', logo = null, x = c.width, last = 0, recorder = null, saving = false;

          const load = k => { try { return localStorage.getItem(k); } catch (e) { return null; } };
          const save = (k, val) => { try { localStorage.setItem(k, val); } catch (e) {} };
          const say = t => $('msg').textContent = t;

          for (const id of ['text', 'head', 'tag', 'theme', 'speed', 'pos', 'size', 'quality', 'ratio']) {
            const s = load(id);
            if (s !== null) $(id).value = s;
            $(id).addEventListener('input', () => { save(id, $(id).value); if (id === 'text') x = 1280; });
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

          function resize() {
            const q = +$('quality').value, wide = $('ratio').value === 'wide';
            c.width = wide ? q * 16 / 9 : q; c.height = wide ? q : q * 16 / 9; x = 1280;
          }

          async function start() {
            resize();
            if (stream) stream.getTracks().forEach(t => t.stop());
            try {
              stream = await navigator.mediaDevices.getUserMedia({
                video: { facingMode: facing, width: { ideal: +$('quality').value * 16 / 9 }, height: { ideal: +$('quality').value }, frameRate: { ideal: 30 } }, audio: true });
              v.srcObject = stream;
              await v.play();
              say('');
            } catch (e) { say('ক্যামেরা চালু হয়নি। অনুমতি দিন। ' + e.name); }
          }
          $('quality').onchange = () => { save('quality', $('quality').value); start(); };
          const orient = () => { if (window.Android && Android.orient) Android.orient($('ratio').value === 'wide'); };
          $('ratio').onchange = () => { save('ratio', $('ratio').value); orient(); resize(); setTimeout(start, 700); };
          $('flip').onclick = () => {
            if (recorder) return say('আগে ভিডিও বন্ধ করুন');
            facing = facing === 'user' ? 'environment' : 'user';
            start();
          };

          function shade(x0, y0, w, h, top, bottom) {
            const f = g.createLinearGradient(0, y0, 0, y0 + h);
            f.addColorStop(0, top); f.addColorStop(1, bottom);
            g.fillStyle = f; g.fillRect(x0, y0, w, h);
          }
          function slant(x0, y0, w, h, color) {
            g.fillStyle = color; g.beginPath();
            g.moveTo(x0, y0); g.lineTo(x0 + w, y0); g.lineTo(x0 + w - 24, y0 + h); g.lineTo(x0, y0 + h); g.fill();
          }
          const font = px => g.font = 'bold ' + px + 'px sans-serif';

          function drawNews(W, H, dt, now) {
            const text = $('text').value.trim(), head = $('head').value.trim(), tag = $('tag').value.trim();
            if (!text && !head) return;
            const color = $('theme').value, m = 20, side = 150;
            const ty = H - 104, th = 76;               // ticker
            const hh = head ? 104 : 0, hy = ty - hh;   // headline
            g.textBaseline = 'middle'; g.textAlign = 'left';

            if (head) {
              shade(m, hy, W - 2 * m, hh, '#ffffff', '#d9dde6');
              g.fillStyle = color; g.fillRect(m, hy, 14, hh);
              let px = 50; font(px);
              while (px > 28 && g.measureText(head).width > W - 2 * m - 60) font(--px);
              g.fillStyle = '#0b1020'; g.fillText(head, m + 34, hy + hh / 2, W - 2 * m - 60);
            }
            if (tag) {
              font(34);
              const w = Math.min(W - 2 * m - 140, g.measureText(tag).width + 70), y = hy - 58;
              slant(m, y, w, 58, color);
              g.fillStyle = '#fff'; g.fillText(tag, m + 22, y + 30, w - 56);
              slant(m + w - 14, y, 134, 58, '#f5c518');
              g.fillStyle = Math.floor(now / 600) % 2 ? '#c8102e' : '#111';
              g.beginPath(); g.arc(m + w + 14, y + 29, 8, 0, 7); g.fill();
              g.fillStyle = '#111'; font(28); g.fillText('LIVE', m + w + 30, y + 30);
            }
            g.fillStyle = '#f5c518'; g.fillRect(m, ty - 5, W - 2 * m, 5);
            shade(m, ty, W - 2 * m, th, '#1d3461', '#0b1020');
            if (text) {
              const left = m + side;
              g.save(); g.beginPath(); g.rect(left, ty, W - m - left, th); g.clip();
              font(40);
              const unit = text + '     ◆     ', w = g.measureText(unit).width;
              x -= +$('speed').value * dt;
              if (x + w < left) x += w;
              g.fillStyle = '#fff';
              for (let p = x; p < W; p += w) g.fillText(unit, p, ty + th / 2);
              g.restore();
            }
            shade(m, ty, side - 10, th, color, '#3a0009');
            g.fillStyle = '#fff'; font(30); g.textAlign = 'center';
            g.fillText(new Date().toLocaleTimeString('bn-BD', { hour: 'numeric', minute: '2-digit' }), m + (side - 10) / 2, ty + th / 2, side - 24);
            g.textAlign = 'left';
          }

          function draw(now) {
            if (now - last < 30) return requestAnimationFrame(draw);
            const wide = $('ratio').value === 'wide', W = wide ? 1280 : 720, H = wide ? 720 : 1280, dt = Math.min(0.1, (now - last) / 1000); last = now;
            g.setTransform(c.width / W, 0, 0, c.height / H, 0, 0);
            g.fillStyle = '#000'; g.fillRect(0, 0, W, H);
            if (v.videoWidth) {
              const k = Math.max(W / v.videoWidth, H / v.videoHeight), w = v.videoWidth * k, h = v.videoHeight * k;
              g.drawImage(v, (W - w) / 2, (H - h) / 2, w, h);
            }
            if (logo) {
              const w = +$('size').value, h = w * logo.height / logo.width, p = $('pos').value;
              g.drawImage(logo, p === 'l' ? 30 : p === 'r' ? W - w - 30 : (W - w) / 2, 30, w, h);
            }
            drawNews(W, H, dt, now);
            requestAnimationFrame(draw);
          }

          const b64 = blob => new Promise(res => {
            const r = new FileReader();
            r.onload = () => res(r.result.slice(r.result.indexOf(';base64,') + 8));
            r.readAsDataURL(blob);
          });
          const pause = () => new Promise(r => setTimeout(r, 0));

          // Saving happens only after recording stops, so it never interrupts the camera
          async function store(blob, name, mime, label) {
            if (!window.Android) {
              const a = document.createElement('a');
              a.href = URL.createObjectURL(blob); a.download = name; a.click();
              return;
            }
            saving = true;
            let ok = Android.begin(name, mime);
            for (let i = 0; ok && i < blob.size; i += 262144) {
              ok = Android.chunk(await b64(blob.slice(i, i + 262144)));
              say('সেভ হচ্ছে ' + M
