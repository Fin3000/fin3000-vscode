# Fin3000.com für VS Code mit GitHub Copilot

**Fin3000.com – die AI-First-Buchhaltungslösung aus Deutschland.**

**Buchhaltung selber machen lassen.**

Für Selbstständige und Unternehmen jeder Größe.

Verbinde GitHub Copilot in VS Code per MCP mit Fin3000.com und gib deinem KI-Agenten einen Auftrag.

> Mach meine Buchhaltung für November. Zeig mir, welche Belege noch fehlen.

Dein KI-Agent ordnet Belege zu, gleicht Zahlungen ab und bucht nach DATEV
mit dem Kontenrahmen SKR03 oder SKR04. Er kann Rechnungen schreiben und
deine Umsatzsteuer-Voranmeldung für den ELSTER-Versand vorbereiten.
Du legst fest, was er tun darf. Die Meldung sendest du selbst in Fin3000.com ab.

Version 1.6.2 · [ZIP herunterladen](https://github.com/Fin3000/fin3000-vscode/releases/latest/download/fin3000-vscode.zip) · [Einrichtung](https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/) · [Berechtigungen](https://app.fin3000.com/features#mcp) · [Datenschutz](https://fin3000.com/datenschutz/)

## Einrichtung

Prüfe in der Befehlspalette mit `MCP: List Servers`, ob der Server `fin3000` bereits eingerichtet ist. Sichere die vorhandenen Einstellungen und wähle einen der beiden Wege.

- [Server in VS Code einrichten](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fin3000%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.fin3000.com%252Fmcp%2522%257D). Öffne den Link im Browser und prüfe die angezeigte Serveradresse vor dem Einrichten. Falls dein Browser den Wechsel zu VS Code blockiert, verwende die Projektdatei.
- Für ein Projekt enthält das entpackte Paket die [Projektdatei .vscode/mcp.json](.vscode/mcp.json). Übernimm nur `servers.fin3000` in den Abschnitt `servers` deiner Projektdatei. Bei einer neuen Datei kannst du die Vorlage kopieren. Achte darauf, lokale Einstellungen nicht ungewollt ins Projekt einzuchecken.

Starte den Server über die Befehlspalette. Prüfe dort vor einem Update auch die Benutzereinstellungen auf doppelte Einträge. Zum Entfernen stoppe den Server und lösche nur `fin3000` im gewählten Geltungsbereich. Bei Problemen stelle die Sicherung wieder her.

## Erste Abfrage

Prüfe die Adresse `https://api.fin3000.com/mcp`. Melde dich als Kontoinhaber über den Browser an. Gib keinen API-Schlüssel im Chat ein. Die Rechte für KI-Assistenten gelten für alle verbundenen Clients. Für diese Frage genügt Lesezugriff.

> Welche Kundenrechnungen sind heute bei meiner Firma Musterbüro überfällig? Zeige Rechnungsnummer, offenen Betrag und Stichtag. Berücksichtige alle Seiten. Ändere nichts.

Ersetze Musterbüro durch deinen Firmennamen. Vergleiche die Antwort mit den offenen Posten derselben Firma zum selben Stichtag. Auch null Treffer sind ein gültiges Ergebnis. Bei einem Anmeldefehler prüfe den aktivierten KI-Zugang und die Anmeldung als Kontoinhaber. Bei einer abgewiesenen Rücksprungadresse melde Client und Version an den [Support](https://fin3000.com/kontakt/). Sende keine Zugangsdaten.

Trenne beim Entfernen auch die zugehörige OAuth-Verbindung. Eine Änderung der gemeinsamen Rechte wirkt sich auf andere Assistenten aus.
