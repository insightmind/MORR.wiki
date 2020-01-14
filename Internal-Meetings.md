## November 7, 2019

Vorläufige Struktur Pflichtenheft:
- Einführung/Motivation
- Zielbestimmung
- Produkteinsatz
- Produktumgebung
- Funktionale Anforderungen (mit Verweis auf Produktdaten):
	- keine Details wie explizites Datenformat
- Produktdaten (z. B. Mausevents, Tastaturinput, Browserevents)
- Nichtfunktionale Anforderungen (Installierbarkeit durch Endnutzer/IT)
	- Verständlichkeit
- Globale Testfälle (Orientierung an Beispiel Pflichtenheft "Azure Chatbot"): Integrationstests etc.
- Szenarien (Aufteilen nach funktionalen Anforderungen)
- Systemmodelle:
	- Benutzergruppen: Ärzte, Forscher/IT, Administrator
	- Grobe Architektur-Übersicht, ggf. als Graph
	- Anwendungsfälle
- Benutzerschnittstelle
- Durchführbarkeitsanalyse
	- nutzbare Frameworks, ähnliche Produkte

Brainstorming Inhalte:
- Funktionale Anforderungen:
	- Aufnahme starten und stoppen
	- auf Daten zugreifen / Daten extrahieren
	- Indikation einer laufenden Session
	- Anzeige aufgenommener Sessions
- Wunschkriterien:
	- aufgezeichnete Daten bearbeiten
	- minimale/maximale Aufnahmelänge konfigurieren
	- Abfrage bei Aufnahmestop, ob gespeichert wird (konfigurierbar)
	- Stop nach X Sekunden idle
	- websitespezifische Konfiguration der aufgezeichneten Events //TODO: Rücksprache halten, ob das ein Musskriterium ist
- Abgrenzungskriterien:
	- Aufnahmen sollen nicht heimlich passieren: Nutzer muss jederzeit informiert sein
	- Daten werden nicht verarbeitet/interpretiert, um dem Benutzer Suchvorschläge o. ä. zu präsentieren
- nicht-funktionale Anforderungen
	- Software verlangsamt Rechner nicht spürbar
	- Ein nicht Technik-affiner Benutzer soll das Programm nach einer kurzen Einführung (5 Minuten) selbstständig bedienen können
	- Erweiterbarkeit (ist das nicht-funktional?)
	- Zuverlässigkeit
	- Datenschutzhinweis beim Starten der Aufnahme
- Produktdaten:
	- Fenster bekommt Fokus
	- Videostream (Framerate konfigurierbar?) mit Audio?
	- Mausevents (Klicks, Scrollen, Mausvektor)
	- Tastatureingaben
	- Browserevents:
		- Seitenaufrufe
		- Menuinteraktionen (Öffnen, Auswahl)
		- Eingaben/Inhalte von Textfeldern
		- Website-Interaktionen (Javascript-injection?)
		- Seiteninhalt (Semantik)
		- Inhalte von Popups
	- Sessions-IDs
	- Prozessnamen
- Globale Testfälle:
	- Nutzer startet Aufnahme, öffnet eine Website, macht 5 Klicks...
	- Nutzer logged sich bei laufender Aufnahme aus (Aufnahme sollte gesichert werden, falls spezifiziert)

Planung nächste Tage:
- Zuteilung Kapitel siehe Issues in GitLab

Nächstes Treffen: Donnerstag 14.11.2019, Informatik Bibliothek Raum 001.5
Organisatorisch: Slack-Kommunikation ab sofort auf Englisch
