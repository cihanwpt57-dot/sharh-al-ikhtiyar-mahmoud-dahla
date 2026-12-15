# شرح الاختيار – Shaykh Mahmoud Dahla – Transkripte

Automatische Transkripte der YouTube-Playlist
[الفقه الحنفي | شرح الاختيار | نسخة دار الفقهاء – الشيخ محمود دحلا](https://www.youtube.com/playlist?list=PLNd1MzLVXPC0UubRSHEUXwu9xfSfnL1MD):
Unterricht im hanafitischen Fiqh anhand von *al-Ikhtiyar li-Taʿlil al-Mukhtar* von ʿAbdallah ibn Mahmud al-Mawsili
(Ausgabe Dar al-Fuqaha), durch الشيخ محمود دحلا (Shaykh Mahmoud Dahla), auf Arabisch. Position 60–62 (Titel-Lektion 61–63) beginnen Kitab al-Buyuʿ (Handel).

- **62 Vorträge, rund 67.5 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Lektionen in Playlist-Reihenfolge, mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Lektion**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 20 Lektionen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Lektion (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.
Die Nummer im Videotitel liegt ab Position 45 um eins höher als die Playlist-Position (Position 44 trägt keine Nummer).

Verwandte Repos: `hidaya-mahmoud-dahla` (derselbe Lehrer, al-Hidaya), `al-lubab-1-adham-al-asimi`, `al-lubab-2-adham-al-asimi`, `sharh-al-quduri-adham-al-asimi`.

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Der vorgelesene Text,
  Namen, Fachbegriffe und Zitate sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
