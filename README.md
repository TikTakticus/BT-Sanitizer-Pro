# BT-Sanitizer Pro

Wenn dein Bluetooth unter Windows 10 oder 11 spinnt – Kopfhörer verbinden sich nicht mehr, der Ton bricht ab, alte Geräte hängen als „Geister“ im System oder der Adapter zeigt einen gelben Fehlercode – räumt **BT-Sanitizer Pro** das für dich auf.

- **Projekt-Seite:** https://github.com/chrisbinda99-a11y/bt-sanitizer-pro
- **Online-Vorschau (nur zum Anschauen im Browser):** https://chrisbinda99-a11y.github.io/bt-sanitizer-pro/
- **Fragen, Wünsche & Fehler melden:** https://github.com/chrisbinda99-a11y/bt-sanitizer-pro/issues
- **Sicherheitsprobleme melden:** https://github.com/chrisbinda99-a11y/bt-sanitizer-pro/security/advisories

---

## 1. Was macht das Programm eigentlich?

Windows merkt sich über Monate hinweg alte Bluetooth-Geräte, abgebrochene Kopplungen und belegte Anschlüsse – selbst dann, wenn du das Gerät längst weggeworfen hast. **BT-Sanitizer Pro** spürt genau diese Datenreste, hängende Bluetooth-Dienste und Gerätefehler auf und repariert sie automatisch mit einem Klick.

Bevor das Programm irgendetwas an Windows ändert, legt es automatisch ein **Backup** (eine Sicherheitskopie deiner Einstellungen, wie ein Foto vom Zustand vorher) an. Deine aktuell benutzte Bluetooth-Maus, deine Tastatur und deine gekoppelten Geräte bleiben dabei automatisch geschützt.

---

## 2. Die wichtigsten Funktionen

Das Programm ist links in klare Bereiche aufgeteilt. Hier siehst du, was welcher Knopf wirklich macht:

### Dashboard & Auto-Fix (Startseite)
- **Bluetooth Health Index (0 bis 100 Punkte):** Zeigt dir auf einen Blick, wie gesund dein Bluetooth gerade ist – und genau welche Punkte abgezogen wurden.
- **Knopf „ALLE FEHLER JETZT AUTOMATISCH REPARIEREN“:** Der Hauptknopf. Er sichert erst deine Einstellungen, löscht danach verwaiste **Ghost-Geräte** (alte Geräte-Leichen, die gar nicht mehr angeschlossen sind), gibt blockierte **COM-Ports** frei (virtuelle Anschluss-Nummern wie COM4 oder COM8, die Windows wie besetzte Parkplätze blockiert), startet hängende Bluetooth- und Audio-Dienste in der richtigen Reihenfolge neu, behebt Gerätefehler (wie Code 10, 22, 28, 31, 43) und aktiviert sichere Bluetooth-Einstellungen. Am Ende scannt das Programm noch einmal nach, ob wirklich alles behoben ist.
- **Knopf „Live-Scan“:** Prüft dein Windows-System neu, ohne etwas zu verändern.
- **Knopf „AutoFix.ps1“:** Lädt die Datei `BT-Sanitizer-AutoFix.ps1` herunter, falls du die Reparatur direkt per PowerShell-Skript ausführen möchtest.
- **Schalter „Experten-Option: Nur Testlauf (Dry-Run)“ (standardmäßig AUS):** Wenn du hier einen Haken setzt, tut das Programm nur so – es zeigt dir im Protokoll jeden Schritt, ändert aber **nichts** an deinem PC. Gut zum vorher Ausprobieren.
- **Ampel-Übersicht (`SAFE_AUTO` / `WARN_MANUAL` / `KEEP`):**
  - `SAFE_AUTO` (Grün): Kann das Programm sicher allein reparieren.
  - `WARN_MANUAL` (Gelb): Fasst das Programm nicht automatisch an – du entscheidest selbst (z. B. alte doppelte Treiber).
  - `KEEP` (Blau): Deine aktiven und gekoppelten Geräte – streng geschützt.
- **3 Schnell-Reparaturen für typische Probleme:**
  - **„Pairing-Schleifen bereinigen“:** Hilft, wenn sich ein Gerät endlos verbindet und sofort wieder trennt.
  - **„Audio-Endpunkte bereinigen“:** Löscht doppelte oder kaputte Kopfhörer-Einträge und startet die Windows-Audio- und Bluetooth-Dienste sauber neu.
    - *Optionaler Haken „HFP/SCO-Konflikt deaktivieren (SCOEnabled=0)“* (**standardmäßig AUS**): Nur anhaken, wenn dein Kopfhörer dauernd in den blechernen „Telefon-Modus“ umschaltet. Achtung: Damit schaltest du das Freisprech-Mikrofon von Bluetooth-Headsets ab.
  - **„COM-Ports freigeben“:** Räumt blockierte virtuelle Bluetooth-COM-Ports frei. Echte aktive Anschlüsse bleiben unberührt.

### Geräte, Audio & Ghosts
- Zeigt alle gefundenen Bluetooth- und Audio-Einträge mit Suchfeld und Filtern (*Alle*, *Ghost / Unplugged*, *Audio-Endpunkte*, *Fehlerhaft*, *Geschützt*).
- Rechts in der Detailansicht hast du **Direkte System-Aktionen** für ein einzelnes Gerät: **Gerät neu starten**, **Aktivieren (Code 22)**, **USB-Energiesparen ausschalten** (hilft oft bei Abbrüchen nach dem Standby) oder **Ghost entfernen**.
- **Eingabegeräte-Schutz:** Deine aktive Bluetooth-Maus oder -Tastatur ist mit einem Schloss gesperrt, damit du dich nicht selbst aussperrst. Nur wenn du das Schloss bewusst entsperrst, lässt sich so ein Gerät markieren.

### COM-Ports & Assistent
- Zeigt dir eine Übersicht der Anschlüsse **COM1 bis COM64** und welche davon unnötig blockiert sind.
- Der **Gerätefehler-Assistent** führt dich in 3 Schritten durch einzelne Windows-Fehlercodes (z. B. Code 43 oder Code 22), führt die passende Reparatur aus und prüft direkt danach per neuem Scan, ob Windows wirklich wieder „Code 0 (Fehlerfrei)“ meldet.

### Stack, Dienste & Treiber
- Zeigt die 5 wichtigsten Windows-Bluetooth- und Audio-Dienste (`bthserv`, `BthAvctpSvc`, `BTAGService`, `DeviceAssociationService`, `Audiosrv`) mit echtem Status. Du kannst jeden Dienst einzeln auf **Start**, **Stopp** oder **Neustart** drücken.
- **Knopf „Bluetooth-Stack sauber neu starten“:** Startet alle Bluetooth-Dienste und den USB-Bluetooth-Adapter einmal komplett neu. *Hinweis:* Wenn du eine Bluetooth-Maus oder -Tastatur nutzt, setzen diese dabei für etwa 4 bis 6 Sekunden kurz aus – vorher erscheint deshalb eine Sicherheitsabfrage.
- **Windows Driver Store:** Zeigt installierte Bluetooth-**Treiber** (kleine Hilfsprogramme, damit Windows deine Hardware versteht). Aktive Treiber sind gesperrt; alte, unbenutzte Doppelgänger kannst du einzeln über **„Ohne /force entfernen“** sicher aufräumen.

### Security-Hardening (Bluetooth absichern)
- Schützt dein Windows vor unsicheren Bluetooth-Verbindungen (zu schwache Verschlüsselung, ständige Sichtbarkeit für Fremde, Bluetooth-Tracking und automatische Schnellkopplung).
- Du kannst wählen zwischen **16 Bytes (128-Bit)** (Standard, sehr sicher) und **7 Bytes (56-Bit)** (falls ein sehr altes Gerät sonst streikt).
- Die drei zusätzlichen Schutz-Schalter (*Keine Dauersichtbarkeit*, *BLE-Tracking-Schutz*, *Swift-Pair-Schutz*) sind **standardmäßig AN**.
- **Knopf „1-Klick-Rollback“:** Macht alle Sicherheitseinstellungen sofort wieder rückgängig und stellt den Windows-Standard her.

### Forensik & Backups
- Zeigt die geprüften Bereiche der **Registry** (das zentrale Einstellungsbuch von Windows) sowie die letzten Bluetooth-Fehlermeldungen aus dem Windows-Ereignisprotokoll.
- **Knopf „Snapshot jetzt erstellen“:** Legt jederzeit manuell ein frisches Backup deiner Bluetooth-Einstellungen auf der Festplatte an.
- **Bericht exportieren:** Speichert deinen Systemzustand als Datei (`.md`, `.json` oder `.csv`), z. B. wenn du Hilfe in einem Forum suchst.

### Anleitung & Hilfe
- **Schalter „Autostart beim Windows-Start (\SanizerAutoGuard)“ (standardmäßig AUS):** Wenn du ihn einschaltest, prüft das Programm beim Windows-Start leise im Hintergrund dein Bluetooth.
- **Knopf „Backup-Ordner öffnen“** und **„Letztes Log öffnen“:** Öffnet direkt deine gespeicherten Sicherungen bzw. das letzte **Log** (das Protokoll, in dem jeder Schritt aufgeschrieben wird).
- **Knopf „Autostart & Logs bereinigen (--uninstall-cleanup)“:** Entfernt den Autostart-Eintrag und alte Protokolle sauber wieder vom PC. Deine Backups bleiben zur Sicherheit liegen.

### Weitere praktische Helfer
- **Echtzeit-Konsolen-Drawer (Leiste ganz unten):** Aufklappbares Protokoll – hier siehst du live jeden Befehl, den das Programm gerade an Windows schickt, und kannst alles mit einem Klick kopieren.
- **Symbol neben der Windows-Uhr (System-Tray):** Rechtsklick bietet *Öffnen*, *Jetzt prüfen & optimieren*, *Anleitung & Hilfe*, *Letztes Log öffnen*, *Autostart* und *Beenden*. Die Farbe zeigt den Zustand: **Grün** = alles gut, **Gelb** = manueller Hinweis, **Rot** = Fehler.
- **Python-Quellcode & Build:** Ein eigener Bereich für Bastler, die sich alternativ die beiliegende Python-Version anschauen oder als ZIP herunterladen möchten.

---

## 3. Download, Voraussetzungen & Schnellstart

### Wichtig vorab: Browser vs. Windows-`.exe`
Die Online-Vorschau im Webbrowser ist nur zum Anschauen und Ausprobieren da – ein Browser darf aus Sicherheitsgründen **nicht** direkt in dein Windows eingreifen. Für echte Reparaturen brauchst du die **Windows-`.exe`** (oder das PowerShell-Skript `BT-Sanitizer-AutoFix.ps1`).

### Was du brauchst
- **Windows 10 oder Windows 11** (64-Bit)
- **Administrator-Rechte (UAC):** Beim Start fragt Windows einmal nach deiner Erlaubnis („Möchten Sie zulassen, dass diese App Änderungen an Ihrem Gerät vornimmt?“). Ohne dieses „Ja“ darf Windows weder Dienste noch Geräte oder Einstellungen reparieren.
- **Nur wenn du die `.exe` selbst bauen willst:** [Node.js (LTS)](https://nodejs.org/) – ein kostenloses Hilfsprogramm, das die `.exe` aus dem Projektordner zusammenbaut.

### Schnellstart: In 3 Schritten zur fertigen Windows-`.exe`

**Schritt 1 – Projekt herunterladen & entpacken**
Lade das Projekt von GitHub herunter (grüner Knopf *Code → Download ZIP*) und entpacke es am besten in einen kurzen, normalen Ordner wie `C:\build\bt-sanitizer-pro` (nicht direkt in OneDrive).

**Schritt 2 – 1-Klick-Builder starten**
Mache einen Doppelklick auf die Datei **`1_KLICK_EXE_BAUEN.bat`** im Hauptordner.
- Das Skript prüft automatisch, ob Node.js da ist, lädt die nötigen Pakete und baut dir die portable Windows-Datei **`BT-Sanitizer Pro-v1.0.0-Windows-Portable.exe`**.
- Sobald es fertig ist, öffnet sich automatisch der Ordner `dist_exe`.

**Schritt 3 – Programm starten & reparieren**
1. Starte **`BT-Sanitizer Pro-v1.0.0-Windows-Portable.exe`** per Doppelklick und bestätige die Windows-Admin-Abfrage mit **Ja**.
2. Warte kurz, bis der erste automatische Live-Scan durchgelaufen ist.
3. Klicke auf dem Dashboard auf **„ALLE FEHLER JETZT AUTOMATISCH REPARIEREN“** – fertig.

*(Für Entwickler: Alternativ geht lokal im Terminal auch `npm install --legacy-peer-deps`, dann `npm run dev` für die Browser-Vorschau, `npm test` für die Tests oder `npm run build:exe` für die `.exe`. Die `.exe` unterstützt außerdem Startparameter wie `--tray --auto-optimize`, `--uninstall-cleanup`, `--remove-backups` und `--help`.)*

---

## 4. Tipps & „Wenn mal was klemmt“

- **Das Fenster ist zu, aber das Programm läuft noch?**
  Ein Klick auf das **`X`** oben rechts minimiert BT-Sanitizer Pro absichtlich nur in den **System-Tray** (das kleine runde Symbol unten rechts neben der Windows-Uhr). Wenn du es komplett schließen willst, klicke mit der **rechten Maustaste** auf das kleine Symbol und wähle **„Beenden“**.
- **Ein sehr altes Bluetooth-Gerät verbindet sich nach der Absicherung nicht mehr?**
  Das passiert manchmal bei älteren Lautsprechern oder Controllern, die keine starke 128-Bit-Verschlüsselung können. BT-Sanitizer Pro erkennt diesen Windows-Hinweis (*Event-ID 48*) automatisch. Gehe einfach in den Bereich **Security-Hardening** und wähle dort **„7 Bytes (56-Bit)“** oder klicke auf **„1-Klick-Rollback“**.
- **Wo finde ich meine Backups und Protokolle, wenn etwas schiefläuft?**
  Das Programm legt niemals Müll in deinem Programmordner ab. Alles liegt sauber unter:
  - Backups: `%LOCALAPPDATA%\Sanizer\backups` (ein Doppelklick auf eine `.reg`-Datei dort stellt die alten Registry-Werte wieder her)
  - Protokolle (Logs): `%LOCALAPPDATA%\Sanizer\logs`
  Beide Ordner kannst du direkt über den Bereich **Anleitung & Hilfe** öffnen.
- **Beim Bauen der `.exe` kommt der Fehler „dist_exe gesperrt / EBUSY“?**
  Schließe erst eine eventuell noch offene BT-Sanitizer-Pro-`.exe` und alle Windows-Explorer-Fenster, die den Ordner `dist_exe` anzeigen. Falls der Projektordner auf dem Desktop oder in OneDrive liegt, verschiebe ihn nach `C:\build\bt-sanitizer-pro` und starte `1_KLICK_EXE_BAUEN.bat` noch einmal.
- **Ein hängender Dienst (z. B. `BTAGService`) lässt sich trotzdem nicht starten?**
  Windows teilt sich manchmal einen Hintergrund-Prozess (`svchost.exe`) für mehrere Dienste gleichzeitig. Aus Sicherheitsgründen bricht BT-Sanitizer Pro so einen geteilten Prozess nicht gewaltsam ab, sondern zeigt dir einen klaren Hinweis im Protokoll – dann hilft ein normaler Windows-Neustart.

---

## 5. Lizenz, Copyright & rechtlicher Hinweis

**Copyright © 2026 Tiktakticus**

Dieses Projekt ist **veröffentlicht unter der MIT-Lizenz** (vollständiger Lizenztext in [LICENSE](./LICENSE)).
Du darfst dieses Programm kostenlos nutzen, kopieren und anpassen – solange der Copyright-Hinweis (`Tiktakticus`) erhalten bleibt.

- **Datenschutz:** 100 % lokal auf deinem PC – keine Cloud, keine Datensammlung, keine Telemetrie (Details in [PRIVACY.md](./PRIVACY.md)).
- **Haftungs- & Drittanbieter-Hinweis:** Nutzung auf eigene Gefahr, ohne Gewährleistung. Falls externe Dienste, Datenquellen, Bibliotheken oder Marken Dritter genutzt werden (z. B. Windows, Bluetooth oder die verwendeten Open-Source-Bibliotheken in [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)), liegen deren Rechte bei den jeweiligen Eigentümern; es besteht keine offizielle Verbindung zu diesen Anbietern.
- **Support & Sicherheitsmeldungen:** Bitte ausschließlich über [GitHub Issues](https://github.com/chrisbinda99-a11y/bt-sanitizer-pro/issues) bzw. [GitHub Security Advisories](https://github.com/chrisbinda99-a11y/bt-sanitizer-pro/security/advisories).

