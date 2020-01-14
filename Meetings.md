# Meetings
## November 4, 2019
- Dokumente auf Englisch ok, insofern konsistent
- Beispiel-Exceldatei möglich, sobald vorhanden
- Rechner werden nicht exklusiv für Recherche genutzt (Toggle)
- Wir können davon ausgehen, dass die Rechner Windows 10 haben
- Datenbank (Server) bevorzugt, am besten flexibel (Datenbank oder lokal), eventuell .mkv?. Gespeichert pro Session
- Python/R API optional
- Browser: Chrome/Mozilla
- Mouseheatmap eher nicht (wenn, dann generieren aus Events). Mausbewegung eher unwichtig
- Events modularisieren. Datensammlung ggf. abhängig von Website, Presets erstellen und selektierbar machen
- Browserinteraktion/Clipboardevents: ja, wie beschrieben
- Videostream statt screenshots (mkv, mpeg7 ...)
- bestenfalls Indikator für laufende Aufnahme. GUI/Menu minimal
- Strategien für Websitetypen. Vererbung: Abstraktes Event -> Event...
- Fokus Nutzerinteraktion: Start/Stopp
- keine Visualisierung, maximal zur (teilw.) Datenlöschung (versehntliche Aufnahme) --> Nutzer sieht, was aufgezeichnet wurde (Transparenz)
- voraussichtlich keine parallelen Browsersessions
- Anzahl Bildschirme unbekannt
- kein Treffen am 23.12., erst wieder 13.01.
- Websites sind bekannt, aber flexibel. Linkliste erhalten wir bis Mittwoch

## November 11, 2019
- Windows-build: version 1903 not guaranteed, but some version of Windows 10 can be assumed
- Audio-recording: none required/wanted
- functional specifications are a more precise version of necessary requirements
- default-filter: rather not, but make think about which default settings could be feasible. Better save too much information than lose some.
- generally, filter functionality should be available
- Session-identifiers: yes (the sessions should also be associated to individual users, e. g. the windows-accountname should suffice as such an identifier)
- Recordings should only be accessible by the correct windows-user (local data could for example be stored in the corresponding user directory)
- If we implement a server-based solution, we should use a VM of teco. No on-premise servers.
- Editing/Deletion of recordings should only be possible on locally stored data (z. B. show a save-dialog on session-completion, asking if the recording should be saved), no alteration after the data has been sent to the server (if applicable)

## November 18, 2019

Commented FSD: [PSEFunctionalSpecifications.pdf](uploads/248b8ae6246068c5ed19ded9941ca272/PSEFunctionalSpecifications.pdf)