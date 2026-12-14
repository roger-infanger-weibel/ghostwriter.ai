# Podcast: KI-Wochenrückblick

Der Wochenrückblick wird automatisch zu einem Podcast mit zwei Stimmen (Lena und Marc) in drei
Sprachen – Schweizerdeutsch, Deutsch und Englisch – und als RSS-Feed auf GitHub Pages
veröffentlicht – ohne Hoster. Gelistet auf Spotify und Apple Podcasts.

## Links

<img width="128" height="128" alt="cover (1)" src="https://github.com/user-attachments/assets/ef4e684e-783a-40f9-9f36-fda4e6ace387" />

* User Doku (mit Sprachwahl): https://roger-infanger-weibel.github.io/ghostwriter.ai/podcast/

| Sprache | RSS-Feed | Spotify | Apple Podcasts |
|---|---|---|---|
| 🇨🇭 Schweizerdeutsch | [feed.xml](https://roger-infanger-weibel.github.io/ghostwriter.ai/podcast/feed.xml) | [Spotify](https://open.spotify.com/show/3C4tP9QIc022wpRr49xEsY) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/%F0%9F%87%A8%F0%9F%87%AD-rogers-ki-radar-schweizerdeutsch/id6839993864) |
| 🇩🇪 Deutsch | [feed-de.xml](https://roger-infanger-weibel.github.io/ghostwriter.ai/podcast/feed-de.xml) | [Spotify](https://open.spotify.com/show/7ytNG2UAbV6zwNEaoxxWaY) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/%F0%9F%87%A9%F0%9F%87%AA-rogers-ki-radar-deutsch/id6839994962) |
| 🇬🇧 English | [feed-en.xml](https://roger-infanger-weibel.github.io/ghostwriter.ai/podcast/feed-en.xml) | [Spotify](https://open.spotify.com/show/06c7isJWADMvwYlrwEUqcq) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/%F0%9F%87%AC%F0%9F%87%A7-rogers-ai-radar-english/id6839994867) |

## Ablauf

```
Mo 06:00  Cloud Routine «KI-Wochenrückblick»
          → posts/YYYY-Www.md
          → podcast/scripts/YYYY-Www.md          (Dialog-Skript)
          → podcast/tools/build_episode.py       (Gemini TTS, Key via Agent-Proxy)
          → docs/podcast/episodes/YYYY-Www.mp3 + feed.xml   → ein Commit direkt auf main
GitHub    Pages veröffentlicht docs/ (Deploy from branch main /docs)
Podcast-App  holt neue Episoden selbständig über den RSS-Feed
```

## Einmalige Einrichtung

1. **Gemini API Key** (gratis, ohne Kreditkarte): Google AI Studio → «Get API key» → Key erstellen. Der Gemini-Key liegt **nicht** in GitHub, sondern als Network Secret im Claude-Cloud-Environment.
2. **Network Secret in der Claude-Cloud:** claude.ai/code → Environment der Routine bearbeiten →
   **Network secrets** → **Add secret**
   - Name: `Gemini API`
   - Allowed websites: `generativelanguage.googleapis.com`
   - Custom header: Name `x-goog-api-key`, Prefix leer, Value = der Key
   Der Proxy hängt den Key ausserhalb der Session an; Claude sieht ihn nie, und er landet weder im
   Repo noch in Umgebungsvariablen. Den Key **nicht** unter «Environment variables» eintragen
   (dort ist er für jede Session lesbar).
3. **GitHub Pages:** Repo → Settings → Pages → Source: **Deploy from a branch** → `main` / `/docs`.
4. **Erste Episode:** In einer Cloud-Session mit diesem Environment ausführen:
   `python podcast/tools/build_episode.py --week 2026-W46`, Ergebnis committen und pushen.
5. **Abonnieren:** Feed-URL in einer Podcast-App einfügen, die eigene Feeds annimmt:
   Apple Podcasts (Mediathek → «…» → «Sendung per URL folgen»), Pocket Casts, Overcast,
   AntennaPod, Podcast Addict. Oder direkt auf Spotify bzw. Apple Podcasts (Links oben).

Verzeichnisse: `owner_email` in `show.yaml` ist gesetzt (für die Bestätigung nötig, im Feed
öffentlich). Spotify und Apple Podcasts: alle drei Sprachen live, Links in `show.yaml`
(`spotify_url`, `apple_url`) und auf der Abo-Seite.

## Dateien

| Datei | Zweck |
|---|---|
| `podcast/show.yaml` | Titel, Beschreibung, Stimmen, TTS-Modell |
| `podcast/scripts/YYYY-Www.md` | Dialog-Skript pro Woche (schreibt die Routine) |
| `podcast/episodes.json` | Episodenliste (schreibt `build_episode.py`) |
| `podcast/tools/` | Build-Skripte (TTS, MP3, Feed) |
| `docs/podcast/` | Öffentliche Dateien: Feed, Cover, MP3s |

## Bedienung

- **Episode neu erzeugen** (z. B. nach Skriptkorrektur): in einer Cloud-Session
  `python podcast/tools/build_episode.py --week 2026-W46 --force`
- **Lokal:** mit `GEMINI_API_KEY` als Umgebungsvariable gleich aufrufen.
- **Themen-Trenner:** Eine eigene Zeile `[Pause]` im Skript erzeugt vor der nächsten Wortmeldung einen
  kurzen Sonar-Ping mit Pause (zusammen ca. 1,9 s, Minimum 1,5 s; `audio.separator` in `show.yaml`,
  Datei `podcast/assets/separator-ping.wav` aus `make_jingle.py`). Weil die TTS Pausen-Anweisungen nicht
  zuverlässig einhält, sucht nach der Vertonung ein Gemini-Modell (`audio.align_models`, 1 Aufruf pro
  Folge, nicht das TTS-Kontingent) die Startzeiten der Themen-Sätze; der Ping ersetzt die Sprechpause
  dort. Test KW 50: 9 von 9 gesetzt. Schlägt das fehl, entsteht die Folge trotzdem, nur ohne Ping.
  `build_episode.py` meldet «Themen-Trenner: x von y gesetzt».
- **Skript prüfen ohne API:** `python podcast/tools/build_episode.py --dry-run`
- **Drei Sprachen** (ab KW 47): Schweizerdeutsch (`feed.xml`, unverändert), Deutsch (`feed-de.xml`)
  und Englisch (`feed-en.xml`). Einstellungen unter `languages` in `show.yaml`, Skripte in
  `podcast/scripts/`, `podcast/scripts/de/`, `podcast/scripts/en/`. Erzeugen mit `--lang be|de|en`.
  Die Abo-Seite hat oben einen Sprachumschalter mit Flaggen (auch per `?lang=de` / `?lang=en`);
  bei English wechseln auch alle Seitentexte. Covers pro Sprache: `cover-de.png`, `cover-en.png`
  (aus `cover.png` erzeugt mit `python podcast/tools/make_covers.py docs/podcast`).
- **Shownotes:** Jede Folge listet im Feed die Meldungen der Woche mit Titel und Link (gruppiert nach
  Global / Europa / Schweiz / Radar), dazu Links auf den Wochenpost und auf `SOURCES.md`. Quelle: `news`
  im Frontmatter des Skripts (pro Sprache übersetzt); fehlt es, nimmt `build_feed.py` die Titel aus dem
  Post. Text-Fassung in `<description>` (Spotify), HTML in `<content:encoded>` (Apple).
- **Startmusik:** `podcast/assets/intro-radar.wav` (ca. 4 s, rein synthetisch, Radar-Sweep mit
  Sonar-Pings) läuft vor jeder Folge. Neu erzeugen/anpassen: `python podcast/tools/make_jingle.py`;
  abschalten: `audio.intro` in `show.yaml` leeren.
- **Länge:** Ziel fast 3 Minuten (`length` in `show.yaml`, 2400–2800 Zeichen). Der Dry-Run meldet
  «ZU KURZ» / «ZU LANG».
- **Testfolge ohne Feed:** `--script <datei> --out test-runs/.../podcast.mp3` (siehe `test-runs/README.md`).
- **Stimmen ändern:** `tts.speakers[].voice` in `show.yaml` (30 vordefinierte Stimmen, z. B. Kore,
  Puck, Charon, Aoede, Leda, Orus).

## Grenzen

- Gratis-Kontingent der Gemini API: Limits ändert Google laufend, aktueller Stand in AI Studio.
  Bei HTTP 429 wartet das Skript und versucht es erneut. Inhalte im Gratis-Kontingent darf Google
  zur Produktverbesserung nutzen.
- MP3s liegen im Repo (ca. 3–4 MB pro Folge, rund 200 MB pro Jahr).
