# Spulenlager einrichten (ohne Claude)

Die App besteht aus ein paar Dateien, die du kostenlos ins Internet stellst. Der gemeinsame Bestand liegt in einem kostenlosen Firebase-Projekt. Du brauchst nur einen Google-Account und etwa 15 Minuten. Das geht komplett im Browser, auch am Handy, am Computer ist es aber bequemer.

## 1. Firebase-Projekt anlegen

1. Öffne <https://console.firebase.google.com> und melde dich mit Google an.
2. **Projekt hinzufügen**, Namen vergeben (z. B. `spulenlager`), Google Analytics ausschalten, erstellen.

## 2. Anonyme Anmeldung einschalten

1. Links **Build → Authentication → Los geht's**.
2. Reiter **Anmeldemethode**, **Anonym** wählen, aktivieren, speichern.

## 3. Datenbank anlegen

1. Links **Build → Firestore Database → Datenbank erstellen**.
2. Standort: `eur3 (europe-west)` oder `europe-west3 (Frankfurt)`.
3. **Im Produktionsmodus starten**, erstellen.
4. Reiter **Regeln**: alles löschen und den Inhalt der Datei `firestore.rules` einfügen. **Veröffentlichen**.

## 4. Web-App registrieren und Konfiguration kopieren

1. Oben links auf das Zahnrad, **Projekteinstellungen**, Reiter **Allgemein**.
2. Ganz unten bei **Meine Apps** auf das Web-Symbol `</>` tippen. Namen vergeben, **Hosting nicht ankreuzen**, registrieren.
3. Es erscheint ein Codeblock mit `const firebaseConfig = { ... }`. Kopiere ihn komplett. Du fügst ihn später in die App ein.

## 5. App ins Internet stellen

Die einfachste Variante ist Netlify Drop:

1. Öffne <https://app.netlify.com/drop> (Konto nötig, kostenlos).
2. Ziehe den **ganzen Ordner** `spulenlager` (mit `index.html`, `sw.js` und den anderen Dateien) auf die Seite.
3. Du bekommst eine Adresse wie `https://xyz.netlify.app`. Das ist deine App.

Alternativen sind GitHub Pages oder Cloudflare Pages. Wichtig ist nur, dass die Adresse mit `https://` beginnt.

## 6. Auf dem iPhone installieren

1. Öffne die Adresse in **Safari**.
2. **Teilen**-Symbol, **Zum Home-Bildschirm**, **Hinzufügen**.
3. Starte die App über das neue Symbol. Beim ersten Start siehst du die Einrichtung:
   - Füge die kopierte `firebaseConfig` in das große Feld ein.
   - Der Lager-Code ist schon ausgefüllt. Das ist euer gemeinsames Passwort.
   - Tippe auf **Verbinden**.
4. Tippe auf **Bestand aus der Liste laden**. Damit stehen deine 94 Spulen in der App.

## 7. Kumpel einladen

1. In der App oben rechts auf das Zahnrad tippen, **Code kopieren**, und ihm den Code schicken.
2. Er öffnet die Adresse aus Schritt 5 in Safari und legt die App auf den Home-Bildschirm.
3. Er startet die App über das Symbol, fügt den Code in das große Feld ein und tippt auf **Verbinden**.

Die Reihenfolge ist wichtig: Erst die App auf den Home-Bildschirm legen, dann den Code in der installierten App einfügen. Die installierte App hat in iOS ihren eigenen Speicher und sieht eine Einrichtung aus Safari nicht.

## Scanner (Barcode am Karton)

- Unten auf **Scannen** tippen, Kamera erlauben und den Strichcode vor die Kamera halten. Bekannte Kartons werden erkannt, du bestätigst und die Spule kommt ins Lager.
- Ein unbekannter Code öffnet das Hinzufügen-Fenster. Du wählst einmal Sorte und Farbe, die App merkt sich den Code, und beim nächsten Mal klappt es automatisch.
- Die gemerkten Codes liegen in der Datenbank. Dafür müssen die **Firestore-Regeln** aus der Datei `firestore.rules` veröffentlicht sein (Firestore Database, Reiter Regeln, Inhalt ersetzen, Veröffentlichen). Ohne diese Regeln werden Spulen trotzdem hinzugefügt, nur der Code wird nicht gemerkt.
- Spulen und Nachfüllungen werden nicht getrennt gezählt.

## Gut zu wissen

- **Kosten:** Der kostenlose Spark-Tarif von Firebase reicht für zwei Leute weit aus. Es fällt keine Zahlungsmethode an.
- **Offline:** Die App öffnet auch ohne Internet. Änderungen werden übertragen, sobald du wieder online bist.
- **Sicherheit:** Der Lager-Code steckt im Pfad der Datenbank. Die Regeln erlauben nur angemeldeten Nutzern den Zugriff, und der Code ist lang und zufällig. Gib den Code nur an Leute weiter, die den Bestand sehen sollen.
- **Updates der App:** Wenn du Dateien änderst und neu hochlädst, ändere in `sw.js` die Zeile `const CACHE = "spulenlager-v6";` (z. B. auf `v7`), damit die Handys die neue Version laden.
- **Trennen:** Zahnrad, **Trennen**. Der Bestand bleibt in der Cloud, du kannst dich mit demselben Code wieder verbinden.
