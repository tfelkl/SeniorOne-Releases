# SeniorOne – Hinweise zu Drittanbieterbestandteilen

Die App enthält unter anderem die folgenden unveränderten Bibliotheken (direkte und transitive Android-Laufzeitabhängigkeiten). Ihre jeweiligen Lizenzen bleiben bestehen. Die App selbst wird dadurch nicht unter Apache-2.0 oder einer anderen Open-Source-Lizenz gestellt.

## Bibliotheken
- AndroidX Core, Lifecycle, Annotation, Collection, Concurrent, VersionedParcelable, Arch Core und Media3/ExoPlayer: Copyright Android Open Source Project und jeweilige Mitwirkende. Apache-2.0. Quellen: https://android.googlesource.com/platform/frameworks/support/ und https://github.com/androidx/media.
- Kotlin Standard Library und JetBrains Annotations: Copyright JetBrains s.r.o. und jeweilige Mitwirkende; Apache-2.0. Quellen: https://github.com/JetBrains/kotlin und https://github.com/JetBrains/java-annotations.
- Guava und failureaccess: Copyright Google LLC und jeweilige Mitwirkende; Apache-2.0; https://github.com/google/guava. Die listenablefuture-Dummy-Abhängigkeit verhindert Dubletten und enthält keinen eigentlichen Laufzeitcode.
Die exakt aufgelöste Liste ist im beigefügten Laufzeitinventar angegeben. Der vollständige Apache-Lizenztext steht in Apache-2.0.txt.

## Sprachansagen
228 feste deutsch- und persischsprachige Ansagen wurden lokal mit Piper 1.3.0 synthetisiert. Die App enthält weder Piper-Binärdateien noch Modellgewichte. Keine Nutzerdaten waren Eingaben.
- Deutsch: Kerstin, deutsche weibliche Stimme. CC0-Datensatz, MIT-Modellsammlung: https://github.com/rhasspy/dataset-voice-kerstin und https://huggingface.co/rhasspy/piper-voices/blob/5512791644e2148e4be301d4c7fc2a4bf51a5057/de/de_DE/kerstin/low/MODEL_CARD. Modell SHA-256 d352a7641892cebf2903859af94e9ba81a141110215fe3943bcda7f7da401b7a.
- Persisch: Ganji, CC0-Datensatz, MIT-Modellsammlung: https://huggingface.co/rhasspy/piper-voices/blob/3cc32fd004ef9552c85a1fb7c17732657fe237b2/fa/fa_IR/ganji/medium/MODEL_CARD. Modell SHA-256 6a98504bb77dc2fd3a863c977d37e67a6a525fdf661917385d569a3ff78e6cae.
- CC0: https://creativecommons.org/publicdomain/zero/1.0/; MIT: https://opensource.org/license/mit.

## Geräusche
- Amada44: Sound Effect - Door Bell.ogg (Türklingel), https://commons.wikimedia.org/wiki/File:Sound_Effect_-_Door_Bell.ogg – CC0.
- Jidanni: Bird call with so-called separated chirps.ogg (Vogel), https://commons.wikimedia.org/wiki/File:Bird_call_with_so-called_separated_chirps.ogg – CC0.
- Broadbeer: George vuf 1996.ogg (Hund), https://commons.wikimedia.org/wiki/File:George_vuf_1996.ogg – Public Domain, weltweite Freigabe.
- ZooFari: Water drops dripping.ogg (Wasser), https://commons.wikimedia.org/wiki/File:Water_drops_dripping.ogg – CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/. Bearbeitet: Ausschnitt bis zu vier Sekunden, Mono 22.050 Hz, Lautstärke 0,7; der bearbeitete Wasser-Clip game_sound_water.ogg wird unter CC BY-SA 3.0 bereitgestellt. Keine Übertragung dieser Lizenz auf unabhängigen App-Code.
Alle vier Aufnahmen sind in der App als gekürzte/angepasste Ogg-Vorbis-Töne gespeichert. Keine Titel oder Musikausschnitte wurden übernommen.

## Exakte Laufzeitabhängigkeiten
- androidx.core:core:1.9.0 – Apache-2.0
- androidx.annotation:annotation:1.3.0 – Apache-2.0
- androidx.annotation:annotation-experimental:1.3.0 – Apache-2.0
- org.jetbrains.kotlin:kotlin-stdlib:1.7.10 – Apache-2.0
- org.jetbrains.kotlin:kotlin-stdlib-common:1.7.10 – Apache-2.0
- org.jetbrains:annotations:13.0 – Apache-2.0
- androidx.collection:collection:1.0.0 – Apache-2.0
- androidx.concurrent:concurrent-futures:1.0.0 – Apache-2.0
- com.google.guava:listenablefuture:9999.0-empty-to-avoid-conflict-with-guava – empty conflict-avoidance artifact (Guava group)
- androidx.lifecycle:lifecycle-runtime:2.3.1 – Apache-2.0
- androidx.arch.core:core-runtime:2.1.0 – Apache-2.0
- androidx.arch.core:core-common:2.1.0 – Apache-2.0
- androidx.lifecycle:lifecycle-common:2.3.1 – Apache-2.0
- androidx.versionedparcelable:versionedparcelable:1.1.1 – Apache-2.0
- androidx.media3:media3-exoplayer:1.1.1 – Apache-2.0
- androidx.media3:media3-common:1.1.1 – Apache-2.0
- com.google.guava:guava:31.1-android – Apache-2.0
- com.google.guava:failureaccess:1.0.1 – Apache-2.0
- androidx.media3:media3-container:1.1.1 – Apache-2.0
- androidx.media3:media3-database:1.1.1 – Apache-2.0
- androidx.media3:media3-datasource:1.1.1 – Apache-2.0
- androidx.media3:media3-decoder:1.1.1 – Apache-2.0
- androidx.media3:media3-extractor:1.1.1 – Apache-2.0
