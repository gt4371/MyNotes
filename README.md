# MyNotes

Zwei Apps (die Web-App enthält Berichte **und** Notizen):

| | Web-App „Berichte“ (`web/`) | Android-App „Notizen“ (`app/`) |
|---|---|---|
| Installation | Im Browser öffnen, „Zum Startbildschirm hinzufügen“ | APK installieren |
| Offline | ✅ nach dem ersten Öffnen | ✅ |
| Speicherort | Browser-Speicher (IndexedDB) auf dem Gerät | App-Speicher (`notes.json`) |
| Inhalt | Berichte mit Unterpunkten, Fotos, Sprachnotizen | einfache Textnotizen |
| Export eines Berichts (HTML, Teilen, PDF) | ✅ | – |
| Export/Import als Datei | ✅ | – |

Beide: **automatisches Speichern**, Suche, Teilen, Löschen; keine Daten verlassen das Gerät.

## Web-App „Berichte“

Adresse: **https://gt4371.github.io/MyNotes/**

**Android:**
1. Auf dem Handy in **Chrome** öffnen.
2. Menü **⋮ → „App installieren“** bzw. **„Zum Startbildschirm hinzufügen“**.
3. Fertig – ab jetzt startet „Berichte“ wie eine App, auch ohne Internet.

**iPhone / iPad:**
1. Die Adresse in **Safari** öffnen (ab iOS 16.4 geht es auch aus Chrome oder Edge).
2. Unten auf das **Teilen-Symbol** tippen (Quadrat mit Pfeil nach oben; am iPad oben rechts).
3. Nach unten scrollen → **„Zum Home-Bildschirm“** → (falls angezeigt „Als Web-App öffnen“ eingeschaltet lassen) → **„Hinzufügen“**.
4. Ab jetzt die App **immer über das Symbol auf dem Home-Bildschirm** starten.

Hinweise fürs iPhone:
- Die App auf dem Home-Bildschirm hat **eigene Daten**, getrennt von einem Safari-Tab mit derselben Adresse.
  Was im Safari-Tab eingetragen wurde, ist in der installierten App nicht zu sehen (und umgekehrt).
- Kamera und Mikrofon fragt iOS beim ersten Mal nach der Erlaubnis.
- **Sicherung:** „📤 Teilen“ öffnet das iOS-Teilen-Menü → **„In Dateien sichern“** (iCloud Drive, OneDrive, „Auf meinem iPhone“)
  oder direkt OneDrive, Mail usw.
- Sprachnotizen, die auf einem Android-Handy aufgenommen wurden (WebM-Format), spielen ältere iPhones (vor iOS 17.4)
  eventuell nicht ab; auf dem iPhone aufgenommene Sprachnotizen sind M4A.

**Sprache:** Menü ⋮ → **🌐 Sprache** – Deutsch, Italiano, English, Français. Beim ersten Start wird die Sprache
des Handys verwendet (sonst Deutsch). Eigene Texte der Berichte werden nicht übersetzt; exportierte Berichte
erhalten Überschriften und Datumsformat in der gewählten Sprache.

**Startseite:** oben zwei Reiter – **Berichte** und **Notizen**. Die App merkt sich den zuletzt geöffneten Reiter.

**Notizen**
- einzelne Notizen mit Titel, Text, **📷 Fotos** (mit Kommentar), **🖼 Galerie** und **🎤 Sprachnotizen** –
  wie ein Unterpunkt eines Berichts
- jede Notiz gehört zu einer **Kategorie** (Auswahl oben in der Notiz); in der Übersicht filtern die Knöpfe
  „Alle · Allgemein · Geschenke · Urlaub · Freizeit · Einkaufen“ mit Anzahl; eine neue Notiz bekommt die gerade
  gewählte Kategorie
- Kategorien verwalten: Menü ⋮ → **🏷 Kategorien der Notizen** – umbenennen, hinzufügen, Reihenfolge ↑↓, löschen
  (Notizen der gelöschten Kategorie wandern in die erste Kategorie)
- Verschieben (gedrückt halten + ziehen) und Löschen (zur Seite wischen) wie bei den Berichten;
  Teilen/Export/Drucken über ⇪ bzw. ⋮ in der Notiz
- Notizen und Kategorien sind in der Sicherung (Datei und OneDrive) enthalten

**Aufbau eines Berichts**
- **Titel**, **Datum** (vorbelegt mit heute), **Ort**, **Teilnehmer** und **Notizen** zum ganzen Bericht;
  der Titelbereich lässt sich mit ▾/▸ einklappen (dann nur Titel + Kurzinfo mit Datum, Ort, Teilnehmern, Notizanfang)
- beliebig viele **Unterpunkte**, jeweils mit Überschrift, **Text**, Fotos und **🎤 Sprachnotizen**
- **📷 Foto** öffnet direkt die Kamera, **🖼 Galerie** wählt vorhandene Bilder (mehrere auf einmal); über ⋮ am Unterpunkt nach oben/unten verschieben oder löschen
- Unterpunkte mit ▾/▸ **ein- und ausklappen** (eingeklappt: Kurzinfo mit 📷/🎤 und Textanfang, antippen öffnet);
  Tippen auf die Überschrift **„Unterpunkte“** klappt alle ein (nochmal: alle aus);
  der Zustand bleibt auf dem Gerät gespeichert
- gespeichert wird automatisch; Fotos werden auf max. 1920 Pixel verkleinert
- Foto antippen = Vollbild mit **Kommentar zum Foto** (wird unter dem Vorschaubild, im Export als Bildunterschrift
  und in der Suche berücksichtigt), Teilen, Speichern, Löschen; Aufnahme mit „Fertig“ beenden oder „Verwerfen“ (max. 15 Min.)

**Übersicht sortieren und löschen:**
- Bericht **gedrückt halten** (kurzes Vibrieren) und **nach oben/unten ziehen** = Reihenfolge ändern
  (bleibt gespeichert; neue Berichte kommen oben hin; nicht während einer Suche)
- Bericht **nach links oder rechts wischen** = löschen, danach kurz „Rückgängig“ möglich
- im Bericht über ⋮ → „Bericht löschen“ (mit Rückfrage)

**Bericht exportieren** (Menü ⋮ im Bericht bzw. ⇪ oben):
- **Als Datei speichern (HTML)** – der ganze Bericht in *einer* Datei (`Bericht JJJJ-MM-TT Titel.html`):
  Fotos eingebettet, Sprachnotizen abspielbar; öffnet sich in jedem Browser
- **Teilen** – dieselbe Datei direkt per WhatsApp, Mail usw.
- **Drucken / als PDF speichern** – Druckansicht (Sprachnotizen nur als Hinweis mit Länge)

**Sicherung** (Menü ⋮ in der Liste): alle Berichte inkl. Fotos und Sprachnotizen. Die App fragt, wohin:
- **☁️ In OneDrive sichern** – lädt die Sicherung direkt in den OneDrive-Ordner `Berichte-Sicherungen`
  (einmalige Einrichtung nötig, siehe unten)
- **📤 Teilen** – Android-Teilen-Menü, z. B. „In Drive speichern“ (mit Ordnerwahl), Dateien, E-Mail;
  Android erlaubt dabei keine `.json`-Dateien, daher heißt die Datei `berichte-sicherung-JJJJ-MM-TT.txt`
- **📁 Speicherort wählen** – nur wo der Browser das kann (z. B. Chrome/Edge am PC)
- **⤓ In „Downloads“ speichern** – `berichte-sicherung-JJJJ-MM-TT.json`

**Sicherung importieren** spielt sie wieder ein
(auch ältere Notizen-Sicherungen und `.txt`-Dateien). Frühere Notizen wurden automatisch zu Berichten
mit einem Unterpunkt.

### OneDrive einrichten (einmalig)

Die App meldet sich direkt bei Microsoft an und lädt nur in den eigenen OneDrive hoch (Berechtigung
`Files.ReadWrite`). Dafür braucht sie eine **App-Registrierung** bei Microsoft:

1. https://entra.microsoft.com (oder https://portal.azure.com) mit dem Microsoft-Konto öffnen →
   **App-Registrierungen → Neue Registrierung**.
2. Name: `Berichte`. **Unterstützte Kontotypen:**
   - privates OneDrive: „Konten in einem beliebigen Organisationsverzeichnis … und persönliche Microsoft-Konten“
   - Firmen-OneDrive: „Nur Konten in diesem Organisationsverzeichnis“ (meist macht das die IT)
3. **Umleitungs-URI:** Plattform **„Single-Page-Anwendung (SPA)“**, Adresse `https://gt4371.github.io/MyNotes/`
   → **Registrieren**.
4. **API-Berechtigungen → Berechtigung hinzufügen → Microsoft Graph → Delegierte Berechtigungen:**
   `Files.ReadWrite` und `offline_access` hinzufügen.
5. Auf der Übersichtsseite die **Anwendungs-ID (Client)** kopieren (bei Firmenkonten auch die
   **Verzeichnis-ID (Mandant)**).
6. In der App: Menü ⋮ → **OneDrive einrichten …** → IDs eintragen → Speichern.
7. Optional: **„Täglich automatisch in OneDrive sichern“** anhaken. Dann sichert die App beim Öffnen (bzw. solange sie
   offen ist) einmal pro Tag – nur wenn sich seit der letzten automatischen Sicherung etwas geändert hat – als
   `berichte-sicherung-auto-JJJJ-MM-TT.json`. Die letzten 14 automatischen Sicherungen bleiben, ältere löscht die App;
   manuelle Sicherungen werden nicht angerührt. Eine Web-App kann nicht laufen, während sie geschlossen ist –
   die Sicherung passiert also beim nächsten Öffnen. Ist die Microsoft-Anmeldung abgelaufen (nach ca. 24 Stunden),
   erscheint ein Hinweis mit **„Anmelden“**; nach der Anmeldung läuft die Sicherung automatisch weiter.
8. Manuell: Menü ⋮ → **Sicherung exportieren → ☁️ In OneDrive sichern**. Beim ersten Mal kommt die Microsoft-Anmeldung,
   danach lädt die App die Sicherung automatisch hoch. Später reicht ein Tipp (die Anmeldung hält ca. 24 Stunden,
   danach kommt sie erneut).

⚠️ Die Daten liegen im Browser. Wer in Chrome „Browserdaten löschen“ inkl. Website-Daten wählt, löscht sie mit –
deshalb regelmäßig eine **Sicherung exportieren**. Das Menü zeigt, wann zuletzt gesichert wurde, und die App-Version.

Veröffentlicht wird automatisch per GitHub Actions („Web-App veröffentlichen“) bei jeder Änderung in `web/`.
Nach Änderungen an den App-Dateien in `web/sw.js` die `VERSION` erhöhen.

Lokal testen:

```bash
cd web && python3 -m http.server 8000
```

## Android-App

Bei jedem Push baut GitHub Actions die App (Workflow „Android Notizen-App bauen“, auch manuell startbar).
Im Lauf unter **Artifacts → notizen-apk** die ZIP-Datei herunterladen, `app-debug.apk` aufs Handy
kopieren und öffnen (einmalig „Installation aus unbekannten Quellen“ erlauben).

Lokal: Projektordner in Android Studio öffnen, oder `./gradlew assembleDebug`
(APK unter `app/build/outputs/apk/debug/app-debug.apk`).

Technik: Kotlin, reines Android-Framework (keine Zusatzbibliotheken), minSdk 24 (Android 7.0), targetSdk 35.
