# English-App: Anleitung

## 1. Repo auf GitHub anlegen

1. Auf https://github.com/new gehen.
2. **Repository name:** `english`
3. **Public** auswählen (GitHub Pages ist für öffentliche Repos kostenlos).
4. Kein README, keine .gitignore, keine Lizenz ankreuzen (die Dateien bringst du mit).
5. **Create repository** klicken.

## 2. Dateien hochladen per Terminal

Lade die Dateien `index.html`, `README.md`, `Prompt.md` und `Anleitung.md` aus dem Projektordner herunter und lege sie in einen neuen Ordner, z. B. `~/english`. Dann im Terminal:

```bash
cd ~/english
git init
git add .
git commit -m "English-App: erste Version"
git branch -M main
git remote add origin https://github.com/Langphysik/english.git
git push -u origin main
```

Wenn du nach einem Passwort gefragt wirst, nimm dein GitHub-Token (wie bei der Radtraining-App).

## 3. GitHub Pages einschalten

1. Im Repo auf **Settings → Pages** gehen.
2. Unter **Build and deployment → Source:** „Deploy from a branch“.
3. **Branch:** `main`, Ordner `/ (root)`, **Save**.
4. Nach ein bis zwei Minuten läuft die App unter
   **https://langphysik.github.io/english/**

## 4. Aufs Handy holen (installieren)

Zum Repo gehören dafür auch `manifest.json`, `sw.js` und die Icons (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`).

- **Android / Chrome:** Die Adresse öffnen, Menü ⋮ → **App installieren** (oder „Zum Startbildschirm hinzufügen“).
- **iPhone (Safari):** Teilen-Symbol → **Zum Home-Bildschirm**.
- **Computer (Chrome/Edge):** Installieren-Symbol rechts in der Adressleiste.

Die App läuft danach auch offline. Nach einem Update einmal öffnen, schließen und wieder öffnen, dann ist die neue Version da.

## 5. So benutzt du die App

1. Englischgespräch mit Claude führen.
2. Am Ende den Prompt aus `Prompt.md` (oder aus der App, Tab **Import**, „Prompt kopieren“) in den Chat schicken.
3. Die Antwort kopieren, in der App unter **Import** einfügen, **Prüfen**, dann **Übernehmen**.
4. Täglich im Tab **Lernen** die fälligen Karten wiederholen. Dort kannst du auch auf **Fehler** umschalten und deine Fehler üben. Ein Fehler gilt als ausgemerzt, wenn du ihn dreimal hintereinander richtig weißt.
   Unter **Eigene** kannst du selbst Wörter und Sätze eintippen und sofort üben. Sie kommen danach auch in die normale Wiederholung unter **Wörter**.
5. Im Tab **Erfolge** siehst du Aktivität, Wortschatz-Kurve, Minuten pro Woche und Meilensteine.

**Meine Auswertung** (Aufklappmenü oben auf der Startseite):

- **Strukturzusammenfassung:** deine offenen Fehler, nach Prinzipien geordnet, jeweils mit Beispielsatz.
- **Tipps:** eine englische Stimme geht deine Fehler durch, mit Pausen zum Nachsprechen.
- Beides funktioniert ohne Claude. Für Beispielsätze zu deinen Themen: **Prompt mit meinen Fehlern kopieren**, in Claude einfügen, die Antwort dort oder unter **Import** einfügen.

**Streak:** Ein Tag zählt, wenn du ein Gespräch importiert oder mindestens eine Karte wiederholt hast.

**Wichtig:** Die Daten liegen nur im Browser auf dem jeweiligen Gerät. Unter ⚙️ → **Backup herunterladen** regelmäßig sichern. Mit derselben Seite kannst du ein Backup auch auf einem anderen Gerät wiederherstellen.

## 6. Später etwas ändern

Neue Version von `index.html` in den Ordner legen, dann:

```bash
cd ~/english
git add .
git commit -m "Update"
git push
```
