# OmniCloud - Verwaltung virtueller Maschinen

## Projektübersicht

**OmniCloud** ist ein fiktiver Cloud-Anbieter, der virtuelle Maschinen (VMs) vermietet. Das Ziel dieses Projekts ist es, eine Website zu entwickeln, die die **VM-Provisionierung**, **Verwaltung** und **Abrechnung** simuliert. Das Projekt wurde im Rahmen eines Schulprojekts an der **Informatikmittelschule (IMS)** entwickelt.

Die Website ermöglicht es Kunden, virtuelle Maschinen mit verschiedenen Spezifikationen wie **CPU**, **RAM** und **Speicherplatz** zu konfigurieren und zu bestellen. Die Backend-Logik sorgt dafür, dass die VMs korrekt auf verfügbare Server verteilt und die Kosten berechnet werden.

### VM-Provisionierung:

Kunden können VMs bestellen, indem sie die Anzahl der Prozessoren (CPU), den Arbeitsspeicher (RAM) und den Speicherplatz (SSD) auswählen.

### Automatische Ressourcenprüfung:

Es wird sichergestellt, dass die bestellten VMs nur auf Servern bereitgestellt werden, die genügend Kapazitäten haben.

### VM-Ausserbetriebnahme:

Kunden können VMs löschen, um die Ressourcen wieder freizugeben.

### Kostenberechnung:

Der Gesamtpreis der VM wird auf Basis der gewählten Spezifikationen berechnet.

### Datenmanagement:

Kundenspezifische Daten werden in einer externen Datei gespeichert und bei zukünftigen Sitzungen wieder geladen.

## Technologien

- **Frontend**: HTML, CSS
- **Backend**: PHP
- **Datenmanagement**: Speicherung und Bearbeitung von Daten in externen Dateien

## Nutzung

### VM-Bestellung:

- Wählen Sie die Anzahl der CPU-Kerne, den Arbeitsspeicher und den Speicherplatz, um Ihre VM zu konfigurieren.
- Das System prüft, ob noch genügend Ressourcen auf den physischen Servern vorhanden sind.
- Wenn die VM bereitgestellt werden kann, wird der Preis berechnet und angezeigt.

### VM-Löschung:

- Bereits erstellte VMs können gelöscht werden, wodurch die genutzten Ressourcen wieder freigegeben werden.

### Preisberechnung:

- Der Preis für die VM wird aus den Kosten für CPU, RAM und SSD zusammengerechnet.
- Der Gesamtumsatz für alle aktiven VMs kann ebenfalls berechnet werden.

## Anforderungen

- Webserver mit PHP-Unterstützung
- Möglichkeit, Dateien serverseitig zu lesen und zu schreiben

## Herausforderungen

Eine der größten Herausforderungen war die Implementierung der Datenverwaltung, da die bestellten VMs und deren Spezifikationen über verschiedene Sitzungen hinweg gespeichert werden mussten. Dies wurde durch das Speichern der Daten in einer externen Datei gelöst, die bei jeder neuen Bestellung aktualisiert wird.

## Team

Das Projekt wurde von **Anis Tabakovic**, **Mirella Damiano** und **Vincent Bernardini** im Rahmen eines Schulprojekts an der Informatikmittelschule entwickelt.
