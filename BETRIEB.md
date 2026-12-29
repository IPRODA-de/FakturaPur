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

### Zertifikat aus einer PEM-Datei eines anderen Werkzeugs (freiwillig)

Ohne diesen Schritt ändert sich nichts: `setup.ps1` und `update.ps1` richten dafür nichts ein. Erneuert ein anderes Werkzeug das Zertifikat für Ihren eigenen Domainnamen und legt es als **eine PEM-Datei** ab (Zertifikat, Zwischenzertifikate, unverschlüsselter Schlüssel), übernimmt FakturaPur es mit `uebernehmen-cert.ps1`. Voraussetzung: Die Domain ist mit `setup.ps1 -Domain` eingerichtet (ab Version 0.9.28). PowerShell als Administrator, im Ordner `C:\Program Files\FakturaPur\scripts`; `rechnung.example.de` und `D:\Zertifikate\zertifikat.pem` sind erfundene Beispiele für Ihren Namen und Ihre Datei:

```
powershell -ExecutionPolicy Bypass -File .\uebernehmen-cert.ps1 -Domain rechnung.example.de -Pem D:\Zertifikate\zertifikat.pem -Pruefen
powershell -ExecutionPolicy Bypass -File .\uebernehmen-cert.ps1 -Domain rechnung.example.de -Pem D:\Zertifikate\zertifikat.pem
powershell -ExecutionPolicy Bypass -File .\uebernehmen-cert.ps1 -Domain rechnung.example.de -Pem D:\Zertifikate\zertifikat.pem -Einrichten
```

- `-Pruefen` meldet nur und ändert nichts. Ohne Angabe übernimmt das Skript sofort. `-Einrichten` legt die Aufgabe „FakturaPur Zertifikat Übernahme <Domain>“ an (täglich 5:00 Uhr, SYSTEM), je Domain eine eigene.
- Übernommen wird nur, wem der Rechner vertraut: Die Kette muss mit den Zwischenzertifikaten aus der Datei bis zu einem Stammzertifikat des Rechners reichen (geprüft ohne Netzzugriff). Selbst ausgestellte, Test- oder unvollständige Zertifikate lehnt das Skript ab, das bisherige bleibt. Stammt das Zertifikat von einer eigenen Zertifizierungsstelle, muss deren Stammzertifikat im Rechnerspeicher „Vertrauenswürdige Stammzertifizierungsstellen“ liegen.
- Die Datei wird nur gelesen. Der Schlüssel geht nicht exportierbar in den Speicher des Rechners; es entsteht keine PFX- oder Schlüsseldatei. Die PEM-Datei und ihr Ordner dürfen für „Jeder“, „Benutzer“ und „Authentifizierte Benutzer“ weder lesbar noch änderbar sein, sonst übernimmt das Skript nichts; nur SYSTEM, Administratoren und das liefernde Werkzeug sollen Zugriff haben (Ordner unter `C:\ProgramData` erben standardmäßig Leserecht für „Benutzer“; dann die Vererbung abschalten).
- Übernommen wird nur ein Zertifikat, das später abläuft als das benutzte (außer das benutzte fehlt, ist abgelaufen oder ein Testzertifikat).
- Ist das Zertifikat gleich, passiert nichts. Sonst startet FakturaPur kurz neu; liefert der Server danach nicht das neue Zertifikat aus, gilt wieder das alte, das Skript endet mit Fehler und `acmeStatus` in `server.json` nennt den Grund.
- `renew-cert.ps1` erneuert und mahnt diese Domain nicht mehr. Läuft das Zertifikat in der Datei in weniger als 20 Tagen ab, meldet das die Übernahme und FakturaPur erinnert.
- Zurück zu Let's Encrypt durch FakturaPur: die Aufgabe der Domain in der Aufgabenplanung löschen, die Domain entfernen und neu einrichten, **mit `-Produktion`** (sonst gibt es nur ein Testzertifikat) und mit Ihren früheren Angaben (`-AcmeHook`, `-AcmeEmail`). Zweite Domain: `setup.ps1 -OhneDomain2`, dann `setup.ps1 -Domain2 <zweite> -Produktion`. Erste Domain: `setup.ps1 -OhneDomain` (entfernt **beide**, deren Aufgaben auch löschen), dann `setup.ps1 -Domain <erste> -Domain2 <zweite> -Produktion`.

### Aktualisierung am Server

Auf dem Server sieht nur der Systemadministrator den Hinweis auf eine neue Version.

**Per Klick (ab 0.9.23 auch von einem anderen Rechner):** Melden Sie sich als Systemadministrator an, entweder im eigenen Netz über `https://` oder am Server selbst unter `localhost`, `127.0.0.1` oder `[::1]`. Aus dem Internet und über `http://` aus dem Netz gibt es den Knopf nicht. In der Hinweisleiste „Eine neue Version … ist verfügbar“ klicken Sie auf „Jetzt aktualisieren“, bestätigen die Rückfrage und dann mit Ihrem zweiten Faktor. Alle angemeldeten Benutzer werden sofort gewarnt; die Aktualisierung beginnt zwei Minuten später, während des Neustarts sind alle abgemeldet. Der Server startet die Windows-Aufgabe „FakturaPur Aktualisierung“ (Ordner `\FakturaPur`, Konto SYSTEM, ohne Zeitplan); sie prüft Prüfsumme und Signatur, sichert Programm und Daten und holt bei einem Fehler den alten Stand zurück. Stand, Ergebnis und bei einem Fehler Grund und Protokoll zeigt FakturaPur dem Systemadministrator selbst an.

Läuft ein Proxy oder Tunnel davor, muss er unter `KnownProxies` eingetragen sein und die Kopfzeilen `X-Forwarded-For` und `X-Forwarded-Proto` setzen. Ein nicht eingetragener Proxy oder Tunnel ohne diese Kopfzeilen lässt Fremde wie Rechner aus dem eigenen Netz aussehen; das betrifft auch die Verwaltungsseiten. Dasselbe gilt für jede Weitergabe ohne Kopfzeilen: einen Router, der Besucher aus dem Internet unter seiner Adresse im Netz weiterreicht (Quell-NAT), eine Portweiterleitung auf dem Server (`netsh interface portproxy`), `ssh -R` oder einen TCP-Tunnel. Richten Sie so etwas für FakturaPur nicht ein.

**Notfallweg ohne Klick**, am Server als Administrator in der PowerShell (statt `0.9.21` steht die Nummer der neuen Version):

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\update.ps1" -Version 0.9.21
```

Das Skript lädt das Paket von GitHub, prüft Signatur und Prüfsumme, sichert Programm und Daten, spielt die neue Version ein und prüft, ob sie antwortet; sonst holt es den alten Stand zurück. Ohne gültige Signatur ändert es nichts. Wer das Paket selbst herunterlädt (`-Package`), legt `.sha256`, `update.json` und `update.json.sig` aus derselben Veröffentlichung daneben. Danach jede Firma einmal öffnen. Legen Sie vorab eine Datensicherung an.

**Erste Aktualisierung auf 0.9.21:** Entpacken Sie das neue Paket und führen Sie dessen `scripts\update.ps1 -Version 0.9.21` aus, nicht das Skript im Programmordner. Entpacken Sie in einen Ordner, in dem nur Administratoren schreiben dürfen (nicht in eine Netzwerkfreigabe), und vergleichen Sie vorher die SHA-256 der ZIP-Datei (`Get-FileHash <Datei>`) mit einer zweiten Quelle, zum Beispiel der Webseite: beim ersten Mal beweist die Signatur die Herkunft noch nicht. Nur das neue Skript richtet die Aufgabe für den Klick ein. Mit dem alten Skript läuft FakturaPur auch, der Knopf meldet dann aber, dass die Aufgabe fehlt.

**Kein Hinweis auf eine neue Version?** Bis 0.9.20 hat ein Server nicht nach neuen Versionen gesucht, weil `setup.ps1` die Datei `VERSION.txt` nicht in den Programmordner kopiert hat. Ab 0.9.21 ist das behoben. Unter „Einstellungen“, „Daten“ sucht „Jetzt nach Updates suchen“ sofort (nur Systemadministrator) und nennt den Grund, wenn es nicht klappt. Ohne diesen Knopf läuft die erste Suche wenige Minuten (höchstens zehn) nach dem Start.

**Zurück zum alten Stand:**

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\update.ps1" -Rollback
```

Achtung: Alles, was seit der Aktualisierung erfasst wurde, fehlt dann. Die Ordner `...vor-Update` enthalten vollständige Kopien mit Personendaten; löschen Sie sie, sobald alles geprüft ist.

**„Die Daten stammen aus einer neueren Version“ nach einem Update:** Am Server holt `-Rollback` Programm und Daten gemeinsam zurück. Läuft trotzdem ein älteres Programm mit neueren Daten (zum Beispiel bei PostgreSQL), installieren Sie zuerst wieder die neuere Version. Läuft sie nicht, ersetzen Sie unter „Datensicherung“ jede betroffene Firma aus der Sicherung vor dem Update (Dateiname endet auf `_pre-update.zip`). Alles, was nach dieser Sicherung erfasst wurde, fehlt dann.

### Aktualisierung wurde unterbrochen

Bei Stromausfall, beendetem Skript oder nach der Zeitgrenze von vier Stunden kann FakturaPur stehen bleiben. Die Daten sind nicht gelöscht. Welcher Schritt zuletzt lief, steht in `update-protokoll.txt` im Programmordner (Klick) oder in der Konsole; `update.ps1` und `setup.ps1` merken sich den Abschnitt und nennen beim nächsten Lauf den richtigen Weg.

| Abgebrochen bei | Richtig | Falsch |
|---|---|---|
| Sperren oder Sichern (das alte Programm ist vollständig) | `setup.ps1` aus `C:\Program Files\FakturaPur\scripts` ohne weitere Angaben: setzt die Rechte und startet | `-Rollback`: holt einen **älteren** Stand, neuere Eingaben fehlen |
| „Neue Version einspielen“ (Programm fehlt oder ist unvollständig) | `update.ps1 -Rollback`: holt den eben gesicherten Stand | `update.ps1` erneut |
| Rückfall | `update.ps1 -Rollback` erneut | |

Meldet ein Skript, die Daten lägen unter einem Ordner mit `.probe-` im Namen, halten Sie **zuerst FakturaPur an** (als Administrator: `Stop-ScheduledTask -TaskPath '\FakturaPur\' -TaskName 'FakturaPur'`), sonst scheitert das Umbenennen. Führen Sie dann den genannten `Rename-Item`-Befehl aus. Liegt unter dem eigentlichen Namen inzwischen ein anderer (leerer) Ordner, benennen Sie ihn vorher um; löschen Sie nichts, bevor alles geprüft ist. Danach `setup.ps1` ausführen.

**Wenn `-Rollback` dauerhaft scheitert:** Solange die Merkdatei `C:\Program Files\FakturaPur\update-schritt.txt` besteht, verweigern die Skripte jeden anderen Weg. Löschen Sie sie nur, wenn alles davon zutrifft: Die Meldung von `-Rollback` ist gelesen und ihre Ursache behoben oder nicht behebbar; der Datenordner liegt unter seinem richtigen Namen (nichts mit `.probe-`); `app\FakturaPur.Web.exe` im Programmordner ist vorhanden und vollständig (sonst aus dem Ordner `...vor-Update\<Stand>\app` oder aus dem entpackten Paket derselben Version zurückkopieren); Programm und Daten passen zusammen (beide aus demselben Stand). Danach `setup.ps1` ausführen und die Firmen prüfen. Im Zweifel vorher den ganzen Ordner `...vor-Update` sichern.

### Sonderrechte auf einem übergeordneten Ordner

Meldet ein Skript, ein Konto habe Sonderrechte auf einem Ordner über dem Datenordner (zum Beispiel `C:\`), prüfen Sie zuerst als Administrator mit `icacls C:\` (den gemeldeten Ordner einsetzen), welches Konto dort eingetragen ist. Ein verwaistes Konto erscheint nur als Kennung der Form `S-1-5-21-…` ohne Namen; entfernen Sie es mit `icacls C:\ /remove "*S-1-5-21-…"` (die vollständige Kennung aus der Ausgabe) und starten Sie das Skript erneut. Einträge mit Namen und andere Kennungen (etwa `S-1-15-…`) entfernen Sie nicht. Auf einem Rechner in einer Domäne erscheinen auch gültige Konten ohne Namen, wenn der Domänencontroller nicht erreichbar ist: klären Sie dort vorher mit der IT, ob das Konto wirklich gelöscht ist. Notieren Sie die Ausgabe von `icacls` vor der Änderung. Bleibt die Meldung, verlegen Sie den Datenordner.

### Datenordner verlegen

Nötig, wenn `setup.ps1` oder `update.ps1` meldet, dass andere einen Ordner über dem Datenordner ändern dürfen. Alle Befehle als Administrator in der PowerShell; Beispiel von `D:\Daten\FakturaPur` nach `D:\FakturaPurDaten` (ungeprüft, vorher eine Datensicherung anlegen):

1. FakturaPur anhalten: `Stop-ScheduledTask -TaskPath '\FakturaPur\' -TaskName 'FakturaPur'`
2. Ordner verschieben (gleiches Laufwerk): `Move-Item -LiteralPath 'D:\Daten\FakturaPur' -Destination 'D:\FakturaPurDaten'`. Gibt es `D:\Daten\FakturaPur.vor-Update`, verschieben Sie ihn als `D:\FakturaPurDaten.vor-Update` mit.
3. In `C:\Program Files\FakturaPur\server.json` bei `dataDir` den neuen Pfad eintragen, mit doppelten Schrägstrichen: `"D:\\FakturaPurDaten"`.
4. `powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\setup.ps1"` ausführen: setzt die Rechte, passt die Aufgabe an und startet.
5. In FakturaPur unter „Datensicherung“ das Ziel prüfen; wer `copy-setup.ps1` benutzt, führt es erneut aus.

### Windows-Aufgaben

FakturaPur startet als Windows-Aufgabe (Konto LOKALER DIENST, beim Hochfahren). Die Aufgaben „FakturaPur“ und „FakturaPur Zertifikat“ liegen in der Aufgabenplanung im Ordner **`\FakturaPur`**. Ältere Installationen hatten sie im Hauptordner; `update.ps1` zieht sie um (Konto, Zeitplan und Einstellungen bleiben, eine laufende Aufgabe wird vorher angehalten und danach wieder gestartet). Verwenden Sie dafür bei der ersten Aktualisierung das Skript **aus dem neuen Paket** (entpacken, dann `scripts\update.ps1`). Die Aufgabe „FakturaPur Sicherungskopie“ (nur wer `copy-setup.ps1` benutzt) bleibt im Hauptordner.

FakturaPur von Hand neu starten, als Administrator in der PowerShell:

```powershell
Stop-ScheduledTask -TaskPath '\FakturaPur\' -TaskName 'FakturaPur'
Start-ScheduledTask -TaskPath '\FakturaPur\' -TaskName 'FakturaPur'
```

### Datensicherung

Im Servermodus sichert FakturaPur täglich um 02:00 Uhr; die Uhrzeit ist einstellbar. War der Rechner zu dieser Zeit ausgeschaltet, wird die Sicherung beim nächsten Start nachgeholt. Ablageort, Netzwerkpfad (NAS) und Passwort stellen Sie unter „Datensicherung“ ein. Eine Gesamtsicherung enthält auch die Zugangsdaten; legen Sie deshalb ein Sicherungspasswort fest.

### Ablageordner, Eingangsordner und Prüfer

Der Server-Administrator trägt Eingangs- und Ablageordner in der App ein, nur aus dem eigenen Netz: einen lokalen Ordner des Servers oder einen NAS-Pfad mit Benutzer und Kennwort. Änderungen an Ordner- und NAS-Zielen (auch bei der Datensicherung) bestätigt er mit dem zweiten Faktor; richten Sie ihn vorher unter „Mein Zugang“ ein. Die nötigen Rechte und gesperrten Ordner beschreibt `NOTEBOOK_SERVER.html`. Mit einem echten NAS ist das noch nicht erprobt.

Für eine Betriebsprüfung legen Sie unter „Benutzer“ einen Benutzer mit der Rolle „Prüfer“ an und legen auf der Seite „Betriebsprüfung“ fest, welche Jahre er sieht und bis wann (höchstens 90 Tage).

### Entfernen

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Program Files\FakturaPur\scripts\remove.ps1"
```

Das entfernt auch die Aufgaben samt dem Ordner `\FakturaPur`. Die Daten bleiben erhalten; mit `-RemoveData` werden sie nach Rückfrage gelöscht.

## Rückmeldung und Fehler

In der App stellt „Problem melden“ eine fertige E-Mail an info@iproda.de zusammen, mit Version, Betriebsart und auf Wunsch einem Systemprotokoll. Aus dem Protokoll entfernt FakturaPur persönliche Angaben vorher automatisch (ohne Gewähr); Sie sehen den ganzen Text vor dem Senden.
