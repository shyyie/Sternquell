# Die Erbin von Sternquell

Ein interaktives Zauberschul-Mystery als Buch zum Mitspielen: zwei Staffeln mit je acht Kapiteln, erzählt von einer KI-Spielleiterin.

## Dateien

```
index.html               das ganze Spiel
manifest.webmanifest     damit es sich auf dem Handy wie eine App installieren lässt
sw.js                    hält das Spiel offline bereit
icons/icon-192.png       App-Symbol
icons/icon-512.png       App-Symbol groß
icons/icon-maskable-512.png  App-Symbol für Android
icons/apple-touch-icon.png   App-Symbol für iPhone und iPad
icons/logo.svg           das Logo als Vektorgrafik
README.md                diese Anleitung
```

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `sternquell`.
2. Alle Dateien hochladen (Add file → Upload files). Der Ordner `icons` muss mit hoch.
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach ein bis zwei Minuten ist das Spiel unter `https://DEINNAME.github.io/sternquell/` erreichbar.

## Auf dem iPhone als App

Die Adresse in Safari öffnen → Teilen-Knopf → „Zum Home-Bildschirm“. Dann startet Sternquell wie eine eigene App mit dem Logo.

## KI-Spielleiterin

Außerhalb von Claude braucht das Spiel einen eigenen Schlüssel von Anthropic:

1. Auf console.anthropic.com ein Konto anlegen und Guthaben aufladen. Am besten ein monatliches Limit setzen.
2. Einen API-Schlüssel erstellen.
3. Im Spiel: Menü → „KI-Schlüssel“ → einfügen → Speichern.

Der Schlüssel wird nur im Browser auf deinem Gerät gespeichert. **Lade ihn niemals ins Repository hoch** und schreib ihn nirgends in die Dateien.

## Spielstand mitnehmen

Spielstände werden pro Gerät und pro Adresse gespeichert. Um deinen Stand aus Claude auf GitHub (oder auf ein anderes Gerät) zu bringen: Menü → „Spielstand sichern“ → Code kopieren, und in der anderen Version unter „Spielstand wiederherstellen“ einfügen.
