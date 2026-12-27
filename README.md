# Dram – Whisky-Tagebuch (Web-App)

Diese App enthält **keine Daten**. Alles, was du einträgst, bleibt nur auf deinem Handy
(im Speicher der installierten App). Sicherungen machst du als Datei.

## Einrichten auf GitHub Pages
1. Bei github.com anmelden → oben rechts **+** → **New repository**.
2. Name z. B. `dram`, Sichtbarkeit **Public** → **Create repository**.
3. Auf der neuen Seite **uploading an existing file** anklicken.
4. Den **Inhalt** dieses Ordners hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`,
   `README.md` und die Ordner `icons` und `scan` (nicht die Sicherungsdatei!). → **Commit changes**.
5. **Settings** → **Pages** → *Build and deployment*: Source **Deploy from a branch**,
   Branch **main**, Ordner **/ (root)** → **Save**.
6. Nach 1–2 Minuten steht oben die Adresse, z. B. `https://DEINNAME.github.io/dram/`.

## Auf dem Handy installieren
- **iPhone (Safari):** Adresse öffnen → Teilen-Symbol → **Zum Home-Bildschirm** → Hinzufügen.
- **Android (Chrome):** Adresse öffnen → Menü ⋮ → **App installieren**.

## Daten übernehmen
1. Sicherungsdatei (`dram-sicherung-….json`) aufs Handy bringen, z. B. per AirDrop,
   iCloud Drive oder Mail an dich selbst → **In Dateien sichern**.
2. Die **installierte** App vom Home-Bildschirm öffnen (nicht Safari – das ist ein eigener Speicher).
3. **Einstellungen → Datensicherung → Aus Datei wiederherstellen** → Datei wählen.

## Regelmäßig sichern
Einstellungen → Datensicherung → **Erinnerung** (wöchentlich / monatlich / aus).
Wenn es fällig ist, erscheint oben in der Sammlung ein Hinweis. **Jetzt sichern** →
im Teilen-Menü **In Dateien sichern** und z. B. einen Ordner „Dram-Sicherungen“ in iCloud Drive wählen.

## Barcode scannen (optional)
Beim neuen Eintrag auf **Barcode scannen** tippen. Der Barcode wird auf dem Handy gelesen, nur die
Nummer geht an [Open Food Facts](https://world.openfoodfacts.org) (Daten: ODbL, Fotos: CC BY-SA).
Ohne Internet oder Treffer trägst du die Flasche wie gewohnt ein.

## Updates
Neue `index.html` hochladen (vorhandene ersetzen) und in `sw.js` `VERSION` hochzählen
(z. B. `dram-v2`). Deine Daten auf dem Handy bleiben dabei erhalten.
