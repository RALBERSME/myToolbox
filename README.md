# 🎨 Creative Image Toolbox

Eine zentrale, **100 % browserbasierte und lokale** Übersichtsseite für neun spezialisierte Bildbearbeitungs-, Retusche-, Montage- und Zeichenwerkzeuge.

Alle verlinkten Anwendungen laufen vollständig clientseitig im Arbeitsspeicher des Browsers – **ohne Server-Uploads, ohne externe Datenübertragung und ohne Installation**.

---

## ✨ Highlights der Übersichtsseite

- **Echtzeit-Suche:** Filtert Werkzeuge sofort nach Namen, Beschreibung oder hinterlegten Schlüsselwörtern (`#searchInput`).
- **Kategorie-Filter:** Schnelles Umschalten zwischen allen Tools sowie den Bereichen _Retusche & Restore_, _Montage & Schnitt_ und _Zeichnen & Animation_.
- **100 % Datenschutz:** Alle enthaltenen Werkzeuge verarbeiten Bilder ausschließlich lokal im Browser (u. a. über die HTML5 Canvas API und WebRTC).

---

## 🛠️ Enthaltene Werkzeuge

### 🩹 Retusche & Restore

- **[MagicEraser Pro](https://ralbersme.github.io/myRemover/)** – Störende Personen, Kabel oder Flecken per automatischem Inpainting oder Kopierstempel spurlos aus Fotos entfernen.
- **[PhotoRestoreStudio](https://ralbersme.github.io/myRestore/)** – Alte Fotos von Staub, Kratzern und Gelbstichen befreien sowie Schwarz-Weiß-Aufnahmen per Automatik, Zauberstab oder Pinsel kolorieren.

### 🖼️ Montage & Schnitt

- **[MontageStudio Pro](https://ralbersme.github.io/myAssembly)** – Mehrere Bildebenen und Texte mit Mischmodi, Tiefenschärfe (Bokeh), Schlagschatten und Lichtanpassung zu Fotomontagen kombinieren.
- **[FaceSwapStudio 3D](https://ralbersme.github.io/mySwap/)** – Gesichter über 3-Punkt-Ausrichtung, 3D-Achsendrehung (X/Y/Z), RGB-Hauttonangleichung und Vordergrund-Radierer tauschen.
- **[ImageExpandStudio](https://ralbersme.github.io/myExpand/)** – Bildränder per Spiegel-Kanten, Unschärfe-Hintergrund oder Farbverlauf nahtlos vergrößern (Outpainting) und mit Randtexten versehen.
- **[CutStudio](https://ralbersme.github.io/myCut/)** – Motive per Punkt-Lasso, Freihand-Schere oder Weiß-Klick-Zauberstab freistellen und automatisch zugeschnitten als transparentes PNG speichern.

### ✏️ Zeichnen & Animation

- **[SketchStudio](https://ralbersme.github.io/myConverter/)** – Fotos oder Live-Webcam-Aufnahmen in Bleistift-, Tusche-, Kohle- oder Buntstiftzeichnungen inklusive Papierstruktur und Vergleichs-Slider umwandeln.
- **[GIF-Studio](https://ralbersme.github.io/myGif/)** – Animierte Endlos-GIFs aus Bildsequenzen (PNG, JPG, WEBP) mit individueller Anzeigedauer und eigener 256-Farben-Palette offline erstellen.
- **[GridMaster](https://ralbersme.github.io/myGrid/)** – Anpassbare Koordinaten- und Zeichenraster über Bildvorlagen legen, heranzoomen und als druckfertiges PNG exportieren.

---

## ⚠️ Rechtlicher Hinweis zur Nutzung

Die gesamte Bildverarbeitung erfolgt lokal auf dem Endgerät des Nutzers, ohne dass Dateien an einen Server übertragen werden. Der Nutzer ist selbst dafür verantwortlich, dass durch das Bearbeiten, Verändern oder Weiterverwenden der Bilder keine fremden Urheber-, Marken- oder Persönlichkeitsrechte (Recht am eigenen Bild) verletzt werden.

---

## 🚀 Lokale Nutzung

Da das Projekt aus reinem HTML, CSS und Vanilla JavaScript besteht, ist kein Build-Schritt erforderlich:

1. Repository klonen oder herunterladen:
   ```bash
   git clone https://github.com<REPOSITORY-NAME>.git
   ```
2. Die Datei `index.html` direkt per Doppelklick im Browser öffnen.
