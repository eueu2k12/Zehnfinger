# Zehn-Finger-Schreiben (Web-App für iPad)

Lernprogramm zum 10-Finger-Schreiben für Kinder und Anfänger – Version 0.2612
Copyright by Patrick Uhle

24 Lektionen von der Grundstellung bis zu ganzen Sätzen. Läuft im Browser, ohne Installation,
ohne Server-Code und ohne Internet (nach dem ersten Öffnen). Der Fortschritt bleibt auf dem iPad gespeichert.

Geeignet für iPad mini 4 (iPadOS 15) und iPad Pro mit angeschlossener USB-Tastatur.

## 1. Auf GitHub hochladen (GitHub Pages)

1. Auf github.com ein neues Repository anlegen, z. B. `zehnfinger`. (Öffentlich, damit GitHub Pages kostenlos funktioniert.)
2. Alle Dateien aus diesem Ordner hochladen („Add file“ → „Upload files“). Es gibt keine Unterordner und keine versteckten Dateien:
   Alle Dateien (auch die drei `icon-…png`) liegen direkt im Hauptverzeichnis des Repositorys.
3. Im Repository: **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**,
   Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ca. 1–2 Minuten ist die App erreichbar unter
   `https://DEIN-NAME.github.io/zehnfinger/`.

## 2. Auf dem iPad einrichten (Vollbild)

1. Die Adresse in **Safari** öffnen.
2. Auf das **Teilen-Symbol** tippen → **„Zum Home-Bildschirm“** → „Hinzufügen“.
3. Die App ab sofort über das neue Symbol starten. Sie läuft dann im **Vollbild ohne Browserleiste**
   und funktioniert auch **offline**.

Tipp: Einmal mit Internet öffnen, damit sich die App für den Offline-Betrieb selbst speichert.

## 3. USB-Tastatur

- Tastatur über den passenden Adapter anschließen (iPad mini 4: Lightning-auf-USB-Kamera-Adapter,
  neue iPad Pro: USB-C).
- Unter **Einstellungen → Allgemein → Tastatur → Hardware-Tastatur** das Layout **Deutsch** wählen,
  damit Y/Z, Umlaute und ß stimmen.
- Beim Üben erscheint keine Bildschirmtastatur, die Eingaben kommen direkt von der USB-Tastatur.

## 4. Fortschritt

- Wird nach jeder Lektion automatisch gespeichert, außerdem beim Schließen der App und mit Strg/Cmd + S.
- Unter **„Fortschritt“** gibt es außerdem „Jetzt speichern“, eine Sicherung als Datei oder als Code
  (z. B. zum Umziehen auf ein anderes iPad) und „Alles zurücksetzen“.
- Der Fortschritt liegt im lokalen Speicher der Home-Bildschirm-App. Wird die App vom Home-Bildschirm
  gelöscht oder der Safari-Websitedaten-Speicher geleert, ist er weg – eine Sicherung lohnt sich daher gelegentlich.

## 5. Aktualisieren

Neue Dateien ins Repository hochladen. In `sw.js` die Zeile `var CACHE = ...` hochzählen
(z. B. `-2`), damit die iPads die neue Version laden.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (Lerninhalte, Tastatur, Hände, Speichern) |
| `manifest.webmanifest` | Angaben für die Installation auf dem Home-Bildschirm |
| `sw.js` | Offline-Betrieb |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App-Symbole |
