

# Erstellung eines Simulationsergebnisses für E-Fahrzeuge zur Einhaltung der EU-Verordnung

## Status

Aktuell besteht die Forderung, Simulationen aller Elektrofahrzeuge im Betrieb zu erstellen. Hierfür gibt es mehrere Domains, welche benötigt werden, um die Simulation durchführen zu können. 

## Kontext

Um den Richtlinien der EU gerecht zu bleiben, müssen Simulationen aller E-Fahrzeuge erstellt werden. Es soll anhand einer Konfigurationsnummer bei den Domains Vehicle-Data und Logistics erfragt werden, was die Messdaten, Gewichte und Abmessungen der Bestandteile des jeweiligen Fahrzeugs sind. Aus diesen Daten soll dann eine entsprechende Simulation erstellt werden.

## Entscheidung

Unsere Entscheidungsmöglichkeiten dazu, welche Programmiersprache wir für die programmiertechnische Umsetzung des Simulationsergebnisses anwenden, sind relativ begrenzt. Das liegt daran, dass wir bisher nur mit der Programmiersprache "Java" programmiert haben. Somit haben wir uns auch für Java entschieden, und andere Programmiersprachen sind nicht sehr stark in Frage gekommen.

Als Entwicklungsumgebung haben wir uns für "Eclipse" entschieden. Dort haben wir "Packages" erstellt, um den Code in logisch zusammenhängende Gruppen zu organisieren und um eine gewisse Struktur zu schaffen. In diesen befinden sich die jeweiligen Klassen, die benötigt werden, um die Architektur auf programmiertechnische Weise umzusetzen, wie beispielsweise die "Pipes und Filter"-Architektur.


## Konsequenzen

Neben der Tatsache, dass wir bisher nur mit Java programmiert haben, bietet die Programmiersprache auch viele weitere Vorteile. Java ist vor allem plattformunabhängig und kann so auf unterschiedlichen Betriebssystemen ausgeführt werden, ohne dafür den Code selbst ändern zu müssen. 

Ein weiterer Grund liegt in der Robustheit von Java: dadurch, dass der Compiler die Korrektheit des Codes während der Kompilierung überprüft, werden Fehler bereits zur Kompilierzeit erkannt und nicht erst zur Laufzeit.

Außerdem verfügt Java über eine sehr umfangreiche Standardbibliothek. Diese enthält viele nützliche Klassen und Methoden, die uns die Arbeit erleichtern können.

Darüber hinaus gilt Java allgemein als eine der beliebtesten und weit verbreitetsten  Programmiersprache, sodass es entsprechend viele Entwickler und Ressourcen dazu gibt, die uns bei der Entwicklung und/oder bei Fehlerbehebungen helfen können.

