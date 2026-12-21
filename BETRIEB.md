# FakturaPur: Betrieb und Technik

Diese Seite ist für den Systemadministrator und für Installationen mit einem zentralen Rechner (Server). Die Installation am Arbeitsplatz und der E-Rechnungs-Viewer stehen in der [README](README.md).

## Zentraler Rechner (Server)

### Voraussetzungen

- Windows 11, Administratorrechte
- Der Rechner läuft am Netzteil und das Heimnetz ist in Windows auf „Privat“ eingestellt.
- Möglichst eine feste IP-Adresse für den Rechner, zum Beispiel in der FRITZ!Box.

Die ausführliche Anleitung `NOTEBOOK_SERVER.html` liegt im Programmpaket.

### Einrichtung mit `setup.ps1`

1. **ZIP entpacken**, zum Beispiel nach `D:\Transfer\FakturaPur\FakturaPur-<Version>-win-x64`.
2. **PowerShell als Administrator** öffnen (Start, „PowerShell“, Rechtsklick, „Als Administrator ausführen“) und in den entpackten Ordner wechseln.
3. **Datenbank wählen.** Das Paket enthält kein PostgreSQL. Es gibt zwei Wege:
   - **Eigenes PostgreSQL** (selbst installiert oder im Netz vorhanden):
     `-Datenbank Extern -Verbindung "Host=localhost;Port=5432;Username=postgres;Password=..." -PgBin "C:\Program Files\PostgreSQL\19\bin"`
   - **Ohne PostgreSQL**, für kleine Umgebungen: `-Datenbank Sqlite`. Später lässt sich der Server mit `scripts\postgresql-umstellen.ps1` auf PostgreSQL umstellen.

   Ohne eine der beiden Angaben bricht `setup.ps1` mit „In diesem Paket fehlt PostgreSQL“ ab. Ein eingegebenes Kennwort steht danach im Verlauf der PowerShell; ändern Sie es nach der Einrichtung.
4. **Vorschau** (ändert nichts), hier mit SQLite und den Daten auf `D:\FakturaPurDaten`:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -DataDir D:\FakturaPurDaten -Datenbank Sqlite -WhatIf
   ```

   Die Zeilen „NUR ANZEIGE“ zeigen, was später geschieht. Ohne `-DataDir` liegen die Daten in `C:\ProgramData\FakturaPur`.
5. **Einrichten:** derselbe Befehl ohne `-WhatIf`.

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -DataDir D:\FakturaPurDaten -Datenbank Sqlite
   ```

   Das Skript installiert das Programm nach `C:\Program Files\FakturaPur`, richtet HTTPS (Anschluss 5443) mit eigener Zertifizierungsstelle ein, öffnet die Firewall nur für das eigene Netz, stellt die Energieeinstellungen und den Autostart ein und zeigt einen **Einrichtungscode**. Es meldet jeden Schritt als „Schritt x von y“.
6. **Erster Zugang:** Im Browser auf dem Server-Rechner `http://localhost:5443` öffnen (nur dort erreichbar), den Einrichtungscode eingeben und den ersten Zugang anlegen. Danach läuft FakturaPur nur noch über HTTPS.
7. **Zertifikat auf die Geräte bringen:** Die Datei `C:\Program Files\FakturaPur\FakturaPur-CA.cer` (nur diese, **nie** `FakturaPur-CA.pfx`) per USB-Stick oder E-Mail auf jedes Gerät bringen und dort installieren. Die Schritte je Gerät zeigt FakturaPur auf der Seite „Zertifikat“. Danach rufen Sie FakturaPur mit `https://<IP-Adresse-des-Servers>:5443` auf.
8. **Prüfen:** Aufruf vom Handy ohne Zertifikatswarnung, anmelden, eine Testfirma mit erfundenen Daten anlegen, den Rechner neu starten (ohne sich anzumelden) und vom Handy aufrufen.

Mit eigener Domain lässt sich statt der eigenen Zertifizierungsstelle ein Zertifikat von Let's Encrypt verwenden (`setup.ps1 -Domain ... -AcmeEmail ...`). Das ist in `NOTEBOOK_SERVER.html` beschrieben und noch nicht auf allen Geräten erprobt.

### Aktualisierung am Server

Auf dem Server sieht nur der Systemadministrator den Hinweis auf eine neue Version. Er aktualisiert am Server selbst, als Administrator in der PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\update.ps1" -Version 0.9.19
```

Das Skript lädt das Paket von GitHub, prüft die Prüfsumme, sichert Programm und Daten, spielt die neue Version ein und prüft, ob sie antwortet; sonst holt es den alten Stand zurück. Danach jede Firma einmal öffnen. Legen Sie vorab eine Datensicherung an.

**Zurück zum alten Stand:**

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\update.ps1" -Rollback
```

Achtung: Alles, was seit der Aktualisierung erfasst wurde, fehlt dann. Die Ordner `...vor-Update` enthalten vollständige Kopien mit Personendaten; löschen Sie sie, sobald alles geprüft ist.

### Datensicherung

Im Servermodus sichert FakturaPur täglich um 02:00 Uhr; die Uhrzeit ist einstellbar. War der Rechner zu dieser Zeit ausgeschaltet, wird die Sicherung beim nächsten Start nachgeholt. Ablageort, Netzwerkpfad (NAS) und Passwort stellen Sie unter „Datensicherung“ ein. Eine Gesamtsicherung enthält auch die Zugangsdaten; legen Sie deshalb ein Sicherungspasswort fest.

### Ablageordner, Eingangsordner und Prüfer

Der Server-Administrator trägt Eingangs- und Ablageordner in der App ein, nur aus dem eigenen Netz: einen lokalen Ordner des Servers oder einen NAS-Pfad mit Benutzer und Kennwort. Änderungen an Ordner- und NAS-Zielen (auch bei der Datensicherung) bestätigt er mit dem zweiten Faktor; richten Sie ihn vorher unter „Mein Zugang“ ein. Die nötigen Rechte und gesperrten Ordner beschreibt `NOTEBOOK_SERVER.html`. Mit einem echten NAS ist das noch nicht erprobt.

Für eine Betriebsprüfung legen Sie unter „Benutzer“ einen Benutzer mit der Rolle „Prüfer“ an und legen auf der Seite „Betriebsprüfung“ fest, welche Jahre er sieht und bis wann (höchstens 90 Tage).

### Entfernen

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\remove.ps1"
```

Die Daten bleiben erhalten; mit `-RemoveData` werden sie nach Rückfrage gelöscht.

## Rückmeldung und Fehler

In der App stellt „Problem melden“ eine fertige E-Mail an info@iproda.de zusammen, mit Version, Betriebsart und auf Wunsch einem Systemprotokoll. Aus dem Protokoll entfernt FakturaPur persönliche Angaben vorher automatisch (ohne Gewähr); Sie sehen den ganzen Text vor dem Senden.
