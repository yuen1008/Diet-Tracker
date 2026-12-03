# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

Ein Ernährungs-Tracker im Browser: Laden Sie ein Foto mit Essen und Hand hoch; Gemini nutzt Ihre Handmaße, um Portionsgröße und Nährwerte zu schätzen.

## Funktionen

- Berechnet tägliche Kalorien- und Makroziele aus dem Profil
- Verwendet Handlänge und Handflächenbreite als Größenreferenz
- Analysiert Essensfotos mit Gemini Vision
- Speichert Mahlzeiten, Tageswerte und Kalender
- Nutzt Browser-Speicher, wenn Firebase nicht konfiguriert ist

## Lokal starten

Im Projektordner ausführen:

```bash
python3 -m http.server 8080
```

Öffnen Sie `http://localhost:8080`. `index.html` kann direkt geöffnet werden, ein lokaler Server wird jedoch empfohlen.

## Kostenlose Gemini API einrichten

1. Erstellen Sie einen Gemini-API-Schlüssel in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Öffnen Sie in der App **API & Local Setup** und speichern Sie den Schlüssel.
3. Tragen Sie unter **Profile Setup** Profil, Handlänge und Handflächenbreite in cm ein.
4. Laden Sie ein Bild mit Essen und Hand im selben Bild hoch und analysieren Sie es.

Der Schlüssel wird nur im localStorage dieses Browsers gespeichert. Fügen Sie ihn nie in `index.html` oder Git ein und speichern Sie ihn nicht auf gemeinsam genutzten Geräten.

## Mit GitHub Pages veröffentlichen

Pushen Sie `index.html` und die README-Dateien in den Standard-Branch und wählen Sie unter **Settings → Pages** dessen Stammordner. Jeder Besucher hinterlegt seinen eigenen API-Schlüssel im Browser.

## Daten und Datenschutz

- Im lokalen Modus bleiben Daten nur in diesem Browser und werden beim Löschen der Websitedaten entfernt.
- Wenn die Host-Umgebung Firebase bereitstellt, speichert die App die Daten dort.
- Nährwert- und Portionsangaben sind KI-Schätzungen und keine medizinische oder professionelle Ernährungsberatung.
