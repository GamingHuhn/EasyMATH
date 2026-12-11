# EasyMATH
Deutschsprachiges digitales Matheheft für iPhone, Tablet und PC. 32 Themen mit zufällig erzeugten Aufgaben, Rechenwegen, Erklärbär, lokal gespeicherten Notizen und Sandbox.

## Start
Die Dateien in das Hauptverzeichnis eines GitHub-Repositorys hochladen (nicht den umgebenden Ordner). Settings → Pages → Deploy from a branch → main / (root) → Save. Danach die von GitHub angezeigte URL in Safari öffnen, Teilen → Zum Home-Bildschirm. Kein Konto in der App nötig. Offline-Nutzung nach erfolgreichem erstem Laden. Lokal kann man `python -m http.server 8000` im Projektordner starten.

## Sandbox & Schrifterkennung
Neue leere Seiten, Stift, Radierer und Rückgängig; ✓ erkennt die sichtbare Seite. Erkannte Zeichen in der Vorschau prüfen/korrigieren. Für verschiedene eigene Aufgaben je eine Zeile benutzen. Für Umformungen derselben linearen Gleichung den entsprechenden Schalter aktivieren. Numerische Rechnungen werden auf Gleichheit geprüft; lineare Gleichungen werden gelöst bzw. auf dieselbe Lösung geprüft. Ein einzelner Ausdruck ohne Ergebnis wird berechnet, nicht als richtige Antwort gewertet. Brüche als `a/b` schreiben, Multiplikation mit Punkt oder Stern. Erkennung ist experimentell (einfaches lokales neuronales Modell, Ziffern und begrenzte Rechenzeichen, keine verlässliche Erkennung verschachtelter oder zweidimensionaler Notation). Nicht alle mathematischen Ausdrücke sind prüfbar. Die Bestätigung ist erforderlich, um Fehlinterpretationen zu vermeiden. Keine Übertragung von Handschrift, kein Server, Daten verbleiben im Browser. Keine native IPA-Datei.

## Entwicklung
`index.html` enthält die Übungslogik und Oberfläche. `handwriting.js` enthält die Erkennung und einen eingeschränkten mathematischen Parser ohne eval. `ocr-model.js` enthält das lokale Modell, trainiert auf scikit-learn-Digits und synthetisch erzeugten Zeichen. `sw.js` unterstützt Offline-Start.
