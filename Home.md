

# Erstellung eines Simulationsergebnisses für E-Fahrzeuge zur Einhaltung der EU-Verordnung

## Status

Aktuell besteht die Forderung, Simulationen aller Elektrofahrzeuge im Betrieb zu erstellen. Hierfür gibt es mehrere Domains, welche benötigt werden, um die Simulation durchführen zu können. 

## Kontext

Um den Richtlinien der EU gerecht zu bleiben, müssen Simulationen aller E-Fahrzeuge erstellt werden. Es soll anhand einer Konfigurationsnummer bei den Domains Vehicle-Data und Logistics erfragt werden, was die Messdaten, Gewichte und Abmessungen der Bestandteile des jeweiligen Fahrzeugs sind. Aus diesen Daten soll dann eine entsprechende Simulation erstellt werden.

## Entscheidung

Für die Umsetzung dieses Simulationsergebnisses, haben wir uns für das Architektur-Pattern "Pipes und Filter" entschieden, da dieses Pattern unseren Vorstellungen des Programmablaufs entspricht. In der ersten Pipe wird die Konfigurationsnummer des Dokumentendrucks an das System übergeben und dort dekodiert. Daraufhin werden dann zuerst über die Schnittstelle von Logistics die Gewichte und Abmessungen abgefragt und anschließend gespeichert. Die nächsten Pipes beinhalten die Abfrage der Messdaten über die Schnittstelle zu Vehicle-Data und ebenfalls das anschließende Speichern. Abschließend wird dann aus diesen Daten das Simulationsergebnis mit vesto4j erstellt und in der letzten Pipe an den Dokumentendruck zurückgeliefert.

## Konsequenzen

Durch die Pipes-und-Filter-Architektur wird der Prozess schritt für schritt ausgeführt. Der Vorteil dessen ist die Übersichtlichkeit und die Vereinfachung des Vorgangs, da der Programmablauf sequenziell ist. 

Durch das Verbinden der Pipes gibt es keinen gemeinsamen Status, sodass die Laufzeit bei einem anderen Architekturpattern eventuell verkürzt werden könnte, da gewisse Abläufe in dem Programm, wie zum Beispiel der Aufruf der beiden Schnittstellen zu Logistics und Vehicle-Data gleichzeitig aufgerufen werden könnten.