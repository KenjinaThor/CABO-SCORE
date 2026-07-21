# 🎴 CABO Punktezähler

Ein moderner Punktezähler für das Kartenspiel **CABO** – als Web-App (PWA) für Smartphone
und Tablet, mit automatischer Wertung, Kamikaze-Regel, Rundenverlauf und Offline-Modus.

![Icon](icons/icon-192.png)

## ✨ Funktionen

- **2–8 Spieler** mit eigenen Namen
- **Automatische Wertung**: Kartensummen eintragen, Cabo-Rufer antippen – fertig.
  Die App verrechnet 0 Punkte für die beste Hand, **+5 Strafe** bei verfehltem Cabo (in den Optionen einstellbar),
  die **Kamikaze-Regel** (2× 12 + 2× 13 → 0 Punkte, alle anderen +50) und die
  **Rettung bei genau 100** (Rücksetzung auf 50)
- **Live-Vorschau** der Punkte schon bei der Eingabe
- **Rundenverlauf** und **Rückgängig-Funktion**
- **Automatisches Speichern** – App schließen und später weiterspielen
- **Offline nutzbar** und als App **auf dem Home-Bildschirm installierbar** (PWA)
- Eingebaute **Spielregeln / Anleitung** (📖 oben rechts in der App)

## 🚀 Auf GitHub Pages veröffentlichen (Schritt für Schritt)

1. **Repository anlegen**
   Auf [github.com](https://github.com) → oben rechts **+** → **New repository** →
   Name z. B. `cabo-punktezaehler` → **Public** → **Create repository**.

2. **Dateien hochladen**
   Im neuen Repository auf **„uploading an existing file"** (bzw. *Add file → Upload files*)
   klicken und **alle Dateien und Ordner aus diesem Paket** hineinziehen:

   ```
   index.html
   manifest.webmanifest
   sw.js
   .nojekyll
   icons/ (kompletter Ordner mit 4 PNG-Dateien)
   README.md
   ```

   > 💡 Beim Upload per Browser den `icons`-Ordner einfach mitziehen – GitHub übernimmt
   > die Ordnerstruktur automatisch. Danach **Commit changes** klicken.

3. **GitHub Pages aktivieren**
   Im Repository: **Settings → Pages** → unter *Build and deployment*
   bei **Source** „Deploy from a branch" wählen → Branch **main**, Ordner **/ (root)** → **Save**.

4. **Fertig!** Nach 1–2 Minuten ist die App erreichbar unter:

   ```
   https://DEIN-BENUTZERNAME.github.io/cabo-punktezaehler/
   ```

   (Die genaue Adresse zeigt GitHub oben auf der Pages-Seite an.)

## 📱 Auf dem Handy/Tablet installieren

Die App läuft direkt im Browser – installiert wirkt sie aber wie eine echte App
(eigenes Icon, Vollbild, offline nutzbar):

**iOS (iPhone/iPad, Safari):**
1. Die GitHub-Pages-Adresse in **Safari** öffnen
2. **Teilen-Symbol** (Quadrat mit Pfeil) antippen
3. **„Zum Home-Bildschirm"** wählen → **Hinzufügen**

**Android (Chrome):**
1. Die Adresse in **Chrome** öffnen
2. Menü **⋮** oben rechts antippen
3. **„Zum Startbildschirm hinzufügen"** bzw. **„App installieren"** wählen

## 🔄 Später etwas ändern

Einfach die gewünschte Datei im Repository öffnen → Stift-Symbol (**Edit**) →
ändern → **Commit changes**. GitHub Pages aktualisiert die Seite automatisch.

> ⚠️ Wenn du `sw.js` oder `index.html` änderst und die Änderung auf dem Handy nicht
> sofort erscheint: In `sw.js` die Zeile `const CACHE = "cabo-v1";` auf `"cabo-v2"`
> erhöhen – dann holt sich die App die neue Version.

## 📂 Projektstruktur

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (Design, Logik, Regeln) |
| `manifest.webmanifest` | Macht die App installierbar (Name, Icon, Farben) |
| `sw.js` | Service Worker – Offline-Modus |
| `icons/` | App-Icons (192/512 px, Apple Touch Icon, Favicon) |
| `.nojekyll` | Sagt GitHub Pages, dass keine Jekyll-Verarbeitung nötig ist |

## 🃏 Spielregeln (Kurzfassung)

Ziel ist es, möglichst **wenige Punkte** zu sammeln. Jeder hält 4 verdeckte Karten;
reihum wird gezogen, getauscht oder abgeworfen. Karten 7/8 = eigene Karte ansehen,
9/10 = fremde Karte ansehen, 11/12 = Karten tauschen. Wer glaubt, die niedrigste
Summe zu haben, ruft **„Cabo!"** – danach ist jeder noch einmal am Zug, dann wird
abgerechnet. Wer das Punktelimit (Standard 100) überschreitet, beendet das Spiel;
es gewinnt, wer die wenigsten Punkte hat. Die vollständige Anleitung steckt in der
App unter 📖.

---

Viel Spaß beim Spielen! 🦎
