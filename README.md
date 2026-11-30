# Harmonische Strukturen in Salsa- und Bachata-Musik

### Korpusbasierte Analyse mithilfe mithilfe von Pitch-Class-Sets

Dieses Repositorium begleitet eine Bachelorarbeit im Studienfach Musikwissenschaft, in der die harmonischen Strukturen populärer Salsa- und Bachata-Musik mithilfe computergestützter und statistischer Methoden untersucht werden.


Abstract:

Diese Arbeit untersucht die harmonischen Strukturen populärer Salsa- und Bachata-Songs und geht der Frage nach, in welchen Merkmalen sich die Akkordfolgen beider Genres unterscheiden. Hierzu wird eine korpusbasierte Analyse von jeweils 30 Songs pro Genre mit theoriegeleiteten Hypothesen durchgeführt. Die Akkordfolgen der kompletten Songs wurden manuell transkribiert und in transpositionsinvariante Sequenzen von Pitch-Class-Sets (PCS) umgewandelt. Auf dieser Grundlage wurden Verteilungen der PCS und ihrer Kardinalitäten, Übergangsintervalle, Quintdistanzen, N-Gramme sowie Netzwerke der häufigsten Akkordwechsel deskriptiv-statistisch verglichen. Anschließend wurden die Befunde um inferenzstatistische Signifikanztests und algorithmischer Genre-Klassifikation ergänzt.
Dier Ergebnisse zeigen deutliche Genre-Unterschiede in der harmonischen Organisation der Akkordfolgen: Salsa-Songs sind durch eine höhere Akkorddichte, häufige Verwendung erweiterter Akkorde, jazztypische Akkordwechsel und häufige Bewegung entlang direkter Quintlinien geprägt. Bachata-Songs weisen eine stärkere Präsenz einfacher Dreiklänge auf, die Bewegungen der Basstöne verlaufen kleinschrittiger und einige harmonische Muster werden songübergreifend häufig wiederholt. Verschiedene Genre-Klassifikationsmodelle erreichen je nach Merkmal Genauigkeiten zwischen 70 % und 90 %. Bemerkenswert ist, dass die Unterschiede auch in einer auf Dreiklänge reduzierten, harmonischen Kernstruktur Bestand haben und sich die Song-Akkordfolgen auch dann noch größtenteils ihrem Genre zuordnen lassen. Die Befunde stützen die aufgestellten Hypothesen und die angewandte Methode ist auf weitere Korpora und Musikgenres übertragbar. 


## Forschungsziel

Die Arbeit untersucht strukturelle Gemeinsamkeiten und Unterschiede zwischen den harmonischen Akkordfolgen von Salsa und Bachata. Im Mittelpunkt stehen Akkordqualitäten, Verteilungen von Pitch-Class-Sets, harmonische Übergänge und wiederkehrende Akkordmuster.

Die Untersuchung folgt einem explorativen, korpusbasierten Ansatz mit theoriegeleiteten Hypothesen und inferenzstatistischer Auswertung.

## Korpus und Methodik

Die Untersuchung basiert auf einem Korpus von 60 Songs:

- 30 Salsa-Songs
- 30 Bachata-Songs

Die Akkordfolgen wurden manuell transkribiert und mithilfe einer transpositionsinvarianten, relativen Modulo-12-Darstellung in Pitch-Class-Set-(PCS)-Sequenzen umgewandelt.

Die Analyse umfasst:

- Akkorddichte und Kardinalitäten der Akkorde
- Verteilungen der Pitch-Class-Sets
- Harmonische Kernstruktur auf Grundlage von Dreiklängen
- Gerichtete Intervalle zwischen Akkordübergängen
- Abstände im Quintenzirkel
- Bi-, Tri- und Tetragrammanalysen
- Visualisierungen von Übergangsnetzwerken
- Songähnlichkeit und Genreklassifikation

Die statistische Auswertung kombiniert deskriptive Statistik, Welch-t-Tests, Mann-Whitney-U-Tests, Effektstärken und Klassifikationsverfahren des maschinellen Lernens.

## Reproduzierbarkeit der Analysen

Das Notebook ist so konzipiert, dass es sowohl in Google Colab als auch in einer lokalen Jupyter-Umgebung ausgeführt werden kann.

1. Dieses Repository klonen oder herunterladen.
2. Die in `requirements.txt` aufgeführten Abhängigkeiten installieren.
3. Den benötigten Datensatz salsa_bachata_corpus.csv im dokumentierten Format bereitstellen.
4. Das Notebook ausführen

## Verfügbarkeit der Daten

Der weitgehend vollständige songbezogene Datensatz salsa_bachata_corpus.csv enthält manuell transkribierte Akkordfolgen sowie Metadaten aus externen Quellen. Seine öffentliche Weitergabe setzt voraus, dass die einschlägigen Nutzungs- und urheberrechtlichen Genehmigungen geklärt sind.

## Zitieren

Bei der Verwendung des Codes oder der Forschungsmaterialien wird darum gebeten, die zugehörige Bachelorarbeit und die entsprechende Version dieses Repositories zu zitieren.

Die erforderlichen Angaben finden sich in `CITATION.cff`.

## Danksagung und Datenquellen

Für die Untersuchung werden öffentlich verfügbare Musikmetadaten und Informationen zu Playlists verwendet. Zu den Metadatenquellen gehören die Spotify Web API und Discogs. Darüber hinaus wurden Playlists von Spotify, Apple Music und YouTube herangezogen.

Die Identifikation der Akkorde wurde durch Tools wie ChordAI, Chordify, Ultimate Guitar und Cifra Club unterstützt. Die endgültigen Akkordtranskriptionen wurden anschließend manuell überprüft.

## Einschränkungen

Das Korpus umfasst 60 ausgewählte populäre Songs und erhebt keinen Anspruch darauf, die Gesamtheit eines der beiden Musikgenres abzubilden. Die Akkordtranskriptionen beruhen teilweise auf interpretativen Entscheidungen. Zudem abstrahiert die PCS-Repräsentation von verschiedenen Aspekten der musikalischen Aufführung, darunter Rhythmus, Dynamik und Artikulation.

Die Ergebnisse sind daher als explorative Befunde innerhalb des untersuchten Korpus zu interpretieren.

## Kontakt

Bei Fragen zur Methodik oder zur technischen Umsetzung können die Issues dieses GitHub-Repositories genutzt werden.
Für weitere Fragen oder Anregungen:

simonellinghoven@gmail.com
