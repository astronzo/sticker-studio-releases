# Changelog — Sticker Studio (`it.stickerstudio.whatsapp`)

## [1.1.9] - 2026-12-04
- **Centro Versioni, Changelog & Punti di Ripristino In-App**: aggiunta sezione dedicata in `PacksScreen` (accessibile dalla TopAppBar e dal pannello aggiornamenti) per consultare tutte le release GitHub, leggere i changelog, scaricare/installare qualsiasi versione (incluso il **Punto di Ripristino `v1.1.8`**), salvare backup APK locali offline ed esportare APK in `Download/StickerStudio`.
- **FileProvider**: abilitata esposizione sicura della cartella `filesDir/restore_points/` in `file_paths.xml`.
- **Documentazione Handoff IA**: creata cartella `docs/` con `HANDOFF_FOR_AI.md`, `CHANGELOG.md` e `KNOWN_ISSUES_AND_FIXES.md`.

## [1.1.8] - 2026-12-04 **(Punto di Ripristino Stabile Pre-Handoff)**
- **Compatibilità reale WhatsApp Android (`<= 950 KB`)**: `WaNativeClient` comprime automaticamente Audio (`<= 900 KB` Ogg/Opus con floor dinamico fino a `6 kbps` e verifica dimensione reale) e WebP (`<= 900 KB` con FPS adattivi e merge frame di sicurezza in `VideoStickerEngine`) evitando che WhatsApp Android mostri sticker trasparenti e `"Impossibile riprodurre il suono dello sticker"`.
- **Progress Bar Invio in Tempo Reale (`0% → 100%`)**: aggiunto endpoint `WaGetSendProgress` in `wa-native/main.go` + JNI `wa_bridge_jni.cpp`, polling live in `WaNativeClient` e `LinearProgressIndicator` con percentuale e fase corrente in `WhatsAppSendSheet`.
- **Ottimizzazione probe WebP**: `WebpContainerUtils.probeWebpDurationMs` legge i chunk `ANMF` in streaming (~2 ms senza decodificare i pixel).

## [1.1.7] - 2026-12-04
- **Fix blocco audio 12 minuti**: eliminati i polling `dequeueInputBuffer(10_000L)` / `dequeueOutputBuffer(10_000L)` in `AudioEngine` e introdotto `transcodeFileToOggOpusStreaming` a 48 kHz con memoria O(1).
- **DSP Audio più leggero**: `AudioDspProcessor` convertito da `DoubleArray` a `FloatArray` (dimezzata la RAM su tracce lunghe).
- **Retag WebP in streaming**: introdotto `WebpContainerUtils.retagWebpFile` (buffer 64 KB) + `sha256Base64(File)`.
- **Timeout upload WhatsApp estesi**: portati a `180s` (Sound Sticker) e `120s` (Plain Sticker) in `wa-native/main.go`.
- **Sincronizzazione YouTube on Save**: in `StickerCreatorScreen`, l'audio grezzo da YouTube viene convertito subito in Ogg/Opus pulito rispettando il trim video.

## [1.1.6] - 2026-12-04
- **Fix crash 100% al salvataggio sticker lunghi**: `StickerRepository.addStickerToPack` evita `readBytes()` / `retagWebp()` in RAM su WebP > 2 MB (usa `copyTo`), legge solo `4096` byte di header per `LibWebP.nativeGetInfo` e usa `ImageDecoder` ridimensionato 96x96 per l'icona del pack.

## [1.1.5] - 2026-12-04
- **Fix crash OutOfMemoryError al 92%**: introdotto `WebpContainerUtils.buildAnimatedWebpToFile` per scrivere il contenitore WebP direttamente su disco via `BufferedOutputStream` invece di allocare tutto il file in RAM.

## [1.1.4] - 2026-12-04
- **Fix blocco "Preparazione audio..." su YouTube lunghi (14+ min)**: allegata subito la traccia audio scaricata senza ricodifica sincrona bloccante durante l'importazione.

## [1.1.3] - 2026-12-04
- **Fix crash importazione video/YouTube**: migliorata gestione downloader CDN, sample rate adattivo `16/24/48 kHz` anti-OOM su audio lunghi, `OnErrorListener` su `VideoView` e catch `Throwable` in `loadVideoFile`.

## [1.1.2] - 2026-12-04
- Priorità automatica traccia audio **Italiano** + selettore lingua in importazione YouTube.
- Modalità automatica Sound Sticker ad alta qualità su importazione YouTube.
- Barra salvataggio lineare (eliminato loop al 100%).
- **Motion Studio UI stile Alight Motion** ridisegnata con dock a schede, Touch Pad Sposta/Trasforma, diamanti keyframe, grafico curve Bezier e libreria Effetti.

## [1.1.1] - 2026-12-04
- Download YouTube parallelo a 4 thread e cache persistente 24h.
- Modello matematico Rate-Distortion log-lineare + codifica frame parallela multi-core in `VideoStickerEngine`.

## [1.1.0] - 2026-12-04
- Importatore YouTube completo (video, audio e sottotitoli sincronizzati ON/OFF).
- Motion Studio stile Alight Motion (timeline multi-traccia, keyframe, Bezier, parenting, blend modes, effetti).
- Creazione/rinomina pack personalizzati e campanellina notifiche aggiornamenti.

## [1.0.10] - 2026-12-03
- Ricerca audio online multi-motore (`MyInstants` + `Wikimedia Commons` + `Archive.org`) con paginazione infinita e skeleton, auto-trim su 1 ripetizione dello sticker e avviso durata.

## [1.0.9] - 2026-12-03
- Fix salvataggio GIF (`Failed to instantiate extractor`), UI Audio Studio ripulita (Impostazioni Avanzate collassabili, rimozione Audio FX, maniglie trim più grandi, anteprima Play/Stop online, pulsante unico Importa Sticker, matrice ordinata per risoluzione/FPS).

## [1.0.8] - 2026-12-03
- Fix `clipToBounds` in griglia, paginazione fino a 500 elementi, long-press pop-up (`Utilizza / + Audio / Modifica`), riproduzione loop nell'editor.

## [1.0.7] - 2026-12-03
- Browser full-screen GIPHY/Tenor (GIF, Sticker, Emoji, Testo), trending automatici e animazioni loop in griglia.

## [1.0.6] - 2026-12-03
- Zoom/Pan/Rotazione con snap, Gomma e Gomma Magica con mirino e offset, Testo live con 100+ font, persistenza sticker tra update.

## [1.0.0 - 1.0.5] - 2026-12-03
- Release iniziale con tutorial interattivo, Audio Studio DSP, StickerContentProvider WhatsApp e auto-updater GitHub Releases.
