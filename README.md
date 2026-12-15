name: Build PIYAS AI APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Setup Java 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Fix Maven Central 429 Rate Limit
        run: |
          mkdir -p ~/.gradle/init.d
          cat << 'EOF' > ~/.gradle/init.d/mirror.gradle
          allprojects {
            repositories {
              all { ArtifactRepository repo ->
                if (repo instanceof MavenArtifactRepository && repo.url.toString().contains("repo.maven.apache.org")) {
                  repo.url = "https://maven-central.storage-download.googleapis.com/maven2/"
                }
              }
            }
          }
          EOF

      - name: Unzip Web App into www/
        run: |
          ZIP_FILE=$(ls *_APK_Ready.zip 2>/dev/null | head -n 1)
          if [ -z "$ZIP_FILE" ]; then
            echo "No *_APK_Ready.zip found!"
            exit 1
          fi
          mkdir -p www
          unzip -o "$ZIP_FILE" -d www/

      - name: Setup Capacitor Android
        run: |
          npm init -y
          npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
          npx cap init "PIYAS AI" "com.piyas.ai" --web-dir=www
          npx cap add android
          npx cap sync android

      - name: Inject Native AndroidTTS, AndroidSTT & AndroidDownload
        run: |
          MAIN_JAVA=$(find android/app/src/main/java -name "MainActivity.java" | head -n 1)
          PKG_LINE=$(head -n 1 "$MAIN_JAVA")
          cat << EOF > "$MAIN_JAVA"
          $PKG_LINE

          import android.Manifest;
          import android.content.ContentValues;
          import android.content.Intent;
          import android.content.pm.PackageManager;
          import android.net.Uri;
          import android.os.Build;
          import android.os.Bundle;
          import android.os.Environment;
          import android.provider.MediaStore;
          import android.speech.RecognitionListener;
          import android.speech.RecognizerIntent;
          import android.speech.SpeechRecognizer;
          import android.speech.tts.TextToSpeech;
          import android.util.Base64;
          import android.webkit.JavascriptInterface;
          import android.webkit.WebSettings;
          import android.webkit.WebView;
          import androidx.core.app.ActivityCompat;
          import androidx.core.content.ContextCompat;
          import com.getcapacitor.BridgeActivity;
          import java.io.File;
          import java.io.FileOutputStream;
          import java.io.OutputStream;
          import java.util.ArrayList;
          import java.util.Locale;

          public class MainActivity extends BridgeActivity {
              private TextToSpeech tts;
              private SpeechRecognizer speechRecognizer;

              @Override
              public void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  if (ContextCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
                      ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.RECORD_AUDIO}, 101);
                  }
                  tts = new TextToSpeech(this, status -> {
                      if (status == TextToSpeech.SUCCESS) {
                          tts.setLanguage(new Locale("bn", "BD"));
                          tts.setSpeechRate(0.95f);
                          tts.setPitch(1.0f);
                      }
                  });
                  WebView webView = getBridge().getWebView();
                  WebSettings settings = webView.getSettings();
                  settings.setMediaPlaybackRequiresUserGesture(false);
                  webView.addJavascriptInterface(new NativeBridge(), "AndroidTTS");
                  webView.addJavascriptInterface(new NativeSTT(), "AndroidSTT");
                  webView.addJavascriptInterface(new NativeDownload(), "AndroidDownload");
              }

              public class NativeBridge {
                  @JavascriptInterface
                  public void speak(String text) {
                      runOnUiThread(() -> {
                          if (tts != null) tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "piyas_tts");
                      });
                  }
                  @JavascriptInterface
                  public void stop() {
                      runOnUiThread(() -> {
                          if (tts != null) tts.stop();
                      });
                  }
              }

              public class NativeSTT {
                  @JavascriptInterface
                  public void startListening() {
                      runOnUiThread(() -> {
                          try {
                              if (speechRecognizer != null) speechRecognizer.destroy();
                              speechRecognizer = SpeechRecognizer.createSpeechRecognizer(MainActivity.this);
                              Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
                              intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
                              intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, "bn-BD");
                              speechRecognizer.setRecognitionListener(new RecognitionListener() {
                                  public void onReadyForSpeech(Bundle params) {}
                                  public void onBeginningOfSpeech() {}
                                  public void onRmsChanged(float rmsdB) {}
                                  public void onBufferReceived(byte[] buffer) {}
                                  public void onEndOfSpeech() {}
                                  public void onError(int error) {
                                      getBridge().getWebView().evaluateJavascript("window.onAndroidSTTError && window.onAndroidSTTError(" + error + ")", null);
                                  }
                                  public void onResults(Bundle results) {
                                      ArrayList<String> matches = results.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
                                      String txt = (matches != null && !matches.isEmpty()) ? matches.get(0).replace("'", "\\\\'") : "";
                                      getBridge().getWebView().evaluateJavascript("window.onAndroidSTTResult && window.onAndroidSTTResult('" + txt + "')", null);
                                  }
                                  public void onPartialResults(Bundle partialResults) {}
                                  public void onEvent(int eventType, Bundle params) {}
                              });
                              speechRecognizer.startListening(intent);
                          } catch (Exception e) {}
                      });
                  }
              }

              public class NativeDownload {
                  @JavascriptInterface
                  public void saveFile(String filename, String base64Data, String mimeType) {
                      try {
                          byte[] data = Base64.decode(base64Data, Base64.DEFAULT);
                          if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                              ContentValues values = new ContentValues();
                              values.put(MediaStore.Downloads.DISPLAY_NAME, filename);
                              values.put(MediaStore.Downloads.MIME_TYPE, mimeType);
                              values.put(MediaStore.Downloads.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS);
                              Uri uri = getContentResolver().insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, values);
                              if (uri != null) {
                                  try (OutputStream out = getContentResolver().openOutputStream(uri)) {
                                      out.write(data);
                                  }
                              }
                          } else {
                              File dir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS);
                              File file = new File(dir, filename);
                              try (FileOutputStream fos = new FileOutputStream(file)) {
                                  fos.write(data);
                              }
                          }
                      } catch (Exception e) {}
                  }
              }
          }
          EOF

      - name: Build Debug APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug --max-workers=2 --no-daemon

      - name: Upload APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: PIYAS-AI-app-debug
          path: android/app/build/outputs/apk/debug/app-debug.apk
          
