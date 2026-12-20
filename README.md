# FakturaPur

> ## Bitte noch nicht verwenden
>
> FakturaPur ist noch in Entwicklung und **noch nicht zur Verwendung freigegeben**. Bitte nehmen Sie es nicht in Betrieb, auch nicht zum Ausprobieren. Vor einer ersten Verwendung bitte Rücksprache mit **info@iproda.de** halten.

Rechnungsprogramm für Selbstständige und kleine Firmen: Kunden, Angebote, Zeiterfassung, Rechnungen als E-Rechnung (ZUGFeRD und XRechnung), Eingangsrechnungen und Export für den Steuerberater. FakturaPur läuft auf Ihrem eigenen Windows-Rechner und wird im Browser bedient.

> **Beta-Version: noch nicht fertig, sie kann Fehler enthalten. Nur für Unternehmer.**
>
> Wir empfehlen, FakturaPur zunächst mit **Testdaten** zu nutzen. Wir verhindern es nicht, wenn Sie gleich mit echten Daten arbeiten, das geschieht aber auf eigene Verantwortung: Machen Sie vorher eine Datensicherung und prüfen Sie alle Ergebnisse (Rechnungen, E-Rechnungen, Summen, Exporte), bevor Sie sie verwenden.

## Herunterladen

Die Ausgaben stehen unter „Releases“ in diesem Repository. Zu jeder Ausgabe gehören:

| Datei | Inhalt |
|---|---|
| `FakturaPur-<Version>-win-x64.zip` | Programm für Windows 11 (64 Bit), ein .NET SDK ist nicht nötig |
| `FakturaPur-<Version>-win-x64.zip.sha256` | Prüfsumme des Pakets |
| `update.json`, `update.json.sig` | Beschreibung der Ausgabe mit Prüfsumme (SHA-256) für die Aktualisierung im Programm, dazu die Signatur. In der Beta prüft das Programm nur die Prüfsumme über HTTPS; eine Signaturpflicht kommt erst nach der Beta (eine vorhandene Signatur wird geprüft, sobald der öffentliche Schlüssel im Programm liegt) |
| `NOTEBOOK_SERVER.html` | Anleitung zum Einrichten auf einem Windows-11-Rechner im Heimnetz |
| `FakturaPur-<Version>-Lizenzhinweise.zip` | Lizenzen der enthaltenen Bausteine anderer Urheber |

Die Einträge „Source code“, die GitHub selbst anfügt, enthalten nur diese Seite, nicht das Programm.

## Prüfsumme vergleichen

In der PowerShell, im Ordner der heruntergeladenen Datei:

`Get-FileHash .\FakturaPur-<Version>-win-x64.zip -Algorithm SHA256`

Die ausgegebene Zeichenfolge muss der in der `.sha256`-Datei gleichen (Groß- und Kleinschreibung spielt keine Rolle). Weicht sie ab, verwenden Sie das Paket nicht.

Das Paket ist noch nicht digital signiert. Windows kann beim Start warnen.

## Einrichten

Folgen Sie der Anleitung `NOTEBOOK_SERVER.html`. Die Nutzungsbedingungen und die Lizenzen der Bausteine zeigt FakturaPur unter „Einstellungen“.

© IPRODA.de Jürgen Teufel. Alle Rechte vorbehalten.
