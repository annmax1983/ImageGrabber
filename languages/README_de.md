# Image Grabber

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | Deutsch | [日本語](README_ja.md) | [Français](README_fr.md)

**Image Grabber** ist ein kostenloser Bild-Downloader für Chrome und Edge: scannt jede Webseite und lädt alle Bilder mit einem Klick im Batch herunter.

> Chrome / Edge / Firefox · Manifest V3 · Kein Tracking · Side Panel / Popup UI

---

## Funktionen

### Kostenlose Funktionen

| Funktion | Beschreibung |
|----------|--------------|
| 🔍 **Intelligente Bilderkennung** | Scannt `<img>` (inkl. `data-src` / Lazy-Load-Attributen), `srcset` (größte Variante), CSS `background-image` (inline, `::before` und `::after`), `<video poster>`, `<source srcset>`, SVG `<image>` sowie Bilder in **iframes** und **offenen Shadow Roots** |
| 💎 **Originalbild-Erkennung** | Findet in der Seite offengelegte hochauflösende Originale (Lazy-Load-`data-*`-Attribute, übergeordnete Bildlinks, `<picture>`- / `srcset`-Kandidaten) und prüft deren tatsächliche Abmessungen, bevor sie verwendet werden; ohne bestätigt größeres Original wird das angezeigte Bild verwendet. Über den **Original**-Schalter deaktivierbar |
| 🤖 **Auto-Sammlung** | Sammelt Bilder kontinuierlich während die Seite lädt (MutationObserver + Idle Callback) |
| 🔃 **Auto-Scrollen** | Optionaler **Scrollen**-Schalter (in den Einstellungen): Vor dem Scan wird die Seite (und jeder iframe) nach unten gescrollt, damit Lazy-Load-Bilder laden, dann wird gescannt. Stoppt, wenn die Seite nicht mehr wächst, nach 40 Schritten oder 60 Sekunden, oder sobald du scrollst, wischst oder eine Blättertaste drückst. Standardmäßig aus |
| 📋 **Raster- & Listenansicht** | Zwischen Miniaturansicht-Raster und kompakter Tabellenansicht wechseln |
| 🔎 **Filtern & Sortieren** | Nach Mindestabmessungen und Bildtyp filtern; nach Breite, Höhe oder Dateiname sortieren |
| 🖱️ **Rechtsklick-Einstieg** | Rechtsklick auf die Seite → **Bilder auf dieser Seite sammeln**, um das Panel zu öffnen und den aktuellen Tab sofort zu scannen – ohne erst das Symbolleisten-Symbol zu suchen |
| 🖼️ **Lightbox-Vorschau** | Vollbild-Vorschau mit Tastaturnavigation (← → Esc), Download und URL-Kopieren |
| 🔗 **URLs kopieren** | Kopiert die URLs der ausgewählten (oder aller gefilterten) Bilder in die Zwischenablage |
| 📥 **Batch-Download (max. 10 pro Batch)** | Jedes Bild wird mit den Cookies und dem `Referer` der Seite innerhalb der Erweiterungsseite abgerufen und der Download-Engine als Blob übergeben — Bilder hinter Hotlink-Schutz oder Login-Sitzungen werden als echte Datei gespeichert, nicht als 403-Seite. Das Panel muss bis zum Ende des Batches geöffnet bleiben |
| 📦 **ZIP-Download** | Packt den aktuellen Stapel in eine einzige `.zip`-Datei — praktisch für Galerien, mit derselben hotlink-sicheren Abholung wie ein normaler Batch. Sehr große Stapel werden automatisch in nummerierte Teile aufgeteilt (300 Dateien oder 300 MB pro Teil). Kostenlos, bis zum Limit von 10 Bildern |
| 📊 **Download-Ergebnisbericht** | Nach Abschluss eines Batches meldet ein Hinweis, wie viele Dateien erfolgreich waren und wie viele fehlgeschlagen sind |
| 💾 **Dauerhafter Zustand** | Bildlisten und deine „Entfernt"-Markierungen überleben Seiten-Neuladen und Service-Worker-Neustarts |
| 🔄 **SPA-Unterstützung** | Erkennt echte Navigationen sowie `pushState` / `replaceState` / `popstate`; Bilder der vorherigen Seite werden gelöscht und die neue Ansicht automatisch neu gescannt |

### Pro-Funktionen (Lizenz erforderlich)

| Funktion | Beschreibung |
|----------|--------------|
| ⭐ **Unbegrenzte Auswahl** | Kein 10-Bilder-Limit — so viele auswählen und herunterladen wie gewünscht |
| 🎯 **Manuelle Auswahl** | Klicke direkt auf ein Element der Seite, um dessen Bild zu erfassen (Side Panel / abgetrennter Tab) |
| 🔬 **pHash-Deduplizierung** | Perceptual Hash erkennt doppelte/ähnliche Bilder selbst von verschiedenen URLs und behält pro Gruppe das Bild mit der höchsten Auflösung |
| 🏷️ **Dateinamen-Vorlagen** | Dateinamen mit Variablen wie `{name}`, `{index}`, `{date}`, `{domain}`, `{width}`, `{height}` und `{ext}` benennen |
| 📄 **Metadatenexport** | Ausgewählte/gefilterte Bilder als CSV oder JSON exportieren — mit Dateiname, URL, Domain, Abmessungen und Format |
| 🔄 **Formatkonvertierung** | Beim Download nach JPG, PNG oder WebP konvertieren. GIF, SVG, AVIF und andere Ausgangsformate bleiben unverändert, statt verlustbehaftet neu codiert zu werden |
| 🗜️ **Bildkompression** | Qualität und maximale Breite anpassen, um Dateigröße zu reduzieren. Bei **Original** ohne Größenänderung werden die Originalbytes unverändert heruntergeladen |
| 🚀 **Erweiterte Download-Pipeline** | Ein-Klick-Pipeline: pHash-Deduplizierung (wenn aktiviert) → Konvertieren/Skalieren (nur wenn Format oder maximale Breite gesetzt) → Download |

---

## Kostenlos vs. Pro

| | Kostenlos | Pro |
|---|:---:|:---:|
| Bilderscannen & Browsen | ✅ Unbegrenzt | ✅ Unbegrenzt |
| Bild-URLs kopieren | ✅ | ✅ |
| Manuelle Auswahl | — | ✅ |
| Dateinamen-Vorlagen | — | ✅ |
| CSV-/JSON-Metadatenexport | — | ✅ |
| Batch-Download-Limit | 10 Bilder pro Batch | Unbegrenzt |
| Standard-Download (Originalformat) | ✅ | ✅ |
| ZIP des aktuellen Stapels | ✅ | ✅ |
| Hotlink-/Login-geschützte Downloads | ✅ | ✅ |
| pHash-Deduplizierung | — | ✅ |
| Formatkonvertierung (nach JPG / PNG / WebP) | — | ✅ |
| Bildkompression | — | ✅ |
| Erweiterte Download-Pipeline | — | ✅ |

---

## Vorschau

<p align="center">
  <img src="../screenshots/01-sidepanel.png" alt="Image Grabber Oberfläche" >
</p>

---

## Unterstützte Browser

| Browser | Status |
|---------|--------|
| Google Chrome | ✅ Vollständig unterstützt (Side Panel) |
| Microsoft Edge | ✅ Vollständig unterstützt (Side Panel) |
| Mozilla Firefox | ✅ Vollständig unterstützt |
| Andere Chromium-basierte Browser | ✅ Unterstützt (Popup-Fallback) |

> **Firefox-Hinweis:** Firefox kennt keine `sidePanel`-API, deshalb öffnet sich die Erweiterung als **Symbolleisten-Popup**. Das Popup enthält die komplette Arbeitsoberfläche (Raster-/Listenansicht, Filter, Auswahl, Downloads und Einstellungen) und kann für größere Stapel auch als eigener Tab geöffnet werden; **🎯 Manual Pick** steht im abgetrennten Tab zur Verfügung (nicht im Popup selbst). Die Berechtigung `sidePanel` wird in der Firefox-Version nicht angefordert. Während eines Stapel-Downloads das Popup oder den Tab geöffnet lassen, da die Downloads von dieser Seite ausgeführt werden.

---

## Oberflächen

| Oberfläche | Öffnen | Funktionsumfang |
|---------|--------------|----------------|
| **Side Panel** | Klick auf das Toolbar-Symbol (Chrome / Edge) | Vollständige UI, inklusive ⚙️ Einstellungs-Panel zur Eingabe des Lizenzschlüssels, plus 🎯 **Manuelle Auswahl** (Pro) |
| **Popup** | Öffnet sich automatisch in Browsern ohne Side-Panel-API oder wenn das Side Panel nicht geöffnet werden kann | Raster-/Listenansicht, Filter, Auswahl und Downloads (inkl. Pro-Einstellungen; ohne manuelle Auswahl) |
| **Abgetrennter Tab** | Öffnet sich automatisch als Fallback, wenn das Side Panel nicht genutzt werden kann | Rasteransicht, Filter, Auswahl, Downloads und 🎯 Manuelle Auswahl (Pro) |

---

## Installation

| Store | Link |
|---|---|
| Chrome Web Store | [In Chrome installieren](https://chromewebstore.google.com/detail/chahehfnmhgnekhnnlmnganffejjaocc) |
| Microsoft Edge Add-ons | [In Edge installieren](https://microsoftedge.microsoft.com/addons/detail/peiilcogdklfmnlioikcmdkgmnlpobke) |
| Firefox-Add-ons (AMO) | [Für Firefox installieren](https://addons.mozilla.org/firefox/addon/vkt-image-grabber/) |

> Installieren Sie nur über die offiziellen Stores oben – meiden Sie Download-Seiten Dritter.

---

## Verwendung

1. **Beliebige Webseite besuchen** — Das Content Script sammelt Bilder von der aktuellen Seite
2. **Panel öffnen** — Klicke auf das Image Grabber-Symbol, um das Side Panel zu öffnen, oder mache einen Rechtsklick auf die Seite → **Bilder auf dieser Seite sammeln**
3. **Auto aktivieren** — Schalte „Auto" um, um Bilder kontinuierlich während des Seitenladevorgangs zu sammeln
4. **Oder auf Scan klicken** — Manuell einen einmaligen Vollseiten-Scan auslösen. Ist **Scrollen** aktiviert, wird die Seite zuerst nach unten gescrollt, damit Lazy-Load-Bilder laden, und dann gescannt
5. **Filtern** — Mindestbreite/-höhe einstellen, Bildtyp wählen, Sortierreihenfolge wählen
6. **Ansichten wechseln** — Zwischen Raster (▦) und Listen (☰) Layout umschalten
7. **Auswählen** — Bilder anklicken zum Auswählen (bis zu 10 für kostenlose Nutzer)
8. **Vorschau** — Auf ein beliebiges Bild klicken, um die Lightbox zu öffnen
9. **Kopieren** — Mit dem Kopier-Button die URLs der ausgewählten Bilder in die Zwischenablage legen
10. **Download** — ⬇️ für Standard-Download, 📦 um den Stapel als ZIP zu speichern, oder ⭐ für erweiterten Download (Pro). Ein Hinweis meldet, wie viele Dateien heruntergeladen wurden und wie viele fehlgeschlagen sind. Die Downloads werden von der Panel-Seite ausgeführt; halte sie bis zum Ende des Batches geöffnet. Große ZIP-Stapel werden automatisch in nummerierte Teile aufgeteilt

### Erweiterter Download (Pro)

1. Hole deinen Lizenzschlüssel auf [annmax1983.com](https://annmax1983.com/checkout?plugin=imagegrabber)
2. Öffne die Einstellungen (⚙️ Zahnradsymbol) → gib deinen Lizenzschlüssel ein
3. Konfiguriere Ausgabeformat, Qualität und Deduplizierungsoptionen
4. Wähle Bilder aus und klicke auf den ⭐ Erweiterter Download-Button
5. Die Pipeline: Deduplizieren (falls aktiviert) → Konvertieren/Skalieren (nur wenn ein Format oder eine maximale Breite gewählt wurde) → Download

Konvertierungsziele sind auf JPG, PNG und WebP begrenzt. GIF, SVG, AVIF, BMP und andere Formate werden im Originalformat heruntergeladen (als „degradiert" gemeldet, wenn eine Konvertierung angefordert wurde). **Original** ohne maximale Breite lädt die Quelldatei ohne Neucodierung, unabhängig vom Qualitätsregler.

---

## Datenschutz

- Benötigte Berechtigungen: `storage`, `downloads`, `declarativeNetRequest` und `contextMenus` (`sidePanel` nur unter Chrome / Edge; Firefox fordert sie nicht an und nutzt ein Symbolleisten-Popup)
- `contextMenus` fügt nur den Rechtsklick-Eintrag hinzu; darüber werden keine Seiteninhalte gelesen
- Die Host-Berechtigung `<all_urls>` ist erforderlich, um Bilder auf beliebigen Domains zu erkennen und herunterzuladen
- `declarativeNetRequest` wird nur verwendet, um den `Referer`-Header zu setzen. Die Regel ist aktiv, während ein Panel Bilder eines Tabs anzeigt (damit Vorschauen auf Hotlink-geschützten Seiten laden) und während eines Download-Batches (damit die gespeicherte Datei das echte Bild ist, kein Fehler-Platzhalter). Sie ist auf die aktuell sichtbaren Bild-Domains begrenzt und wird beim Schließen des Panels, beim Tabwechsel oder bei Navigation entfernt.
- Solange die Regel aktiv ist, gilt sie für Anfragen an diese Bild-Domains, nicht nur für die Bildabrufe der Erweiterung: Auch eine Seitenanfrage an dieselbe Bild-Domain während eines Batches trägt den `Referer` der Seite. Die Regel ist sitzungsgebunden und domainbezogen; sie schreibt Header nicht dauerhaft um
- SPA-Navigation wird lokal durch Vergleich von `location.href` erkannt. Es wird kein Navigationsverlauf gelesen, aufgezeichnet oder gesendet
- Die Originalbild-Erkennung prüft Kandidaten-URLs lokal mit temporären Bildladungen; diese Anfragen gehen direkt an den Bild-Host (denselben Host, der bereits die Bilder der Seite ausliefert). Es werden nur Abmessungen gelesen – keine Bildinhalte hochgeladen oder gespeichert; die bestätigten Ergebnisse bleiben im lokalen Speicher. Über den **Original**-Schalter deaktivierbar
- Die gesamte Bildverarbeitung läuft **lokal** in deinem Browser — keine externen Datenuploads
- Keine Analytik, kein Nutzertracking, keine Remote-Datensammlung
- Bilddaten werden nur im lokalen Browser-Speicher abgelegt
- Die Lizenzvalidierung sendet Lizenzschlüssel, eine zufällige Installationskennung und grundlegende Browser-Metadaten – niemals Bilder, Seiteninhalte oder Browserdaten

---

## Urheberrechtshinweis

Diese Erweiterung bietet nur lokale Bildressourcen-Ansicht und Download-Funktionen für die persönliche Offline-Sortierung und Referenz. Alle Bilder, Illustrationen und grafischen Materialien auf Webseiten unterliegen dem Urheberrecht und dem geistigen Eigentum. Nutzer dürfen batch-downloaded Bilder nicht für kommerzielle Produktion, unbefugte Weiterveröffentlichung, Sekundärverbreitung, massenhaftes Crawling oder andere verletzende Handlungen verwenden. Alle zivil- und strafrechtlichen Folgen aus missbräuchlicher Nutzung trägt allein der Nutzer.

## Crawling-Hinweis

Verwende dieses Tool nicht, um Bildressourcen massenhaft von Websites mit Urheberrechtsschutz, Anti-Crawl-Mechanismen oder klaren Inhaltsnutzungsbeschränkungen zu erfassen. Bitte halte dich an die Website-Zugriffsregeln und lokalen Gesetze beim Scannen von Seitenbildern.

---

## Hinweis zum Quellcode

> ⚠️ **Dieses Repository dient ausschließlich der Projektpräsentation — der vollständige Quellcode wird hier nicht veröffentlicht.** Es enthält nur die Nutzungsdokumentation, die Release-Notizen und Support-Informationen zur Erweiterung.

> 📥 **Installation ausschließlich über die offiziellen Browser-Stores:** Chrome Web Store · Microsoft Edge Add-ons · Firefox-Add-ons (AMO). Von hier werden keine Offline-Installer verteilt.

---

## Lizenz

Copyright © 2026 Image Grabber. Alle Rechte vorbehalten.

Diese Software ist proprietär und quellgeschlossen. Ohne vorherige schriftliche Genehmigung des Autors ist das Dekompilieren, Reverse-Engineering, Knacken, Verändern, Neuverpacken, Weiterverbreiten oder Weiterverkaufen der Software (ganz oder teilweise) streng untersagt.

---

## ❤️ Den Entwickler unterstützen

Wenn dir Image Grabber hilft, kannst du mir gerne einen Kaffee ausgeben!

**[👉 Hier unterstützen](https://ko-fi.com/annmax?ref=imagegrabber)**

---

## Links

- **Offizielle Website:** https://annmax1983.com/
- **Diese Erweiterung:** https://annmax1983.com/extensions/imagegrabber
- **Datenschutz:** https://annmax1983.com/privacy
- **Kontakt:** support@annmax1983.com
