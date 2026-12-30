# Reise-Karten-Animator (4K)

Ein 100 % browserbasierter, **API-Key-freier** Routen- & Karten-Animator im Stil animierter Reise-/Abenteuerkarten – wahlweise modern oder mit Vintage-Filter – mit direktem **MP4-Video-Export in Hochformat, Querformat und bis zu 4K-Auflösung**.

## Features

- **Moderne & klassische Kartenstile (API-Key-frei, CORS-fähig):**
  - *Minimal Light (Clean)* (Standard, ohne unruhige Raster-Schrift)
  - *Modern Dark (Clean)*
  - *Modern Topo (Esri)* & *Modern Street (Esri)*
  - *Satellit (Esri)*
  - *OpenStreetMap (DE)* & *OpenTopoMap*
  - *Indiana Jones / NatGeo* (Klassik-Look)
  - Optionale Raster-Beschriftungen zuschaltbar
- **Video-Export bis 4K (Hochformat & Querformat):**
  - **Querformat (16:9):** `1280×720`, `1920×1080`, `3840×2160` (4K UHD)
  - **Hochformat (9:16):** `720×1280`, `1080×1920`, `2160×3840` (4K UHD)
  - **Social / Quadrat:** `1080×1350` (4:5), `1080×1080` (1:1)
  - `30 fps` oder `60 fps`, `MP4 (H.264)` via **WebCodecs + `mp4-muxer.min.js`** (Frame-für-Frame Offline-Rendering) mit automatischem `MediaRecorder`-Fallback (`MP4`/`WebM`).
- **Frei anpassbare Optik & Animation:**
  - **Karten-Zoom (Faktor):** `0.5×` bis `10.0×`
  - **Karten-Schriftgröße:** `0.8×` bis `3.0×` (kompensiert 1080p/4K-Skalierung automatisch)
  - **Städte-Anzeige (HUD):** `0.7×` bis `2.2×`, zeigt während der Fahrt stets das **nächste Ziel** inkl. Kilometerzähler & `@fs_fotografie`
  - **Linien-Farbe & Linien-Dicke**, *Alle behalten* / *Verblassen*
  - **Wartezeit pro Ort** (`0.0–5.0 s`) & **Dynamischer Zoom**
  - **Gesamtansicht am Ende:** ein-/ausschaltbar, Zoom-out- & Haltedauer einstellbar, inkl. Vorschau-Button
  - **Vintage-Filter** (Sepia & Vignette, Standard `0 %`)
- **Eigene Orte & automatisches Geocoding:**
  - Standardmäßig geladen: alle **16 deutschen Landeshauptstädte** als anonyme Demo-Route.
  - Format: `TT.MM.JJJJ – Ort`, `JJJJ-MM-TT – Ort` oder einfach `Ort` (eine Zeile pro Stopp).
  - Unbekannte Orte werden automatisch über OpenStreetMap Nominatim nachgeschlagen und lokal in `localStorage` gespeichert.
- **Foto-Popups pro Stopp (EXIF-Auto-Zuordnung):**
  - Ordnet Fotos beim Mehrfach-Upload automatisch per **1. EXIF-Aufnahmedatum** (JPEG, WebP, PNG), **2. Datum im Dateinamen**, **3. Datei-Datum (optional)** oder **4. Ortsname** zu.

## Nutzung

### Lokal starten
1. Alle Dateien dieses Ordners (`index.html` und `mp4-muxer.min.js`) im selben Verzeichnis belassen.
2. `index.html` in einem modernen Browser (empfohlen: Chrome oder Edge für WebCodecs-4K-MP4-Export) öffnen.

### GitHub Pages
Einfach diesen Ordner in ein GitHub-Repository hochladen und in den Repository-Einstellungen unter **Settings → Pages** den Branch als Quelle auswählen. `.nojekyll` ist bereits enthalten.

## Social Media

- Instagram: [@fs_fotografie](https://www.instagram.com/fs_fotografie/)
- Instagram: [@cosplayfotografie](https://www.instagram.com/cosplayfotografie/)
- YouTube: [@cosplayfotografie](https://www.youtube.com/@cosplayfotografie)

## Datenschutz & Hinweise

- Die App arbeitet **100 % clientseitig** – Fotos und Ortslisten verlassen deinen Browser nicht (außer Ortsnamen beim optionalen Geocoding über OpenStreetMap Nominatim).
- Kartendaten: © Esri, HERE, Garmin, © OpenStreetMap-Mitwirkende, © OpenTopoMap (CC-BY-SA), National Geographic.
- Videomuxing: `mp4-muxer.min.js`.
