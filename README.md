name: Build APK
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
          include ':app', ':template'
          EOF_FILE
          cat > build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' version '8.5.2' apply false }
          EOF_FILE
          mkdir -p template
          cat > template/build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' }
          android {
              namespace 'com.h2a.template'
              compileSdk 34
              defaultConfig { applicationId 'com.h2a.gen.aaaaaaaa'; minSdk 24; targetSdk 34; versionCode 1; versionName '1.0' }
              lint { checkReleaseBuilds false }
          }
          EOF_FILE
          mkdir -p template/src/main
          cat > template/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <application android:label="APPNAME_______________________"
                  android:theme="@android:style/Theme.Material.Light.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:configChanges="orientation|screenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p template/src/main/java/com/h2a/template
          cat > template/src/main/java/com/h2a/template/MainActivity.java <<'EOF_FILE'
          package com.h2a.template;

          import android.app.Activity;
          import android.os.Bundle;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;

          public class MainActivity extends Activity {
              private WebView web;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  web = new WebView(this);
                  web.getSettings().setJavaScriptEnabled(true);
                  web.getSettings().setDomStorageEnabled(true);
                  web.setWebViewClient(new WebViewClient());
                  setContentView(web);
                  web.loadUrl("file:///android_asset/index.html");
              }

              @Override public void onBackPressed() {
                  if (web.canGoBack()) web.goBack(); else super.onBackPressed();
              }
          }
          EOF_FILE
          mkdir -p app
          cat > app/build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' }
          android {
              namespace 'com.h2a.converter'
              compileSdk 34
              defaultConfig { applicationId 'com.h2a.converter'; minSdk 24; targetSdk 34; versionCode 1; versionName '1.0' }
              sourceSets { main { assets.srcDirs += "$buildDir/templateAssets" } }
          }
          dependencies { implementation 'com.android.tools.build:apksig:8.5.2' }
          tasks.register('copyTemplate', Copy) {
              dependsOn ':template:assembleRelease'
              from project(':template').file('build/outputs/apk/release/template-release-unsigned.apk')
              into "$buildDir/templateAssets"
              rename { 'template.apk' }
          }
          tasks.named('preBuild') { dependsOn 'copyTemplate' }
          EOF_FILE
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application android:label="HTML to APK"
                  android:theme="@android:style/Theme.Material.Light">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p app/src/main/java/com/h2a/converter
          cat > app/src/main/java/com/h2a/converter/MainActivity.java <<'EOF_FILE'
          package com.h2a.converter;

          import android.app.Activity;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.security.keystore.KeyGenParameterSpec;
          import android.security.keystore.KeyProperties;
          import android.widget.*;
          import com.android.apksig.ApkSigner;
          import java.io.*;
          import java.nio.charset.StandardCharsets;
          import java.security.*;
          import java.security.cert.X509Certificate;
          import java.util.*;
          import java.util.zip.*;

          public class MainActivity extends Activity {
              private EditText name;
              private TextView status;
              private byte[] html;
              private File result;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  LinearLayout box = new LinearLayout(this);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setPadding(48, 48, 48, 48);
                  name = new EditText(this);
                  name.setHint("অ্যাপের নাম (সর্বোচ্চ ৩০ অক্ষর)");
                  status = new TextView(this);
                  status.setText("প্রথমে HTML ফাইল বাছাই করুন");
                  Button pick = new Button(this);
                  pick.setText("১. HTML ফাইল বাছাই");
                  pick.setOnClickListener(v -> {
                      Intent i = new Intent(Intent.ACTION_OPEN_DOCUMENT);
                      i.addCategory(Intent.CATEGORY_OPENABLE);
                      i.setType("text/html");
                      startActivityForResult(i, 1);
                  });
                  Button make = new Button(this);
                  make.setText("২. APK তৈরি ও সেভ");
                  make.setOnClickListener(v -> make());
                  box.addView(name);
                  box.addView(pick);
                  box.addView(make);
                  box.addView(status);
                  setContentView(box);
              }

              private void make() {
                  String n = name.getText().toString().trim();
                  if (html == null || n.isEmpty() || n.length() > 30) {
                      status.setText("HTML ফাইল ও ৩০ অক্ষরের মধ্যে নাম দিন");
                      return;
                  }
                  status.setText("তৈরি হচ্ছে...");
                  new Thread(() -> {
                      try {
                          result = build(n);
                          runOnUiThread(() -> {
                              Intent i = new Intent(Intent.ACTION_CREATE_DOCUMENT);
                              i.addCategory(Intent.CATEGORY_OPENABLE);
                              i.setType("application/vnd.android.package-archive");
                              i.putExtra(Intent.EXTRA_TITLE, n + ".apk");
                              startActivityForResult(i, 2);
                          });
                      } catch (Exception e) {
                          runOnUiThread(() -> status.setText("সমস্যা: " + e));
                      }
                  }).start();
              }

              @Override protected void onActivityResult(int req, int res, Intent data) {
                  if (res != RESULT_OK || data == null) return;
                  Uri uri = data.getData();
                  try {
                      if (req == 1) {
                          try (InputStream in = getContentResolver().openInputStream(uri)) {
                              html = read(in);
                          }
                          status.setText("HTML নেওয়া হয়েছে");
                      } else {
                          try (InputStream in = new FileInputStream(result);
                               OutputStream out = getContentResolver().openOutputStream(uri)) {
                              out.write(read(in));
                          }
                          status.setText("APK সেভ হয়েছে");
                      }
                  } catch (Exception e) {
                      status.setText("সমস্যা: " + e);
                  }
              }

              private static byte[] read(InputStream in) throws IOException {
                  ByteArrayOutputStream o = new ByteArrayOutputStream();
                  byte[] buf = new byte[8192];
                  for (int n; (n = in.read(buf)) > 0; ) o.write(buf, 0, n);
                  return o.toByteArray();
              }

              // Replaces a UTF-16 string in the binary manifest with one of equal length
              private static void patch(byte[] data, String from, String to) throws IOException {
                  byte[] a = from.getBytes(StandardCharsets.UTF_16LE);
                  byte[] b = to.getBytes(StandardCharsets.UTF_16LE);
                  int hits = 0;
                  for (int i = 0; i + a.length <= data.length; i++) {
                      int j = 0;
                      while (j < a.length && data[i + j] == a[j]) j++;
                      if (j == a.length) {
                          System.arraycopy(b, 0, data, i, b.length);
                          hits++;
                      }
                  }
                  if (hits == 0) throw new IOException("Template text not found: " + from);
              }

              private File build(String appName) throws Exception {
                  // Same name gives same package, so a rebuilt app installs as an update
                  byte[] h = MessageDigest.getInstance("SHA-256").digest(appName.getBytes(StandardCharsets.UTF_8));
                  StringBuilder id = new StringBuilder("com.h2a.gen.");
                  for (int i = 0; i < 8; i++) id.append((char) ('a' + (h[i] & 255) % 26));
                  StringBuilder label = new StringBuilder(appName);
                  while (label.length() < 30) label.append(' ');

                  File unsigned = new File(getCacheDir(), "unsigned.apk");
                  File signed = new File(getCacheDir(), "signed.apk");
                  Count count = new Count(new FileOutputStream(unsigned));
                  try (ZipInputStream in = new ZipInputStream(getAssets().open("template.apk"));
                       ZipOutputStream out = new ZipOutputStream(count)) {
                      for (ZipEntry e; (e = in.getNextEntry()) != null; ) {
                          if (e.getName().equals("assets/index.html")) continue;
                          byte[] d = read(in);
                          if (e.getName().equals("AndroidManifest.xml")) {
                              patch(d, "com.h2a.gen.aaaaaaaa", id.toString());
                              patch(d, "APPNAME_______________________", label.toString());
                          }
                          put(out, count, e.getName(), d, e.getMethod() == ZipEntry.STORED);
                      }
                      put(out, count, "assets/index.html", html, false);
                  }

                  KeyStore ks = KeyStore.getInstance("AndroidKeyStore");
                  ks.load(null);
                  if (!ks.containsAlias("h2a")) {
                      KeyPairGenerator g = KeyPairGenerator.getInstance("RSA", "AndroidKeyStore");
                      g.initialize(new KeyGenParameterSpec.Builder("h2a", KeyProperties.PURPOSE_SIGN)
                              .setKeySize(2048)
                              .setDigests(KeyProperties.DIGEST_SHA256, KeyProperties.DIGEST_SHA512)
                              .setSignaturePaddings(KeyProperties.SIGNATURE_PADDING_RSA_PKCS1)
                              .build());
                      g.generateKeyPair();
                  }
                  ApkSigner.SignerConfig signer = new ApkSigner.SignerConfig.Builder("h2a",
                          (PrivateKey) ks.getKey("h2a", null),
                          Collections.singletonList((X509Certificate) ks.getCertificate("h2a"))).build();
                  signed.delete();
                  new ApkSigner.Builder(Collections.singletonList(signer))
                          .setInputApk(unsigned).setOutputApk(signed)
                          .setMinSdkVersion(24)
                          .setV1SigningEnabled(false).setV2SigningEnabled(true)
                          .build().sign();
                  return signed;
              }

              private static void put(ZipOutputStream out, Count count, String name, byte[] d, boolean stored)
                      throws IOException {
                  ZipEntry e = new ZipEntry(name);
                  if (stored) {
                      CRC32 crc = new CRC32();
                      crc.update(d);
                      e.setMethod(ZipEntry.STORED);
                      e.setSize(d.length);
                      e.setCompressedSize(d.length);
                      e.setCrc(crc.getValue());
                      out.flush();
                      long start = count.n + 30 + name.getBytes(StandardCharsets.UTF_8).length;
                      int pad = (int) ((4 - start % 4) % 4);
                      if (pad > 0) {
                          byte[] extra = new byte[4 + pad]; // 4-byte header keeps the same alignment
                          extra[0] = 0x35;
                          extra[1] = (byte) 0xd9;
                          extra[2] = (byte) pad;
                          e.setExtra(extra);
                      }
                  }
                  out.putNextEntry(e);
                  out.write(d);
                  out.closeEntry();
              }

              private static class Count extends FilterOutputStream {
                  long n;
                  Count(OutputStream o) { super(o); }
                  @Override public void write(int b) throws IOException { out.write(b); n++; }
                  @Override public void write(byte[] b, int off, int len) throws IOException {
                      out.write(b, off, len);
                      n += len;
                  }
              }
          }
          EOF_FILE
      - name: Build
        run: gradle --no-daemon :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: html-to-apk
          path: app/build/outputs/apk/debug/app-debug.apk
