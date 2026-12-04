# Problemi Noti & Idee Tecniche di Risoluzione

Questo file raccoglie i bug/limiti attualmente aperti o critici e le piste concrete su cui lavorare per risolverli.

---

## 1. [PRIORITÀ ALTA] Sound Sticker lunghi su WhatsApp: qualità bassa + interruzione audio dopo tot secondi

### Sintomo osservato (su `v1.1.8`)
Quando l'utente invia un Sound Sticker molto lungo (es. 2 minuti `120s` o 14 minuti `881s` da YouTube):
1. Lo sticker arriva ed è finalmente visibile e udibile (non è più bianco/rotto come in `v1.1.7`), **MA**:
   - **La qualità video e audio è molto degradata** (su clip da 14 minuti scende a ~128px @ 1 fps e audio ~6-8 kbps Opus).
   - **L'audio si ferma dopo tot secondi** su WhatsApp Android anziché riprodurre tutti i 2/14 minuti.

### Analisi tecnica delle cause
Ci sono **due fattori distinti** che causano questo comportamento lato client WhatsApp Android:

1. **Taglio / Durata massima lato WhatsApp Android player (`AudioStickerMessage`)**:
   - L'app WhatsApp Android riproduce il suono di un `AudioStickerMessage` (probabilmente sincronizzato con il loop/durata del player sticker interno o con un cap client-side nell'audio-sticker `MediaPlayer`/`ExoPlayer` di ~10-30 secondi, oppure legato al ciclo dell'animazione WebP).
   - Inoltre, quando `WaNativeClient` comprime 881 secondi sotto i `900 KB`, il WebP scende a `128x128 @ 1 fps` e l'audio scende a `6–8 kbps`: su bitrate così bassi alcuni encoder `c2.android.opus.encoder` possono anche produrre frame silenziosi/corrotti o pacchetti con metadati `preSkip`/granule non graditi dopo un certo offset, oppure WhatsApp stesso tronca il playback dopo N secondi.

2. **Collo di bottiglia dei ~`950 KB` del `StickerMessage` WebP**:
   - In `v1.1.7` (quando caricavamo > 1 MB WebP + 5.3 MB Audio) WhatsApp Android mostrava **box completamente trasparente** (`"Impossibile visualizzare le informazioni dello sticker"` + `"Impossibile riprodurre il suono dello sticker"`).
   - Questo dimostra che almeno **uno o entrambi** tra `StickerMessage` (`MediaImage`) e `AudioMessage` (`MediaAudio`) hanno un tetto rigido lato downloader dell'app WhatsApp Android (~`1 MB` sul `StickerMessage`, o ~`1 MB` su entrambi).

### Idee concrete da testare per risolvere / aggirare il problema
1. **Isolare il limite esatto con test A/B controllati su WhatsApp**:
   - Test A: WebP animato corto/nitido in loop (`<= 500 KB`, 3-6 secondi a `384px` o `512px` @ `15-20 fps`, che su WhatsApp si ripete in loop all'infinito!) + **Audio `120s` ad alta qualità (`48-56 kbps`, ~800 KB)** -> verifica se WhatsApp riproduce tutti i 120s quando il WebP è < 500 KB, oppure se WhatsApp tronca comunque l'audio di `AudioStickerMessage` a 10s/30s!
   - Test B: Se WebP < 500 KB + Audio **1.5 MB - 5 MB (`48 kbps`)**: in `v1.1.7` fallirono insieme; non abbiamo ancora isolato se WhatsApp accetta `WebP <= 500 KB` + `Audio 3-5 MB` (ricorda che `MediaAudio` normale in chat arriva fino a `16 MB`!). **Se `AudioMessage` dentro `AudioStickerMessage` usa lo stesso downloader audio fino a 16 MB ed era solo il `StickerMessage > 1 MB` a far fallire tutto in `v1.1.7`**, allora mantenendo il WebP nitido `< 900 KB` si può lasciare l'audio a **`48-64 kbps` fino a 16 MB**! Questa è la **prima verifica** da fare in `WaNativeClient.kt` (`WA_ANDROID_MAX_STICKER_BYTES = 950_000L` per WebP, testando `audioMaxBytes = 5_500_000L`!).
2. **Se WhatsApp Android tronca davvero l'audio dei Sound Sticker dopo ~10-30s**:
   - **Opzione 1 (Suddivisione automatica in capitoli/sequenza "Story Stickers")**: spezzare automaticamente un video da 2-15 minuti in N micro-Sound-Sticker consecutivi da `10-20s` ciascuno ad **alta qualità** (`512px @ 15fps`, `64 kbps` Opus, tutti `< 900 KB`) inviati in sequenza o salvati come serie numerata!
   - **Opzione 2 (Video Quadrato "Fake Sticker" MP4 / GIF con Audio / PTT sincronizzato)**:
     - Esporre direttamente nel foglio di invio WhatsApp (`WhatsAppSendSheet`) un pulsante **"Invia come Video Sticker 512x512 HD (Audio Completo)"** usando `cli.Upload(..., whatsmeow.MediaVideo)` (`waE2E.VideoMessage`) con `SoundStickerMp4Exporter` (512x512 H.264 + AAC ad alta qualità fino a 16 MB -> zero limite 1 MB, zero limite 10s/30s su WhatsApp Android, qualità perfetta!), oppure invio combinato **Sticker animato + Nota Vocale (`PTT = true` `AudioMessage` fino a 16 MB)** se l'utente vuole comunque il formato sticker + traccia intera!
3. **Migliorare qualità visiva del WebP sotto 900 KB**:
   - Quando un video dura > 30s e deve stare sotto ~900 KB come WebP, invece di comprimere l'intera timeline a `128px @ 1 fps`, l'app può usare una **clip loop ad alta definizione (`6-10s` a `320-384px @ 15 fps`)** o frame delta/keyframe intelligenti così lo sticker appare sempre nitido e fluido.
   - Inoltre, `VideoStickerEngine` attualmente codifica ogni frame come intra indipendente (`LibWebP.nativeEncodeStill` -> VP8/VP8L); usando **inter-frame blending / crop delta (`WebPAnimEncoder` di `libwebp/src/mux/anim_encode.c`, già presente nel tree C++!)** invece di soli keyframe completi, la dimensione scende del **40%–70%** a parità di qualità visiva e FPS! Integrare `WebPAnimEncoder` in `webp_jni.cpp` darebbe un salto enorme di qualità per `<= 950 KB`.

---

## 2. Altri Bug / Miglioramenti da Verificare

### A. Downgrade APK in-place su Android (`INSTALL_FAILED_VERSION_DOWNGRADE`)
- **Stato**: Android impedisce l'installazione diretta tramite PackageInstaller di un APK con `versionCode` inferiore a quello attualmente installato.
- **Soluzione parziale in `v1.1.9`**: il Centro Versioni & Ripristino consente di esportare l'APK della versione desiderata in `Download/StickerStudio/` (e avvisa di esportare prima i pack in ZIP se si disinstalla per fare downgrade).
- **Miglioramento futuro**: aggiungere pulsante **"Esporta tutti i Pack in Backup Unico"** in `PacksScreen` + guida auto-ripristino al riavvio dopo reinstallazione.

### B. `OggOpusWriter` su dispositivi con encoder Opus anomali o bitrate < 12 kbps
- **Stato**: alcuni device OEM clampano `KEY_BIT_RATE` di `c2.android.opus.encoder` a minimo ~12-16 kbps.
- **Idea**: integrare `libopus` nativo in CMake (`app/src/main/cpp/`) come encoder Opus deterministico cross-device (eliminando differenze tra implementazioni OEM di `MediaCodec`, garantendo frame esatti a 6-96 kbps VBR/CBR e qualità vocale SILK superiore).

### C. Test end-to-end `SoundStickerMp4Exporter` su clip > 60s
- **Stato**: `SoundStickerMp4Exporter.kt` ha attualmente `MAX_DURATION_MS = 60_000L` (riga 40).
- **Fix facile**: alzare `MAX_DURATION_MS` fino a `900_000L` (15 min) con bitrate audio/video adattivo (`<= 15.5 MB`) se usato per export/invio diretto HD su WhatsApp.

### D. Warning Kotlin minore in `WhatsAppHubSheet.kt`
- In `WhatsAppHubSheet.kt:294` il compilatore segnala `Condition is always 'true'` su `if (busy && sticker != null)` perché è già dentro `if (sticker != null ...)`. Pulibile in qualsiasi refactoring.
