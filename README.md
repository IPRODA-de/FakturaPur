# FakturaPur (Beta)

FakturaPur ist ein Rechnungsprogramm für Selbstständige sowie kleine und mittlere Firmen. Sie schreiben Angebote und Rechnungen, erfassen Zeiten, legen Eingangsrechnungen ab und übergeben Ihre Daten an die Steuerberatung. Rechnungen entstehen auf Wunsch als E-Rechnung (ZUGFeRD oder XRechnung).

FakturaPur läuft auf einem Windows-11-Rechner (64 Bit). FakturaPur ist in seinem jetzigen Umfang kostenlos. Neue Zusatzmodule können später kostenpflichtig angeboten werden. Die Webseite zum Produkt finden Sie unter https://www.iproda.de/FakturaPur.html.

> **Beta-Version.** Sie können von Beginn an dabei sein und Wünsche einstellen. Probleme beheben wir zeitnah, wir empfehlen mit Testdaten zu beginnen.

FakturaPur stellt die Technik bereit und leistet keine Steuerberatung. Bitte stimmen Sie Ihr Vorgehen mit Ihrem Steuerberater ab und verwenden Sie es erst nach dessen Freigabe.

## Was FakturaPur kann

**Verkauf**
- **Kunden und Artikel:** Kundenstamm, Artikelstamm mit Standardpreis und Kundenpreisen mit Gültigkeit, eigene Einheiten (zum Beispiel „Sack“ oder „m²“).
- **Angebote** schreiben.
- **Zeiterfassung:** Zeiten je Projekt und Mitarbeiter erfassen, Zeitnachweise für den Kunden erstellen und alte Zeiten aus einer Excel-Vorlage oder JSON-Datei importieren. Aus offenen Zeiten entsteht mit einem Klick ein Rechnungsentwurf.
- **Rechnungen** mit Positionen, Rabatt, Umsatzsteuer und Zahlungsziel, als PDF mit eingebetteter E-Rechnung (ZUGFeRD) oder als reine XRechnung. Die erzeugten Dateien werden mit dem Prüfwerkzeug KoSIT-Validator und mit Mustang geprüft. Auf der Rechnung steht ein QR-Code (GiroCode) zum Bezahlen per Banking-App. Reverse Charge ist berücksichtigt.
- **Storno und Korrektur:** Korrekturen laufen über eine Stornorechnung.
- **Festschreiben (GoBD):** Eine festgeschriebene Rechnung lässt sich nicht mehr ändern; Änderungen werden nachvollziehbar protokolliert.
- **CO2-Block für Heizöl:** Wer Heizöl verkauft, kann je Firma einen CO2-Block auf der Rechnung einschalten. Die Werte tragen Sie selbst ein.
- **Offene Posten im Blick:** Die Übersicht zeigt, was offen, teilbezahlt oder überfällig ist.

**Einkauf und Buchhaltung**
- **Eingangsrechnungen** ablegen und lesbar anzeigen, auch E-Rechnungen (XML, ZUGFeRD), mit Überweisungs-QR-Code (GiroCode). Mit Zahlungsmerker und Aufwandskonto behalten Sie den Überblick.
- **Aufteilen:** Eine Eingangsrechnung lässt sich auf mehrere Konten und Steuersätze verteilen; der Export erfolgt je Teil.
- **Prüfung und Freigabe mit Eingangsstempel:** Eingegangen, geprüft, freigegeben, bezahlt, mit Name, Datum und Uhrzeit je Schritt. Auf Wunsch je Firma einschaltbar; einfach (eine Person) oder streng (Vier-Augen-Prinzip). FakturaPur überweist nichts; die Zahlung ist ein Vermerk.
- **Kontoauszug-Abgleich:** Kontoauszüge einlesen und Zahlungen zuordnen; Zahlungskonten für Bank, Kreditkarte und PayPal.
- **Export für die Steuerberatung:** Aus- und Eingangsrechnungen als DATEV-Datei nach öffentlicher DATEV-Spezifikation (EXTF) oder als CSV. Bereits Exportiertes ist markiert.
- **Volltextsuche** über Kunden, Rechnungen, Angebote und Eingangsrechnungen.
- **Ablageordner für Belege:** Auf Wunsch legt FakturaPur jede festgeschriebene Rechnung und jede Eingangsrechnung zusätzlich als Datei in einem Ordner ab, getrennt nach Ausgang, Eingang und Jahr, auch auf einem Netzlaufwerk.
- **Betriebsprüfung:** Export der Daten und Belege für die Prüfung, befristeter Lesezugang für Prüfer (Server) oder Prüfermodus (Arbeitsplatz) und eine Vorlage für die Verfahrensdokumentation.

**Betrieb**
- **Mehrere Firmen** getrennt führen, jede mit eigenen Daten.
- **Mehrere Benutzer** mit Administrator (im Betrieb mit zentralem Rechner) und **Rollen je Firma**: Sachbearbeiter, Freigeber, Zahlung, Leser und Prüfer. Ein Benutzer kann in jeder Firma eine andere Rolle haben.
- **Automatische Datensicherung** mit Ablage in einem Ordner oder auf einem Netzlaufwerk.
- **Mobil lesbar:** Die Oberfläche passt sich dem Handy an.
- **E-Rechnungs-Viewer:** E-Rechnungen (XML, ZUGFeRD-PDF) lesbar wie eine Rechnung ansehen, drucken oder als PDF speichern, per Doppelklick oder „Öffnen mit“, mehrere Dateien in Reitern, mit Überweisungs-QR-Code (GiroCode) bei Rechnungen in Euro mit IBAN. Die Daten bleiben auf Ihrem Rechner. Der Viewer ist kostenlos und funktioniert auch ohne FakturaPur.

## Betriebsarten

- **Arbeitsplatz:** FakturaPur läuft auf Ihrem Windows-11-Rechner, und Sie arbeiten direkt am Programm. Die Daten liegen auf diesem Rechner. Das ist der einfachste Weg für Selbstständige.
- **Zentraler Rechner (Server):** FakturaPur läuft auf einem Rechner im Büro oder im Heimnetz. Mehrere Personen arbeiten im Browser ihrer Geräte, jeweils mit eigener Anmeldung. Die Verbindung ist verschlüsselt (HTTPS).

Der **E-Rechnungs-Viewer** ist ein kostenloses Zusatzprogramm. Er braucht weder Arbeitsplatz noch zentralen Rechner und funktioniert auch ohne FakturaPur.

## Kostenlos starten

FakturaPur ist in seinem jetzigen Umfang kostenlos. Neue Zusatzmodule können später kostenpflichtig angeboten werden. Nach dem Start können Sie eine **Beispielfirma mit erfundenen Daten** ausprobieren, ohne Ihre eigenen Daten anzufassen. Dann legen Sie Ihre eigene Firma an und starten.

## Als Nächstes

Diese Funktionen sind geplant und noch nicht enthalten:
- Rechnungen aus alten Programmen importieren und in E-Rechnungen umwandeln
- KI-Unterstützung: Steuerung der App und Erfassung von Eingangsrechnungen

## Herunterladen

Alle Dateien stehen unter [Releases](https://github.com/IPRODA-de/FakturaPur/releases/latest) in diesem Repository. Zu jeder Version gehören:

| Datei | Wofür |
|---|---|
| `FakturaPur-Viewer-Setup-<Version>.exe` | A) der E-Rechnungs-Viewer: herunterladen, doppelt anklicken |
| `FakturaPur-Setup-<Version>.exe` | B) FakturaPur für den Arbeitsplatz (Windows 11, 64 Bit): herunterladen, doppelt anklicken; ein .NET SDK ist nicht nötig |
| `FakturaPur-E-Rechnungs-Viewer-<Version>-win-x64.zip` | der Viewer als Paket zum Entpacken (auch für die automatische Aktualisierung) |
| `FakturaPur-<Version>-win-x64.zip` | FakturaPur als Paket zum Entpacken, für den zentralen Rechner (C) und die automatische Aktualisierung |
| `.sha256` zu jeder Datei | Prüfsumme dazu |
| `update.json`, `viewer-update.json` | nur für die automatische Aktualisierung; bitte nicht herunterladen |

Die Einträge „Source code“ fügt GitHub automatisch an; sie enthalten nur diese Seite, nicht das Programm.

**Prüfsumme vergleichen:** In der PowerShell im Ordner der heruntergeladenen Datei

```powershell
Get-FileHash .\FakturaPur-Setup-<Version>.exe -Algorithm SHA256
```

Die ausgegebene Zeichenfolge muss der in der `.sha256`-Datei gleichen (Groß- und Kleinschreibung spielt keine Rolle). Weicht sie ab, verwenden Sie das Paket nicht. Die Prüfsumme belegt, dass die Datei vollständig und unverändert übertragen wurde; wer sie herausgegeben hat, belegt sie nicht, denn sie steht an derselben Stelle wie die Datei. Laden Sie die Programme deshalb nur von dieser Seite. Liegt dem Release `SHA256SUMS.txt.sig` bei, sind die Prüfsummen zusätzlich mit dem Schlüssel der automatischen Aktualisierung signiert.

## Installation

FakturaPur braucht am Arbeitsplatz für sein eigenes Fenster die Windows-Komponente „WebView2“, die auf Windows 11 in der Regel schon vorhanden ist. Der E-Rechnungs-Viewer braucht sie nicht.

**Hinweis zu Windows:** Das Programm ist noch nicht digital signiert. Windows kann deshalb beim Starten oder Entpacken warnen („Der Computer wurde durch Windows geschützt“, SmartScreen). Vorbeugen: Rechtsklick auf die heruntergeladene Datei, „Eigenschaften“, „Zulassen“ anhaken, „OK“, dann erst starten oder entpacken. Erscheint die Warnung trotzdem, wählen Sie „Weitere Informationen“ und „Trotzdem ausführen“. Ein Virenscanner kann eine unbekannte, nicht signierte Setup-Datei zurückhalten; nehmen Sie dann das Paket zum Entpacken. Ist „Intelligente App-Steuerung“ (Smart App Control) von Windows 11 eingeschaltet, blockiert sie nicht signierte Programme ganz.

### A) E-Rechnungs-Viewer

1. `FakturaPur-Viewer-Setup-<Version>.exe` herunterladen, die Prüfsumme vergleichen und die Datei doppelt anklicken. Sie bereitet die Installation in einem eigenen Ordner Ihres Benutzerkontos vor und räumt ihn danach wieder auf.
2. Ohne Setup-Datei: die ZIP-Datei in einen beliebigen Ordner entpacken und im Ordner `app` die Datei `FakturaPur.Viewer.exe` doppelt anklicken.
3. Beim ersten Start fragt er „Jetzt installieren?“. Mit „Ja“ richtet er sich für Ihr Benutzerkonto ein (ohne Administratorrechte): Startmenü, Desktop-Symbol, ein Eintrag unter „Apps“ sowie für XML- und PDF-Dateien der Eintrag unter „Öffnen mit“ und im Rechtsklick-Menü „Mit E-Rechnungs-Viewer öffnen“ (im kurzen Menü von Windows 11 gegebenenfalls erst unter „Weitere Optionen anzeigen“). Mit „Nein“ beendet sich das Programm wieder.
4. Starten Sie den Viewer ab dann über das Startmenü oder das Desktop-Symbol. Das Symbol in der Taskleiste heften Sie selbst an (Rechtsklick auf das Symbol, „An Taskleiste anheften“).
5. Eine E-Rechnung (XML oder PDF mit ZUGFeRD) auswählen, etwa per Doppelklick oder über „Datei wählen“. Sie sehen sie lesbar wie eine Rechnung; drucken oder als PDF speichern können Sie sie von dort. Das PDF trägt den Hinweis, dass es eine Kopie ist.
6. Rechnungen per Rechtsklick „Öffnen mit“ öffnen: Wählen Sie beim ersten Mal den Viewer aus und bestätigen Sie „Immer diese App verwenden“ (für XML ist das ein Doppelklick auf die Datei). Windows erlaubt Programmen nicht, das selbst festzulegen; Ihr Standardprogramm für PDF bleibt unverändert.

**Aktualisieren:** Siehe unten unter „Aktualisierung“. **Entfernen:** unter „Apps“ in den Windows-Einstellungen („Installierte Apps“, E-Rechnungs-Viewer, „Deinstallieren“). Der Viewer liest die Datei nur auf Ihrem Rechner, speichert keine Rechnungsdaten und ist nur auf diesem Rechner erreichbar.

### B) Arbeitsplatz

1. `FakturaPur-Setup-<Version>.exe` herunterladen, die Prüfsumme vergleichen (siehe oben) und die Datei doppelt anklicken.
2. Ohne Setup-Datei: die ZIP-Datei in einen beliebigen Ordner entpacken und im Ordner `app` die Datei `FakturaPur.exe` doppelt anklicken.
3. Beim ersten Start fragt das Programm „Jetzt installieren?“. Mit „Ja“ richtet es sich für Ihr Benutzerkonto ein (ohne Administratorrechte): Startmenü, Desktop-Symbol und ein Eintrag unter „Apps“. Mit „Nein“ beendet sich das Programm wieder.
4. Starten Sie FakturaPur ab dann über das Startmenü oder das Desktop-Symbol; den entpackten Ordner brauchen Sie nicht mehr. Das Symbol in der Taskleiste heften Sie selbst an (Rechtsklick auf das Symbol, „An Taskleiste anheften“); Windows erlaubt das Programmen nicht.
5. Beim ersten Start bestätigen Sie die Beta-Bedingungen und können die Beispielfirma ausprobieren oder gleich Ihre eigene Firma anlegen.

**Aktualisieren:** Siehe unten unter „Aktualisierung“. **Entfernen:** unter „Apps“ in den Windows-Einstellungen („Installierte Apps“, FakturaPur, „Deinstallieren“). Beim Entfernen fragt das Programm, ob auch Ihre Daten (Rechnungen, Kunden, Belege) gelöscht werden sollen; Vorgabe ist „Nein“, die Daten bleiben dann erhalten.

### C) Zentraler Rechner (Server)

Für mehrere Personen richten Sie FakturaPur auf einem zentralen Rechner im Büro oder im Heimnetz ein. Die Einrichtung macht der Systemadministrator mit dem Skript `setup.ps1` in einer PowerShell als Administrator, Schritt für Schritt. Dabei wählen Sie die Datenbank, richten die verschlüsselte Verbindung (HTTPS) ein und melden die Geräte an.

Die vollständige Anleitung mit allen Befehlen, Voraussetzungen, Sicherung, Aktualisierung und Entfernen steht in **[BETRIEB.md](BETRIEB.md)**. Die ausführliche Anleitung für den Server (`NOTEBOOK_SERVER.html`) liegt im Programmpaket.

## Aktualisierung

FakturaPur sucht beim Start und danach etwa alle 15 Minuten nach einer neuen Version. Die Suche lässt sich unter „Einstellungen“ abschalten.

- **Am Arbeitsplatz:** Eine neue Version installiert sich beim Programmstart selbst, mit Hinweis („Jetzt nicht“ bricht ab): FakturaPur lädt sie, prüft die Signatur, sichert Ihre Daten und startet kurz neu. Während Sie arbeiten, wird nichts installiert. In den Einstellungen wählen Sie stattdessen „Nur anzeigen“ (Installation erst nach Ihrem Klick) oder „Aus“.
- **Am zentralen Rechner:** Nur der Systemadministrator sieht den Hinweis und aktualisiert per Klick, mit zweitem Faktor, im eigenen Netz über https oder am Server selbst; Einzelheiten stehen in [BETRIEB.md](BETRIEB.md).
- **Der E-Rechnungs-Viewer** arbeitet genauso; die drei Stufen wählen Sie unten im Fenster.

## Datenschutz

Ihre Daten bleiben auf Ihrem eigenen Rechner. FakturaPur fragt nur bei GitHub nach neuen Versionen; GitHub sieht dabei die IP-Adresse des Rechners. Rechnungs- oder Kundendaten werden nie gesendet. Am Arbeitsplatz und im E-Rechnungs-Viewer werden neue, signierte Versionen beim Programmstart selbst installiert; in den Einstellungen (Viewer: unten im Fenster) stellen Sie auf „Nur anzeigen“ oder „Aus“. Ein Server wird nur durch den Serveradministrator aktualisiert. Vor jedem Update von FakturaPur entsteht eine Datensicherung. Der E-Rechnungs-Viewer fragt zum ersten Mal, nachdem Sie den Hinweis dazu bestätigt haben.

## Rückmeldung

Ihre Rückmeldung hilft uns sehr. Schreiben Sie an **info@iproda.de** oder nutzen Sie in der App den Knopf „Problem melden“. Er stellt eine fertige E-Mail zusammen; Sie sehen den ganzen Text vor dem Senden, FakturaPur sendet nie selbst etwas.

## Kontakt und Rechtliches

- E-Mail: info@iproda.de
- Webseite: https://www.iproda.de/FakturaPur.html
- Die Nutzungsbedingungen und die Lizenzen der enthaltenen Bausteine zeigt FakturaPur unter „Einstellungen“; sie liegen auch im Programmpaket.

© IPRODA.de Jürgen Teufel. Alle Rechte vorbehalten.
