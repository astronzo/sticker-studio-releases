# Sticker Studio (`it.stickerstudio.whatsapp`) — Guida di Continuità per la Prossima IA

> **Importante**: questo documento serve a darti il 100% del contesto tecnico, delle scelte architetturali, dei comandi esatti di build/firma/pubblicazione e delle regole da non rompere, così da poter riprendere il lavoro senza regressioni.

---

## 1. Posizione Progetto & Struttura Cartelle

- **Root App Android**: `d:\Antigravity\Traduttore parmigiano\whatsapp-sticker-studio\`
- **Bridge Go nativo (`whatsmeow`)**: `d:\Antigravity\Traduttore parmigiano\whatsapp-sticker-studio\wa-native\`
  - Sorgenti Go: `main.go`, `message.go`, `build_android.ps1`
  - Librerie compilate risultanti: `app\src\main\jniLibs\{arm64-v8a,armeabi-v7a,x86_64}\libwa_native.so`
- **C++ JNI & libwebp**: `app\src\main\cpp\`
  - `wa_bridge_jni.cpp` (carica `libwa_native.so` via `dlopen`/`dlsym` ed espone `WaNativeBridge`)
  - `webp_jni.cpp` + `libwebp/` (encoding frame e info WebP nativo)
- **Codice Kotlin Jetpack Compose**: `app\src\main\java\it\stickerstudio\whatsapp\`
  - `data/StickerRepository.kt`: persistenza locale dei pack su `filesDir/packs/<id>/` + `index.json` + export/import ZIP.
  - `media/`:
    - `VideoStickerEngine.kt`: decodifica hardware video (`MediaExtractor` + `MediaCodec` + OpenGL `GlVideoFrameCompositor`), GIF (`Movie`), WebP (`LibWebP`), Rate-Distortion log-lineare, budget 500 KB / 950 KB / 15 MB, encoding multi-thread per frame e container `WebpContainerUtils`.
    - `AudioEngine.kt` + `OggOpusWriter.kt` + `AudioDspProcessor.kt`: analisi waveform, DSP float (noise gate, biquad EQ, compressore/limiter, normalizzazione peak, fade), transcoder **streaming Ogg/Opus 48 kHz** (`transcodeFileToOggOpusStreaming`) e fallback AAC M4A.
    - `WebpContainerUtils.kt`: costruzione chunk EXIF WhatsApp (`0x5741 "WA"` con `sound-sha256`), scrittura container RIFF in streaming (`buildAnimatedWebpToFile`, `retagWebpFile`), lettore veloce durata `ANMF` (`probeWebpDurationMs`).
    - `YouTubeImporter.kt`: basato su `NewPipeExtractor v0.27.1` + OkHttp; seleziona traccia audio italiana/originale, scarica video/audio in parallelo a 4 thread (con fallback single-stream se il CDN rifiuta Range), cache su disco per 24h, parser sottotitoli sincronizzati.
    - `OnlineMediaSearch.kt`: ricerca multi-motore GIF/Sticker/Audio (Tenor/Giphy, MyInstants, Wikimedia Commons, Archive.org) con paginazione fino a 500 elementi e cache anteprime.
    - `SoundStickerMp4Exporter.kt`: esportazione opzionale MP4 H.264 + AAC quadrato (con audio ad alta qualità e durata fino a 60s+, estendibile).
    - `MotionModels.kt` / `MotionCompositor.kt`: motore keyframe/curve Bezier, effetti (Shake, Beat Pulse, Wave, RGB Split, Glow, Blur, Hue Shift), parenting, forme vettoriali e sottotitoli stile Alight Motion.
  - `ui/screens/`:
    - `PacksScreen.kt`: lista pack, aggiunta a WhatsApp (`StickerContentProvider`), campanellina aggiornamenti, **Centro Versioni & Punti di Ripristino**.
    - `PackDetailScreen.kt`: griglia sticker del pack, riproduzione audio in app, apertura `WhatsAppSendSheet`, export MP4.
    - `StickerCreatorScreen.kt`: import immagine/video/GIF/YouTube, editor statico + gomma/zoom/testo, collegamento a `MotionStudioScreen` e `AudioStudioScreen`.
    - `AudioStudioScreen.kt`: waveform, trim, impostazioni avanzate sync A/V e catena DSP/Mastering.
    - `MotionStudioScreen.kt`: UI stile Alight Motion con dock a schede, timeline multi-traccia, playhead, diamanti keyframe, grafico curve Bezier e libreria effetti.
    - `WhatsAppHubSheet.kt`: pairing 8 cifre WhatsApp, lista contatti/chat, invio Sound Sticker con **Progress Bar in tempo reale (`0% → 100%`)**.
  - `whatsapp/`:
    - `WaNativeClient.kt`: wrapper Kotlin sopra `WaNativeBridge`, polling `nativeGetSendProgress()`, auto-fit WebP/Audio.
    - `StickerContentProvider.kt`: `ContentProvider` ufficiale WhatsApp Sticker Pack.
    - `WaPairingService.kt`: foreground service durante pairing 8 cifre.
  - `update/AppUpdater.kt`: check/download/install da GitHub Releases (`astronzo/sticker-studio-releases`), notifiche campanellina, lista tutte le release + changelog, salvataggio/ripristino APK locali ed export in `Download/StickerStudio`.
- **Documentazione & Ripristino**:
  - `docs/`: `HANDOFF_FOR_AI.md`, `CHANGELOG.md`, `KNOWN_ISSUES_AND_FIXES.md`
  - `restore_points/`: contiene il backup binario `StickerStudio-v1.1.8.apk` (punto di ripristino stabile prima dell'handoff)

---

## 2. Ambiente di Build, Firma e Pubblicazione (Windows)

### Variabili e Strumenti Verificati
- **Java JDK**: `C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot` (`JAVA_HOME`)
- **Android SDK**: `$env:LOCALAPPDATA\Android\Sdk` (`ANDROID_HOME`)
- **Android NDK**: `$env:LOCALAPPDATA\Android\Sdk\ndk\27.2.12479018`
- **apksigner**: `$env:LOCALAPPDATA\Android\Sdk\build-tools\35.0.0\apksigner.bat`
- **Go**: `go version go1.27.4 windows/amd64`
- **GitHub CLI**: `C:\Program Files\GitHub CLI\gh.exe` (autenticato come `astronzo`, repo rilasci: `astronzo/sticker-studio-releases`)

### Comandi Esatti
1. **Se modifichi `wa-native/*.go`** (ricordati di aggiornare `wa_bridge_jni.cpp` se cambi/aggiungi symbol C):
   ```powershell
   powershell -ExecutionPolicy Bypass -File "d:\Antigravity\Traduttore parmigiano\whatsapp-sticker-studio\wa-native\build_android.ps1"
   ```
   *(Compila `arm64-v8a`, `armeabi-v7a`, `x86_64` con `-Wl,-z,max-page-size=16384` per supporto 16KB page size Android 15+.)*

2. **Test unitari + Build APK Release**:
   > **Attenzione**: incrementare SEMPRE `versionCode` e `versionName` in `app\build.gradle.kts` prima della build (`debug` signingConfig è usato anche per `release`, quindi gli aggiornamenti sovrascrivono l'app senza cambiare firma!).
   ```powershell
   $env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot"
   $env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
   Set-Location "d:\Antigravity\Traduttore parmigiano\whatsapp-sticker-studio"
   .\gradlew.bat testReleaseUnitTest assembleRelease --no-daemon
   ```

3. **Verifica firma e pubblicazione su GitHub Releases**:
   ```powershell
   Copy-Item "app\build\outputs\apk\release\app-release.apk" "StickerStudio.apk" -Force
   & "$env:LOCALAPPDATA\Android\Sdk\build-tools\35.0.0\apksigner.bat" verify "StickerStudio.apk"
   & "C:\Program Files\GitHub CLI\gh.exe" release create "vX.Y.Z" "StickerStudio.apk" --repo "astronzo/sticker-studio-releases" --title "vX.Y.Z" --notes "Note release..."
   ```

---

## 3. Regole Critiche & Trappole già Risolte (NON Reintrodurle!)

1. **MAI caricare WebP lunghi in RAM con `readBytes()` + `retagWebp()`**:
   - WebP da 5-15 minuti generano OOM istantanei.
   - Usa sempre `WebpContainerUtils.buildAnimatedWebpToFile(...)`, `WebpContainerUtils.retagWebpFile(...)`, `WebpContainerUtils.probeWebpDurationMs(...)` e in `StickerRepository.addStickerToPack` leggi solo i primi `4096` byte per `LibWebP.nativeGetInfo`.
2. **MAI usare `dequeueInputBuffer(10_000L)` / `dequeueOutputBuffer(10_000L)` singoli nei loop `MediaCodec` audio**:
   - Su 15 minuti di audio, 10 ms di timeout per frame causano un blocco di ~12 minuti!
   - Usa sempre drain non bloccante `0L` con attesa breve (`2_000L`) solo quando il codec è davvero fermo, come in `AudioEngine.transcodeFileToOggOpusStreaming`.
3. **Ogg/Opus RFC 7845 misura SEMPRE `preSkip` e `granulePos` a 48.000 Hz**:
   - Anche se decodifichi a sample rate diversi, ricampiona a `48_000 Hz` prima dell'encoder Opus + `OggOpusWriter` (960 sample = 20 ms = 960 granule ticks).
4. **Doppia firma WhatsApp: Pack Importer vs Direct `whatsmeow` Send**:
   - I **Pack aggiunti tramite Intent (`StickerContentProvider`)** hanno limiti rigidi di WhatsApp Android (`100 KB` statico, `500 KB` animato, max 10s, NO audio ufficiale nei pack).
   - L'**Invio Diretto Sound Sticker (`wa-native`, `AudioStickerMessage` campo 134 -> `StickerMessage` + `AudioMessage` campo 26)** viaggia su rete E2E: i server CDN accettano fino a `16 MB`, **MA l'app WhatsApp Android client** rifiuta di scaricare/mostrare `AudioStickerMessage` con blob WebP o Audio oltre **~1 MB (`960 KB`)** (mostra box trasparente + `"Impossibile visualizzare le informazioni dello sticker"` + `"Impossibile riprodurre il suono dello sticker"`). Vedi `KNOWN_ISSUES_AND_FIXES.md` per i dettagli su come investigare qualità & durata!
5. **YouTube `Range` & Lingua Audio**:
   - Non usare `RandomAccessFile` + header `Range` se non gestisci i casi in cui CDN YouTube restituisce 200 o blocca chunk; mantieni la selezione lingua prioritaria Italiano (`it`) -> Originale in `YouTubeImporter.kt`.
6. **FileProvider**:
   - Ogni nuova sottocartella in `filesDir` usata per condividere/installare file deve essere dichiarata in `app/src/main/res/xml/file_paths.xml`.

---

## 4. Punti di Ripristino

- **GitHub Release stabile pre-handoff**: `v1.1.8` (`https://github.com/astronzo/sticker-studio-releases/releases/tag/v1.1.8`)
- **Backup locale APK su PC**: `d:\Antigravity\Traduttore parmigiano\whatsapp-sticker-studio\restore_points\StickerStudio-v1.1.8.apk`
- **Sezione In-App**: Dalla schermata principale (`PacksScreen`), il pulsante **Cronologia / Versioni** (e la campanellina aggiornamenti) apre il pannello completo **Versioni, Changelog & Punti di Ripristino** con download diretto di qualsiasi release da GitHub, salvataggio/ripristino APK locale offline ed export nella cartella `Download/StickerStudio` del telefono (utile se Android blocca un downgrade in-place).
